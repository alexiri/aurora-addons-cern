# Working in this repository

This is an **addon repository** for [Aurora](https://github.com/alexiri/aurora). It publishes signed **app packages** for CERN services (the phonebook, the maps, the rotas). An app lets Aurora's agents use one service through Aurora's gateway: the package says which hosts and requests belong to the app, what the gateway adds to or blocks on them, how a person connects it, and what an agent is told about it. An instance administrator registers this repository as an addon source and approves each package version before anyone can connect it.

There is no application code here. A package is a `plugin.yaml`, a setup guide, icons and test fixtures. The formats are defined in the Aurora repository, and those documents are normative; this file is the working summary plus this repository's conventions.

| Topic | Aurora document |
|-------|-----------------|
| `plugin.yaml`, the linter, fixtures, the `aurora plugin` commands | `docs/09-app-plugins.md` |
| What an app gives agents: summary, essentials, skills | `docs/24-apps-for-agents.md` |
| The repository manifest, signing, what a check does | `docs/22-addon-repos.md` |
| Authoring rules and a reference package (`gitlab/`) | `plugins/builtin/README.md` |

## Layout

```
aurora-addons.yaml             the manifest Aurora reads. GENERATED: never edit it by hand
scripts/manifest-head.yaml     the fixed top of the manifest: repository info, publisher, the public signing key
scripts/release.sh             build, test, sign, record, generate the manifest
plugins/<id>/                  one package; the directory name is the package id
  plugin.yaml                  the manifest of the package
  docs/setup.md                the setup guide (CommonMark, no raw HTML, at most 64 KiB)
  assets/icon.png              required: PNG, square; ours are 256x256, with assets/icon-dark.png
  tests/*.yaml                 fixtures
  skills/<app_id>/<name>/      optional: skills for agents (no package here has any yet)
releases/<id>-<version>.release   the immutable record of a published version
.github/workflows/release.yml  verify on every push and pull request; sign and publish on a v* tag
dist/                          build output, ignored by git
```

## Three rules that shape every change

1. **A recorded version is immutable.** A record holds the sha256 of the unsigned build, and the build is deterministic. Any change under `plugins/<id>/` (the guide, a fixture and an icon included) needs a higher `package.version`, or CI fails with "the source changed since it was recorded".
2. **A new version cannot reach `main` without its record, and a record needs the signing key.** `scripts/release.sh all --key <file>` writes the record and regenerates the manifest. So you prepare and test a change without the key, and the recording, the tag and the release are the maintainer's steps. Do them only when the maintainer asks you to.
3. **The private key is never yours to read.** `cern-release.key` may sit in the maintainer's checkout (git ignores it). Never open it, print it, copy it or commit it. The only use is its path as the `--key` argument of `scripts/release.sh`. Never change `signing_key` in `scripts/manifest-head.yaml`: a changed key freezes the source on every Aurora instance until an administrator confirms it.

## The tools

Two binaries, both from a `cli-v<version>` release of the Aurora repository: `aurora-linux-x86_64` (the `aurora` CLI) and `aurora-gateway-linux-x86_64` (`aurora plugin test` runs it), each with a `.sha256` beside it. CI pins the release in `AURORA_CLI_TAG` of the workflow, with the sha256 of each binary, and installs a binary only when it matches. Use the same release locally, so a build gives the bytes CI will check:

```sh
tag=cli-v0.2.0      # AURORA_CLI_TAG in .github/workflows/release.yml
mkdir -p ~/aurora-bin && cd ~/aurora-bin
for b in aurora aurora-gateway; do
  curl -fsSLO "https://github.com/alexiri/aurora/releases/download/$tag/$b-linux-x86_64"
  curl -fsSLO "https://github.com/alexiri/aurora/releases/download/$tag/$b-linux-x86_64.sha256"
  sha256sum -c "$b-linux-x86_64.sha256" && install -m 755 "$b-linux-x86_64" "$b"
done
export AURORA=~/aurora-bin/aurora AURORA_GATEWAY_BIN=~/aurora-bin/aurora-gateway

scripts/release.sh check                  # everything CI does without the key: fixtures, build, manifest drift
$AURORA plugin test plugins/<id>          # the fixtures of one package
$AURORA plugin build plugins/<id> --out /tmp/<id>.aurora-plugin
$AURORA plugin validate /tmp/<id>.aurora-plugin --allow-unsigned    # the linter, with its warnings
$AURORA plugin preview plugins/<id> --app <id> --access custom      # exactly what an agent will find for the app
```

`scripts/release.sh check` on a version that has no record yet stops at "has no release record". That is expected for a change in progress: the fixtures and the build before it must pass. `check` empties `dist/` first.

## Developing a new app

### 1. Study the service first

Before writing anything, establish these and write them down in the pull request:

- **How is it reached?** Public or only inside CERN's network (a private address), which certificate authority signed its certificate, and whether the server sends its intermediate certificates. Every package here that needed an operator setting found it this way.
- **How does it authenticate?** All three packages so far are credential-free. An app with a credential needs a `connect` method that stores it and a `hosts[].inject` that places it; the agent never sees it.
- **Which requests answer the questions people will ask?** Call the real service and keep the answers. Write the agent's instructions from what the service returned, not from its documentation.
- **What else is on that host?** Personal data, write endpoints, administration pages. This decides what you block.

### 2. Decide the scope

- **Read-only unless there is a reason.** Every tool here is a read. A write tool goes under `tools.write` with an approval summary, and is its own decision with the maintainer.
- **Catalogue the few requests the app needs and block the rest.** When the host serves more than the app should reach, claim the whole host and set `grants.block_untooled: true`, so a request that matches no tool is blocked under every grant (`cern-maps`, `cern-rotas`).
- **Leave personal data out on purpose, and say so.** `cern-phonebook` lists the attributes that can be read and offers neither contract status nor nationality. `cern-rotas` blocks the team member list because it can carry private phone numbers. If the service returns something sensitive that you cannot filter (the leave type in ASM's answers), say it plainly in the setup guide.
- **Let the gateway do what must not be left to the agent.** Fixed parameters are injected (`cern-maps` sets the format and coordinate system). A value that scopes the connection replaces whatever the agent sent (`cern-rotas` rewrites the team in the path with `path_regex`).
- **One connection is one thing** when people will have several (one rota per connection). Then a required `store: label` field names the connection, because the label is all the agent sees to tell accounts apart.

### 3. Write `plugin.yaml`

Copy the closest existing package. YAML is strict: an unknown key is an error.

```yaml
package:
  id: cern-rotas              # equals the directory name; cern-<service>, lowercase with dashes
  version: 0.1.0
  contract: 1
  min_core: 0.1.0
  publisher: cern             # must equal `publisher` in scripts/manifest-head.yaml
  name: CERN Rotas
  description: One line, at most 280 characters (the manifest's limit), written without double quotes.
  homepage: https://github.com/alexiri/aurora-addons-cern
apps:
  - about:
      id: cern-rotas          # no underscore, or the app cannot ship skills
      name: CERN Rota
      description: What agents can do with it, for the person deciding whether to connect it.
      category: scheduling
      api_docs: https://asm.cern.ch
      connect_note: { text: "What to enter, in one or two sentences.", url: https://asm.cern.ch }
    metadata:
      - { name: team_id }     # non-secret values kept with the connection
    connect:
      - id: team
        kind: fields          # `fields: []` when there is nothing to enter
        fields:
          - { name: name, label: Rota name, type: text, store: label, required: true, placeholder: "Linux rota" }
          - { name: team_id, label: ASM team ID, type: text, store: metadata, required: true }
    hosts:
      - match: { host: asm.cern.ch }
        inject:
          - path_regex: { pattern: "^/api/teams/[^/]+/(on-duty|week-plan|roles)$", replacement: "/api/teams/{metadata.team_id}/$1" }
    grants:
      block_untooled: true
    tools:
      read:
        items:
          - { id: get_on_duty, name: "Who is on duty in the rota now", host: asm.cern.ch, path: /api/teams/*/on-duty, methods: [GET],
              description: "What the answer contains, in plain words, at most 200 characters." }
    agent:
      summary: "One line, at most 160 characters, naming the tasks the app serves."
      instructions: |
        The essentials, at most 2,000 characters.
```

Conventions:

- **Comment the decisions in the YAML**: why a host is claimed whole, why there is no connect probe, why a value is metadata and not a credential. The administrator who reviews the package reads this file.
- **Give every tool a `description`** and every new app an `agent.summary`. The summary is the only text of the app that is always in an agent's instructions, so it is what makes an agent pick the app. (The existing packages predate both; add them when you next change one.)
- A connect `probe` reaches public addresses only. An app on a private host has none; say in the guide that a wrong value is not caught at connect time.
- A host-only directory lookup goes through the gateway's LDAP lane (`ldap:` in `cern-phonebook`): one server, one base, a fixed attribute list. Adding an attribute is a widening.

### 4. Write what the agent reads

`agent.instructions` is read by an agent that knows nothing about the service. From the existing packages:

- Give the **exact requests**, as full URLs, and say what Aurora adds so the agent sends only what it chooses.
- Describe the **answer's shape** and its traps: units, time zones, what an empty list means, which field is not usable.
- Map **the questions people ask to the calls** ("who is next": the first entry whose start is in the future).
- State the **limits and what to say at them**: only seven days are published, at most 50 entries come back, never guess beyond what was returned.
- With several connections, say how to pick one, and to ask when it is unclear.
- End with what is blocked, so the agent does not try.
- Never cite Aurora's documents, sections or ticket numbers, and never this repository's files. State the fact.

When the text outgrows the essentials, move procedures into skills (`skills/<app_id>/<name>/SKILL.md`, the name being the app id or starting with `<app_id>-`): one skill per task a person asks for, as numbered steps with the exact requests. Scripts go in the skill's `scripts/`, committed executable, as UTF-8 text, with no secret and no hard-coded host.

### 5. Write the fixtures

`tests/*.yaml` run each request through the gateway's own matcher, with no network. A case names a request, optionally the connection's values, and what must happen:

```yaml
- name: "get_on_duty: another team in the path is replaced by the connection's"
  request: { method: GET, url: "https://asm.cern.ch/api/teams/14652/on-duty" }
  connection: { metadata: { team_id: "14651" } }
  expect:
    app: cern-rotas
    tool: get_on_duty
    upstream: { url: "https://asm.cern.ch/api/teams/14651/on-duty" }
- name: "negative get_on_duty: POST selects no tool"
  request: { method: POST, url: "https://asm.cern.ch/api/teams/rota/on-duty" }
  expect: { app: cern-rotas, no_tool: true }
```

Required here:

- for **every tool**, one positive case and one case named `negative <tool_id>: …` that does not select it;
- for **every injection**, a case that shows the upstream URL or header, including that the agent's own value is replaced;
- for **every request the scope decision excluded** (the member list, the full planning, another team), a `negative: …` case that selects no tool;
- a hostile value where a connection value enters a URL (a team ID with a slash stays one path segment);
- an app with a credential also shows that the credential is not sent outside its paths (`expect.upstream.headers_absent`).

Use invented values. Nothing token-shaped and no real person's data goes in a fixture.

### 6. Write `docs/setup.md`

It is for the administrator who approves the package and the person who connects it. Follow the existing guides:

1. What the package lets agents do, and whether there is anything to sign in to.
2. **Before you connect it**: every operator setting, with its exact name and the error seen without it (`gateway.allowed_private` and `destination_refused`, the certificate authority to add to `tls.extra_ca_bundle` with a download address and its SHA-256 fingerprint, the network policy egress rule).
3. **Connect it**: the fields, where to find each value, and what is not checked.
4. **What it can and cannot do**: the exact paths it reads, what is blocked, the limits, and which personal data the agent receives.

No raw HTML. Don't describe the dashboard's pages by path; name the action ("Give access on the agent's Access tab").

### 7. Icons

Original artwork only: a monogram on a plain ground, as the existing ones. CERN's logo and marks are CERN's and are not used. `icon.png` and `icon-dark.png`, square 256x256 PNG, under 256 KiB.

### 8. Try it on a real Aurora

Fixtures prove the matching, not the service. Before a release, build the package, load it on an Aurora instance, connect it and ask an agent the questions it is for. Every package here was corrected by this step (a missing certificate authority, a request that needed `block_untooled`, an agent guessing between two rotas). Say in the pull request what you ran, or that you could not.

## Versions

Each package has its own `package.version`. Releases of the repository are numbered separately (`v1`, `v2`, …) and one release carries every package version recorded since the previous one.

- **Patch**: the guide, the instructions, a description, a fixture.
- **Minor**: a new tool, a new connect field, a new operator requirement, a change in what the agent does.
- **Major**: a big change in what the app does. Aurora sends every major version through the full review.

Aurora activates an update with identical or narrower permissions on the administrator's approval, and sends a widening (a new host, a new tool, a dropped protection, a new LDAP attribute) through the full review. Text for agents is not a widening. Say in the commit which kind the change is.

When a package needs an Aurora feature newer than its `min_core`, raise `min_core` to the Aurora version that has it: an older Aurora then does not offer the version instead of refusing it. If the pinned CLI release is older than that, raise the pin first, in its own commit. Say so in the setup guide, and make it a minor version: it is a new requirement for the operator. `cern-rotas` does this from 0.3.0 (`min_core: 0.2.0`, for its `store: label` field).

A new connect field must leave existing connections working, and the guide says what happens to them (see the last paragraph of "Connect it" in `cern-rotas`).

## Releasing (when the maintainer asks)

1. Change the package, raise `package.version`, and for a new package add its row to the table in `README.md` and mention it in `repo.description` of `scripts/manifest-head.yaml`.
2. `scripts/release.sh all --key <path to the private key>`. It tests, builds, signs, verifies, writes `releases/<id>-<version>.release` and regenerates `aurora-addons.yaml`, and prints the release number the new records name.
3. Commit with the house subject, `cern-rotas 0.2.0: <what changed, in one sentence>`, records and manifest included (or in a second commit, `cern-rotas 0.2.0: release record and manifest (release v4)`). Push `main` and wait for CI.
4. Tag that commit with the release number and push the tag. The `publish` job signs, creates the GitHub release and downloads the assets again to compare them with the manifest.

Never move or reuse a tag, never edit or delete a record or a published release, and never commit anything from `dist/`. A mistake in a published version is fixed by a new version.

## Don't

- Don't edit `aurora-addons.yaml` by hand. Change `plugins/`, `releases/` (through the script) or `scripts/manifest-head.yaml`, then run `scripts/release.sh manifest`.
- Don't change a package without raising its version.
- Don't widen what a package reaches (a host, a path, a method, an attribute) or remove `block_untooled` as a side effect of another change. A widening is its own change, agreed with the maintainer and named in the commit.
- Don't put real names, logins, phone numbers, tokens or internal addresses in fixtures, examples or commit messages. Team IDs and host names that the service itself publishes are fine.
- Don't change the pinned CLI release, `scripts/release.sh` or the workflow together with a package change.
