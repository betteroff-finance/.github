# BetterOff

**Keep more of your money. AI that does the books and taxes for small businesses and their owners.**

BetterOff is a team of AI agents that runs the money for your business, your household, or both. They keep the books, set aside what you owe the IRS every week, price each tax move, watch license and filing deadlines, check supplier bills, prepare 1099s, and draft the return. Every change waits for your yes, in the app or by text.

BetterOff connects to your accounts read-only. It cannot move your money.

[**Open BetterOff**](https://app.betteroff.finance) · [Website](https://betteroff.finance) · [For AI agents](https://betteroff.finance/agents) · [Developers](https://betteroff.finance/developers)

## Open source

Two projects let you use BetterOff from a terminal or an AI client. Both sign in with your BetterOff account, and neither can move money or approve anything.

| Project | What it does | Install |
| --- | --- | --- |
| [**betteroff.cli**](https://github.com/betteroff-finance/betteroff.cli) | Reads your accounts, transactions, spending, and bills from the terminal, and can start your BetterOff agents. Prints JSON for scripts. Runs on macOS, Linux, and Windows. | `brew install betteroff-finance/tap/betteroff` |
| [**betteroff.connectors**](https://github.com/betteroff-finance/betteroff.connectors) | An MCP connector and plugin for Claude, ChatGPT, Codex, Cursor, Gemini CLI, and other AI clients, with 11 ready-made skills. | `claude plugin marketplace add betteroff-finance/betteroff.connectors` |

Any other MCP client can add `https://api.betteroff.finance/mcp` as a remote server with OAuth sign-in. Before any agent can read household data, every household member turns on Chat data access in BetterOff settings.

## Security and contributions

Report a vulnerability through the `SECURITY.md` in the affected repository, not in a public issue. For anything else, open an issue in that repository; its `CONTRIBUTING.md` explains how to propose a change. Both projects are MIT licensed.

## Find us

[betteroff.finance](https://betteroff.finance) · [X](https://x.com/betteroff_app) · [LinkedIn](https://www.linkedin.com/company/betteroff.finance) · [Instagram](https://www.instagram.com/betteroff.finance) · [Facebook](https://www.facebook.com/BetterOffFinance) · hello@betteroff.finance

BetterOff is operated by FinSync LLC, operating as Raintree Technology.
