<p align="center">
  <a href="https://goat-it.fr">
    <img src="https://raw.githubusercontent.com/goat-it-labs/.github/main/assets/banners/goat-it-web-game-banner.png" alt="Goat It, the game where the answer is guessed" width="100%"/>
  </a>
</p>

<p align="center">
  <em>You don't need to know everything. You just need to ask the right questions.</em>
</p>

<p align="center">
  <a href="https://goat-it.fr"><strong>🎮 Play now</strong></a> ·
  <a href="https://goat-it.fr/rules"><strong>📖 Rules</strong></a> ·
  <a href="https://github.com/sponsors/antoinezanardi"><strong>💜 Sponsor</strong></a>
</p>

---

## 🐐 What is Goat It?

Goat It is a cooperative deduction quiz hosted by a Game Master. I wanted a quiz that everyone can play, even with limited knowledge: what counts is not knowing the answer but **investigating it together**.

> **The goal isn't to know. The goal is to find out.**

## 🕵️ How a round works

1. **The Game Master reads a question.** They are the only one who needs the app, which gives them the answer, the context and the sources.
2. **The players investigate.** They think out loud and ask anything that can be answered by **yes**, **no** or a choice between two options.
3. **Every answer is a clue.** A wrong guess costs nothing, it rules out a lead, until the group finds the answer.

You can play from **2 people** (1 Game Master and 1 player), and it gets better with a bigger group. The game speaks 🇬🇧 🇫🇷 🇩🇪 🇪🇸 🇮🇹 🇵🇹.

<p align="center">
  <img src="https://raw.githubusercontent.com/goat-it-labs/.github/main/assets/screenshots/home.png" alt="Goat It home screen" width="30%"/>
  &nbsp;
  <img src="https://raw.githubusercontent.com/goat-it-labs/.github/main/assets/screenshots/question.png" alt="A question and its answer, as seen by the Game Master" width="30%"/>
  &nbsp;
  <img src="https://raw.githubusercontent.com/goat-it-labs/.github/main/assets/screenshots/context.png" alt="Context and trivia of a question" width="30%"/>
</p>

## 🏗️ Under the hood

```mermaid
flowchart LR
  game["🎮 Web game"] --> api["⚙️ API"]
  admin["🛠️ Web admin"] --> api
  api --> db[("🍃 MongoDB")]
  infra["🚢 Infra"] -. deploys .-> game & admin & api
  agents["🤖 Agents"] -. helps build .-> game & admin & api
```

| Repository | What it does | Built with |
| --- | --- | --- |
| [🎮 goat-it-web-game](https://github.com/antoinezanardi/goat-it-web-game) | The game you play | Nuxt, Vue |
| [🛠️ goat-it-web-admin](https://github.com/antoinezanardi/goat-it-web-admin) | Back-office for questions and themes | Nuxt, Vue |
| [⚙️ goat-it-api](https://github.com/antoinezanardi/goat-it-api) | REST API and the `@goat-it/schemas` package | NestJS, Fastify, MongoDB |
| [🚢 goat-it-infra](https://github.com/antoinezanardi/goat-it-infra) | Hosting and deployments | Docker Compose, Nginx |
| [🤖 goat-it-agents](https://github.com/antoinezanardi/goat-it-agents) | AI agents, skills and the GOAT rulebook | OpenCode |

## 🤝 Join the herd

Contributions of all kinds are welcome.

- 💡 **Got an idea or a question for the game?** [Open a request](https://github.com/antoinezanardi/goat-it-web-game/issues/new?template=feature_request.yml).
- 🐛 **Found a bug?** [Report it](https://github.com/antoinezanardi/goat-it-web-game/issues/new?template=bug_report.yml).
- 🧑‍💻 **Want to code?** Start with the [contributing guide](https://github.com/goat-it-labs/.github/blob/main/CONTRIBUTING.md) and the [code of conduct](https://github.com/goat-it-labs/.github/blob/main/CODE_OF_CONDUCT.md).
- 🔒 **Found a vulnerability?** Follow the [security policy](https://github.com/goat-it-labs/.github/blob/main/SECURITY.md).
- ✉️ **Anything else?** Write to [contact@goat-it.fr](mailto:contact@goat-it.fr).
