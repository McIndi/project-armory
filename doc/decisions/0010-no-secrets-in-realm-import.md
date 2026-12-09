# 0010 - No secrets in the KeycloakRealmImport

Status: accepted (2026-12-09)

## Context

`KeycloakRealmImport` is a custom resource. Kubernetes does not treat custom
resources as Secrets, so anyone with `get` on the resource can read its spec,
and the spec sits unencrypted-by-default in etcd. CVE-2026-142136 (CVSS 8.1)
covers this for the Keycloak Operator. No fixed operator version exists, so
the exposure depends on what the resource contains.

The armory realm import rendered the seed admin user's password into
`users[0].credentials`. The same password already lives in OpenBao and reaches
the cluster as a Secret through VSO, so the CR copy was redundant.

The operator's `kubernetes.yml` (26.5.2) defines the realm-import ClusterRole
only for the operator service account. It has no `aggregate-to-view`,
`aggregate-to-edit` or `aggregate-to-admin` labels. In a stock install,
`cluster-admin` is the only built-in role that can read the CR. A custom role
or an aggregation added later would widen that.

## Decision

Realm imports carry no secrets: no user credentials, client secrets, identity
provider secrets, SMTP passwords, LDAP bind credentials or private keys.

Users and their passwords are created after the import through the admin REST
API (`realm_users.yml`, `realm_user_item.yml`). Passwords are read from OpenBao
before generation and never regenerated on re-run. Tasks that handle them keep
`no_log`.

If a future import needs a secret that REST cannot set, use Keycloak's
`${...}` placeholder substitution fed from a mounted Kubernetes Secret, so the
CR holds only the placeholder.

## Consequences

- The import defines the realm, groups and event settings only.
- Existing installs keep the old plaintext until the CR is deleted and
  recreated, and the admin password is rotated. Steps are in the
  [keycloak role README](../../ansible/roles/keycloak/README.md).
