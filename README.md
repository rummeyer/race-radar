# Race Radar

[![Version](https://img.shields.io/badge/version-1.4.0-blue.svg)](CHANGELOG.md)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Go](https://img.shields.io/badge/go-1.25+-00ADD8.svg)](https://go.dev)

**Never miss a start line.** Your race sold out? Tickets come back — people get injured, swap
days, change plans — and they're gone again within minutes. Race Radar watches the ticket shops
for you and sends a notification the moment the ticket you want can be bought.

<p align="center">
  <img src="docs/dashboard.png" alt="Race Radar's dashboard: Miami Beach watched with its Open Men tickets sold out, New York set up by hand and not on sale yet, a live log of the checks, and a search waiting for a Berlin race" width="820">
</p>

One small Go program with a dashboard in the browser, made to run around the clock on a
Raspberry Pi or any Linux box:

| | |
|---|---|
| 🎯 **Any race, any ticket** | Pick the race from HYROX's *Find my race*, make the same choices as in its shop — Singles › Open › Men — and tick the tickets you want: Friday, Saturday, or any of them. |
| 🔔 **Told at once** | Pushover (all your devices, or just one) and email. Once per ticket coming back, not every few minutes while it lasts. |
| 🌍 **Every region's shop** | USA, DACH, UK, France, Spain, Benelux, Nordics, Asia, Australia… — the shop's current design and its classic checkout alike. |
| 🕒 **Before the shop opens** | Set a race up by hand — Singles, Open, Men, Friday — and be told when its shop opens; from then on it is watched like any other. |
| 🗓️ **Races not announced yet** | Wait for `Berlin`: you're told when a race whose name contains it shows up, and again when its tickets go on sale. |
| 📡 **A dashboard** | What is watched, what is sold out or available, what is being checked right now, when the next round is, and a live log. |
| 🔕 **Only news** | Alerts are for tickets and races. A failed check shows on the dashboard and in its log, and sends nothing. |

## How it works

```
   Find my race ──────────────►  races to pick from, and new ones for your searches
   hyrox.com/find-my-race          (plain page, read every half hour)

   Ticket shop  ──── Chromium ──►  Buy Tickets › Singles › Open › Men
   (vivenu, per region)   headless   every ticket listed: available or not, and its price
                                         │
                                         ▼
                                   race-radar ── a ticket you want came back? ──► Pushover
                                   :8590 dashboard                                 Email
```

The ticket shops build their pages in the browser, so the radar opens them the way you would: in
headless Chromium, clicking *Buy Tickets* and then your choices, and reading which tickets say
*Unavailable* or *Sold out*. One shop at a time, every 5 minutes by default — about 7 to 10
seconds per race on a Raspberry Pi 5. It never logs in, never adds anything to a cart and never
buys.

Every region has its own shop — `usa.hyrox.com`, `da.hyrox.com`, `gb.hyrox.com`,
`singapore.hyrox.com` and so on — all run by vivenu, in one of two designs: the current one, and
the classic checkout that opens over the race's page (the DACH and Spanish shops, among others).
The radar reads both, and finds a race's shop from its page on hyrox.com, passing over the
hotel, volunteer and local Youngstars links there.

## Install

You need Go 1.25 or newer to build it, and Chromium (or Chrome) where it runs.

```sh
sudo apt install chromium            # Raspberry Pi OS, Debian, Ubuntu
go install github.com/rummeyer/race-radar@latest
race-radar                          # dashboard on http://<this machine>:8590
```

Or from a clone: `go build && ./race-radar`.

### Run it as a service

[`race-radar.service`](race-radar.service) keeps it running and starts it at boot. Set `User=`
to yours and `ExecStart=` to where the binary is, then:

```sh
sudo cp race-radar.service /etc/systemd/system/
sudo systemctl enable --now race-radar
journalctl -u race-radar -f         # what it is doing
```

### Options

| Flag | Default | |
|---|---|---|
| `-listen` | `:8590` | Address of the dashboard |
| `-data` | `~/.race-radar` | Where the races, searches and settings are kept (`radar.json`, readable only by you) |
| `-chromium` | found on the `PATH` | Chromium or Chrome to use |
| `-version` | | Print the version |

## Using it

1. **Settings** — switch on Pushover and/or email and send yourself a test.
   - *Pushover*: the app token from [pushover.net → Your Applications](https://pushover.net/apps/build)
     and your user key. *Send to* lists your devices, to alert just one phone.
   - *Email*: any SMTP server — port 587 with STARTTLS, or 465 with TLS. Several addresses
     with commas.
2. **Add race** — choose the race, then *Singles*, *Open*, *Men* and so on as the shop asks.
   Each step opens the shop afresh, so give it a few seconds. Tick the tickets you want and
   *Start watching*. None ticked means any of them.
   - **Shop not open yet?** Races without tickets show under *Races without tickets yet*.
     Choose one and set it up by hand: category, class, gender, and the days you'd race —
     the plain tickets of those, not charity or adaptive ones. It shows *Not on sale yet*
     until the shop opens; then you're told, and its tickets are watched from the next check.
3. **Dashboard** — your races with their tickets. A race's name opens its page on hyrox.com,
   *Open shop* its ticket shop, sold out or not. *Check now* looks at once, *Pause* stops
   watching for a while.
4. **Waiting for a race** — enter part of its name: `Berlin`, `Hamburg`, `Miami`, any case.
   Races there already when you add it are not news; a new one is, and so is its tickets going
   on sale.

<p align="center"><img src="docs/phone.png" alt="The dashboard on a phone" width="300"></p>

### The alert

> **Tickets available: Sweatpals HYROX Miami Beach**
> HYROX MEN | Friday $218.33
> Be quick.
> *Open ticket shop*

Pushover alerts are sent with high priority, so they come through quiet hours. Tap the link,
pick the ticket, pay — returned tickets go fast. The link opens the shop's tickets page, one click
shorter than the event's.

Before it alerts, the radar looks a second time, 3 seconds later: only a ticket available both
times counts. It keeps what the ticket's card said and a screenshot of the shop — the dashboard
shows them under *Seen available* on the race, the last five times, so that you can see what was
there even when it was gone by the time you looked.

## Good to know

- **Keep the dashboard to your network.** It has no login, and it is where the Pushover keys
  and the email password are set (it never shows them again once saved). Don't forward its port
  to the internet.
- **Not too often.** Every 5 minutes is plenty and fair to the shops; 2 minutes is the least.
- **Shops change.** The radar reads the shops' current pages. If HYROX's shop is rebuilt, checks
  keep failing, which only the dashboard shows — then it needs an update here.
- **It reads, it doesn't reserve.** You still have to be quick yourself.

## Development

```sh
go test ./...
go run . -data /tmp/radar -listen :8591
```

`shop.go` drives the shop, `events.go` reads Find my race, `radar.go` decides what is news,
`notify.go` and `pushover.go` send it, `server.go` and `web/` are the dashboard.

## Not affiliated

Race Radar is an independent hobby project. It is not affiliated with, endorsed by or connected
to HYROX or vivenu. HYROX is a trademark of its owner. The radar only reads public pages, as a
visitor's browser would.

## License

[MIT](LICENSE) © 2026 Oliver Rummeyer
