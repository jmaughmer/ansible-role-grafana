# Changelog

## Unreleased

### Added

- Initial release. Installs Grafana from the official Grafana RPM repository
  (`rpm.grafana.com`, GPG-verified) on RHEL 8, 9 and 10, with an optional
  `grafana_version` pin.
- TLS from one of three sources, in the same variable shape as
  ansible-role-apache: a self-signed private CA and server certificate the role
  creates, supplied certificates in `ssl_certificates`, or Let's Encrypt through
  certbot's standalone challenge (Grafana owns its own port, so certbot binds
  port 80 itself; the renewed certificate is copied to the stable paths and
  Grafana restarts through the deploy hook).
- Grafana reads its key as the `grafana` user, so every source writes the
  server key `root:grafana 0640` instead of the root-only default.
- `/etc/grafana/grafana.ini` rendered from the role's template: flat knobs for
  the listener, root_url, admin credentials, secret key, reporting and sign-up,
  plus `grafana_custom_ini` deep-merged over the rendered defaults (known
  sections override, unknown sections append).
- Optional provisioning: `grafana_datasources`, `grafana_dashboard_providers`
  and `grafana_dashboards` write `provisioning/datasources`,
  `provisioning/dashboards` and the dashboard JSON files; removing an entry
  keeps its file.
- firewalld integration (the listener port, plus port 80 for the Let's Encrypt
  standalone challenge) and extra SELinux booleans — the Grafana RPM ships its
  own SELinux policy.
- A `restart grafana` handler other roles in the same play can notify after
  dropping provisioning files or editing grafana.ini. There is no reload
  handler: grafana-server.service ships without ExecReload, so systemd refuses
  a reload job.
- Preflight assertions: supported platform, certificate source, pinned version
  shape, listener port, custom-ini section shapes, name safety and uniqueness
  for every provisioning entry, and the Let's Encrypt settings.
- `meta/argument_specs.yml` documents the role's interface for
  `ansible-doc -t role ansible-role-grafana`; malformed input fails with an
  early type error before any task runs.
- Molecule test on the Proxmox test lab's VM (`grafana-default-el9`, home band
  9340): SELinux enforcing, self-signed TLS verified through the role's CA,
  the admin API, the merged grafana.ini, the provisioning files, the key
  ownership, the listener port and the non-loopback path.
