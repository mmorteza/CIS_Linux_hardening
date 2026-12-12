# CIS Linux & Windows Server Hardening

Ansible playbooks and roles to harden **Linux (Ubuntu/Debian & RHEL/Rocky 9)** and **Windows Server 2022 / 2025** hosts based on CIS Benchmarks.

## Prerequisites

Install required Ansible collections:

```bash
ansible-galaxy collection install -r requirements.yml
```

## Usage

### Linux Hardening (`full` inventory group)

```bash
ansible-playbook deploy_hardening.yml --ask-vault-pass
```

### Windows Server 2022 / 2025 Hardening (`windows` inventory group)

Ensure WinRM (HTTPS/5986) is enabled on target Windows hosts and update credentials/hosts in `inventory/hosts.yml` and `group_vars/windows/all.yml`:

```bash
# Level 1 (default)
ansible-playbook deploy_windows_hardening.yml --ask-pass

# Level 1 + Level 2 (High Security)
ansible-playbook deploy_windows_hardening.yml --ask-pass -e "win_cis_level=2"
```

#### Windows Hardening Scope (`roles/windows_hardening`)
* **Level 1 (`cis_l1`, default `win_cis_level: 1`)**:
  * **Account Policies**: Password history/complexity/length/age, account lockout thresholds, Guest account disabled (`account_policies.yml`).
  * **Security Options & UAC**: Legal notice banner, UAC enforcement, NTLMv2-only (`LmCompatibilityLevel=5`), anonymous access restrictions, WDigest disabled, SMB signing, AutoRun disabled (`security_options.yml`).
  * **Audit Policy**: Advanced Audit Policy subcategories via `auditpol`, command-line process auditing (Event ID 4688), PowerShell Script Block & Module Logging (`audit_policy.yml`).
  * **Windows Defender Firewall**: Domain/Private/Public profiles enabled with default inbound block and logging (`firewall.yml`).
  * **Services & Protocols**: SMBv1 disabled, LLMNR disabled, WinRM hardened, SSL 2.0/3.0 & TLS 1.0/1.1 disabled, TLS 1.2/1.3 enabled, risky L1 services disabled (`services_and_protocols.yml`).
  * **RDP**: NLA & high encryption enforced (`rdp.yml`).
  * **Microsoft Defender Antivirus**: Real-time protection, behavior monitoring, PUA protection, cloud/network protection (`defender.yml`).
* **Level 2 (`cis_l2`, enabled when `win_cis_level: 2`)** (`l2_hardening.yml`):
  * LSA Protection (`RunAsPPL`), `DisableDomainCreds`, `RestrictNullSessAccess`.
  * RDP Drive/COM/LPT/PnP redirection disabled.
  * Domain & Private firewall local policy merge disallowed.
  * Virtualization-Based Security (VBS) & Credential Guard enabled.
  * Microsoft Defender Attack Surface Reduction (ASR) rules.
  * Telemetry/WER disabled and additional L2 services (`DiagTrack`, `WerSvc`, `Fax`, `Spooler`) disabled.
