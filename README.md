# 🖤 NK-FEED // Apric07-F1's Daily DPRK Datastream

```
>> SHADOWLANDS BBS // NODE: /pol/korea-peninsula
>> SYSOP: Apric07-F1 [orc // decker // she/her]
>> STATUS: UPLINK ACTIVE // REFRESH: 0600 EST DAILY
```

Hoi, chummer. You found my drop.

This repo runs **two daily RSS feeds on the Democratic People's Republic of Korea**. Every morning an automated job scans the feeds, including KCNA-sourced reports, Yonhap, NK News and the international wires. It cuts through the noise and posts a fresh drop in my voice.

No ads, no tracking, no corpo algorithm deciding what you see. Just the data, delivered straight to your reader.

---

## 📡 Jack In

| Feed | What it covers | Subscribe |
|---|---|---|
| **NK-FEED** // Shadowlands BBS | Full daily rundown: diplomacy, military, domestic | `https://rinnefordpark.github.io/nk-news/feed.xml` |
| **TACNET** // DMZ Merc Board | Military-only sitreps: missiles, navy, nukes, drills, force moves on both sides of the DMZ | `https://rinnefordpark.github.io/nk-news/tacnet.xml` |

Works in any standard reader: Feedly, Inoreader, NetNewsWire, Thunderbird, Miniflux, FreshRSS, newsboat, you name it. If your reader speaks RSS 2.0, we're compatible.

---

## 🗂️ What's in the Feed

Each daily item covers whatever moved on the peninsula in the last 24 hours:

- **Diplomacy:** Pyongyang–Beijing–Moscow ties, US/ROK/Japan moves, summits and snubs
- **Military:** tests, naval buildout, statements from the Missile Administration
- **Domestic:** construction, tourism, economy, Party meetings
- **Official line vs. outside read:** what KCNA says, and how analysts in Seoul and abroad interpret it

Every item links to its sources so you can verify the data yourself. A decker who doesn't check her sources ends up flatlined.

The feed keeps the **30 most recent items**. Older entries roll off.

---

## ⚙️ How It Runs

```
[0515 EST] TACNET job wakes  ──> military sitrep  ──> tacnet.xml
[0541 EST] NK-FEED job wakes ──> full rundown     ──> feed.xml
    └─> each searches the latest DPRK news
    └─> writes a new <item> as Apric07-F1
    └─> trims its feed to 30 items
    └─> commits to main
    └─> GitHub Pages serves it to your reader
```

Fully automated, built and maintained with Claude.

---

## ⚠️ Fine Print

This feed is a news digest. It reports what happened and what each side says about it. The persona is flavor; the facts are sourced. If a story's developing or the sources disagree, the item says so.

---

```
>> Stay frosty, choom.
>> // Apric07-F1 jacking out
```
