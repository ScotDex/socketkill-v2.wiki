# Socket.Kill — V2

Real-time EVE Online killmail feed. Kills stream to the browser the moment
they're processed: no refresh, no polling.

**Live site:** [socketkill.com](https://socketkill.com)
**Walkthrough video:** [YouTube](https://youtu.be/zbiEjZFed30)

This repo is the **frontend only**. It connects to a private backend over
WebSocket for the live kill stream, and to a REST API for kill detail and
archive lookups. The backend is not public (see [Open source](#open-source)).

---

## Contents

- [What it is](#what-it-is)
- [How it compares to zKill and EVE-Kill](#how-it-compares-to-zkill-and-eve-kill)
- [Using the site](#using-the-site)
- [How it works](#how-it-works)
- [Data sources](#data-sources)
- [Stack](#stack)
- [Design](#design)
- [Open source](#open-source)
- [Partner slot and advertising](#partner-slot-and-advertising)
- [The developer](#the-developer)
- [Support the project](#support-the-project)
- [Credits and legal](#credits-and-legal)

---

## What it is

Socket.Kill is optimised to deliver killmails as fast as the internet allows,
streamlining every step of the rendering process. The original question was
simple: how fast can a kill travel from the endpoint to the front page?

## How it compares to zKill and EVE-Kill

zKillboard and EVE-Kill keep the historical record: stats, history and deep
detail. Socket.Kill is a live feed focused on low latency. They're
complementary tools, not competitors. Use both.

## Using the site

### Live filter

Type a corporation, alliance, system or region name and the feed filters to
matching kills. Filters chain together, so you can build your own view
(for example, one region plus a minimum ISK value plus a security band).
A filtered view can be shared as a link.

### Search killmails

The search engine uses the data the site already holds. Chain a query
together and look at kills since 00:01 UTC.

### Tutorial

A full run-through of how the site works is on
[YouTube](https://youtu.be/zbiEjZFed30).

## How it works

The frontend opens a Socket.IO connection to a whitelisted WebSocket endpoint
and listens for kill events. Each kill is normalised and run through the
client-side filters before it's added to the feed.

Data passes through several caching layers on the way: image caching
alongside the backend, and edge rules at Cloudflare that cache killmails and
related data. Those layers keep the feed fast and leave room to transform the
data for presentation.

## Data sources

- **Killmails:** zKillboard's [R2Z2 feed](https://github.com/zKillboard/zKillboard/wiki/API-(R2Z2))
  from Squizz, which powers several EVE killmail tools. Socket.Kill renders it differently.
- **Ship fittings:** rendered with [EVEShip.fit](https://eveship.fit).
- **Names, logos and portraits:** EVE's ESI API and image server.

## Stack

- **Astro**: static shell and routing
- **Svelte 5** (runes): reactive components, feed and filter logic
- **Tailwind 4**: styling
- **Socket.IO client**: live kill stream
- **Cloudflare Workers**: hosting and edge

## Design

Many interfaces opt for utility and reusability. Socket.Kill does things
slightly differently, fusing the *Alien* franchise with the dark industrial
feel of EVE Online. It's not perfect, but it's cool.

## Open source

The frontend is open: you're looking at it. The backend stays closed for now,
because some corporations are sensitive about their data.

## Partner slot and advertising

The site carries a partner slot instead of ad networks.

- **Why referral links?** They pay for the servers. Every link in the partner
  slot is either the developer's own referral or a slot rented by another
  pilot, and each one is labelled.
- **Renting the slot:** it takes a 300 × 250 image and a link, and rotates with
  the other partners. Pay in ISK. In-game mail Dexomus Viliana, or ask on
  [Discord](https://discord.gg/dpgmEm9REc).
- **What can be advertised:** corporations, alliances, EVE tools and community
  projects. No RMT, no scams, nothing that breaks the EVE EULA. Any slot can
  be refused or pulled.

## The developer

In-game: **Dexomus Viliana**. On Twitch: **scottish_dex**.

**Why another killboard?** Purely by chance. While building an application for
a different corporation, a pile of lossmails was being discarded, and the
question became what was possible with them. One thing led to another and the
project ended up in the EVE Creator Awards.

**Other projects:** the [EVE Local chat overlay](https://socketkill.com/local/),
which makes your Twitch chat look like EVE Online Local. It started as
AI-generated code that was redeveloped, and turned out to be much sought after.

### Follow

- [Mastodon](https://mastodon.social/@socketkilldotcom)
- [Bluesky](https://bsky.app/profile/socketkill.bsky.social)
- [X](https://x.com/Dexomus_Viliana)
- [Discord](https://discord.gg/dpgmEm9REc)

## Support the project

The server is designed to run on a tiny VM, so running costs are minimal.
Using a referral link in the partner slot helps, or send some ISK to
Dexomus Viliana to cover the Loki losses.

## Credits and legal

Background art by [Rixx Javix](https://www.flickr.com/photos/rixxjavix/albums/72157651335101023)
and [El Geo](https://www.lloydgeorge.art/).
Kill data via [zKillboard](https://github.com/zKillboard/zKillboard/wiki/API-(R2Z2)).

EVE Online and the EVE logo are registered trademarks of Fenris Creations. All
rights are reserved worldwide. All other trademarks are the property of their
respective owners. FC has granted permission to socketkill.com to use EVE
Online and all associated logos and designs for promotional and informational
purposes on its website but does not endorse, and is not in any way affiliated
with, socketkill.com. FC is in no way responsible for the content on or
functioning of this website, nor can it be liable for any damage arising from
the use of this website.

