# lighthouse-skills

Skills, agents and MCP servers for working on the Lighthouse IDP, packaged for [APM](https://microsoft.github.io/apm/).

## Install

Install from the [orca marketplace](https://github.com/andromeda-nebel/orca-marketplace):

```sh
apm marketplace add andromeda-nebel/orca-marketplace
apm install lighthouse-skills@orca-marketplace
```

## Bedrock router for OpenCode

[opencode-bedrock-router](https://github.com/EAlf91/opencode-bedrock-router) is an OpenCode plugin that routes each prompt to the cheapest capable AWS Bedrock model (Haiku, Sonnet or Opus).

APM can't install OpenCode plugins, and a dependency can't run install scripts, so the plugin isn't installed together with this package. To install it on every `apm install`, add this lifecycle script to the `apm.yml` of the project that depends on lighthouse-skills:

```yaml
lifecycle:
  post-install:
  - type: command
    description: Install the Bedrock router OpenCode plugin
    command: 'if command -v opencode >/dev/null 2>&1; then opencode plugin add github:EAlf91/opencode-bedrock-router#main; else echo "opencode not on PATH; skipping bedrock-router plugin"; fi'
    timeoutSec: 180
```

Then allow it once per machine and install:

```sh
apm lifecycle trust
apm install
```

- The plugin is added to your global OpenCode config (`~/.config/opencode/opencode.json`), so it's active in every project.
- Running it again does nothing if the plugin is already configured.
- `#main` makes OpenCode update the plugin from `main` automatically. Pin a commit (`#<full sha>`) to stay on one version.
- The repository is private. The install uses your existing git credentials.
- Editing the `lifecycle:` block revokes trust; run `apm lifecycle trust` again afterwards.
