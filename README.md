# RedBSD Documentation

**Website:** [redbsd.org](https://redbsd.org) &nbsp;|&nbsp; **Download:** [redbsd.org/Download](https://redbsd.org/Download)

Get RedBSD up and running. RedBSD is built on top of **FreeBSD** — it uses the
standard FreeBSD base system, kernel, and package tools (`pkg`). What sets RedBSD
apart is everything layered on top: a ready-to-use desktop environment and a full
red team / penetration testing toolkit, organized by category and installed out
of the box.

## Table of Contents

- [System Requirements](#system-requirements)
- [What's Included](#whats-included)
- [Provisioning Scripts](#provisioning-scripts)
- [Security Notes](#security-notes)
- [Installation](#installation)
- [First Boot](#first-boot)

## System Requirements

- 64-bit (amd64) CPU with virtualization extensions enabled
- At least 4 GB of RAM (8 GB recommended for running multiple tools/C2 frameworks)
- 20+ GB of disk space
- A hypervisor or bare-metal machine capable of running FreeBSD — RedBSD ships with VMware Tools pre-integrated for VMware-based labs

## What's Included

### Desktop & Base Additions

A hardened FreeBSD base with an XFCE-derived desktop, SDDM login manager, VMware
Tools integration, and a custom boot/UEFI splash — tuned for fast, reliable
VM-based labs.

`FreeBSD base` · `XFCE desktop` · `SDDM login` · `VMware Tools` · `Custom MOTD & branding`

### Tooling Categories

Beyond the desktop, RedBSD adds the following tool categories on top of the plain
FreeBSD base:

| Category | Description | Example Tools |
|---|---|---|
| Wireless Attacks | Audit and exploit Wi-Fi networks with the classic and modern wireless toolkits. | aircrack-ng, bettercap, kismet, reaver, wifite2 |
| Command & Control | Operate full C2 frameworks for adversary simulation and post-exploitation. | Sliver, Havoc, Mythic |
| Social Engineering | Run phishing campaigns and social engineering assessments end to end. | GoPhish, evilginx2, SET |
| Privilege Escalation | Enumerate and exploit local privilege escalation paths on Linux and Windows targets. | PEASS-ng, pspy, sudo_killer, LES, GTFOBins, checksec |
| Tunneling & Pivoting | Pivot through compromised hosts and tunnel traffic across network boundaries. | chisel, ligolo-ng, proxychains-ng, sshuttle, rpivot |
| Reverse Engineering | Disassemble, debug, and exploit binaries with a complete RE toolchain. | radare2, GDB + GEF, pwntools, ROPgadget, Ghidra |
| Wordlists | Generate and customize wordlists for password attacks and content discovery. | SecLists, rockyou, cupp, cewl, crunch |
| Cloud & Container Security | Assess Kubernetes clusters, containers, and cloud accounts for misconfigurations. | kubectl, trivy, pacu, ScoutSuite, cloudfox |
| Reporting | Document findings and produce client-ready reports without leaving the distro. | CherryTree, Obsidian, pwndoc, pandoc |
| Active Directory Exploitation | Enumerate, attack, and move laterally across Active Directory environments. | impacket, kerbrute, pypykatz, evil-winrm, adidnsdump, enum4linux-ng |
| OSINT | Gather intelligence on people, domains, and infrastructure during recon. | recon-ng, sherlock, h8mail, phoneinfoga, SpiderFoot, theHarvester |

## Provisioning Scripts

RedBSD is provisioned by a sequence of numbered setup scripts layered on top of
a plain FreeBSD install. Each one handles a focused piece of the build:

| Script | Purpose |
|---|---|
| `01_create_user.sh` | Create the default `redbsd` user (password `redbsd`), add it to wheel/operator/video, and enable SSH password/root login for deployment (see [Security Notes](#security-notes)). |
| `03_xfce.sh` | Install the Xfce desktop environment, Xorg, D-Bus, Thunar, and Firefox. |
| `04_setup-root-gui-login_SDDM.sh` | Enable the SDDM display manager for graphical login. |
| `05_setup-vmware-tools.sh` | Install VMware guest tools (open-vm-tools) and the VMware SVGA video driver. |
| `07_set_console_resolution.sh` | Configure console resolution and font for EFI/UEFI systems (config only). |
| `08_install_redbsd_base_tools.sh` | Install the bulk of the toolchain: shells, editors, compilers, language runtimes (Python, Go, Rust, Node.js, Java, Ruby, Perl, Lua), build tools, container tools (Podman), web/file servers, SMB/AD interop, crypto tools, data processing utilities, and the Linux binary compatibility layer. |
| `09_install_redbsd_release.sh` | Create RedBSD release metadata and the `redbsd-version` command (config only). |
| `10_install-redbsd-loader-logo.sh` | Apply RedBSD ASCII art branding to the boot loader menu (config only). |
| `10b_install_redbsd_uefi_splash.sh` | Generate and install a graphical RedBSD UEFI splash screen using ImageMagick. |
| `11_install-redbsd-motd.sh` | Replace the FreeBSD MOTD with a RedBSD welcome message (config only). |
| `12_install_wireless_tools.sh` | Install Wi-Fi/RF security tools: aircrack-ng, reaver, pixiewps, kismet, bettercap, wifite2. |
| `13_install_c2_frameworks.sh` | Install red team C2 frameworks: Sliver, plus setup notes for Havoc, Mythic, and Covenant. |
| `14_install_social_engineering.sh` | Install phishing/social engineering frameworks: GoPhish, evilginx2, SET. |
| `15_install_privesc_tools.sh` | Install privilege escalation tooling: PEASS-ng, pspy, sudo_killer, Linux Exploit Suggester, GTFOBins, checksec. |
| `16_install_tunneling_tools.sh` | Install tunneling/pivoting tools: proxychains-ng, chisel, ligolo-ng, sshuttle, rpivot, socat, redsocks. |
| `17_install_reverse_engineering.sh` | Install RE/exploit-dev tools: radare2, rizin, GDB+GEF, pwntools, ROPgadget, checksec, Ghidra. |
| `18_install_wordlists.sh` | Install wordlists and generators: SecLists, rockyou.txt, crunch, cupp, cewl, hashcat, John the Ripper. |
| `19_install_cloud_tools.sh` | Install cloud/container security tools: kubectl, trivy, AWS/Azure CLI, pacu, ScoutSuite, Prowler, cloudfox, Helm. |
| `20_install_reporting_tools.sh` | Install reporting tools: CherryTree, pwndoc, pandoc, wkhtmltopdf. |
| `21_install_ad_exploitation.sh` | Install Active Directory tooling: impacket, kerbrute, pypykatz, evil-winrm, adidnsdump, enum4linux-ng, NetExec, BloodHound. |
| `22_install_osint_tools.sh` | Install OSINT/recon tools: recon-ng, Sherlock, h8mail, PhoneInfoga, SpiderFoot, theHarvester, Holehe, Photon. |
| `23_install_redbsd_menu.sh` | Add desktop launchers for Wireshark, Burp Suite, OWASP ZAP, Ghidra, CherryTree, Maltego, GoPhish, BloodHound CE, SpiderFoot, pwndoc, Sliver C2 (config only). |
| `26_install_llama_cpp.sh` | Install llama.cpp with an OpenAI-compatible API server and a starter Qwen3-1.7B GGUF model for local LLM inference. |

## Security Notes

RedBSD's provisioning scripts make choices that are convenient for an
isolated lab but are **not safe on an untrusted or internet-facing network**:

- **Default credentials.** `01_create_user.sh` creates a `redbsd` user with
  the password `redbsd`, a member of `wheel`, `operator`, and `video`. The
  `root` password is whatever you set during the FreeBSD installer.
- **SSH password and root login are enabled.** The same script sets
  `PermitRootLogin yes`, `PasswordAuthentication yes`, and
  `KbdInteractiveAuthentication yes` in `/etc/ssh/sshd_config` so that
  deployment/provisioning tooling can connect with a password.

Together, this means a freshly provisioned RedBSD VM accepts SSH logins as
`root` or `redbsd` using a well-known default password. **Before connecting
the VM to anything other than an isolated/host-only lab network**:

- Change the default passwords: `passwd redbsd` and `passwd root`.
- Harden `/etc/ssh/sshd_config` once you've installed your own SSH key, e.g.
  set `PermitRootLogin no` and `PasswordAuthentication no`, then
  `service sshd restart`.

## Installation

1. Download the latest RedBSD build from [redbsd.org/Download](https://redbsd.org/Download).
2. Verify the SHA256 checksum against the value listed on the Download page.
3. For VMware: import the provided virtual machine image directly. For
   VirtualBox: import the OVA appliance. For ISO: attach it as the boot CD/DVD
   on a FreeBSD (64-bit) virtual machine or bare-metal install target.
4. Boot the VM (or hardware) and follow the on-screen FreeBSD installer prompts
   if installing from ISO.
5. When prompted with **"Select Installation Type"**, choose **Distribution
   Sets**. Do **not** choose "Packages (Tech Preview)" — RedBSD's first-boot
   provisioning agent is delivered as a distribution set and will not be
   installed under the Packages option.

   ![Select Installation Type - choose Distribution Sets, not Packages (Tech Preview)](DistributionSets.png)

6. On the **"Distribution Select"** screen, make sure **redbsd** (RedBSD
   provisioning agent) stays checked, in addition to any other components you
   want.

   ![Distribution Select screen with the redbsd component checked](DistributionSelection.png)

> **Note (VMware):** if your VM has 3D acceleration enabled with a large video
> memory allocation (e.g. 8GB), the FreeBSD installer can hang during boot.
> Install with 3D acceleration disabled, complete the install and first boot,
> then enable 3D acceleration and increase video memory afterward.

## First Boot

After installation completes and the system reboots, you'll be greeted by the
SDDM login screen. Log in with the user account created during installation to
load the XFCE-derived desktop with the full RedBSD toolset available from the
application menu.

To check your installed version at any time, open a terminal and run:

```sh
redbsd-version
cat /etc/redbsd-release
```

RedBSD enables password-based root SSH login by default for deployment
convenience — see [Security Notes](#security-notes) for why this matters and
how to lock it down before exposing the VM to any untrusted network.
