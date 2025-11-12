## User Story
As a developer, I can run `make all` to build, scan, and deploy a small Flask API to a local single-node k3s cluster (inside a Vagrant VM) so I can validate a secure, automated build/deploy workflow without any public cloud.

## Acceptance
- `make all` builds, scans, pushes, and deploys
- Service responds at `/version` and `/healthz`
