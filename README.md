category: Kernel & Hardware
script number: CFG-0101.001

# CFG-0101.001: sysctl-hardening

## Project Summary
Idempotently applies and verifies baseline kernel network and memory sysctl parameters. Distributed as a named Git submodule (`submodules/CFG-0101.001-sysctl-hardening`) within [`Kdacones94/Debian-Systemd-Example-Services`](https://github.com/Kdacones94/Debian-Systemd-Example-Services.git) for Debian 13 (Trixie).

## Package Dependencies
Required Debian packages for this submodule and runtime service:

| Package | Role & Purpose |
| :--- | :--- |
| `procps` | Required runtime/tooling package for `CFG-0101.001` |
| `sed` | Required runtime/tooling package for `CFG-0101.001` |
| `coreutils` | Required runtime/tooling package for `CFG-0101.001` |
| `systemd` | Required runtime/tooling package for `CFG-0101.001` |

## Directory Structure
```text
submodules/CFG-0101.001-sysctl-hardening/
├── bin/
│   └── CFG-0101.001-sysctl-hardening.sh          # Main idempotent administration script
├── systemd/
│   ├── CFG-0101.001-sysctl-hardening.service     # Hardened oneshot systemd service unit
│   └── CFG-0101.001-sysctl-hardening.timer       # Recurring systemd timer unit
├── metadata/
│   ├── manifest.json             # Submodule metadata and dependencies
│   └── MANIFEST.sha256           # SHA-256 checksums of repository files
├── .env.example                  # Default environment variable template
├── .gitignore                    # Git ignore patterns
├── CHANGELOG.md                  # Release changelog
├── LICENSE                       # MIT License
└── README.md                     # Submodule documentation
```

## File Descriptions & Target Locations
| Repository File | Installed Path on Debian | Purpose |
| :--- | :--- | :--- |
| `bin/CFG-0101.001-sysctl-hardening.sh` | `/usr/local/sbin/CFG-0101.001-sysctl-hardening.sh` | Idempotent Bash script (`0750`). |
| `systemd/CFG-0101.001-sysctl-hardening.service` | `/etc/systemd/system/CFG-0101.001-sysctl-hardening.service` | Hardened `oneshot` service (`0644`). |
| `systemd/CFG-0101.001-sysctl-hardening.timer` | `/etc/systemd/system/CFG-0101.001-sysctl-hardening.timer` | Recurring `systemd` timer (`*-*-* 00/6:00:00`, `0644`). |
| `.env.example` | `/etc/default/CFG-0101.001-sysctl-hardening` | Configuration overrides (`0640`). |

## Setup Instructions
```bash
git submodule add https://github.com/Kdacones94/CFG-0101.001-sysctl-hardening.git submodules/CFG-0101.001-sysctl-hardening
sudo install -m 0750 bin/CFG-0101.001-sysctl-hardening.sh /usr/local/sbin/
sudo install -m 0640 .env.example /etc/default/CFG-0101.001-sysctl-hardening
sudo install -m 0644 systemd/CFG-0101.001-sysctl-hardening.* /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now CFG-0101.001-sysctl-hardening.timer
```
