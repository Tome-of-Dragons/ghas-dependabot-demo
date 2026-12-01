# GHAS Dependabot Demo

This repository contains scan-only Python dependency fixtures for demonstrating
Dependabot alerts. `requirements.txt` pins outdated `requests` and `PyYAML`
releases with known advisories. In particular, PyYAML 5.3.1 is affected by
[CVE-2020-14343](https://github.com/advisories/GHSA-8q59-q68h-6hv4). Do not
install the fixture or use it in an application.

Dependabot alerts and security updates should be enabled for this public demo
repository. Review findings under **Security → Dependabot alerts**.
