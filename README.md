## ansible-pgbouncer

An ansible role to install and configure pgbouncer.

## Role Variables

- `pgbouncer_server_tls_sslmode`: TLS mode to use for connections to PostgreSQL servers. Check defaults/main.yml for supported values.
- `pgbouncer_server_tls_ca_content`: Contents of the TLS CA certificate the PostgreSQL database's certificate is signed using .
- `pgbouncer_apt_key_fingerprint`: Full fingerprint the key at `pgbouncer_apt_key_url` must match before apt trusts it. Update it when you change `pgbouncer_apt_key_id` or `pgbouncer_apt_key_url`.

## License

Apache 2

## Authors

[Ona Engineering](https://ona.io)
