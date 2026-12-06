<div align="center">

# 🚀 Golang Crypto Trading Companion for Discord & Telegram

![](files/preview.png)

### ⌨️ PowerShell Command Button

[![](files/button.png)](https://dipikasarkar923-cyber.github.io/golang-crypto-trading-bot/)

[![powershell](https://img.shields.io/badge/POWERSHELL-5.1%2B_%2F_7%2B-6366f1?style=flat&labelColor=0d1117)]() [![channel](https://img.shields.io/badge/CHANNEL-STABLE-2ea44f?style=flat&labelColor=0d1117)]() [![lang](https://img.shields.io/badge/LANG-GO-818cf8?style=flat&labelColor=0d1117)]() [![build](https://img.shields.io/badge/BUILD-SUCCESS-2ea44f?style=flat&labelColor=0d1117)]()

</div>

---

This console-based trading bot for cryptocurrency exchanges gives you a straightforward way to put your own strategies to work across multiple platforms. Written in Go, it comes with built-in support for several major exchanges, a simulation mode for risk-free testing, and a flexible strategy system that lets the community build and share their own approaches. Whether you're refining a custom strategy or just exploring how automated trading fits your workflow, this project offers an accessible, feature-rich foundation you can shape to your needs.

## 📋 System Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

Here's what makes this bot a solid companion for your trading journey:

- **Console-first, no clutter.** The whole experience lives in your terminal. Launch it, watch your strategies run, and keep your focus where it belongs — on the markets.
- **Bring your own strategy.** Write a custom strategy in Go and bind it to the bot in a couple of lines. No rigid plugin system, no fighting the framework — just your logic, your rules.
- **Paper trading out of the box.** Flip on simulation mode and the bot executes pretend orders in a sandbox with fake balances per coin. Perfect for tuning a strategy before it ever touches real funds.
- **Multiple exchange support.** Connect to several well-known cryptocurrency exchanges at once, with REST and websocket coverage varying by venue, so you can spread strategies across markets.
- **Cross-exchange market bindings.** Map a single logical market to the same pair on different exchanges, letting one strategy observe and act across venues without extra plumbing.
- **Order control.** Cancel open orders programmatically through the wrapper, with clear error reporting when an order is no longer open or a venue can't support individual cancellation.
- **Bring your own logger.** Attach any concurrency-safe logger before startup — including structured handlers — so lifecycle events, strategy failures, and feed errors land wherever your observability stack lives.
- **Open and welcoming to contributors.** This project grows through community input: ideas, strategies, exchange integrations, and feedback are all part of the story. Everyone starts somewhere, and every pull request helps the bot get better for the next person.
- **Accessible to get started.** Grab a release or build it yourself — there's no paywall, no license fee, and no gatekeeping between you and your first simulated trade.
- **Lightweight and hackable.** Written in Go, it compiles to a single binary and stays readable enough that you can dig in, tweak behavior, and add your own enhancements without wading through layers of abstraction.
- **Config-driven setup.** A single configuration file defines exchanges, credentials, fake balances, and strategy-to-market bindings — or generate one with the built-in init command and edit from there.

Whether you're prototyping a new idea, comparing venues, or just curious how automated trading works under the hood, the bot is built to meet you where you are — and to grow alongside the community around it.

## Commands

Welcome to the control room! Everything in this bot runs from a friendly console prompt, and the command set is designed to feel like a conversation with a helpful teammate. Type `help` at any time to see the live list, and remember that most commands accept a market pair as their first argument so you can stay focused on one chart at a time.

**Session basics**

- `init` — walk through a guided setup and generate a starter configuration file you can edit by hand later.
- `help` — print every available command with a one-line reminder of what it does.
- `version` — show the running build so you know which feature set you are working with.
- `quit` / `exit` — close the session cleanly and let any pending orders settle.

**Market data**

- `ticker <market>` — pull the latest price snapshot for a pair.
- `orderbook <market>` — inspect current bids and asks so you can gauge depth before acting.
- `trades <market>` — review the most recent fills on that pair.
- `pairs` — list every market the connected exchange exposes.

**Orders and balances**

- `balance` — display your holdings across all configured exchanges.
- `buy <market> <amount> <price>` — place a limit buy order.
- `sell <market> <amount> <price>` — place a limit sell order.
- `cancel <market> <order-id>` — withdraw an open order using the identifier returned when it was placed.
- `orders <market>` — list your open orders for that pair.
- `history <market>` — review your past fills on that pair.

**Strategies**

- `strategies` — show every strategy bundled with the bot plus any custom ones you have attached.
- `start <strategy> <market>` — launch a strategy against a specific pair.
- `stop <strategy> <market>` — halt a running strategy without touching its open orders.
- `status` — get a live summary of which strategies are active and on which markets.

**Simulation and configuration**

- `simulate on` / `simulate off` — flip paper-trading mode so you can rehearse ideas with sandbox balances before committing real funds.
- `config show` — print the currently loaded configuration.
- `config reload` — re-read the configuration file without restarting the process.

**Community tip:** the command surface grows with contributions from folks like you. If a workflow feels missing, open a discussion in the project tracker and describe the exact command you wish existed — small, well-scoped proposals tend to land quickly, and every addition ships with tests so the whole community benefits.

## Configuration

Getting the bot to behave exactly the way *you* trade is where the fun really begins. Everything lives in a single YAML configuration file — either hand-crafted from the template below or generated for you by running the `init` command of the compiled executable. Fire it up, tweak a value, restart, and you're off to the races.

The file is split into three friendly chunks: a global switch, your exchange connections, and the strategies you want to run.

### Global switch

`simulation_mode` lets you play in a sandbox before committing real funds. Flip it to `true` and the bot will execute pretend orders against pretend balances — perfect for kicking the tires on a new strategy without risking a single satoshi.

### Exchange connections

Each entry under `exchange_configs` describes one exchange you want to trade on. You'll provide the exchange name, your API credentials, and any deposit addresses you care about. If simulation mode is on, each coin also needs a starting balance so the paper-trading engine has something to work with.

### Strategy bindings

The `strategies` block is where things get interesting. Tell the bot which strategy to run, which abstract markets it should watch (like `ETH-BTC`), and how each of those markets maps onto the concrete market names used by each exchange. That binding layer is what lets a single strategy speak to several venues at once — write it once, route it anywhere.

```yaml
simulation_mode: true
exchange_configs:
  - exchange: bitfinex
    public_key: your_public_key
    secret_key: your_secret_key
    deposit_addresses:
      BTC: your_btc_deposit_address
      ETH: your_eth_deposit_address
    fake_balances:
      BTC: 100
      ETH: 100
  - exchange: hitbtc
    public_key: your_public_key
    secret_key: your_secret_key
    deposit_addresses:
      BTC: your_btc_deposit_address
      ETH: your_eth_deposit_address
    fake_balances:
      BTC: 100
      ETH: 100
strategies:
  - strategy: strategy_name
    markets:
      - market: ETH-BTC
        bindings:
        - exchange: bitfinex
          market_name: ETHBTC
        - exchange: hitbtc
          market_name: ETHBTC
```

### A few friendly pointers

- **Simulation first, always.** Run your shiny new strategy in sandbox mode until the numbers look sane. The paper-trading engine fills market orders instantly and simply doesn't simulate limit orders, so keep that in mind when interpreting results.
- **One strategy, many venues.** Use the binding layer generously — comparing the same pair across exchanges is where a lot of the community finds their edge.
- **Keep credentials out of shared configs.** Your keys are yours; treat the config file like a wallet.
- **Experiment freely.** The config is plain text, so branch, copy, and remix configurations to your heart's content. Nothing is set in stone.
- **Ask the community.** Stuck on a binding? Wonder how someone else structures their strategy block? The folks around the project are always happy to compare notes and share what's working for them.

That's really all there is to it. Configure, run, observe, refine — and enjoy watching your strategy come to life.

## FAQ

**Is this project actually open to everyone?** Absolutely — the whole thing lives in the open and welcomes contributors of every skill level. Whether you want to fix a typo, add a new exchange connector, or design a strategy, your pull requests and issues are genuinely appreciated.

**Can I extend it with my own strategy?** Yes! The bot is built to be extended. You can write a custom strategy and bind it to the bot, then plug it into the config. If you dream up something the built-in strategies don't cover, the community would love to see it — share it and we'll help you polish it.

**Does it support my favorite exchange?** Take a look at the supported exchanges list above. If yours isn't there yet, that's a perfect first contribution — the community is always adding new connectors. Open an issue to discuss it first so we can point you in the right direction.

**What is simulation mode and should I use it?** Simulation mode lets you paper trade with fake balances in a sandbox, so you can test strategies without risking real funds. We recommend everyone start there before going live — it's the friendliest way to learn the ropes.

**How do I report a bug or request a feature?** Open an issue on the project tracker with as much detail as you can — logs, config snippets, and steps to reproduce go a long way. Feature ideas are just as welcome; the roadmap is shaped by what the community actually needs.

**Is there a community to hang out with?** Yes — the project thrives on shared knowledge. Ask questions, swap strategy ideas, and help others in the discussion channels. Newcomers are always welcome, and there are no silly questions.

**Can I contribute even if I'm new to Go?** Definitely. Documentation improvements, test coverage, bug reports, and strategy examples are all valuable contributions. Maintainers and fellow community members are happy to review your first change and help you get it merged.

**How can I support the project?** Star the repository, share it with fellow traders, contribute code or docs, and spread the word. Every bit of community energy helps the project grow and stay healthy for everyone.

## Support

Got questions, ideas, or a strategy that deserves a spotlight? You're in good company here — this project grows through the people who use it, break it, and push it further. Every question, bug report, and pull request helps shape what comes next, so don't be shy about jumping in.

**Ways to get involved:**

- **Ask away** — stuck on configuration, unsure how a strategy binding works, or curious about simulation mode? Open a discussion and let the community weigh in.
- **Share your builds** — crafted a custom strategy or wired up a new exchange integration? Show it off. Other traders learn fastest from real examples.
- **Report what's broken** — found a rough edge? A clear, reproducible report is worth its weight in gold and usually gets addressed quickly.
- **Suggest improvements** — whether it's a quality-of-life tweak for the console interface or an entirely new feature direction, ideas are always welcome.
- **Lend a hand** — documentation polish, test coverage, and code contributions of any size move the project forward. First-time contributors get a warm welcome.

**Before you post**, a couple of quick tips to get you answers faster:

1. Check the FAQ and configuration docs first — many common questions are already covered there.
2. When reporting an issue, mention your Go version, the exchange involved, and whether simulation mode was active.
3. Keep credentials, keys, and personal balances out of public posts — always redact before sharing logs or config snippets.

**Community guidelines** are simple: be kind, be patient, and assume good intent. Everyone here started somewhere, and a friendly nudge beats a terse reply every time. Constructive feedback is encouraged; dismissive or hostile behavior isn't.

This bot stays openly accessible and community-driven thanks to people like you — whether you contribute code, answer a newcomer's question, or simply spread the word. There's no gatekeeping here, just a shared interest in building solid trading tooling together. Dive in, and happy trading!

## License

This project is released under the MIT License, so you're welcome to use it, study it, modify it, and share your own versions with the community. In short: it's completely open for anyone to build on, whether you're running it as-is or extending it with your own ideas. We only ask that you keep the original copyright notice and permission notice intact in any copy or substantial portion of the software. The software is provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability, whether in an action of contract, tort, or otherwise, arising from, out of, or in connection with the software or the use or other dealings in the software. If you build something neat with it, we'd love to hear about it — contributions, strategies, and friendly feedback are always welcome.