# UKHO Copilot plugin marketplace

A GitHub Copilot plugin marketplace for the UK Hydrographic Office (UKHO):
one repository for discovering, sharing and maintaining Copilot plugins.

**Status:** active development, preparing its first UKHO release. See
[Maintainers](#maintainers) and [Support](#support).

One file makes the repository a marketplace: the **catalog**,
[marketplace.json](marketplace.json), which names the marketplace and lists its
plugins. Local plugins live in their own folders under [plugins/](plugins/). People
add the marketplace and install only the plugins they want.

## Available plugins

Included local maintenance plugins and optional remote plugins:

| Plugin | What it does |
|---|---|
| [plugin-authoring](plugins/plugin-authoring/) | Scaffold, try locally, and prepare contributions to this plugin marketplace. |
| [marketplace-maintainer](plugins/marketplace-maintainer/) | Review contributed plugins, maintain remote pins, and prepare marketplace releases. |
| [pr-description](plugins/pr-description/) | Draft structured pull request descriptions from supplied change notes or diffs without inventing unshipped work. |
| [ukho-copilot-toolkit](plugins/ukho-copilot-toolkit/) | Run the RPIR (Research, Plan, Implement, Review) lifecycle with coordinator agents, specialist workers, and supporting skills. |
| [GitHub Copilot Evals (Preview)](https://github.com/github/evals/blob/main/README.md) (`eval`, optional remote) | Create, run, review, and compare evals for your Copilot customizations. |

## Background

UKHO teams sharing Copilot customizations need a catalog and a simple way to
add, remove and review plugins. This marketplace provides that shared foundation,
with bundled tools for plugin authoring and marketplace maintenance.

Planned work and known gaps are in the
[open issues](https://github.com/UKHO/ukho-plugin-marketplace/issues).
Contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first.

## Requirements

For marketplace development and evals, use this shared setup.

- One supported Copilot harness: **Copilot CLI, GitHub Copilot app, or VS Code
  with agent plugins enabled**, and a **GitHub Copilot plan**.
- **Node.js 24+ and npm** for repository tooling and the bundled
  [local-install validator](plugins/plugin-authoring/skills/try-plugin-locally/references/local-install.md#test-installation-without-publishing).
- **GitHub Copilot CLI 1.0.85+**.
- **Vally ([`@microsoft/vally-cli`](https://www.npmjs.com/package/@microsoft/vally-cli)) 0.21.0**, pinned in `package.json`.
- **Git 2.28.0+**.

## Marketplace setup

The marketplace is named `ukho-plugin-marketplace` and owned by the
UK Hydrographic Office in [marketplace.json](marketplace.json).
[Repository settings](.github/copilot/settings.json), package metadata and
install commands use that same identity.

Before the first UKHO release:

1. Review the bundled plugins and [add a UKHO plugin](#add-a-plugin) when ready.
   Keep initial versions for unreleased first-release customization and add
   changes to the existing changelog entries. After release, follow the
   [version rules](#add-a-plugin).
2. Have a maintainer configure branch protection or a ruleset for the default
   branch, then [add the marketplace in Copilot](#use-the-marketplace) and
   check that its plugins install.

## Use the marketplace

Add the marketplace, browse it, and install only the plugins you want. Nothing
is installed or turned on for you outside the checkout. In supported hosts,
after you trust the checkout, its
[repository settings](.github/copilot/settings.json) enable only the two local
maintenance plugins. Check with `copilot plugin list`. If they're absent, start
CLI with `--plugin-dir` for each local plugin as shown in the
[local bootstrap guide](plugins/plugin-authoring/skills/try-plugin-locally/references/local-install.md#for-one-session).
For installation from GitHub after publication:

```sh
copilot plugin marketplace add UKHO/ukho-plugin-marketplace
copilot plugin marketplace browse ukho-plugin-marketplace
copilot plugin install plugin-authoring@ukho-plugin-marketplace
copilot plugin install marketplace-maintainer@ukho-plugin-marketplace
copilot plugin install pr-description@ukho-plugin-marketplace
copilot plugin install ukho-copilot-toolkit@ukho-plugin-marketplace
```

For optional GitHub Copilot Evals, install it explicitly:

```sh
copilot plugin install eval@ukho-plugin-marketplace
```

See its [upstream setup guidance](https://github.com/github/evals/blob/main/README.md#install),
including experimental mode for Copilot CLI commands and Canvas. For remote-entry
checks and the local-directory install limitation, see
[Remote pin testing](plugins/marketplace-maintainer/skills/update-remote-pins/references/remote-pins.md#testing-a-remote-entry).

Each plugin installs on its own. Start a new session after installing. In VS
Code, run **Chat: Install Plugin from Source** and enter the repository, and
make sure `chat.plugins.enabled` is on.

Review a plugin before you trust it: plugins can run code on your machine.

## Add a plugin

The `add-plugin` skill does these steps for you. By hand:

1. Create `plugins/<name>/` with a `plugin.json`:

   ```json
   {
     "$schema": "https://agent-plugins.org/schemas/1.0.0/plugin.schema.json",
     "name": "release-notes",
     "version": "0.1.0",
     "description": "Draft release notes from merged pull requests.",
     "license": "MIT",
     "repository": "https://github.com/UKHO/ukho-plugin-marketplace"
   }
   ```

   Use your repository's license and URL. Add a `README.md` that says what it
   does and how to install it, and a `CHANGELOG.md` with a `## 0.1.0` entry.
2. Add the plugin to the `plugins` list in `marketplace.json` with the same
   `name`, `version`, and `description`, and
   `"source": "./plugins/release-notes"`.
3. Add it to the table and install commands in this README.

Then add the plugin's skills, agents, or other parts to its folder. The
[Copilot CLI plugin reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-plugin-reference)
lists what a plugin can contain. Put any evals for it in `evals/<name>/`.
Eval files that several plugins share live in `evals/_shared/`, which can't
clash with a plugin because plugin names start with a lowercase letter or digit.

For changes since a known released base, bump the plugin's version in
`plugin.json` and `marketplace.json` together and add a `CHANGELOG.md` entry.
An unreleased first version keeps its initial version and changelog heading,
including during template customization. Don't bump twice, lower a version, or
rewrite version history. If the released base or first-release status is
unknown, ask before changing versions.

## Try a local change

Work in your marketplace repo on the branch with your new plugin or edits.
Keep your uncommitted changes. Start a fresh Copilot CLI session with that
plugin's absolute local folder:

```sh
copilot --plugin-dir "/absolute/path/to/your-marketplace/plugins/release-notes"
```

Review the source and approve the host's trust and permission prompts before
testing. This loads your local edits for one session without installing anything
or changing settings. Entering the checkout doesn't load every plugin; its
repository settings enable only the two maintenance plugins. Edits take effect
on `/restart` or in a new session, without `plugin update`.

Use `try-plugin-locally` to prepare the command or check discovery and behavior
in an approved session. A prepared command doesn't verify either. See the
[local testing guide](plugins/plugin-authoring/skills/try-plugin-locally/references/local-install.md)
for host details and a separate, optional installation check.

## Remove a plugin

The `release-plugins` skill can retire a plugin for you. By hand, delete
`plugins/<name>/` and `evals/<name>/`, then remove the plugin's entry from
`marketplace.json` and its row and install command from this README. If it's
one of the two plugins in `.github/copilot/settings.json`, remove its key there
too. If surviving cohort evals under `evals/` list the retired plugin's skills
in `agent_environment.skills` or `disallowed`, remove those entries as well.

You can keep only remote entries by deleting the entire `plugins/` and `evals/`
directories, including shared eval files.

## Checks

```sh
npm ci
npm run lint
```

`npm run lint` checks local catalog consistency and skill and eval files without calling a model.
[Validate](.github/workflows/validate.yml) also runs script tests, schema
validation, catalog consistency checks, and remote-pin checks on every pull
request.

**Paid evals:** first complete the
[execution and scoped authentication setup](docs/checks-and-evals.md#execution-and-authentication).
Local examples use a dedicated Copilot Requests token with public-repository
access for the synthetic fixtures, not a broad GitHub CLI login credential.
Then `npm run eval` runs real Copilot sessions and costs AI credits.
[Evals](.github/workflows/evals.yml) runs the full smoke suite only when
manually started (`workflow_dispatch`).

**Baseline vs. Candidate skill comparison:** locally, run
`npm run eval:compare -- --baseline <base-results.jsonl> --candidate <cand-results.jsonl>`
to compare two saved Vally runs (verdicts, score deltas, model, skills invoked,
turns, total and output token deltas, agent wall time deltas, total duration,
and per-case transitions) without calling a model. On same-repository pull
requests (`head.repo.full_name == github.repository`, excluding fork PRs),
[Skill eval comparison](.github/workflows/skill-eval-comparison.yml) uses
`github/evals-action` (`report-id: evals-baseline` and
`baseline-report-id: evals-baseline`), pinned to a full commit SHA. The
[pin updater](docs/checks-and-evals.md#automatic-pin-updates) proposes newer
Plugin and Action releases together in one PR. A changed skill under `plugins/<plugin>/skills/<skill>/` with a matching
`evals/<plugin>/skills/<skill>/eval.yaml` automatically runs Baseline vs.
Candidate and updates one sticky PR comparison comment; see
[automatic PR skill comparison](docs/checks-and-evals.md#automatic-pr-skill-comparison).

Repository evals use **Vally's default local backend**, without an advanced
project backend setting. This keeps [.vally.yaml](.vally.yaml) within the GitHub
Copilot Evals tools' supported project configuration. Docker and Compose are not
required by this default. Execution uses the host, not a container sandbox;
review eval setup, tools, network access and credential exposure before approval.
`npm run eval -- --suite full` selects every retained case, including the
independent reviewer agent, and still spends AI credits. See
[execution and authentication](docs/checks-and-evals.md#execution-and-authentication)
for the compatibility and isolation limits. The smoke-suite workflow remains
manual-only; teams wanting a manual approval gate on PR skill comparisons can
optionally add a protected `environment:` to the comparison workflow's execution
jobs.

**Standard models:** `npm run eval:models` uses the native
[model experiment](evals/standard-models.experiment.yaml) to test every retained
skill and agent eval with Claude Sonnet 5.5 and GPT-6.1 Terra. These are starter
defaults: during setup, customize `matrix.model.values` and its `baseline.model`
to the models you want to test and can access. Preview without model calls with
`npm run eval:models -- --dry-run`. Individual evals and Actions keep their
existing single-model defaults; the experiment does not override them globally.

See [Checks and evals](docs/checks-and-evals.md) for CI details, local test
commands, and Bash and PowerShell eval setup.

## License

This marketplace and its local plugins use the [MIT License](LICENSE), retaining
GitHub's copyright for the template and adding UK Hydrographic Office copyright.

© Crown Copyright (UK Hydrographic Office)

Remote plugins retain their upstream licenses. GitHub Copilot Evals is source
available under the [GitHub Limited Use Source License](https://github.com/github/evals/blob/main/LICENSE).
It isn't MIT-licensed or open source.

## Maintainers

This marketplace is maintained under the UK Hydrographic Office organisation.
[@UKHO/principals](https://github.com/orgs/UKHO/teams/principals) owns review
for the whole repository through [.github/CODEOWNERS](.github/CODEOWNERS).

## Support

Use this repository's issues for non-sensitive questions and bug reports; see
[SUPPORT.md](SUPPORT.md). Follow [SECURITY.md](SECURITY.md) to report a
vulnerability privately, and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for
community standards. Report Code of Conduct issues privately to
SoftwareEngineeringManagers@UKHO.gov.uk.

## Acknowledgement

UKHO's marketplace is based on GitHub's
[plugin marketplace starter](https://github.com/github/plugin-marketplace-starter).
It builds on the [Agent Plugins](https://agent-plugins.org/) standard and runs
its evals with [Vally](https://microsoft.github.io/vally/).
Thanks to [@digitarald](https://github.com/digitarald), the starter's original
author, and to its contributors for the foundation.
