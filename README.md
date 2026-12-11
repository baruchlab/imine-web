<div align="center">
  <img src="img/imine_logo_small.png" alt="iMine" width="240">
  <br><br>
  <a href="https://baruchlab.github.io/imine-web/"><img src="https://img.shields.io/badge/%E2%96%B6%20PLAY%20IN%20BROWSER-e00?style=for-the-badge" alt="Play iMine"></a>
  <img src="https://img.shields.io/badge/license-Peer--Production%20License-black?style=for-the-badge" alt="License: Peer-Production License">
  <img src="https://img.shields.io/badge/no%20build%20%C2%B7%20no%20server%20%C2%B7%20600%20KB-black?style=for-the-badge" alt="no build, no server, 600 KB">
</div>

<br>

![It is not possible to win at iMine](docs/banner.png)

Play a coltan miner in this restoration of the 2010 art-game about **conflict
minerals** — running entirely in your browser. No install, no server, no
accounts. The minerals you dig go into the phone you are holding; what you are
paid for them is the game.

## How to play

- **New Miner** — type a name (returning to a saved name resumes that miner; death is permanent and the name is gone forever)
- **Tap the miner** (or shake your phone) to dig tantalum
- **Settings** — set your wage. The wage slider is a trap: more pay means a higher simulated iPhone price, and the original 2010 formula turns that into risk of death
- **Shovel** ($5) — dig 5g per swing, with the Johannesburg-presentation artwork
- **prices** — tin / tantalum / tungsten references, live gold, and your **exploitation rate**: the share of your mined value that was taken from you

**Survival is a rhythm, not a speed.** A steady pace — about one dig every two
seconds, wage at $1 — holds the simulated iPhone near its real-world $400 price
and your risk near the minimum (1.25% per sync). Hammering fast, or labouring
slow, both kill you. Compliance is the only winning move; that is the point.

## About the economy

Every 8 digs, the game computes a simulated iPhone price from the labour of the
whole miner pool (including 48 drifting "ghost miners" standing in for the
original server's global database) and rolls your fate against the original
bathtub-curve table — cheapest *and* most expensive worlds both mean more dead
miners. The formulas are a faithful port of the recovered 2010 PHP
(`cod_cot`, `iphone_price`, `fate`), with the shipped server bugs fixed and
documented.

- **Survival mode (v2)** - piece-rate pay at a volatile, exploitative daily price; food bill every 5-minute game-day; miss it and malnourishment eats your strength until you can't dig - then you die


## Theory

The game's economy is the argument. See Baruch Gottlieb's essay
[The Materiality of Digital Utopias](docs/materiality-of-digital-utopias.md)
(ISEA 2011, Istanbul): *"ethical values are inscribed in our hardware."*


See also: [The Economics of iMine](docs/the-economics-of-imine.md) — the game's economy, its omissions, and the hardware of its own restoration (2026).


## What's new in v2.0.0

**The networked world.** Every miner can join the global ledger: names are forever (first come, first served - the 2010 rule), grams dug and status sync on every dig, death is permanent and world-visible. The landing screen's **the world** shows the live cumulative tally, the top miners, and a world map of everyone who opted in (approximate location only; participation is consent-based). Data lives in a Supabase project; the game still runs fully offline without it.

## Credits

iMine is made by **Baruch Gottlieb**, **Horacio González Diéguez** & **Cocomoya**.
Supported by LABoral, Transnational Temps, vhplab, guifinet, Birdmovil;
math help: Axel Hunstock, Juan José Pezzutti.

2026 restoration from the original PhoneGap APK and recovered server source
(i-mine.org, SPIP). Shovel miner artwork from the Johannesburg presentation
version.

## License

[Peer-Production License](LICENSE) — non-commercial, copyleft, attributed. Since 2012.
