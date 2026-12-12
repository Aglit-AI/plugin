# Aglit Plugin

Connect to your supported computers through Aglit, then discover and register their phones, simulators, and other device control interfaces when the installed runtime supports them.

## Try Aglit on your computer

This plugin gives Claude Code and Codex instructions for connecting to devices. Install Aglit separately on the computer you want to use.

1. [Install Aglit on an Apple silicon Mac or Windows x64 PC](https://aglit.ai/docs/?utm_source=github&utm_medium=referral&utm_campaign=plugin_quickstart#initialize-a-device). Follow the prompts on that computer. You can try it locally without an Aglit account.
2. Run `aglit status --json` to check setup. If you stopped partway through, run `aglit init` to resume.
3. For a simple test, open a blank document. Ask your assistant to type “Hello from Aglit” and stop before saving. Check that the text appears in the right window.

**Want to check on a task from your phone?** [Get the iPhone, iPad or Android app and connect to your computer](https://aglit.ai/docs/?utm_source=github&utm_medium=referral&utm_campaign=mobile_setup#mobile-app-control). Sign in with the same account on both devices, enable Anywhere Access on the computer and keep it online. Open a chat on that computer from your phone and tap **Open desktop**.

Start with the [connection guide](skills/aglit-connect-devices/references/connection-guide.md) for computer enrollment. Use the [device integration guide](skills/aglit-connect-devices/references/device-integration.md) for physical iPhone/Android devices, simulator keyboard setup, and registering a vendor app or localhost interface such as a printer controller. The [agent skill](skills/aglit-connect-devices/SKILL.md) routes Claude Code or Codex to the relevant procedure.

## Computer and browser readiness (0.4.8)

For first-time setup or a computer that appears connected but cannot be controlled, use the [setup readiness guide](skills/aglit-connect-devices/references/setup-readiness.md). It checks the original installed runtime, desktop viewing/input, the correct enabled Chrome extension, Chrome profile permissions and an actual native browser connection. Compatible repair mode preserves existing enrollment and model choices; unattended checks report blockers without approving OS permissions.

This is a guidance update. New CLI/native diagnostics and repair mode require compatible published releases; installing this plugin does not ship those components or establish device readiness.

## Agentic Dev Swarm Setup (0.4.7)

Use [Agentic Dev Swarm](skills/agentic-dev-swarm/SKILL.md) for development on one device or multiple authorized devices over an existing company private network or Tailscale. The agent first explains hosts, services, private URLs, what can hot reload and what requires a native rebuild, then verifies actual edit-to-screen updates on every claimed device.

Before sharing a real repository, try [a two-file project on Mac and Windows](https://aglit.ai/blog/two-ai-agents-shared-project-mac-windows/?utm_source=github&utm_medium=referral&utm_campaign=plugin_shared_project). Give one agent the page text and the other the stylesheet. Check that an edit made on either computer appears on the other before you let both agents work.

Work accumulates on one `dev` branch with frequent pushes and one rolling PR. Review code links alongside real before/after screenshots, and comparable recordings/timings for slowness or interactions. The skill includes a [media-rich PR template](skills/agentic-dev-swarm/assets/pull-request-template.md) with before/after tables, recordings, timing context and regression results. Evidence belongs in the PR, not extra status documents. User-approved merges use rebase-and-merge with individual commits preserved. No per-feature branch bookkeeping or cross-chat status loops. After a rebase merge, the default reconciliation replays pending commits in an isolated index and requires an identical final tracked tree, an unchanged shared index, an archived old tip and exact leased ref updates. Conflicts or moved refs stop the rewrite. Agents discover the current open dev PR after pushes and create its replacement when the previous PR has merged.

Example: "Use $agentic-dev-swarm to start private development on my laptop and test phone, verify hot reload, and publish a dev PR with before/after proof."

For standalone Codex loading, install/copy `skills/agentic-dev-swarm` into the configured skills directory. Both plugin manifests discover it under `skills/`. This is reusable guidance, not an automatic VPN installer or a completed development session. Device/network enrollment, authentication, native builds and production publication retain their authorization boundaries. Package validation does not establish a new multi-device HMR or feature E2E run.

## Install in Claude Code

Run inside Claude Code:

```text
/plugin install aglit-plugin --marketplace Aglit-AI/plugin
```

Or add the marketplace first, then install:

```text
/plugin marketplace add Aglit-AI/plugin
/plugin install aglit-plugin@aglit
```

Claude requires a repository, URL, or path when adding a third-party marketplace; the bare `marketplace add aglit` is not a global registry lookup. After adding it, the marketplace is named `aglit` and the plugin is named `aglit-plugin`.

If you installed the earlier preview as `aglit@aglit` or `aglit-device-access@aglit-plugins`, install the new name and disable the older plugin to avoid duplicate skills. Previous GitHub repository links redirect to this repository.

Then ask: “Help me connect to my Office Mac through Aglit.” This is Aglit's own GitHub marketplace; it does not imply an official directory listing.

## Local testing

For Claude Code, load this folder using `claude --plugin-dir /absolute/path/to/aglit-plugin`. Ask: “Help me connect to my Office Mac through Aglit.” Validate the package with `claude plugin validate /absolute/path/to/aglit-plugin` where Claude Code is installed.

For Codex skill testing, copy `skills/aglit-connect-devices` into the configured Codex skills directory, then start a new session and ask to use `$aglit-connect-devices`. The `.codex-plugin/plugin.json` manifest also packages the skill for local plugin distribution; follow the current host's local marketplace installation flow.

This is an instruction-only package. It does not install the Aglit CLI automatically, declare an MCP endpoint, or connect a chat to a user's computer by itself. The target-side Aglit enrollment and account authentication remain necessary.

## Device setup revision (0.4.7)

Physical iPhone TestFlight and Android signed APK/Play testing are distinct distribution paths; each requires actual channel and tester readiness.

The [simulator development guide](skills/aglit-connect-devices/references/simulator-development.md) adds conservative configurable shared-host admission policy, protected XCTest recovery for compatible source installations, genuine Dev/Staging and TestFlight readiness, strict native-compatible Metro reload proof, and proxy/ADB/RSD boundaries. Numerical budgets are manual agent policy, not implemented runtime hard caps or measured safe maxima. This documentation release does not ship adapters or establish a new live-device acceptance run.

## Publication status

Public preview package. Official directory approval is separate from GitHub distribution. Readiness commands were checked against installed CLI 1.0.20487 on macOS. New permission diagnostics and repair mode require compatible published CLI/native releases. This guidance update does not establish new enrollment, Windows input or fleet-wide acceptance.

Peripheral guidance describes the shared registry contract; agents must check the installed runtime schema before using it. Documentation publication is separate from native adapter availability and live-device acceptance. Camera playback and input must be verified separately from displaying an app window.

Before advertising production readiness, validate it in both hosts and exercise enrollment plus an actual target connection on each advertised platform. Keep private SSH conditional until compatible release availability and a real two-Mac session are verified.

The package icon is the public Aglit-AI GitHub organization avatar. This repository contains guidance only, without credentials or the proprietary Desktop runtime.

Suggested listing title: **Aglit Plugin**

Suggested description: **Connect to your Mac or Windows PC, discover attached phones and simulators, and register device control interfaces through compatible Aglit runtimes.**

Example prompts:

- Help me connect to my Office Mac through Aglit.
- Set up my Windows PC so I can access it remotely.
- Find my registered Aglit computers.
- Discover the simulators and USB phones attached to this employee's control host.
- Configure simulator keyboard input and verify it in the Aglit viewer.
- Register my printer's vendor app or localhost control UI as a device.
- Diagnose why my Aglit computer is enabled but disconnected.

## Sources

- Aglit CLI 1.0.20487: installed status, desktop readiness and browser readiness checks; current installed help takes precedence on other versions.
- [OpenAI plugin packaging](https://developers.openai.com/plugins/build/plugins)
- [OpenAI submission](https://developers.openai.com/plugins/deploy/submission)
- [Claude manifest reference](https://code.claude.com/docs/en/plugins/manifest-reference)
- [Claude directory submission](https://claude.com/resources/articles/build-plugins-for-claude)

## Storybook avatars (0.3.2)

The [avatar skill](skills/aglit-storybook-avatar/SKILL.md) covers transparent GIF authoring, mouth calibration, output-driven speech movement, voice/background selection, bounded actions, and GIF/image/VRM replacement. Its [GIF and mouth guide](skills/aglit-storybook-avatar/references/gif-mouth-authoring.md) distinguishes real speech loops from still GIF encodings and explains actual-product verification.

This remains an instruction-only plugin. Discover the authenticated `p1_avatar` schema on the selected runtime before invoking it. Phone-local support and raw Live2D models are not implied. Runtime code tests, live audio acceptance, plugin package publication, and directory approval are separate outcomes.
