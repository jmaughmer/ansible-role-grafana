# ansible-role-grafana

Ansible role that installs and configures Grafana on RHEL 8, 9 and 10 (and compatible: AlmaLinux, Rocky, Oracle Linux) from the official Grafana RPM repository, with TLS and optional datasource/dashboard provisioning.

Features:

- Grafana from `rpm.grafana.com` (GPG-verified repository), with an optional `grafana_version` pin.
- TLS from one of three sources: a self-signed CA and server certificate the role creates, certificates you supply with their keys in Ansible Vault, or Let's Encrypt through certbot's standalone challenge. Grafana serves TLS on its own port for every source.
- `/etc/grafana/grafana.ini` rendered from the role's template: flat knobs for the listener, admin credentials and more, plus `grafana_custom_ini` for everything else.
- Optional provisioning: datasources, dashboard providers and dashboard JSON files.
- firewalld integration, extra SELinux booleans (the RPM ships its own SELinux policy), and handlers other roles can notify.
- Molecule tests on the Proxmox test lab's VMs: SELinux enforcing, the paths containers never could.

## Requirements

- Ansible core 2.15 or newer. RHEL 8 targets need ansible-core 2.16 or older on the controller, because 2.17+ no longer supports EL8's Python 3.6.
- Collections from `requirements.yml`: `ansible.posix`, `community.general` and `community.crypto`.
- Grafana comes from the official Grafana RPM repository, not AppStream; certbot (Let's Encrypt only) comes from EPEL. The role only installs `epel-release` with `grafana_tls_source: letsencrypt`: on RHEL that ships in `extras` (enable that repo first), on the other RHEL-compatible distributions it ships in the main repos. Set `grafana_epel_manage: false` if you already have EPEL or a mirror of it.

## Quick start

```yaml
- hosts: monitoring
  become: true
  roles:
    - role: ansible-role-grafana
      vars:
        grafana_server_name: grafana.corp.example.com
        grafana_admin_password: "{{ vault_grafana_admin_password }}"
        grafana_secret_key: "{{ vault_grafana_secret_key }}"
        grafana_datasources:
          - name: prometheus
            type: prometheus
            access: proxy
            url: http://prometheus.corp.example.com:9090
            isDefault: true
```

## TLS

`grafana_tls_source` picks where certificates come from: `selfsigned` (the default), `provided` or `letsencrypt`.

Whichever you pick, Grafana serves `grafana_tls_cert_path` and `grafana_tls_key_path` (`/etc/pki/grafana/server.crt` and `server.key`), so other roles can rely on those paths. **Grafana reads its key as the `grafana` user**, so the role writes the server key `root:grafana 0640` — readable by Grafana, not by the world. With `provided` and `letsencrypt` the real certificate and key sit at those paths (the Let's Encrypt source copies them; it does not link, because certbot's files belong to root and its renewals rewrite them in place).

Tasks that manage the service are skipped in `--check` mode until the package exists. The `community.crypto` certificate generation and validation cannot run in `--check` mode on a host that has never been provisioned either: `python3-cryptography` is only installed by the install step, so a first run there must run without `--check` once before a dry run covers the TLS paths.

### Self-signed

```yaml
# A private CA plus a server certificate, RSA 3072 / SHA-256. SANs cover
# grafana_server_name, the short hostname, localhost and 127.0.0.1.
grafana_tls_source: selfsigned
```

Files go to `/etc/pki/grafana` (`server.crt` 0644, `server.key` root:grafana 0640, `ca.crt` 0644, `ca.key` 0600). Browsers and clients need to trust `ca.crt`. The server certificate is reissued inside the renewal window (`grafana_tls_selfsigned_renew_days`) or when its SANs no longer cover the desired names.

### Supplied certificates

```yaml
grafana_tls_source: provided
ssl_certificates:
  - name: "{{ ansible_facts['fqdn'] }}"
    certificate:
      content: |
        -----BEGIN CERTIFICATE-----
        ...
        -----END CERTIFICATE-----
    key:
      content: !vault |
        $ANSIBLE_VAULT;1.1;AES256
        ...
```

`name` is also the file name: each entry becomes `/etc/pki/grafana/<name>.crt` (mode 0644) and `<name>.key` (root:grafana 0640). Put any intermediate certificates in `certificate.content`, after the server certificate. Encrypt each key with Ansible Vault; `content: "{{ vault_key }}"` in a vaulted vars file works too. The role keeps keys out of its output, including with `-vvv` and `--diff`.

Before it writes anything, the role checks every entry: the certificate and key are valid PEM, the key has no passphrase (Grafana can't prompt for one), the key belongs to the certificate, and the certificate hasn't expired. If an entry fails, the run stops with the existing files and the running Grafana untouched.

`grafana_tls_default_certificate` picks the entry Grafana serves; empty picks the entry named `grafana_server_name`, else the first. Removing an entry doesn't delete its files.

### Let's Encrypt

```yaml
grafana_tls_source: letsencrypt
grafana_letsencrypt_terms_agreed: true   # accepts the CA's subscriber agreement
grafana_letsencrypt_email: netops@example.com
grafana_letsencrypt_domains: [grafana.example.com]
```

certbot gets the certificate with the **standalone** challenge: it binds port 80 itself, because Grafana owns its own port (3000) rather than 80. `grafana_letsencrypt_pre_hook` / `grafana_letsencrypt_post_hook` (defaults: stop/start `grafana-server`) run around every issuance and renewal — set them empty unless something else holds port 80. A `--deploy-hook` copies the renewed `fullchain.pem`/`privkey.pem` to the stable paths (`root:grafana`, 0644/0640) and restarts Grafana; `certbot-renew.timer` renews it. RSA 3072 is the default; for ECDSA, set `grafana_letsencrypt_key_type: ecdsa`.

- **Every name needs public DNS, and port 80 must be reachable from the internet.** Internal-only hosts can't pass the challenge, so use `provided` for those. Wildcards aren't possible with this challenge.
- **The first run starts on a self-signed certificate.** Grafana needs a certificate to start, and the swap happens after certbot has the real one. If the request fails, the run fails and Grafana stays up on the self-signed certificate.
- **Try it on staging first.** Let's Encrypt has rate limits, so set `grafana_letsencrypt_server: https://acme-staging-v02.api.letsencrypt.org/directory` while testing. Staging certificates aren't trusted by browsers.

Extra arguments for `certbot certonly` go in `grafana_letsencrypt_extra_args`.

### Changing source

Change `grafana_tls_source` and re-run. The files at `grafana_tls_cert_path` and `grafana_tls_key_path` are replaced (links from another source are removed, copies are overwritten). Supplied files and Let's Encrypt files stay on disk, so you can switch back, and so does the self-signed `ca.key`; delete them yourself if you no longer want them on the host.

## Configuration

The role renders `/etc/grafana/grafana.ini` (root:grafana 0640; the packaged file is a noreplace config, so updates leave the rendered file alone). TLS is switched on with `[server] protocol = https` plus the certificate and key — Grafana 13 no longer flips the listener to HTTPS from `cert_file`/`cert_key` alone. Flat knobs — empty values omit the line, so Grafana's own default applies:

| Setting | Variable | Default |
|---|---|---|
| Bind address / port | `grafana_http_addr` / `grafana_http_port` | all interfaces / 3000 |
| Public URL | `grafana_root_url` | omitted (derived from the request) |
| Admin user / password | `grafana_admin_user` / `grafana_admin_password` | `admin` / omitted (packaged default) |
| Session signing key | `grafana_secret_key` | omitted (regenerated at every start) |
| Usage reporting | `grafana_reporting_enabled` | true |
| Sign-up | `grafana_allow_sign_up` | true |

Everything else goes in `grafana_custom_ini`, deep-merged over the rendered file: values in a known section replace the flat knobs, and sections the role doesn't know are appended. Sections are mappings of scalars or lists; they don't nest.

```yaml
grafana_custom_ini:
  log:
    mode: console
  auth.anonymous:
    enabled: true
    org_role: Viewer
  database:
    type: mysql
    host: 127.0.0.1:3306
    name: grafana
    user: grafana
    password: "{{ vault_grafana_db_password }}"
```

## Provisioning

Three lists, all optional. Removing an entry keeps its file — Grafana provisions what it finds, so delete the file yourself when you're done with an entry.

- **`grafana_datasources`** — each entry becomes `/etc/grafana/provisioning/datasources/<name>.yml`: the entry's `name` plus any Grafana datasource field (`type`, `access`, `url`, `jsonData`, `secureJsonData`, ...). See the Quick start for an example.
- **`grafana_dashboard_providers`** — each entry becomes `/etc/grafana/provisioning/dashboards/<name>.yml`, a file provider for the dashboards below. Optional fields override the defaults (`folder` = the entry's name, `options.path` = `grafana_dashboard_dir`, `type: file`, `updateIntervalSeconds: 30`, `allowUiUpdates: true`).
- **`grafana_dashboards`** — each entry's `content` (a mapping, rendered as JSON, or a raw string) becomes `/var/lib/grafana/dashboards/<name>.json`.

```yaml
grafana_dashboard_providers:
  - name: my-dashboards
grafana_dashboards:
  - name: node-exporter-overview
    content:
      uid: node-exporter-overview
      title: Node exporter overview
      panels: []
```

The default provider scans `grafana_dashboard_dir` with that folder; point a provider's `options.path` somewhere else (and set `foldersFromFilesStructure`) to serve dashboards from subdirectories.

## Firewall and SELinux

With firewalld running, the role opens `grafana_http_port/tcp` (and port 80 while `grafana_tls_source` is `letsencrypt`, for the standalone challenge) in `grafana_firewalld_zone`. Set `grafana_firewalld_manage: false` to leave the zone alone.

The Grafana RPM ships its own SELinux policy; the role only sets extra booleans from `grafana_selinux_booleans` (persistently), and only on a host that actually runs SELinux.

## Variables

See [`defaults/main.yml`](defaults/main.yml) for every variable with comments. The same interface is machine-readable and type-checked at run time: `ansible-doc -t role ansible-role-grafana` renders it, and a malformed value fails with an early type error before any task runs.

Tags: `grafana`, `grafana_assert`, `grafana_install`, `grafana_tls`, `grafana_letsencrypt`, `grafana_config`, `grafana_provisioning`, `grafana_firewall`, `grafana_selinux`, `grafana_service`.

## Testing

Tests run on the Proxmox test lab: a real KVM VM cloned from the lab fleet onto its
isolated labnet network, `grafana-default-el9` — SELinux enforcing, the paths
containers never could. [`prepare.yml`](molecule/default/prepare.yml) gets the VM onto
the labnet resolver (and installs Python 3.11 if a box runs EL8). The sequence is
destroy → syntax → create → prepare → converge → idempotence → check → verify →
destroy. Converge installs Grafana with a custom-merged `grafana.ini`, a Prometheus
datasource, a dashboard provider and a dashboard JSON; `verify.yml` asserts the service
state, the health endpoint over TLS verified through the role's CA, the admin API, the
merged configuration, the provisioning files, the key's `root:grafana 0640` ownership,
the listening port, SELinux enforcing, the firewalld zone port, and the non-loopback
path.

```bash
molecule test                                   # home band 9340
LAB_TEMPLATE=template-alma8 molecule test       # move the box to EL8
```

Tests run on the lab's molecule control machine: `molecule`, `molecule-proxmox` and the
role's collections are preinstalled there, and the driver's connection secrets and SSH key
live only in its own config files. Nothing lab-specific is in this repo beyond the fleet
template name, the inline `${LAB_NODE:-galactica}` and `${LAB_STORAGE:-galactica-fast}`
fallback defaults, and the home VMID band (9340); hosts, tokens and subnets never leave
the control machine. The Test Lab project's `molecule-labnet/` directory documents the
lab itself. For several runs of this repo at once, use the lab's `mlab` wrapper, which
claims a free VMID band per run:

```bash
/root/labnet/mlab test -s default
```

Lint with `yamllint .` and `ansible-lint` (configured by [`.yamllint`](.yamllint) and
[`.ansible-lint`](.ansible-lint)). There is no CI; run the lint and Molecule from the
control machine.

Not covered by the scenario: the Let's Encrypt paths against a real or Pebble CA (the
standalone flow, hooks and deploy-hook are exercised manually), the EL8 target on the
older ansible-core those scenarios would pin, and firewalld running (the lab image ships
without it; the role's port rules and the verify assertion are both gated on it being
active).

## License

MIT
