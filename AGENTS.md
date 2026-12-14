# Agent Notes

Working notes for AI agents (and humans) making changes in this repo.
Orientation: [doc/architecture.md](doc/architecture.md). Commands:
[doc/operations.md](doc/operations.md). Past decisions:
[doc/decisions/](doc/decisions/) — check there before re-proposing something
(e.g. version pinning, `kubernetes.core`).

## Execution model

Everything runs on the Fedora VM (see [doc/hyperv-vm.md](doc/hyperv-vm.md));
the repo is cloned at `~/project-armory`. From the workstation, reach it with
`ssh armory`.
Before any ansible command, source the environment:

```bash
set -a; source ~/project-armory/.env; set +a
cd "${ARMORY_ANSIBLE_ROOT}"
```

The `env_guard` role fails fast if this wasn't done. There is no
`ansible.cfg`; all Ansible settings come from `ANSIBLE_*` vars in `.env`.

## `ssh armory "..."` quoting

Quoting mistakes here are one of the most common time sinks during
fact-finding. Rules that hold:

- Use **double quotes** around the remote command:
  `ssh armory "sudo k3s kubectl get pods -A"`.
- Escape `$` as `\$` for anything that must expand **on the VM**, not the
  host: `ssh armory "TOK=\$(...); echo \$TOK"`. Unescaped `$VAR`
  is expanded by the host shell before ssh ever runs.
- Avoid nesting single quotes inside jsonpath/jq expressions inside the
  double-quoted command; prefer `-o jsonpath={.status.phase}` (no quotes)
  or move complex pipelines into a heredoc/script on the VM.
- Non-login shell: user-level PATH additions (e.g. `~/.local/bin`,
  where pip puts `ansible-lint`) are missing. Wrap with
  `bash -lc '...'` if a tool isn't found.
- Long multi-step debugging: `ssh armory` interactively or write a script
  to `~/project-armory/` on the VM and execute it, instead of stacking escapes.
- Each `ssh` call has connection overhead; batch related
  commands with `;` into one call.

## Code conventions

Match these exactly; staged migration rules are in
[decisions/0008](doc/decisions/0008-staged-kubernetes-core-migration.md):

- **OpenBao API calls**: `ansible.builtin.uri` with
  `X-Vault-Token` header; idempotency via GET-then-conditional-write
  (model: the KV-mount enable in `roles/openbao/tasks/configure.yml`).
- **Kubernetes objects (transitional mixed mode)**: new or migrated apply/read
  tasks should use `kubernetes.core.k8s` / `kubernetes.core.k8s_info` with an
  explicit `kubeconfig` argument. Legacy `kubectl apply -f -` command tasks are
  expected in roles not yet migrated.
- **Helm (transitional mixed mode)**: new or migrated release tasks should use
  `kubernetes.core.helm` (requires `helm-diff` plugin); legacy
  `helm upgrade --install` command tasks are expected in roles not yet migrated.
- **Residual command allowlist**: keep `command` for `rollout restart`,
  `rollout status`, `create token`, `cluster-info`, and `exec` (unless replaced
  with `k8s_exec` in a targeted follow-up).
- **Sensitive tasks**: always
  `no_log: "{{ not (armory_log_nolog | default(false) | bool) }}"`.
- **Check mode**: guard API/kubectl tasks with
  `when: not ansible_check_mode`.
- **Tags**: every role is tagged; new task files get wired into the role's
  `main.yml` with role tag + a specific tag.
- **Variable scoping**: role defaults are invisible to other roles. A value
  read by more than one role goes in
  `inventories/development/group_vars/all.yml`; when another role must read
  a foreign role's default anyway, use an explicit `| default(...)`.
- **Generated credentials**: read-from-OpenBao-before-generate, never
  regenerate on re-run.

## Validation

After any change (see [doc/operations.md](doc/operations.md) for details):

```bash
ansible-playbook --syntax-check playbooks/site.yml
ansible-lint -c .ansible-lint playbooks/site.yml roles/
yamllint -c .yamllint .
```

The acceptance path for behavior changes is a fresh rebuild
(rebuild the VM from a clean base or Hyper-V checkpoint, then full `site.yml` + a second run for
idempotency + `readiness_check.yml`). There is no migration/upgrade support
for existing deployments during development.

## Documentation rules

- Plain, factual language. No promotional tone.
- Work is tracked in `backlog.md` (gitignored, local).
- Significant decisions get a record in [doc/decisions/](doc/decisions/).
- Implementation plans for handoff follow the format of the documents in
  [doc/handoffs/](doc/handoffs/); once executed, they move there with an
  ARCHIVED banner.
- Upstream breakage from unpinned versions: fix forward to the new
  supported behavior; do not pin and do not use legacy escape hatches
  ([decisions/0005](doc/decisions/0005-track-latest-upstream.md)).
