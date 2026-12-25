<div align="center">

# Wooding Studio Clock

**A hand-made connected clock that always shows the right time — over Wi-Fi, over cellular, or on its own — and displays live information from the Wooding platform.**

</div>

---

## Contents

- [What it is](#what-it-is)
- [Made to order](#made-to-order)
- [Features](#features)
- [Models](#models)
- [Setting it up](#setting-it-up)
- [Reading the display](#reading-the-display)
- [Updating](#updating)
- [Troubleshooting](#troubleshooting)

---

## What it is

The Wooding Studio Clock is a made-to-order clock built around a bright LED display. Its one
essential job is to **always show the correct time** — and it does that three ways, falling
back automatically if one isn't available:

1. **Wi-Fi** — syncs from the internet (most accurate)
2. **Cellular** — a built-in mobile module keeps time even with no Wi-Fi at all
3. **Battery clock** — holds the time through power cuts and outages

But it's **more than a clock.** It connects to the Wooding platform and shows live
information on its face — today, your local **air quality**; more feeds arrive over time as
free updates. Everything is set up from your phone through a small built-in web page — no app
to install.

---

## Made to order

Every Wooding Clock is commissioned and hand-finished — never pulled off a shelf. You tell us
about your space and we build it to match.

- **Frame & finish** — hand-finished pine and premium wood finishes
- **Engraving** — laser-engraved text (a studio name, a quote) or your logo on the frame
- **Decorative details** — custom accents, bases, and stands
- **Installation** — freestanding, wall mount, ceiling mount, or concealed wiring
- **Display size** — panels sized to your viewing distance (desk, room, or large space)

> Getting one is a conversation, not a checkout: **get in touch → we design it together →
> we build and test it → it arrives ready to connect to Wi-Fi.**

---

## Features

Every Wooding Clock — whichever model — includes:

| Feature | What it does |
|---------|--------------|
| **Time you can trust** | Internet sync, cellular backup, and a battery-backed clock — three layers, so it's effectively never wrong. |
| **Works without Wi-Fi** | The built-in cellular module keeps the time set even where there's no Wi-Fi. |
| **Live air quality** | Shows the air-quality reading for a station you choose, colour-coded by how clean the air is. |
| **Connected platform** | Pulls its information from the Wooding platform — new kinds of information can arrive over time. |
| **Set up from your phone** | A built-in web page for setup and status. No app needed. |
| **Custom colours & brightness** | Recolour the display and set brightness from that web page. |
| **Gets better over time** | New features arrive as updates you choose to install — the clock improves without touching a wire. |

---

## Models

One product family, several bodies. They share the same brains, connectivity, and platform —
they differ in the display.

| Model | Display | On the face | Availability |
|-------|---------|-------------|--------------|
| **Wooding Clock** | Full-colour RGB LED | Time, date, **and** air quality | Available |
| **Wooding Clock Mini** | Compact single-colour LED | Time (air quality on the web page) | Available |
| **Wooding Clock Max** | Full-colour RGB LED + sound | Time, date, and air quality | In development |
| **Wooding Clock Legacy** | — | — | Retired |

- **Wooding Clock** — the flagship. A full-colour face showing time, date, and coloured air
  quality.
- **Wooding Clock Mini** — the same capabilities in a smaller single-colour display that
  shows the time; air quality is available on the web page. Comes in two sizes.
- **Wooding Clock Max** — a larger platform that adds sound and room to grow. In development.
- **Wooding Clock Legacy** — an earlier generation, retired and no longer sold.

---

## Setting it up

You'll do this once, from your phone. It takes about two minutes. *(Screens below are from
the flagship Wooding Clock; the Mini's web page is nearly identical.)*

### 1. Power it on

Plug the clock in. It shows a brief startup screen, then the time. On first power-on it hasn't
been told your Wi-Fi yet, so it opens its own temporary setup network.

### 2. Join the clock's setup network

On your phone's Wi-Fi settings, connect to:

| Network | Password |
|---------|----------|
| **`WoodingClock`** (or **`WoodingClockMini`**) | Ask Wooding Studio |

> [!IMPORTANT]
> The setup network **closes 5 minutes after power-on** so it doesn't interfere with nearby
> Wi-Fi. If it's gone, just unplug and replug the clock — it reopens for another 5 minutes.

### 3. Open the dashboard

On a brand-new clock, the setup page **usually pops up on its own** the moment you join the
network — the same "Sign in to network" prompt you get on hotel or café Wi-Fi. If it does,
you can skip straight to the next step.

If it doesn't appear, open a browser to **`http://192.168.4.1`** with your phone still on the
clock's network. You'll see the status dashboard — the time, connection status, and the setup menu.

> [!NOTE]
> The automatic pop-up only appears while the clock has **never** been connected to Wi-Fi. If
> you've set this clock up before (or dismissed the pop-up once), your phone remembers the
> network and won't show it again — that's your phone's behaviour, not a fault. Either open
> **`http://192.168.4.1`** manually, or tell your phone to **forget** the `WoodingClock` network
> and rejoin it to get the pop-up back.

<div align="center"><img src="docs/img/ui-status.png" alt="Status dashboard" width="300"></div>

### 4. Connect it to your Wi-Fi

Tap **WiFi Setup**, choose your network, enter the password, and tap **Save & Connect**.

> [!IMPORTANT]
> The clock joins **2.4 GHz Wi-Fi only — not 5 GHz.** It can't even see 5 GHz networks, so they
> won't appear in the list. On a dual-band router, connect it to the 2.4 GHz network (often
> labelled `…-2.4G` in your router's settings).

<div align="center"><img src="docs/img/ui-wifi.png" alt="Wi-Fi setup" width="300"></div>

Once it joins your network you no longer need the setup network. From then on you can reach
the dashboard from any device on the same Wi-Fi at **`http://woodingclock-XXXXXX.local`**
(the exact address is shown on the clock at start-up).

### 5. Choose your air-quality station

Tap **PM2.5 Setup**. The clock lists nearby stations with their live readings — tap the one
you want.

<div align="center"><img src="docs/img/ui-pm.png" alt="Air-quality station picker" width="300"></div>

> The clock ships already set to the local time zone, so there's no time-zone step.

### 6. (Optional) Brightness & colours

- **General** — set brightness, and find **Reboot** / **Factory Reset**.

  <div align="center"><img src="docs/img/ui-general.png" alt="General settings" width="300"></div>

- **Display** — recolour every part of the face with a live preview, and show or hide the
  date and air-quality rows.

  <div align="center"><img src="docs/img/ui-display.png" alt="Display colours" width="300"></div>

That's it — your clock is set up.

---

## Reading the display

A little more detail on what the clock shows. *(Applies to the full-colour models — Wooding
Clock and Max. The Mini shows the time only.)*

### The face

It rotates every ~10 seconds between **time + date** and **air quality** (the air-quality
number is coloured by severity). A small **`*` in the top-right corner** blinks with the
seconds; its colour tells you how fresh the time is.

### Start-up dots

At power-on the clock shows a brief `LOADING` screen with **five dots**. Each lights up as a
start-up check finishes, and its colour is the result — left to right:

| # | Dot | 🟢 Green | 🟡 Yellow | 🔴 Red |
|---|-----|---------|----------|--------|
| 1 | **Battery clock** | Battery OK, saved time valid | Chip not found | Battery may be flat — saved time suspect |
| 2 | **Wi-Fi** | Connected to your network | Not set up yet | Password saved, but couldn't connect |
| 3 | **Cellular** | Mobile module responding | — | Module not responding |
| 4 | **Time freshness** | Just synced (internet/cellular) | On the battery clock, still accurate | On battery clock **and** time suspect |
| 5 | **Air quality** | Reading fetched | No internet to fetch it | Couldn't fetch it |

### Colour signals

The blinking **`*`** (same as dot 4):

| Colour | Meaning |
|--------|---------|
| 🟢 Green | Time just synced from the internet or cellular |
| 🟡 Yellow | Running on the battery clock — still accurate, just not freshly synced |
| 🔴 Red | On the battery clock **and** the battery may be flat — treat the time with suspicion |

The **air-quality number**, by severity:

| Colour | Reading | Meaning |
|--------|---------|---------|
| 🟢 Green | 0–50 | Good |
| 🟡 Yellow | 51–100 | Moderate |
| 🟠 Orange | 101–150 | Unhealthy for sensitive groups |
| 🔴 Red | 151–200 | Unhealthy |
| 🟣 Magenta | 201–300 | Very unhealthy |
| 🟤 Deep red | 301+ | Hazardous |

If the clock shows **`PM:---`**, it doesn't have a reading yet — check the internet
connection and that a station is selected.

---

## Updating

New features arrive as updates you choose to install — **never automatically.**

1. Open the dashboard → **Firmware**.
2. Tap **Check for updates**.
3. If one's available, tap **Install** — the clock updates and restarts on its own.

> [!IMPORTANT]
> Online updates are paused while we prepare a new release. Until then, **Check for updates**
> shows an error. Your clock keeps working as normal.

<div align="center"><img src="docs/img/ui-firmware.png" alt="Firmware update page" width="300"></div>

> [!NOTE]
> If an update ever misbehaves, the clock automatically returns to the previous version on the
> next restart.

**Which version am I on?** Your clock shows its firmware version on the **Firmware** page (and on
the status dashboard).
---

## Troubleshooting

| Symptom | Why it happens | What to do |
|---------|----------------|-----------|
| **Can't find the `WoodingClock` network to change settings** | The setup network closes 5 minutes after power-on, by design. | Unplug and replug the clock — it reopens for another 5 minutes. |
| **The setup page doesn't pop up automatically** | Your phone only auto-shows it the first time it sees the network; once you've joined (or dismissed it) before, your phone suppresses it. This is your phone's behaviour, not the clock's. | Open **`http://192.168.4.1`** in a browser, or **forget** the `WoodingClock` network on your phone and rejoin to bring the pop-up back. |
| **Saved the Wi-Fi password but it won't connect (or your network isn't in the list)** | The clock only joins **2.4 GHz** Wi-Fi — it can't see or use 5 GHz networks. | Connect it to the 2.4 GHz network (often labelled `…-2.4G` in your router settings), and double-check the password. |
| **The time looks wrong / the `*` is red right after power-on** | It hasn't reached the network yet; cellular takes a few minutes to register. | Wait a few minutes — it keeps retrying and corrects itself. |
| **Cellular shows "connected" but the time is still off** | Joining the mobile network isn't the same as syncing the time — the two can lag apart briefly. | Give it a few minutes; the clock re-checks the time every minute until it's right. |
| **Air quality shows nothing / `PM:---`** | No internet connection, or no station chosen yet. | Connect Wi-Fi (or wait for cellular), then pick a station under **PM2.5 Setup**. |
