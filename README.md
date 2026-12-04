# GHAS Dependabot Demo

This repository contains intentionally vulnerable, scan-only Python dependency
pins to demonstrate real Dependabot alerts. Do not install these packages or
use the fixture in an application.

The fixture uses `requests==2.19.1` and `PyYAML==5.3.1`, which are affected by
[GHSA-x84v-xcm2-53pg](https://github.com/advisories/GHSA-x84v-xcm2-53pg) and
[GHSA-8q59-q68h-6hv4](https://github.com/advisories/GHSA-8q59-q68h-6hv4),
respectively. Dependabot alerts and security updates are enabled for this
public demo repository. Review findings under **Security → Dependabot alerts**.
