---
name: gate-skill
description: >
  Author Gate (`.gate`) workflow files for the Torii / Gitorii ecosystem. Gate is a
  domain-specific language for version control automation — saves, syncs, mirrors,
  releases, multi-platform pushes, with first-class concurrency and error handling.
  Use this skill when writing or editing any `.gate` file, when the user mentions
  "gate workflow", "gate file", or asks to automate a torii operation declaratively.
  Gate is currently archived upstream; the spec frozen here is `gate-spec v0.1` from
  paskidev/gate. Compiles to YAML CI (GitHub Actions, GitLab CI, CircleCI, Azure
  Pipelines, Bitbucket) — not executed in the cloud.
---

Gate authoring rules. Every `.gate` file you write must follow this skill exactly.
When unsure, prefer **simpler** constructs (no struct, no async) — most workflows
are 5-line procedural scripts.

## Hard rules

1. **`.gate` extension always.** Never `.yml`, `.toml`, `.sh` for a workflow.
2. **No semicolons.** Newlines separate statements.
3. **Use native Torii functions** (`save`, `sync`, `tag.create`, `mirror.sync`, …) — never shell out to `git` or `torii` via a string command.
4. **Every workflow that may fail externally needs `on_error`** — silent failures are forbidden.
5. **Every `await` over network needs `timeout`** + `on_timeout`. No infinite waits.
6. **String interpolation** uses `{var}` braces inside `"…"`. No `${var}`, no `%s`, no `+` concat.
7. **Comments**: `// single line` or `/* multi line */`. No `#`.
8. **File header**: optional `import` lines, then enums/structs/workflows. Workflows callable from CLI go last for readability.

## Type cheat sheet

```gate
// Primitives
string number bool null

// Collections
list      // [github, gitlab]
map       // {key: "v", count: 3}

// Domain
version path url regex bytes

// Time
date datetime duration   // 2026-05-01, 30s, 5m, 1h, 7d

// Concurrency
future channel
```

Type annotations only when needed for clarity:

```gate
release_date: date = 2026-05-01
timeout: duration = 30m
```

## Variables

```gate
message = "feat: add login"      // assignment
result = null                    // explicit null
confirmed = confirm("OK?")       // user prompt → bool
msg = input("Commit message")    // user prompt → string
```

## Control flow

```gate
if env == "prod" {
    confirm("Deploy to production?")
}

if version > 1.0.0 {
    tag.release(version)
} else {
    print("Version too low")
}

for platform in platforms {
    sync(push: true)
}
```

## Workflows

A workflow is the unit of execution. Single responsibility. Compose by calling
others.

```gate
workflow deploy(message, env = "prod") {
    save(message)
    sync(push: true)

    on_error {
        snapshot.restore("before-deploy")
        notify("Deploy failed, reverted")
    }
}
```

### Calling other workflows

```gate
workflow release() {
    version = get_next_version()
    deploy("chore: release {version}")
    tag.release(version)
}
```

### Returning values

```gate
workflow get_next_version() {
    return semver.bump(minor)
}
```

## Concurrency

Async + `await all` for parallel platform operations:

```gate
workflow deploy_all(platforms) {
    futures = []
    for platform in platforms {
        f = async sync(push: true)
        futures.push(f)
    }
    await all(futures) timeout 2m

    on_timeout {
        notify("Deploy timed out after 2m")
    }
}
```

Channels for cross-workflow comms:

```gate
ch: channel = channel.new()
workflow producer() { ch.send("ready") }
workflow consumer() {
    msg = ch.receive()
    print("Received: {msg}")
}
```

## Structs + enums

Use only when the same named bundle of fields appears in 2+ workflows. Don't
create a struct for a single use site.

```gate
enum Env { dev, staging, prod }

struct ReleaseConfig {
    message: string,
    env: Env = Env.staging,
    platforms: list = [github, gitlab],
    notify_channel: string = "slack"
}

impl ReleaseConfig {
    fn summary() {
        print("Release to {self.env}: {self.message}")
    }
}
```

## Imports

```gate
import "shared/notify.gate"
import "shared/deploy.gate"
```

Path is relative to the importing file. Recursion forbidden.

## Notifications

Channels configured externally (torii config). Workflows just send:

```gate
notify("Deploy complete")                  // all configured channels
notify.to("slack", "Deploy complete")      // one channel
notify.to("email", "Build #{build_id} failed", to: "team@co.com")
```

## Native Torii functions

Use these — never shell out.

```gate
// Core
save(message)
save(message, files: [path])
sync()
sync(push: true)
sync(pull: true)
sync(force: true)

// Branches
branch.create("feature-x")
branch.switch("main")
branch.delete("old-feature")
branch.list()

// Tags & versions
tag.create("v1.0.0")
tag.release(version)
semver.bump(major)   // 1.2.3 → 2.0.0
semver.bump(minor)   // 1.2.3 → 1.3.0
semver.bump(patch)   // 1.2.3 → 1.2.4

// Snapshots
snapshot.create("before-deploy")
snapshot.restore("before-deploy")
snapshot.list()

// Mirrors
mirror.sync()
mirror.add(platform, repo)

// Remote
remote.create(platform, name)
remote.delete(platform, name)

// Scanner
scan.staged()
scan.history()

// History
history.reflog()
history.rewrite(start, end)

// Repo introspection
repo.current_branch()
repo.status()
repo.last_commit()
```

## I/O

```gate
print("text")                  // stdout
input("Commit message")        // → string
confirm("Deploy to prod?")     // → bool, halts on `no`
```

## Patterns the skill enforces

### Pattern 1 — guarded production deploy
```gate
workflow deploy_prod(message) {
    if !confirm("Deploy to PROD?") {
        return
    }
    snapshot.create("before-prod")
    save(message)
    sync(push: true)
    mirror.sync()

    on_error {
        snapshot.restore("before-prod")
        notify("PROD deploy failed, reverted")
    }
}
```

### Pattern 2 — concurrent multi-platform release
```gate
workflow release_to_all(version) {
    tag.create("v{version}")
    futures = []
    for p in [github, gitlab, codeberg] {
        f = async sync(push: true)
        futures.push(f)
    }
    await all(futures) timeout 5m
    notify("Released v{version} on 3 platforms")

    on_timeout {
        notify("Release timed out, check mirrors manually")
    }
}
```

### Pattern 3 — auto-bumped release
```gate
workflow ship() {
    version = semver.bump(minor)
    save("chore: release {version}")
    tag.release(version)
    sync(push: true)
}
```

### Pattern 4 — pre-merge safety scan
```gate
workflow safe_merge(target) {
    scan.staged()
    if !confirm("Scan clean. Merge into {target}?") {
        return
    }
    sync(target, merge: true)
}
```

## Anti-patterns to refuse

- Embedding shell: `run("git push")` — use `sync(push: true)`.
- String concat with `+`: `"v" + version` — use `"v{version}"`.
- Bare `await` without `timeout` over network ops.
- Struct without `impl` for a single-field bundle — just use a `map` literal.
- Mixing `notify` and `print` for failures — `print` for dev, `notify` for ops alerts.
- `on_error` that swallows and continues without restoring state. Always restore
  the pre-failure snapshot or escalate.

## File checklist before saving

1. ☐ `.gate` extension
2. ☐ No semicolons, no `${…}`, no `#` comments
3. ☐ Every external workflow has `on_error`
4. ☐ Every `await` has `timeout` + `on_timeout`
5. ☐ Workflows are single-responsibility
6. ☐ Functions called by name, not via shell
7. ☐ String interpolation `{var}`, no concat
8. ☐ Imports at the top, workflows at the bottom

## Boundaries

- **Gate is currently archived upstream.** Spec frozen at `gate-spec v0.1`. The
  pivot is `gate-rs` (parser, future Apache 2.0) + `gate-runtime` (proprietary
  interpreter). Until those land, treat `.gate` files as authoritative source
  but expect no runtime to execute them locally.
- **Commit policies use TOML, not Gate.** `policies/commits.toml` is parsed by
  torii directly. Do not write `.gate` for commit policy.
- **CI workflows compile to YAML.** Gate transpiler emits GitHub Actions / GitLab
  CI / CircleCI / Azure / Bitbucket — Gate itself is not executed in the cloud.
- "stop gate" / "normal mode": revert to allowing free-form workflow files.
