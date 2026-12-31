# Agnova — OS Installer

- **Repo**: [MacCracken/agnova](https://github.com/MacCracken/agnova)
- **License**: GPL-3.0-only
- **Tests**: live counts in the repo's CHANGELOG (the 104 here was the Rust-era monolith count)
- **Role**: AGNOS OS installer

Disk partitioning, rootfs deployment, fstab/hostname generation, security configuration (firewall, trust enforcement), validation checks. Runs once during installation.

**Consumers**: installer ISO
