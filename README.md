![Hatcher Labs. Open source tools for coding agents.](media/hatcher.svg)

We build [Hatcher](https://hatcher.host) and five open-source tools for developers working with AI agents. Start with a sample, then try it on your own machine.

[**Try the interactive demos →**](https://hatcher.host/opensource) · [Browse all fifteen agent skills](https://github.com/HatcherLabs/agent-skills/tree/main/skills)

[Contributions to other projects](https://hatcher.host/opensource/contributions) · [CI dashboard](https://hatcher.host/opensource/ci/) · [Relay on npm](https://www.npmjs.com/package/hatcher-relay)

### Start with a task

| What you want to do | Project | Get started |
| --- | --- | --- |
| See when a retry repeats an action across 1,000 simulated agents | [**Hatcher Chaos**](https://github.com/HatcherLabs/hatcher-chaos) | [Run the simulation](https://hatcher.host/opensource/chaos) |
| Move a conversation from Claude Code to Codex, Cursor, Gemini CLI or OpenCode | [**Hatcher Relay**](https://github.com/HatcherLabs/hatcher-relay) | [![Relay release](https://img.shields.io/github/v/release/HatcherLabs/hatcher-relay?label=release&color=18796e)](https://github.com/HatcherLabs/hatcher-relay/releases/latest) |
| Save a checkpoint, recover a workflow or explain a red commit | [**Agent Skills**](https://github.com/HatcherLabs/agent-skills) | [![Skills release](https://img.shields.io/github/v/release/HatcherLabs/agent-skills?label=release&color=18796e)](https://github.com/HatcherLabs/agent-skills/releases/latest) |
| Test public GitHub branches on a Linux worker and report the result on each tested commit | [**Hatcher CI**](https://github.com/HatcherLabs/hatcher-ci) | [![CI release](https://img.shields.io/github/v/release/HatcherLabs/hatcher-ci?label=release&color=18796e)](https://github.com/HatcherLabs/hatcher-ci/releases/latest) |
| Give a local assistant memory and review its proposed actions | [**HatchAI**](https://github.com/HatcherLabs/HatchAI) | [Run an offline demo](https://github.com/HatcherLabs/HatchAI#try-it-in-under-a-minute) |

### What if the email went out but the reply got lost?

Try [Hatcher Chaos](https://hatcher.host/opensource/chaos). Select **Tool timeout**, click **Inject fault**, then **Compare**. Watch the duplicate count as you replay the same incident with idempotency enabled. The Blood engine runs locally via WebAssembly. All calls are simulated.

[![Hatcher Chaos replays a tool timeout with and without duplicate protection](https://raw.githubusercontent.com/HatcherLabs/hatcher-chaos/main/docs/chaos.gif)](https://hatcher.host/opensource/chaos)

### Try a handoff without an account

[Download the offline Relay app](https://github.com/HatcherLabs/hatcher-relay/releases/latest/download/Hatcher-Relay.html), open it in a browser and choose **Load example**. Pick a destination and switch to **Smart handoff**. Each excerpt points back to its source message.

![A sample conversation selected and summarized in Hatcher Relay](media/relay.gif)

<details>
<summary>Watch Agent Skills distinguish two runs on the same commit</summary>

![A saved receipt identifies which run failed](https://raw.githubusercontent.com/HatcherLabs/agent-skills/main/docs/recovery.gif)

</details>

### Make your first contribution

[**Find a task by language and difficulty**](https://hatcher.host/opensource#contribute) · [Meet the contributors](https://hatcher.host/opensource#contributors)

Check the issue discussion before starting. Include a small synthetic example and the command you ran. Keep real conversations, credentials and private logs out of public issues.

| Project | Contribution guide | License |
| --- | --- | --- |
| Hatcher Chaos | [Simulated faults, Blood engine and browser demo](https://github.com/HatcherLabs/hatcher-chaos/blob/main/CONTRIBUTING.md) | MIT |
| Hatcher Relay | [Handoffs and session filters](https://github.com/HatcherLabs/hatcher-relay/blob/main/CONTRIBUTING.md) | MIT |
| Agent Skills | [Skills and offline test fixtures](https://github.com/HatcherLabs/agent-skills/blob/main/CONTRIBUTING.md) | MIT |
| Hatcher CI | [Linux worker and dashboard](https://github.com/HatcherLabs/hatcher-ci/blob/main/CONTRIBUTING.md) | MIT |
| HatchAI | [Memory, issue triage and desktop](https://github.com/HatcherLabs/HatchAI/blob/main/CONTRIBUTING.md) | Apache-2.0 |

If a tool helps you, star its repository so you can find it again.
