# Changelog

## [0.1.1](https://github.com/jpe-cribl/cc-edge-macos-firewall-io/compare/v0.1.0...v0.1.1) (2027-01-01)


### Bug Fixes

* **ci:** follow Cribl v0 and provide a default pack route ([0dcccef](https://github.com/jpe-cribl/cc-edge-macos-firewall-io/commit/0dcccefce36368950861f856c7cf35081a1ef8b5))

## 0.1.0

- Adds the `firewall_logs` pipeline. It sets `index` to `firewall` and
  `sourcetype` to `macos:firewall` on macOS Application Firewall log events.
