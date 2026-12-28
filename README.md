<h1 align="center">🎶 Home Audio Stack</h1>

<p align="center">
  <b>Hi-Fi sound in every room — built from gear you already own.</b><br>
  One music app. Any speaker. Perfect sync. No subscription, no lock-in.
</p>

<p align="center">
  <a href="#-the-problem">The problem</a> ·
  <a href="#-what-you-get">What you get</a> ·
  <a href="#-the-parts">The parts</a> ·
  <a href="#-how-it-fits-together">How it fits</a> ·
  <a href="#-getting-started">Get started</a>
</p>

<p align="center">
  <img src="docs/music-assistant.png" width="94%" alt="Music Assistant with every room as a player: a USB DAC, a Bluetooth speaker, a second DAC, the TV and the LED strips">
  <br><sub>One app, every room — a USB DAC, a Bluetooth speaker, a second DAC, the TV, and the LED strips.<br>All of them built from the projects below.</sub>
</p>

---

## 🤔 The problem

You want good sound in the whole house. The usual answer is to buy a set of
matching wireless speakers — and it works, but it is expensive, it locks you into
one brand, and the box you already have sitting on the shelf is not invited.

Meanwhile you probably already own:

- a **USB DAC** or an amplifier that sounds great
- a **Bluetooth speaker** or two, and some headphones
- an old **laptop, mini-PC or Raspberry Pi** doing nothing
- maybe some **LED strips**

And you already have the music: your own collection, plus Spotify, Plex, YouTube
Music or internet radio.

What is missing is the part in the middle — something that takes all of it and
makes it behave like one system, **in sync**, at **full quality**, controlled from
**one place**.

That is what this is.

## ✨ What you get

|  | |
| :-- | :-- |
| 🎛️ **One app for everything** | [Music Assistant](https://www.music-assistant.io/) is the brain: your own library plus Spotify, Plex, radio and more, all in one interface, inside Home Assistant. |
| 🏠 **Every room in sync** | Press play once and the kitchen, living room and bathroom stay together — no echo walking between rooms. |
| 🖱️ **Set it up in a browser** | Every player — wired DAC, synced room or Bluetooth speaker — is created, started and edited on a web page. No compose edit, no SSH, no restart to add a room. |
| 🎧 **Real Hi-Fi, not "good enough"** | Audio reaches your DAC untouched, at the track's own quality. A 96 kHz/24-bit file plays as 96 kHz/24-bit. |
| 🔊 **Use the speakers you own** | Bluetooth speakers and headphones join as rooms, pair from a web page, several at once. |
| 💡 **Lights that dance** | LED strips react to whatever is playing. |
| 🗣️ **Just ask** | "Play something relaxing in the kitchen" — an LLM agent can drive it. |
| 💸 **Cheap and yours** | Old hardware, free software, runs on your network. Nothing leaves the house, nothing expires. |

## 🧩 The parts

Each piece is its own project. Take only the ones you need — they work alone, and
they work better together.

### 🔈 Multiroom — [pipewire-snapclient](https://github.com/shuricksumy/pipewire-snapclient)

**What it is:** turns any Linux box with a sound output into a synchronised
speaker for the whole system — with a web panel that creates and supervises the
players for you.

**Why you want it:** this is what makes multiroom *multiroom*. Every player gets
the same audio on the same clock, so five rooms sound like one. Walk from the
kitchen to the hall and the song follows you without a stutter or an echo.
Adding a room is a button, not a compose edit: pick the output, name it, press
start. Each row then shows what is playing, with volume and transport, and
restarts itself if the output disappears.

<p align="center">
  <img src="docs/snapclient-panel.png" width="88%" alt="The Snapcast panel: four players with their outputs, what is playing, volume sliders, transport controls, state and uptime">
  <br><sub>Four rooms from one container — a USB DAC, two Bluetooth speakers and a direct
  ALSA card. The stopped one is a speaker that is currently switched off.</sub>
</p>

### 🎯 Bit-perfect playback — [pipewire-squeezelite](https://github.com/shuricksumy/pipewire-squeezelite)

**What it is:** a player that hands audio to your DAC exactly as it was recorded,
with a web panel of its own. Music Assistant drives it directly through its
Squeezelite provider, so it shows up as just another room.

**Why you want it:** cheap setups quietly convert everything to one format —
usually 48 kHz — which is why an expensive DAC can sound ordinary. This does not.
A 44.1 kHz CD rip plays at 44.1 kHz, a 96 kHz/24-bit album plays at 96 kHz/24-bit,
and the DAC switches by itself, track to track, up to 384 kHz and DSD. No
resampling, no volume being mangled in software. You hear the file.

<img align="left" width="30%" src="docs/bitperfect-192.png" alt="Music Assistant showing input Tidal FLAC 192 kHz / 24 bits and output 192 kHz / 24 bits to the DX5">

<b>Proof, not marketing</b> — the kernel's own report of the same moment:

```console
$ cat /proc/asound/card1/stream0
Topping DX5, high speed : USB Audio

Playback:
  Status: Running
    Momentary freq = 191998 Hz
  Interface 1
    Format: S32_LE
    Bits: 32
    Rates: 44100, 48000, 88200,
      96000, 176400, 192000,
      352800, 384000,
      705600, 768000
```

<br clear="left"/>


`Momentary freq` is the DAC's own clock, measured over the USB feedback endpoint —
the host is following the DAC, not resampling to meet it. Captured on an **Orange
Pi Zero 2W**, so none of this needs a powerful machine.

<p align="center">
  <img src="docs/squeezelite-panel.png" width="88%" alt="The Squeezelite panel in dark mode: three players with their outputs, server, state, uptime and per-player actions">
  <br><sub>Three DACs, two driven by Music Assistant and one addressed straight through ALSA.
  Behind <b>Edit</b>: sample format, buffers, DSD and the mixer control — a form instead of a
  wall of command-line flags.</sub>
</p>

### 🔊 Bluetooth speakers — [bluetooth-web-snapclient](https://github.com/shuricksumy/bluetooth-web-snapclient)

**What it is:** a web page to pair Bluetooth speakers and turn them into players.

**Why you want it:** your JBL, your headphones, that portable speaker in the
bathroom — they all become rooms in the same system. Pair them from a browser
instead of the command line, use several at the same time, and take one to the
garden without reconfiguring anything. When a speaker comes back on, its player
reconnects by itself.

<p align="center">
  <img src="https://raw.githubusercontent.com/shuricksumy/bluetooth-web-snapclient/main/docs/players-light.png" width="88%" alt="The Bluetooth panel: paired speakers, what is playing, volume and transport controls">
  <br><sub>Pair a speaker, and it becomes a room — with what is playing, volume and controls.</sub>
</p>

### 💡 Light show — [ledfx-snapcast-docker](https://github.com/shuricksumy/ledfx-snapcast-docker)

**What it is:** the same audio, turned into real-time effects on WLED strips.

**Why you want it:** the room becomes the party. The lights follow the beat of
whatever is playing anywhere in the house — no microphone, no sound card, no
wiring tricks on the host.

<p align="center">
  <img src="docs/ledfx.png" width="88%" alt="LedFx driving five WLED devices with live effect previews">
  <br><sub>Five strips, each with its own effect, all following the same music.</sub>
</p>

**In Home Assistant:** use the
[official LedFx integration](https://github.com/LedFx/home-assistant-integration)
by the LedFx team. Every strip becomes a light, with its effects and presets, so
your dashboards and automations can use it. It needs LedFx 3, which this image
has, and Home Assistant 2026.11 or newer. LedFx 3 is a release candidate until
3.0.0 is out; the image's page says
[how to move from LedFx 2](https://github.com/shuricksumy/ledfx-snapcast-docker#-moving-from-ledfx-2-to-3).

### 🖥️ The lights on your dashboard — [wled-gateway-addon](https://github.com/shuricksumy/wled-gateway-addon)

**What it is:** a Home Assistant add-on that shows what your WLED strips are
doing, live, on every dashboard at once.

**Why you want it:** WLED only allows a couple of live-preview connections
before it starts refusing them, so a second phone opening the dashboard kills
the first one's preview. This holds **one** connection per device and fans it out
to as many viewers as you like — with the effect and palette controls, and the
device's own web UI, embedded in the card.

<p align="center">
  <img src="https://raw.githubusercontent.com/shuricksumy/wled-gateway-addon/main/wled_gateway/screenshots/matrix-card.png" width="25%" alt="A Lovelace card for a 512-LED matrix: live dot-matrix preview with effect and palette controls">
  <br><sub>A live preview in Lovelace — <a href="https://github.com/shuricksumy/wled-gateway-addon">see it animating</a>.</sub>
</p>

### 🏠 In Home Assistant — [home-assistant-apps](https://github.com/shuricksumy/home-assistant-apps)

**What it is:** add-ons that put these tools into your Home Assistant sidebar,
even when they run on a different machine.

**Why you want it:** one browser tab for the house. Home Assistant's login
protects them, and they work from outside over Nabu Casa like anything else.

### 🗣️ Ask for music — [MCP-MusicAssistant](https://github.com/shuricksumy/MCP-MusicAssistant)

**What it is:** a bridge that lets an LLM agent control Music Assistant.

**Why you want it:** "put on something calm in the kitchen and move it to the
living room when I get there" — in a sentence, not five clicks.

## 🔗 How it fits together

```mermaid
flowchart LR
    subgraph control["🕹️ Control it however you like"]
        HA["<b>home-assistant-apps</b><br/>everything in the HA sidebar"]
        MCP["<b>MCP-MusicAssistant</b><br/>ask for music in plain words"]
        WG["<b>wled-gateway-addon</b><br/>live LED previews on every dashboard"]
        LI["<b>LedFx integration</b><br/>effects and scenes from HA"]
    end

    HA -.-> MA
    MCP -.-> MA
    WG -.-> D3
    LI -.-> C3

    MA["🎵 <b>Music Assistant</b><br/>your library · Spotify · Plex · radio"]

    MA -- "Snapcast" --> C1
    MA -- "Snapcast" --> C2
    MA -- "Snapcast" --> C3
    MA -- "Squeezelite" --> C4

    subgraph rooms["🏠 One player per room"]
        C1["<b>pipewire-snapclient</b>"]
        C2["<b>bluetooth-web-snapclient</b>"]
        C3["<b>ledfx-snapcast-docker</b>"]
        C4["<b>pipewire-squeezelite</b>"]
    end

    C1 --> D1["🎛️ USB DAC<br/><i>Topping DX5</i>"]
    C2 --> D2["🔊 Bluetooth speakers<br/><i>JBL · headphones</i>"]
    C3 --> D3["💡 WLED strips"]
    C4 --> D4["🎛️ USB DAC<br/><i>Topping DX3 · bit-perfect</i>"]

    style C2 stroke-width:3px
```

## 🚀 Getting started

**You need one Linux machine** with your DAC or Bluetooth adapter attached — a
mini-PC, an old laptop or a Raspberry Pi is plenty. Home Assistant and Music
Assistant can live on it too, or somewhere else on the network.

Pick your starting point:

| I want to… | Start with |
| :-- | :-- |
| play to a USB DAC, in sync with other rooms | [pipewire-snapclient](https://github.com/shuricksumy/pipewire-snapclient) |
| use my Bluetooth speaker or headphones as a room | [bluetooth-web-snapclient](https://github.com/shuricksumy/bluetooth-web-snapclient) |
| get the absolute best quality out of my DAC | [pipewire-squeezelite](https://github.com/shuricksumy/pipewire-squeezelite) |
| make the lights dance | [ledfx-snapcast-docker](https://github.com/shuricksumy/ledfx-snapcast-docker) |
| control those lights from Home Assistant | [LedFx's official integration](https://github.com/LedFx/home-assistant-integration) |
| see it all inside Home Assistant | [home-assistant-apps](https://github.com/shuricksumy/home-assistant-apps) |
| watch my LED strips live on a dashboard | [wled-gateway-addon](https://github.com/shuricksumy/wled-gateway-addon) |

**A complete, working compose file** — Music Assistant, two bit-perfect DACs,
Bluetooth speakers and the LED strips — is in
**[`examples/`](examples/)**, along with what each part is for and the
three things that will bite you.

```bash
git clone https://github.com/shuricksumy/home-audio-stack
cd home-audio-stack/examples
cp .env.example .env      # set HOST_IP, PUID and the passwords
docker compose up -d
```

Then add your rooms in the browser — `:8080` for wired DACs, `:8081` for synced
rooms, `:8088` for Bluetooth speakers — and they appear in Music Assistant.

## 💡 Things worth knowing before you start

- **One player per output device.** This is the rule that saves the most
  head-scratching. A DAC or a speaker should be driven by exactly one player —
  Squeezelite *or* Snapcast, not both, and never the same sink from two
  containers. Two players on one output do not take turns: you get distorted
  audio, silence, or one of them failing to open the device, and nothing in
  either log says why. Pick the transport that suits the device
  ([which one?](#-the-parts)) and leave the other alone.
- **Mixing transports across the house is fine — mixing them on one device is
  not.** A Squeezelite DAC in the study and Snapcast rooms everywhere else is
  the normal arrangement; both are Music Assistant players and appear in the
  same list. The line you should not cross is one *device* being claimed twice.
- **Bluetooth speakers arrive slightly late.** Bluetooth itself adds about a
  quarter of a second. If a Bluetooth room plays alongside a wired one, set a
  negative latency offset for it, and tune by ear until they line up.
- **A Bluetooth speaker that is off does not exist.** Its audio output only
  appears while it is connected, which is why the Bluetooth panel connects the
  speaker first and keeps watching it.
- **On Ubuntu, add `security_opt: [apparmor=unconfined]`** to the Bluetooth
  container. Ubuntu's security policy blocks containers from talking to the
  system's Bluetooth service, and the failure is not obvious.
- **Old hardware is fine.** These are small containers; a Raspberry Pi 4 runs a
  room comfortably.

---

<p align="center"><sub>MIT, like everything it links to · built because the last 10% was always missing</sub></p>
