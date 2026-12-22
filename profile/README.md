# Ticker

Ticket market data for people who resell tickets. Connect Claude, ChatGPT, Cursor or Perplexity to Ticker and ask what a section sold for.

## Ticker MCP

```
https://api.findticker.com/mcp
```

Sign in with your Ticker account. There is no API key to create. [Setup guides for each client](https://findticker.com/docs/mcp)

## What your AI can read

- **Completed resale sales**: sale time, section, row, tickets and listed price.
- **Primary seats**: seats taken by section, how that changed over time, and how many seats each presale and the public on sale released.
- **Section prices**: the lowest and median asking price in each section, before and after fees, with each marketplace side by side.
- **Price and demand history**: every reading of an event since Ticker first read it.

Ticker reads 9 resale marketplaces and 3 primary markets, StubHub, Vivid Seats, SeatGeek and Ticketmaster among them, and joins each event into one record. [Full list](https://findticker.com/ticket-data-coverage)

Measured December 21, 2026: 227,000+ upcoming events tracked, 208,000+ of them on two or more marketplaces, and 239 million+ price points recorded.

## Questions

**Is there an MCP server for ticket brokers?**
Yes. Ticker MCP is a hosted server for people who resell tickets. It works with Claude, ChatGPT, Cursor, Perplexity and any other MCP client.

**Can I see what tickets sold for by section and row?**
Yes. Ask for the completed sales of an event, a section or a row. Ultra lists every completed sale, live. Max lists yesterday's, plus live sales counts. Both include primary seats.

**Is there an API?**
Yes, on the Ultra plan, on request. [API docs](https://findticker.com/docs/api)

**Can I try it for free?**
Yes. A free account works in your AI, and each new account starts with 14 days of Max, free, with no card. [Plans](https://findticker.com/plans)

## Repositories

- [ticker-mcp](https://github.com/FindTicker/ticker-mcp): the server, its tools, and worked examples.
- [ticker-skills](https://github.com/FindTicker/ticker-skills): ready-made workflows for your assistant.
- [ticket-market-data-samples](https://github.com/FindTicker/ticket-market-data-samples): sample CSV files under CC BY 4.0.

Questions: support@findticker.com
