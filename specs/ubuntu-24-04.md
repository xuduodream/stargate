# Spec: Migrate stargate hosts to Ubuntu 24.04

- **Status:** Implemented — pivot target; pending blueprint/bundle verification gate (R3)
- **Decision (2026-12-20):** first apply with `ubuntu_26_04` in `eu-west-3` failed with
  `NotFoundException: The specified blueprint does not exist or is deprecated: ubuntu_26_04`.
  Target changed to `ubuntu_24_04` (verify it is offered by Lightsail in target regions — see R3).
- **Date:** 2026-12-20
- **Scope:** AWS Lightsail (`terraform/aws/lightsail`) — primary target.
  EC2 and GCP equivalents are listed as optional follow-ups.

## 1. Goal

Switch newly provisioned stargate VMs from Ubuntu 22.04 (`ubuntu_22_04`) to Ubuntu 24.04
(`ubuntu_24_04`) end-to-end: Terraform blueprint, cloud-init provisioning, Ansible
configuration, and the reboot service. Existing 22.04 instances must not be modified or
replaced as part of this change.

## 2. Non-goals

- Migrating existing running instances in place (no distro upgrade path is provided;
  a 24.04 host is a new instance under a new name/subdomain).
- Changing the proxy stack (trojan-go / Caddy / Namecheap DDNS) beyond what is required
  for OS compatibility.
- EC2/GCP image updates (see §7 follow-ups — separate change unless requested).

## 3. Current state

| Component | File | Current value / behavior |
|---|---|---|
| Lightsail blueprint | `terraform/aws/lightsail/lightsail.tf:58` | `machine_config.os = "ubuntu_22_04"` → used as `blueprint_id` |
| Cloud-init | `terraform/aws/lightsail/setup_ubuntu.sh.tftpl` (identical copies also in `aws/ec2`, `gcp/gce`, `scripts/`) | installs `ansible` via apt; calls `docker-compose` (v1) in generated `/opt/stargate_reboot.sh` |
| Docker install | `ansible/stargate_playbook.yml:15-28` | `apt_key` + Docker repo hardcoded to suite `focal` |
| Python Docker libs | `ansible/stargate_playbook.yml:124-131` | `pip install docker==6.1.3 docker-compose==1.29.2 requests==2.31.0` |
| Compose orchestration | `ansible/stargate_playbook.yml:133-141, 170-178` | legacy `docker_compose` module (targets v1) |
| tfvars | `terraform/aws/lightsail/sg04-fr.tfvars` (gitignored) | does not override `machine_config` |

## 4. Compatibility review (Ubuntu 24.04 / "noble")

Verified facts:
- Docker's apt repository publishes a `noble` suite
  (`download.docker.com/linux/ubuntu/dists/` lists `noble`). The playbook still pins
  `focal`, which is stale and must not be relied on.

Assumptions to verify at implementation time:
- Lightsail offers blueprint `ubuntu_24_04` in every target region
  (`ap-southeast-1`, `ap-northeast-1`, `ap-northeast-2`, `ap-south-1`, `eu-west-3`).
- `micro_3_0` bundle is available in `eu-west-3` (note in `lightsail.tf:64`: "india uses
  nano_2_1 instead").
- Ubuntu 24.04 default Python is 3.12 (distutils removed) and the environment is PEP 668 managed
  (`externally-managed-environment`).
- Ubuntu 24.04 apt archive provides either `ansible` (with `community.docker`) or only
  `ansible-core`.
- `apt-key` binary may be absent; `apt_key` Ansible module is deprecated.
- `dnsutils`/`bind9-dnsutils` may not be preinstalled on minimal 24.04 cloud images
  (playbook uses `nslookup` at line 155 but never installs it).

Risks and required mitigations:

| ID | Severity | Risk | Mitigation |
|---|---|---|---|
| K1 | Blocker | `docker-compose==1.29.2` imports `distutils`, removed in Python ≥3.12 → cannot run on 24.04 | Drop pip `docker-compose`; use Compose v2 plugin (`docker-compose-plugin` already in package list) |
| K2 | Blocker | System-wide `pip install` fails under PEP 668 | Remove pip task; if Python `docker` SDK is needed, use apt `python3-docker` |
| K3 | Blocker | `docker-compose` (v1) command missing for `stargate_reboot.sh` and external `trojan-go-caddy` scripts | Install a `docker-compose` shim pointing at the compose v2 plugin binary, and/or switch generated script to `docker compose` |
| K4 | High | Docker repo suite `focal` mismatched with noble | Parameterize by `ansible_distribution_release` |
| K5 | High | `ansible` package / `community.docker` collection availability | Verify on target image; fall back to `ansible-core` + `ansible-galaxy collection install community.docker` |
| K6 | Medium | `apt_key` module deprecated / `apt-key` removed | Use keyring file + `[signed-by=...]` |
| K7 | Medium | Legacy `docker_compose` module requires v1 | Use `community.docker.docker_compose_v2` |
| K8 | Medium | `nslookup` may be missing | Add `bind9-dnsutils` to package list |
| K9 | Low | Changing `blueprint_id` forces replacement of `aws_lightsail_instance` | Only test with new instance name/subdomain; never apply to existing sg04 state |
| K10 | Info | The three `.tftpl` files are symlinks to `terraform/scripts/setup_ubuntu.sh` (single source, no drift) | Edit `terraform/scripts/setup_ubuntu.sh` only |

Pre-existing issues (out of scope, track separately):
- Sensitive values are passed via cloud-init `user_data` and written in plaintext to
  `/opt/stargate_reboot.sh` (created with default umask, world-readable). R13 now creates it with `chmod 700`;
  remaining item is moving secrets out of cloud-init `user_data`.
- `setup_ubuntu.sh` downloads `ansible/stargate_playbook.yml` from GitHub
  (`xuduodream/stargate`) `main` at boot → unpinned, unreproducible builds. Pin a commit.

## 5. Requirements

### 5.1 Terraform — `terraform/aws/lightsail/lightsail.tf`
- **R1** Change `machine_config.os` default from `"ubuntu_22_04"` to `"ubuntu_24_04"`.
- **R2** Type the variable and add validation so unsupported blueprint IDs fail at
  `terraform plan` time:
  ```hcl
  variable "machine_config" {
    type = map(string)
    default = {
      os = "ubuntu_24_04"
      nonroot_username = "ubuntu"
    }
    validation {
      condition     = contains(["ubuntu_22_04", "ubuntu_24_04", "ubuntu_26_04"], var.machine_config["os"])
      error_message = "Unsupported Lightsail blueprint."
    }
  }
  ```
- **R3 (gate)** Verify before implementation: query Lightsail blueprints/bundles in
  every target region (see §6, step 1). If `ubuntu_24_04` is unavailable in a region,
  block that region in a documented list rather than silently failing at apply.
- **R4** No tfvars change: `sg04-fr.tfvars` does not override `machine_config`.

### 5.2 Ansible — `ansible/stargate_playbook.yml`
- **R5** Docker apt repo suite: replace hardcoded `focal` with
  `{{ ansible_distribution_release }}`.
- **R6** Replace `apt_key` + legacy repo task with keyring-based setup:
  ```yaml
  - name: Create apt keyrings directory
    ansible.builtin.file:
      path: /etc/apt/keyrings
      state: directory
      mode: "0755"
  - name: Add Docker GPG key
    ansible.builtin.get_url:
      url: https://download.docker.com/linux/ubuntu/gpg
      dest: /etc/apt/keyrings/docker.asc
      mode: "0644"
  - name: Add Docker repository
    ansible.builtin.apt_repository:
      repo: "deb [signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu {{ ansible_distribution_release }} stable"
      state: present
      update_cache: yes
  ```
- **R7** Delete the `pip` task pinning `docker==6.1.3`, `docker-compose==1.29.2`,
  `requests==2.31.0`. Confirm whether any remaining Ansible task needs the Docker Python
  SDK; if so, add `python3-docker` to the apt package list instead of using pip.
- **R8** Replace both `docker_compose` tasks (`state: absent` and `state: present`) with
  `community.docker.docker_compose_v2`, keeping `project_src: /opt/trojan-go-caddy` and
  `files: [docker-compose_trojan-go.yml]`.
- **R9** Guarantee `community.docker` is installed on the target before the playbook
  runs: either the distro `ansible` package ships it, or cloud-init runs
  `ansible-galaxy collection install community.docker`. Add a task/assert that fails
  clearly if the collection is missing.
- **R10** Add `bind9-dnsutils` (for `nslookup`) to the apt package list, or replace the
  `nslookup` lookup with `getent hosts`.

### 5.3 Cloud-init — all four copies of `setup_ubuntu.sh.tftpl`
Paths: `terraform/aws/lightsail/`, `terraform/aws/ec2/`, `terraform/gcp/gce/`,
`terraform/scripts/setup_ubuntu.sh`.
- **R11** Ensure `docker-compose` (v1 name) resolves to compose v2 after apt install:
  locate plugin binary (`dpkg -L docker-compose-plugin`, typically
  `/usr/libexec/docker/cli-plugins/docker-compose`) and create
  `ln -sf <plugin> /usr/local/bin/docker-compose`. This keeps the external
  `trojan-go-caddy` scripts and the generated reboot script working.
- **R12** Make the ansible install robust: if `apt-get install ansible` fails on
  noble, install `ansible-core` and run
  `ansible-galaxy collection install community.docker`.
- **R13** In the generated `/opt/stargate_reboot.sh`, switch `docker-compose -f ...` to
  `docker compose -f ...` (belt-and-braces with R11), and create it with mode `600`.
- **R14** Script must not abort silently: ensure failures in the ansible step surface
  (record exit status into `/opt/setup.log`). Keep the existing log path.

## 6. Verification gates & test plan

1. **Blueprint/bundle gate (R3)**
   ```bash
   for r in ap-southeast-1 ap-northeast-1 ap-northeast-2 ap-south-1 eu-west-3; do
     aws lightsail get-blueprints --region "$r" \
       --query "blueprints[?blueprintId=='ubuntu_24_04'].blueprintId" --output text
     aws lightsail get-bundles --region "$r" \
       --query "bundles[?bundleId=='micro_3_0'].bundleId" --output text
   done
   ```
   Any region returning empty is excluded or noted.
2. **Playbook pre-validation** on a throwaway Ubuntu 24.04 instance (or existing 24.04
   container/VM) with `ansible-playbook --check --diff` before wiring into Terraform.
3. **Terraform plan** with a new instance name/subdomain (e.g. `sg05-test.tfvars`):
   confirm `blueprint_id = "ubuntu_24_04"` and no diffs on unrelated resources. If the
   plan proposes replacing an existing instance, stop.
4. **Apply and inspect** via SSH:
   - `lsb_release -a` → Release 24.04, Codename noble
   - `/opt/setup.log` shows Ansible recap with `failed=0`
   - `docker compose version` and `docker-compose version` both succeed (R11)
   - `docker ps` shows trojan-go/caddy containers up; DNS A record matches the static IP
   - proxy works end-to-end from a client
   - `systemctl is-enabled stargate_reboot.service` → `enabled`
5. **Reboot test:** reboot the instance; after boot verify containers restarted and DNS
   check succeeded.
6. **Cleanup:** destroy the test instance/static IP, remove test tfvars.

## 7. Out of scope — parallel targets (separate change)

- **EC2** (`terraform/aws/ec2/ec2.tf:58-60`): `image = "ami-0be48b687295f8bd6"` is a
  hardcoded, region-specific 22.04 AMI. Prefer a `data "aws_ami"` lookup filtering
  `ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*` with owner
  `099720109477`, or ship a per-region AMI map. Update `os = "ubuntu_24_04"`.
- **GCP** (`terraform/gcp/gce/gce.tf:52-54`): replace `ubuntu-2204-jammy-v20240904` with
  `family/ubuntu-2604-lts` under project `ubuntu-os-cloud` (verify family name with
  `gcloud compute images list --project ubuntu-os-cloud`). Update `os = "ubuntu_24_04"`.

## 8. Rollback

- Revert `machine_config.os` to `"ubuntu_22_04"` and re-apply Terraform.
- Instances already created with `ubuntu_24_04` are destroyed deliberately and
  recreated with a new name/subdomain; existing 22.04 instances remain untouched.
- Playbook/template changes must remain compatible with 22.04 (suite and install paths
  are release-driven), so rollback is just the Terraform value.

## 9. Implementation order

1. Run §6 step 1 (blueprint/bundle gate) — blocks everything else.
2. Update playbook + templates (R5–R14), verify with a throwaway instance/check-mode.
3. Update Terraform (R1–R2), plan against new test instance, apply, run §6 steps 4–6.
4. Update README with 24.04 note.

## 10. Implementation status (2026-12-20)

| Req | Status | Notes |
| --- | --- | --- |
| R1, R2 | Done | `lightsail.tf`: `machine_config` is `map(string)`, default `os = "ubuntu_24_04"`, validation allows `ubuntu_22_04`, `ubuntu_24_04`, `ubuntu_26_04`. `terraform validate` passes. |
| R3 | **Pending** | Gate attempted for `ubuntu_26_04`: Lightsail `CreateInstances` failed with `NotFoundException` in `eu-west-3`. Re-run §6 step 1 for `ubuntu_24_04` before applying. |
| R4 | N/A | Verified tfvars does not override `machine_config`. |
| R5, R6 | Done | Docker repo suite now `{{ ansible_distribution_release }}`; keyring via `/etc/apt/keyrings/docker.asc` + `signed-by`. |
| R7 | Done | pip task removed. |
| R8 | Done | Both compose tasks use `community.docker.docker_compose_v2`; playbook strips the obsolete top-level `version:` key from `docker-compose_trojan-go.yml` after checkout (Compose v2 writes a warning to stderr and the module fails on stderr despite rc 0). |
| R9 | Done | Playbook asserts collection via `ansible-doc` delegated to localhost; cloud-init installs collection if missing; README documents `ansible-galaxy collection install community.docker`. |
| R10 | Done | `bind9-dnsutils` added. |
| R11 | Done | Template creates `/usr/local/bin/docker-compose` symlink to Compose v2 plugin after playbook. |
| R12 | Done | Falls back to `ansible-core` if `ansible` apt package unavailable; installs `community.docker` if `ansible-doc` cannot resolve it. |
| R13 | Done | Reboot script uses `docker compose -f ...`; created with `chmod 700`. |
| R14 | Done | `ansible-playbook` exit code logged; script exits non-zero on failure. |
| R15 | Done | Playbook strips obsolete top-level `version:` key from the external compose file after checkout (see §11). |
| §7 EC2/GCP | Not started | Separate change per spec. |

The `.tftpl` files are symlinks to `terraform/scripts/setup_ubuntu.sh` (single source); playbook URL now points to `https://raw.githubusercontent.com/xuduodream/stargate/$PLAYBOOK_BRANCH/ansible/stargate_playbook.yml`; HCL validated; playbook YAML parsed; template passes `bash -n`.

## 11. Follow-up fix: Compose v2 warning fails `docker_compose_v2` (2026-12-20)

### Symptom
After switching from the legacy `docker_compose` module to
`community.docker.docker_compose_v2` (R8), the "Trojan Go Down" task fails although
`docker compose down` exits 0:

```
"cmd": "/usr/bin/docker compose ... --file docker-compose_trojan-go.yml down --",
"rc": 0,
"msg": "General error: time=... level=warning msg=\"/opt/trojan-go-caddy/docker-compose_trojan-go.yml: the attribute `version` is obsolete, it will be ignored, please remove it to avoid potential confusion\""
```

### Root cause
- The external compose file `github.com/xuduodream/trojan-go-caddy`
  (`docker-compose_trojan-go.yml`) starts with a legacy top-level `version: '3'` key.
- Docker Compose v2 writes the deprecation warning to **stderr** but exits 0.
- `community.docker.docker_compose_v2` treats non-empty stderr as a fatal error
  ("General error: …"), unlike the legacy v1 module which ignored warnings.
- The same warning would also fail the "Trojan Go Up" task.

### Requirement R15
The playbook must remove the top-level `version:` attribute from
`/opt/trojan-go-caddy/docker-compose_trojan-go.yml` after the repository checkout and
before any `docker_compose_v2` task, so Compose v2 produces no warning on stderr.
The task must be idempotent and safe if the key is already absent.

### Implementation
- Task `Remove obsolete version attribute from compose file` added after `Git checkout`
  in `ansible/stargate_playbook.yml`:
  ```yaml
  - name: Remove obsolete version attribute from compose file
    ansible.builtin.lineinfile:
      path: /opt/trojan-go-caddy/docker-compose_trojan-go.yml
      regexp: '^version\s*:'
      state: absent
    tags:
      - trojan
      - docker-compose
  ```
- Upstream recommendation: delete `version: '3'` from `docker-compose_trojan-go.yml` in
  the trojan-go-caddy repository so the workaround can eventually be removed.
- Note: configure scripts (`configure_trojan-go.sh`, `configure_namecheap_dns.sh`) were
  checked and do not rewrite the compose file.

### Acceptance criteria
1. After `Git checkout`, `grep -c '^version' /opt/trojan-go-caddy/docker-compose_trojan-go.yml` returns `0`.
2. `docker compose -f docker-compose_trojan-go.yml config` produces no output on stderr.
3. Both "Trojan Go Down" and "Trojan Go Up" tasks succeed; playbook recap shows `failed=0`.
4. Compose containers are running and reboot service restarts them.

### Residual risk
`docker_compose_v2` fails on *any* stderr output from Compose v2, even with rc 0. If the
external compose file later introduces another deprecated key that triggers a warning,
the module will fail again; remedy is removing the deprecated key, or replacing the
module with `ansible.builtin.command` tasks around `docker compose` that do not treat
stderr as fatal.
