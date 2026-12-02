# Bernolio

A personal investment dashboard I built to follow my own brokerage account: the real return of the account against the big indices, the Spanish taxes on sales and dividends, the news and results of the companies I hold, the sectors they belong to and where my card money goes.

> **This repository is a showcase.** It has the screenshots, the architecture and the technical decisions. The source code is private and available on request.

![Portfolio page in demo mode](docs/dashboard-demo.png)

*Every screenshot comes from the app's demo mode, with invented companies and figures.*

## Contents

- [What it does](#what-it-does)
- [Architecture](#architecture)
- [Technical decisions](#technical-decisions)
- [Testing](#testing)
- [How it was built](#how-it-was-built)

## What it does

### Portfolio

- **Account value:** the total, the money put in, and what was earned or lost, including closed positions, dividends, interest and fees.
- **Account chart:** the value over 1 day, 1 week, 1, 3 or 12 months, or since the start, with its time-weighted return.
- **Positions:** price, value, P/L in % or in euros, and a mini chart of the last week, month or 3 months. Filter by text, gainers or losers.
- **What's happening:** the holdings that move most today, gold and silver, the next results and the latest headlines.
- **Privacy mode:** one button blurs every amount in euros, for screenshots or showing the app to someone.

### Performance

![Performance page in demo mode](docs/performance-demo.png)

How the account did against the S&P 500, the Nasdaq 100, the MSCI World and the Euro Stoxx 50, all in euros with dividends reinvested.

- **Growth of 100 €:** time-weighted return against each index, so the timing of deposits does not count.
- **Same deposits:** the account against an index fed with exactly the same deposits and withdrawals, on the same days.
- **Risk and return:** TWR and XIRR, maximum drawdown, volatility, Sharpe and Sortino against the ECB deposit rate, and beta against the S&P 500.
- **Month by month:** a heatmap of every month's return, with the year's total.

### Taxes

![Taxes page in demo mode](docs/taxes-demo.png)

The Spanish tax on the investments of each year, laid out as Renta Web asks for it.

- **Sales:** gains and losses with FIFO and each day's ECB exchange rate, with the purchases each sale used.
- **Two-month rule:** a loss waits if the same stock was bought two months before or after the sale.
- **Dividends and interest:** withholding in each country and the double taxation deduction.
- **Carried losses:** the last four years, and the 25 % cross-compensation between gains and income.
- **If I sell today:** the gain and the extra tax of a sale, counting the year so far.
- **Modelo 720:** a warning when foreign holdings pass 50,000 € on 31 December.

### News

![News page in demo mode](docs/news-demo.png)

The last week of news about the US companies held and the market, grouped by day, with search, starred stories and runs of stories about the same company folded into one line.

### Expenses

![Expenses page in demo mode](docs/expenses-demo.png)

Card spending by month, category and merchant, with a heatmap of the days, monthly budgets, detected subscriptions, cashback and custom categories.

### Calendar

![Calendar page in demo mode](docs/calendar-demo.png)

Quarterly results of the companies held, dividends on their payment day and subscriptions on their due day, with the details of each event: revenue and EPS against estimates, or the dividend received.

### Sectors

![Sectors page in demo mode](docs/sectors-demo.png)

A map of the market in 11 sectors and 32 subsectors, each followed through an ETF, sized by its weight in the S&P 500 or by the money held in it, and coloured by its move today, over the last week or month, or the year to date.

## Architecture

```mermaid
flowchart LR
    Browser -->|HTTP| Controllers[Portfolio, Performance, Taxes, News, Expenses, Calendar and Sectors controllers]
    Controllers --> Services[Services: positions, account, ledger, performance, taxes, prices, news, expenses, calendar, sectors]
    Scheduler[Scheduled jobs] --> Services
    Services --> Clients{{"Broker, Finnhub, Alpha Vantage, Tiingo, ECB and OpenFIGI clients (interfaces)"}}
    Clients -->|default profile| Live[Live clients: real APIs]
    Clients -->|demo profile| Demo[Demo clients: invented data]
    Services --> Repos[Spring Data repositories]
    Repos --> DB[(PostgreSQL)]
```

The services depend on interfaces, and a Spring profile chooses the implementation. That is what makes the demo mode possible and lets the tests replace every client with a mock. Pages are rendered on the server with Thymeleaf; the charts and the sector map are drawn in plain JavaScript, without chart libraries.

**Tech stack:** Java 21, Spring Boot 3.3 (Web, Data JPA, Thymeleaf, Scheduling), PostgreSQL 16, Flyway (24 migrations), Docker Compose, JUnit 5, Mockito, MockMvc and GitHub Actions.

## Technical decisions

- **`BigDecimal` and `NUMERIC` for money.** `double` accumulates binary rounding errors when summing hundreds of movements.
- **Flyway instead of `ddl-auto: update`.** Schema changes are versioned SQL scripts that can also transform existing data; Hibernate only validates the schema at startup.
- **Incremental, all-or-nothing sync.** Movements arrive newest first, so the sync stops at the first known one. New ones are saved only after every page has been read, so an interrupted first load cannot leave a permanent gap.
- **Selective retries.** A `429 Too Many Requests` waits and retries the same page, up to 3 attempts. Other errors are not retried, because waiting would not fix them.
- **Requests paced to the free plans.** A daily budget counted in memory keeps the app under every provider's limit in normal use.
- **The account's past rebuilt from its movements.** Each day's value is the cash plus the shares held that day at that day's close, converted at that day's ECB rate.
- **Two returns, because they answer two questions.** The time-weighted return chains each day's growth without the money that came in, so it compares fairly with an index. The money-weighted return (XIRR, solved by bisection) shows what the euros actually earned.
- **Indices in euros with dividends.** Index fund closes are adjusted for dividends and converted at each day's ECB rate, since a European investor earns in euros.
- **Taxes as pure functions.** The FIFO engine and the tax calculator take the movements and a year and return the result, with no database or clock inside, so every rule of the Spanish law has its own test.
- **Isolated demo.** The demo profile has its own in-memory database and never creates HTTP clients for the real APIs, so it cannot touch real data.
- **Privacy by design.** No external service receives quantities, prices or amounts, company logos are stored by the server, and the app is only reachable over a private network (Tailscale), with API keys kept out of the repository.
- **A small design system.** One stylesheet holds the type scale, radii, colours and shared controls. Nothing clickable is under 24 px, and text keeps at least 4.5:1 contrast (WCAG AA).

## Testing

910 tests with JUnit 5, Mockito and MockMvc that need neither a database nor network access. GitHub Actions runs them and builds the Docker image on every push and pull request. They cover the sync algorithm (pagination, stopping at known movements, all-or-nothing, retries), the Spanish tax rules (FIFO, the two-month rule, carried losses, withholding, Modelo 720), the rebuilt daily value, TWR, XIRR and the risk figures, CSV import, the expense summary, the calendar, the sector map, the controllers and the consistency of the demo data.

## How it was built

A personal project started in October 2026, my first one in Java. I wrote the backend and the infrastructure with guidance; the frontend and the tests were built with AI assistance (Claude Code).

*Personal project for my own account. Not financial or tax advice.*
