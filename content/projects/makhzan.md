---
name: makhzan
summary: The hardware store Egypt does not have. One place to find what a project needs — wood, metal, electronics, springs, pipe — assembled from the shops that already sell it.
magnitude: 5
kind: service
firstLight: 2026-07-15
updated: 2026-12-10
url: https://makhzan.merope.dev
repo: https://github.com/ahmedsaed/makhzan
---

Egypt has no hardware store — not in the sense the phrase carries elsewhere, of
one building you drive to knowing that whatever the project needs, from timber
to terminal blocks, is somewhere inside it. What exists instead is specialists:
a shop for springs, a shop for pipe, a shop for connectors, each very good at one
aisle of a store that was never built. Finding a part means knowing which street
sells it, then a phone call to learn whether anyone on that street has it today.

makhzan is that store, assembled from the shops that already exist. It reads what
suppliers already publish, normalises it, and keeps it searchable in one place.
It is a directory rather than a marketplace — no cart, no payment, no delivery.
It tells you what exists and who has it, and then sends you to them.

## Where it is

makhzan is live, and its aisles reach well past electronics: tools, electrical,
piping, timber, welding, safety gear and more, each a department of its own.
It reads the shops' public catalogues on a schedule, on whichever platform
each shop runs, Shopify and WooCommerce among them, and keeps what it finds
current.

When several shops sell the same part, makhzan puts them on one page, matched
by part number and, where the listings disagree on what to call it, by local
models that compare the two and say whether they are the same thing. Each
product shows who has it, at what price, whether it is in stock, and how that
price has moved. Search understands part numbers, and an answer that has not
been checked recently is marked as such rather than passed off as current.

The aisles grow as more shops are added. The next ones depend on which shops
want to be found.

## Being a good guest

A crawler that costs a supplier anything is a crawler that has misunderstood the
job — being listed is meant to send them buyers.

- **Public pages only.** The catalogue endpoints a shop already serves to any
  visitor. No accounts, no logins, nothing behind authentication, and nothing
  about a supplier's customers.
- **`robots.txt` is honoured,** fetched per host and obeyed.
- **`Crawl-delay` is a floor, not a target.** A site asking for twenty seconds
  gets twenty, and the default pause is already longer than most crawlers use.
- **One request at a time per shop,** at least fifteen seconds apart, with a full
  pass over a catalogue spread across about a week rather than run in one burst.
- **The crawler says who it is** in every request, and leaves an address to write
  to. Suppliers can ask us to slow down, change something, or stop.

## Open source

makhzan is open source under Apache-2.0: the crawler, the matching, the API,
the site and the MCP server, all in [one
repository](https://github.com/ahmedsaed/makhzan). The list of shops it reads
and how each one is read stays private; everything that does the reading does
not.

## For AI assistants

An assistant can search makhzan as well as a person can. Its [MCP
server](https://makhzan.merope.dev/for-ai-assistants) lets Claude, ChatGPT or
any other client find a part, see which shops list it and whether it is in
stock, and get a shop's contact details. It is read-only and needs no account.
It is listed in both Claude's and ChatGPT's directories, so connecting it is a
search and a click.

## Links

- [makhzan.merope.dev](https://makhzan.merope.dev), the directory itself
- [Source on GitHub](https://github.com/ahmedsaed/makhzan)
- [makhzan for AI assistants](https://makhzan.merope.dev/for-ai-assistants),
  how to connect an assistant
- [makhzan in Claude's directory](https://claude.ai/plugins/id/plugin_01CioEN7zXYEMXzWPz4xAd68?via=directory)
- [makhzan in ChatGPT's directory](https://chatgpt.com/plugins/plugin_asdk_app_6b181dc163048191a1a5fb675cca8587)
- [makhzan on mcptry](https://mcptry.com/servers/dev.merope.makhzan/makhzan),
  with its live status
- [The official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=dev.merope.makhzan),
  as `dev.merope.makhzan/makhzan`
- [How we crawl](https://makhzan.merope.dev/how-we-crawl) and
  [How we use AI](https://makhzan.merope.dev/how-we-use-ai)
