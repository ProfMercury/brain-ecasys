# SukIPT Sarawak 2026 — Website Build Spec
> **For Cursor / Antigravity AI** — Full implementation guide. Follow this document top-to-bottom. Every section contains precise intent, structure, copy, and code direction. Do not improvise layout or palette — all decisions are specified here.

---

## 0. Project Overview

| Field | Value |
|---|---|
| **Event** | SukIPT Sarawak 2026 |
| **Full name** | Sukan Institut Pengajian Tinggi Sarawak 2026 |
| **Type** | Static single-page website (HTML + CSS + Vanilla JS) |
| **Layout paradigm** | Horizontal-transition single page — panels slide left/right, no vertical scroll on desktop |
| **Navigation** | Fixed left sidebar (icon + label), collapses to icon-only on mobile |
| **Output** | Single `index.html` file with embedded `<style>` and `<script>` tags |

---

## 1. Tech Stack & Constraints

- **No frameworks.** Pure HTML5, CSS3, Vanilla JavaScript only.
- **No external JS libraries** (no jQuery, no GSAP, no Swiper).
- **Fonts via Google Fonts CDN** — load in `<head>`:
```html
  <link href="[https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Inter:wght@400;500;600;700&family=Roboto+Mono:wght@400;600&display=swap](https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Inter:wght@400;500;600;700&family=Roboto+Mono:wght@400;600&display=swap)" rel="stylesheet">
  ```
- **Icons via Font Awesome 6 CDN** (free tier):
```html
  <link rel="stylesheet" href="[https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css](https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css)"/>
  ```
- **Images:** Use placeholder images from `https://placehold.co/` with appropriate dimensions and descriptive alt text. All image URLs follow the pattern `https://placehold.co/{W}x{H}/{bg}/{text}` — use hex colors matching the palette.
- **Single file output:** Everything in `index.html`. CSS in `<style>` inside `<head>`. JS in `<script>` before `</body>`.

---

## 2. Design System

### 2.1 Color Palette

```css
:root {
  --navy:   #0B1F3A;   /* Primary dark — panels, sidebar bg */
  --red:    #C8102E;   /* Sarawak Red — CTA, active states, highlights */
  --gold:   #F5A800;   /* Gold — medal accents, headings on dark */
  --green:  #1A7A4A;   /* Rainforest Green — secondary badges, success */
  --ice:    #F0F2F5;   /* Light panel backgrounds */
  --white:  #FFFFFF;

  /* Derived */
  --navy-80:  rgba(11,31,58,0.80);
  --red-10:   rgba(200,16,46,0.10);
  --gold-20:  rgba(245,168,0,0.20);

  /* Text */
  --text-dark:  #0B1F3A;
  --text-mid:   #3D5275;
  --text-light: #F0F2F5;
  --text-muted: #8FA0B8;
}
```

### 2.2 Typography

```css
/* Display — all caps athletic headings */
font-family: 'Bebas Neue', sans-serif;
letter-spacing: 0.04em;

/* Body — clean readable text */
font-family: 'Inter', sans-serif;

/* Utility — scores, tables, schedules */
font-family: 'Roboto Mono', monospace;
```

**Type scale:**
| Role | Font | Size | Weight |
|---|---|---|---|
| Hero title | Bebas Neue | `clamp(72px, 10vw, 140px)` | 400 |
| Panel heading | Bebas Neue | `clamp(36px, 5vw, 64px)` | 400 |
| Sub-heading | Inter | `20px` | 700 |
| Body | Inter | `15px` | 400 |
| Caption/label | Inter | `12px` | 500, uppercase, ls: 0.1em |
| Score/data | Roboto Mono | `14–24px` | 600 |

### 2.3 Spacing & Shape

```css
:root {
  --sidebar-w: 220px;         /* Expanded sidebar width */
  --sidebar-w-collapsed: 60px; /* Icon-only sidebar */
  --panel-pad: clamp(32px, 5vw, 72px);
  --radius-sm: 6px;
  --radius-md: 14px;
  --radius-lg: 28px;
  --radius-pill: 999px;
}
```

### 2.4 Signature Element — Diagonal Split Hero

The hero panel uses a **CSS `clip-path` diagonal split**: left half is `--navy`, right half is a sport-action image with a `--red` overlay. A large `--gold` angled stripe cuts across the seam. Bebas Neue title slams across both halves in two colors. This diagonal motif repeats as a subtle 3° rotated accent block behind section headings throughout the site.

---

## 3. Global Layout Architecture

### 3.1 HTML Skeleton

```html
<body>
  <nav id="sidebar">...</nav>

  <main id="stage">
    <section class="panel" id="panel-home">...</section>
    <section class="panel" id="panel-mascot">...</section>
    <section class="panel" id="panel-participants">...</section>
    <section class="panel" id="panel-sports">...</section>
    <section class="panel" id="panel-schedule">...</section>
    <section class="panel" id="panel-schedule-sport">...</section>
    <section class="panel" id="panel-results">...</section>
    <section class="panel" id="panel-rules">...</section>
    <section class="panel" id="panel-infographics">...</section>
    <section class="panel" id="panel-venue">...</section>
    <section class="panel" id="panel-gallery">...</section>
    <section class="panel" id="panel-committee">...</section>
    <section class="panel" id="panel-admin">...</section>
  </main>
</body>
```

### 3.2 Stage (Horizontal Slide Engine)

```css
#stage {
  display: flex;
  flex-direction: row;            /* All panels in a horizontal row */
  width: calc(13 * (100vw - var(--sidebar-w)));  /* 13 panels wide */
  height: 100vh;
  transition: transform 0.55s cubic-bezier(0.77, 0, 0.175, 1);
  will-change: transform;
}

.panel {
  width: calc(100vw - var(--sidebar-w));
  height: 100vh;
  flex-shrink: 0;
  overflow-y: auto;               /* Individual panel scrolls vertically if content overflows */
  overflow-x: hidden;
  padding: var(--panel-pad);
  box-sizing: border-box;
}
```

**JS Navigation Logic:**
```javascript
let currentPanel = 0;
const panels = document.querySelectorAll('.panel');
const stage = document.getElementById('stage');

function goTo(index) {
  currentPanel = index;
  const offset = index * (window.innerWidth - parseInt(
    getComputedStyle(document.documentElement).getPropertyValue('--sidebar-w')
  ));
  stage.style.transform = `translateX(-${offset}px)`;
  updateNavActive(index);
}
```

On `window.resize`, recalculate and re-apply `stage.style.transform` so layout doesn't break.

### 3.3 Sidebar Navigation

```
┌──────────────┐
│  🏆 SukIPT  │  ← Logo / wordmark (collapsed: just icon)
│   Sarawak   │
│    2026     │
├──────────────┤
│ ⌂  Home     │  ← nav items, icon + label
│ 🦅 Mascot   │
│ 🏫 Peserta  │
│ 🏅 Sukan    │
│ 📅 Jadual   │
│ 📊 Jadual   │
│    Sukan    │
│ 🥇 Keputusan│
│ 📜 Peraturan│
│ 📈 Infografik│
│ 📍 Venue    │
│ 🖼 Galeri   │
│ 👥 Jawatankuasa│
│ 🔒 Pentadbir│
└──────────────┘
```

**Sidebar CSS rules:**
```css
#sidebar {
  position: fixed;
  left: 0; top: 0;
  width: var(--sidebar-w);
  height: 100vh;
  background: var(--navy);
  display: flex;
  flex-direction: column;
  z-index: 1000;
  overflow: hidden;
  transition: width 0.3s ease;
  border-right: 3px solid var(--red);
}

.nav-item {
  display: flex;
  align-items: center;
  gap: 14px;
  padding: 14px 20px;
  cursor: pointer;
  color: var(--text-muted);
  font-family: 'Inter', sans-serif;
  font-size: 13px;
  font-weight: 500;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  transition: background 0.2s, color 0.2s, border-left 0.2s;
  border-left: 3px solid transparent;
  white-space: nowrap;
}

.nav-item.active,
.nav-item:hover {
  background: var(--red-10);
  color: var(--white);
  border-left: 3px solid var(--gold);
}

.nav-item i {
  width: 20px;
  text-align: center;
  font-size: 16px;
  flex-shrink: 0;
}

.sidebar-logo {
  padding: 24px 20px 16px;
  border-bottom: 1px solid rgba(255,255,255,0.08);
  margin-bottom: 8px;
}

.sidebar-logo .logo-title {
  font-family: 'Bebas Neue', sans-serif;
  font-size: 22px;
  color: var(--gold);
  letter-spacing: 0.06em;
  line-height: 1.1;
}

.sidebar-logo .logo-sub {
  font-family: 'Inter', sans-serif;
  font-size: 10px;
  color: var(--text-muted);
  text-transform: uppercase;
  letter-spacing: 0.12em;
  margin-top: 2px;
}
```

---

## 4. Panel Specifications

---

### Panel 1 — HOME (Hero)
**ID:** `panel-home`  
**Background:** `--navy`

**Layout: Diagonal Split**
```
┌─────────────────────────────────────────────────────────┐
│  [LEFT HALF — navy]          [RIGHT HALF — sport image] │
│                                                          │
│  LABEL: "SUKAN IPT SARAWAK"  [placehold image: athlete  │
│  (gold, caption size)         in action, 800x600,        │
│                               red overlay 40% opacity]  │
│  SUKIPT                                                  │
│  SARAWAK     ← split: first word navy, "2026" in gold   │
│  2026                                                    │
│                                                          │
│  "Bersaing. Bersatu. Berjaya."                          │
│  (Inter 18px, --text-muted, italic)                      │
│                                                          │
│  [GOLD diagonal stripe slashing across split seam]       │
│                                                          │
│  [CTA Button: "LIHAT ACARA →"]                          │
│  (--red background, white text, pill border-radius)      │
│                                                          │
│  [Bottom ticker bar — full width, --red bg]             │
│  📢 Selamat datang ke SukIPT Sarawak 2026 · 12 sukan ·  │
│     200+ atlet · 8 universiti · Kuching, Sarawak         │
└─────────────────────────────────────────────────────────┘
```

**Ticker implementation:**
```css
.ticker-bar {
  position: absolute;
  bottom: 0; left: 0; right: 0;
  background: var(--red);
  height: 40px;
  overflow: hidden;
  display: flex;
  align-items: center;
}

.ticker-inner {
  display: flex;
  white-space: nowrap;
  animation: ticker-scroll 30s linear infinite;
  font-family: 'Roboto Mono', monospace;
  font-size: 13px;
  color: white;
}

@keyframes ticker-scroll {
  from { transform: translateX(0); }
  to   { transform: translateX(-50%); }
}
```

Duplicate ticker content twice side-by-side so scroll loops seamlessly.

**Diagonal stripe CSS:**
```css
.hero-stripe {
  position: absolute;
  top: 0;
  left: 48%;
  width: 80px;
  height: 100%;
  background: var(--gold);
  transform: skewX(-6deg);
  z-index: 2;
  opacity: 0.85;
}
```

**Sport Banners** — Below the hero split, render 4 horizontal sport banner cards in a flex row (partial overflow teasing more content). Ensure the container ID is `#public-hero-banners` so JS can dynamically inject Admin-added media here:
```
[⚽ BOLA SEPAK]  [🏀 BOLA KERANJANG]  [🏸 BADMINTON]  [🏊 AKUATIK]  [→ +8 lagi]
```
Each banner: `240x120px` placehold image, sport name in Bebas Neue overlay, red gradient at bottom.

---

### Panel 2 — MASCOT INTRODUCTION
**ID:** `panel-mascot`  
**Background:** `--ice`

**Content:**

**Mascot Name:** HELANG — a Rhinoceros Hornbill (Enggang Badak), Sarawak's iconic bird, stylized as an athletic warrior. Primary color: black and gold with red beak.

**Layout:**
```
┌────────────────────────────────────────────────┐
│  [LEFT 55%]              [RIGHT 45%]           │
│                                                 │
│  [Large mascot image     KENALI HELANG          │
│   placeholder:           (Bebas Neue, --navy)   │
│   400x500, hornbill]                            │
│                          "Semangat Wira         │
│  [Decorative angled       Sarawak"              │
│   gold stripe behind]    (subtitle)             │
│                                                 │
│                          Paragraf pengenalan:   │
│                          "HELANG melambangkan   │
│                          keberanian, kecepatan, │
│                          dan semangat juang     │
│                          atlet-atlet IPT        │
│                          Sarawak. Seperti       │
│                          Enggang yang gagah,    │
│                          atlet SukIPT terbang   │
│                          tinggi membawa nama    │
│                          institusi masing-      │
│                          masing."              │
│                                                 │
│                          [Trait chips:]         │
│                          [⚡ PANTAS] [💪 KUAT]  │
│                          [🦅 GAGAH] [❤️ SEMANGAT]│
└────────────────────────────────────────────────┘
```

Trait chips:
```css
.trait-chip {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  background: var(--navy);
  color: var(--gold);
  font-family: 'Bebas Neue', sans-serif;
  font-size: 16px;
  letter-spacing: 0.06em;
  padding: 8px 18px;
  border-radius: var(--radius-pill);
  margin: 4px;
}
```

---

### Panel 3 — PESERTA (PARTICIPANTS)
**ID:** `panel-participants`  
**Background:** `--navy`

**Section heading:** `PESERTA` in Bebas Neue `--gold`

**Sub-heading:** `8 Institusi Pengajian Tinggi Sarawak`

**University Cards Grid** — 2 rows × 4 columns, responsive (on tall viewports) or 2×4 grid:

Each card:
```
┌─────────────────────┐
│  [Logo placeholder  │
│   160x80, white bg] │
│                     │
│  UNIMAS             │  ← Bebas Neue, white
│  Universiti Malaysia│  ← Inter 12px, --text-muted
│  Sarawak            │
│                     │
│  [● Atlet: 45]      │  ← Roboto Mono, --gold
│  [● Sukan: 8]       │
└─────────────────────┘
```

```css
.participant-card {
  background: rgba(255,255,255,0.05);
  border: 1px solid rgba(255,255,255,0.08);
  border-radius: var(--radius-md);
  padding: 24px 20px;
  text-align: center;
  transition: transform 0.2s, border-color 0.2s;
}

.participant-card:hover {
  transform: translateY(-6px);
  border-color: var(--gold);
}
```

**8 institutions** (use realistic Malaysian IPT names from Sarawak):
1. UNIMAS — Universiti Malaysia Sarawak
2. UCTS — Universiti College of Technology Sarawak
3. UITM Sarawak — Universiti Teknologi MARA Cawangan Sarawak
4. CURTIN Malaysia — Curtin University Malaysia
5. SWINBURNE Sarawak — Swinburne University of Technology Sarawak
6. POLISAS — Politeknik Mukah
7. POLIKU — Politeknik Kuching Sarawak
8. KOPERASI — Kolej Universiti Koperasi Malaysia Sarawak

**Bottom stat bar** (full width, `--red` background):
```
[ 8 UNIVERSITI ]   [ 200+ ATLET ]   [ 12 SUKAN ]   [ 5 HARI PERTANDINGAN ]
```
Each stat: Bebas Neue large number + Inter small label beneath.

---

### Panel 4 — SUKAN DIPERTANDINGKAN (SPORTS COMPETED)
**ID:** `panel-sports`  
**Background:** `--ice`

**Heading:** `SUKAN DIPERTANDINGKAN`

**Layout:** Horizontal scrollable row of sport cards (overflow-x auto within the panel), or a 3×4 grid if height allows.

**12 Sports — Sport Cards:**

| # | Sport | Icon (FA or emoji) | Category |
|---|---|---|---|
| 1 | Bola Sepak | `fa-futbol` | Berpasukan |
| 2 | Bola Keranjang | `fa-basketball` | Berpasukan |
| 3 | Badminton | `fa-shuttlecock` (use fa-feather) | Perseorangan/Berganda |
| 4 | Renang (Akuatik) | `fa-person-swimming` | Perseorangan |
| 5 | Olahraga (Atletik) | `fa-person-running` | Perseorangan |
| 6 | Pingpong | `fa-table-tennis-paddle-ball` | Perseorangan/Berganda |
| 7 | Bola Tampar | `fa-volleyball` | Berpasukan |
| 8 | Catur | `fa-chess` | Perseorangan |
| 9 | E-Sukan | `fa-gamepad` | Berpasukan |
| 10 | Memanah | `fa-bow-arrow` (use fa-crosshairs) | Perseorangan |
| 11 | Futsal | `fa-futbol` (diff color) | Berpasukan |
| 12 | Petanque | `fa-circle-dot` | Perseorangan/Berganda |

**Sport Card Design:**
```
┌──────────────────┐
│                  │
│    [FA Icon]     │  ← 48px, --red
│                  │
│  BOLA SEPAK      │  ← Bebas Neue 22px, --navy
│  Berpasukan      │  ← Inter 12px, --text-muted, uppercase
│                  │
│  ████████░░  8   │  ← "8 pasukan" progress-style bar in --green
│  Pasukan         │
└──────────────────┘
```

```css
.sport-card {
  background: white;
  border-radius: var(--radius-md);
  padding: 28px 20px;
  text-align: center;
  border-bottom: 4px solid var(--red);
  box-shadow: 0 2px 16px rgba(11,31,58,0.08);
  transition: box-shadow 0.2s, transform 0.2s;
  min-width: 160px;
}

.sport-card:hover {
  box-shadow: 0 8px 32px rgba(200,16,46,0.15);
  transform: translateY(-4px);
}
```

---

### Panel 5 — JADUAL AM (GENERAL SCHEDULE)
**ID:** `panel-schedule`  
**Background:** `--navy`

**Heading:** `JADUAL AM`  
**Sub:** `12–16 Jun 2026 · Kuching, Sarawak`

**5-Day Timeline — Horizontal day tabs:**

```
[HARI 1] [HARI 2] [HARI 3] [HARI 4] [HARI 5]
  12 Jun   13 Jun   14 Jun   15 Jun   16 Jun
```

Active tab: `--red` background, white text. Inactive: glass-dark card.

Below tabs, show a **schedule card list** for the active day:

```
┌───────────────────────────────────────────────────────┐
│  08:00  │  🏊 AKUATIK — Sesi Pagi        │  Kolam A  │
│  09:00  │  ⚽ BOLA SEPAK — Pusingan 1    │  Stadium  │
│  10:00  │  🏸 BADMINTON — Kumpulan A     │  Dewan B  │
│  14:00  │  🏀 BOLA KERANJANG — Pusingan 1│  Court 1  │
│  15:00  │  🎾 PINGPONG — Kumpulan        │  Dewan C  │
│  20:00  │  🎉 MAJLIS PERASMIAN           │  Stadium  │
└───────────────────────────────────────────────────────┘
```

Schedule row CSS:
```css
.schedule-row {
  display: grid;
  grid-template-columns: 80px 1fr 120px;
  align-items: center;
  padding: 14px 20px;
  border-bottom: 1px solid rgba(255,255,255,0.06);
  font-family: 'Roboto Mono', monospace;
  font-size: 14px;
  color: var(--text-light);
  transition: background 0.15s;
}

.schedule-row:hover {
  background: rgba(200,16,46,0.08);
}

.schedule-time {
  color: var(--gold);
  font-weight: 600;
}
```

**Key Events highlight strip** (above table, horizontal flex row):
```
[🎉 PERASMIAN: 12 Jun, 8PM]  [🏅 FINAL BESAR: 15 Jun, 3PM]  [🏆 PENUTUPAN: 16 Jun, 6PM]
```

---

### Panel 6 — JADUAL MENGIKUT SUKAN (SCHEDULE BY SPORT)
**ID:** `panel-schedule-sport`  
**Background:** `--ice`

**Heading:** `JADUAL MENGIKUT SUKAN`

**Layout: Two-column**
- **LEFT:** Sport selector list (all 12 sports as clickable list items)
- **RIGHT:** Schedule detail for selected sport

```
┌──────────────────┬─────────────────────────────────────┐
│  ⚽ Bola Sepak ← │  BOLA SEPAK — Jadual Pertandingan   │
│  🏀 Bola Keranjang│                                     │
│  🏸 Badminton    │  ┌──────────────────────────────┐   │
│  🏊 Akuatik      │  │ 12 Jun · 09:00               │   │
│  🏃 Olahraga     │  │ UNIMAS vs UITM               │   │
│  🏓 Pingpong     │  │ Stadium Perpaduan            │   │
│  🏐 Bola Tampar  │  └──────────────────────────────┘   │
│  ♟ Catur         │  ┌──────────────────────────────┐   │
│  🎮 E-Sukan      │  │ 12 Jun · 11:00               │   │
│  🎯 Memanah      │  │ UCTS vs CURTIN               │   │
│  ⚽ Futsal        │  │ Stadium Perpaduan            │   │
│  🎱 Petanque     │  └──────────────────────────────┘   │
│                  │  ... (more matches)                  │
└──────────────────┴─────────────────────────────────────┘
```

Sport selector item (active):
```css
.sport-selector-item.active {
  background: var(--red);
  color: white;
  border-radius: var(--radius-sm);
}
```

Match card:
```css
.match-card {
  background: white;
  border-left: 4px solid var(--red);
  border-radius: var(--radius-sm);
  padding: 16px 20px;
  margin-bottom: 10px;
  box-shadow: 0 1px 8px rgba(11,31,58,0.08);
  font-family: 'Roboto Mono', monospace;
}
```

---

### Panel 7 — KEPUTUSAN (RESULTS)
**ID:** `panel-results`  
**Background:** `--navy`

**Heading:** `KEPUTUSAN`

**Dynamic Rendering Constraint for AI:** Do not hardcode the table rows or match results below in the static HTML. Provide empty container targets (`<tbody id="public-medal-tbody"></tbody>` and `<div id="public-match-results"></div>`). Write a JS hydration function that pulls the arrays from `localStorage.getItem('sukipt_db')` and renders them to match this visual design:

#### Section A: MEDAL TALLY (Kedudukan Pingat)

```
┌──────────────────────────────────────────────────────────┐
│  #  │  UNIVERSITI      │  🥇  │  🥈  │  🥉  │  JUMLAH   │
│──────────────────────────────────────────────────────────│
│  1  │  UNIMAS          │   5  │   3  │   2  │    10     │
│  2  │  UITM Sarawak    │   4  │   4  │   3  │    11     │
│  3  │  CURTIN Malaysia │   3  │   2  │   4  │     9     │
│  4  │  UCTS            │   2  │   3  │   2  │     7     │
│  5  │  SWINBURNE       │   1  │   2  │   3  │     6     │
│  6  │  POLISAS         │   1  │   1  │   2  │     4     │
│  7  │  POLIKU          │   0  │   2  │   2  │     4     │
│  8  │  KOPERASI        │   0  │   0  │   1  │     1     │
└──────────────────────────────────────────────────────────┘
```

```css
.medal-table {
  width: 100%;
  border-collapse: separate;
  border-spacing: 0 6px;
  font-family: 'Roboto Mono', monospace;
  font-size: 14px;
}

.medal-table thead th {
  color: var(--gold);
  font-family: 'Inter', sans-serif;
  font-size: 11px;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  padding: 0 16px 12px;
  text-align: left;
}

.medal-table tbody tr {
  background: rgba(255,255,255,0.04);
  color: var(--text-light);
  border-radius: var(--radius-sm);
  transition: background 0.15s;
}

.medal-table tbody tr:first-child {
  background: var(--gold-20);
  border-left: 3px solid var(--gold);
}

.medal-table tbody tr:hover {
  background: rgba(200,16,46,0.10);
}

.medal-table tbody td {
  padding: 12px 16px;
}

.rank-badge {
  font-family: 'Bebas Neue', sans-serif;
  font-size: 18px;
  color: var(--gold);
}
```

#### Section B: PEMENANG PERLAWANAN (Match Winners)

Tabbed by sport (same sport selector tabs as panel 6). Display results as:

```
┌──────────────────────────────────────────────────────────┐
│  BOLA SEPAK — Keputusan Perlawanan                       │
│                                                          │
│  FINAL     │  UNIMAS    3 – 1    UITM     │  🏆 UNIMAS  │
│  SEPARUH   │  UNIMAS    2 – 0    CURTIN   │             │
│  SEPARUH   │  UITM      1 – 0    UCTS     │             │
│  KUMPULAN  │  SWINBURNE 1 – 2    POLIKU   │             │
└──────────────────────────────────────────────────────────┘
```

Result row:
```css
.result-row {
  display: grid;
  grid-template-columns: 100px 1fr auto;
  align-items: center;
  padding: 12px 16px;
  border-bottom: 1px solid rgba(255,255,255,0.05);
  color: var(--text-light);
  font-family: 'Roboto Mono', monospace;
}

.result-stage {
  font-size: 10px;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  color: var(--red);
  background: var(--red-10);
  padding: 3px 8px;
  border-radius: var(--radius-pill);
}

.score-display {
  text-align: center;
  font-size: 20px;
  font-weight: 600;
  color: var(--white);
}
```

---

### Panel 8 — PERATURAN & UNDANG-UNDANG (RULES & REGULATIONS)
**ID:** `panel-rules`  
**Background:** `--ice`

**Heading:** `PERATURAN & UNDANG-UNDANG`

**Layout: Two columns**
- **LEFT:** Sport selector list (same 12 sports)
- **RIGHT:** Rules accordion for selected sport

**Rules accordion (per sport):**

Each sport has 5–6 rule categories:
1. Kelayakan Peserta
2. Format Pertandingan
3. Peraturan Permainan
4. Pakaian & Peralatan
5. Etika & Disiplin
6. Rayuan & Bantahan

```
▶ Kelayakan Peserta
─────────────────────────────────
▼ Format Pertandingan
  • Sistem kumpulan digunakan pada peringkat awal
  • Dua pasukan teratas setiap kumpulan layak ke separuh
    akhir
  • Perlawanan separuh akhir dan final menggunakan
    sistem perlawanan terus
─────────────────────────────────
▶ Peraturan Permainan
```

Accordion CSS:
```css
.accordion-item {
  border-bottom: 1px solid rgba(11,31,58,0.10);
}

.accordion-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 0;
  cursor: pointer;
  font-family: 'Inter', sans-serif;
  font-weight: 600;
  color: var(--text-dark);
}

.accordion-header:hover {
  color: var(--red);
}

.accordion-body {
  max-height: 0;
  overflow: hidden;
  transition: max-height 0.35s ease;
}

.accordion-body.open {
  max-height: 400px;
}

.accordion-body ul {
  padding: 0 0 16px 20px;
  color: var(--text-mid);
  font-family: 'Inter', sans-serif;
  font-size: 14px;
  line-height: 1.7;
}
```

**General Rules note** (top of panel, full-width `--navy` card):
> "Semua peraturan am SukIPT 2026 tertakluk kepada Perlembagaan Majlis Sukan Universiti Malaysia (MASUM) dan keputusan Jawatankuasa Teknikal adalah muktamad."

---

### Panel 9 — INFOGRAFIK (INFOGRAPHICS)
**ID:** `panel-infographics`  
**Background:** `--navy`

**Heading:** `INFOGRAFIK`

**Layout: 2×2 grid of infographic cards**, each a self-contained data visualization using pure CSS + JS.

#### Card 1: Agihan Atlet Mengikut Universiti
**Type:** Horizontal bar chart (CSS-only, `width` set via inline style as %)

```
UNIMAS       ████████████████░░░░  45 atlet
UITM         ██████████████░░░░░░  38 atlet
CURTIN       ████████████░░░░░░░░  30 atlet
UCTS         ██████████░░░░░░░░░░  28 atlet
...
```

Bar CSS:
```css
.bar-fill {
  height: 100%;
  background: linear-gradient(90deg, var(--red), var(--gold));
  border-radius: 0 3px 3px 0;
  transition: width 1s ease;
}
```

Animate bars in on panel entry (use IntersectionObserver or trigger on nav to this panel).

#### Card 2: Pecahan Sukan Mengikut Kategori
**Type:** CSS Donut chart (conic-gradient)

```css
.donut-chart {
  width: 180px;
  height: 180px;
  border-radius: 50%;
  background: conic-gradient(
    var(--red)   0%   42%,   /* Berpasukan: 5 sukan */
    var(--gold)  42%  75%,   /* Perseorangan: 4 sukan */
    var(--green) 75%  100%   /* Berganda: 3 sukan */
  );
  display: flex;
  align-items: center;
  justify-content: center;
}
.donut-hole {
  width: 100px;
  height: 100px;
  background: var(--navy);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: 'Bebas Neue', sans-serif;
  font-size: 14px;
  color: var(--white);
  text-align: center;
}
```

Legend below: `● Berpasukan (5)  ● Perseorangan (4)  ● Berganda (3)`

#### Card 3: Jadual Hari Demi Hari (Activity Heatmap)
**Type:** Grid heatmap — rows = sports, columns = days

Each cell colored by activity intensity: none (dark), light (gold-20), active (gold), final (red).

```css
.heatmap-cell {
  width: 36px;
  height: 36px;
  border-radius: 4px;
  background: rgba(255,255,255,0.05);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 9px;
  color: transparent;
  transition: transform 0.15s;
}
.heatmap-cell.light   { background: var(--gold-20); }
.heatmap-cell.active  { background: var(--gold);    }
.heatmap-cell.final   { background: var(--red);     }
.heatmap-cell:hover   { transform: scale(1.15);     }
```

#### Card 4: Jumlah Pingat — Animated Counter Cards

Three large counter cards side by side:
```
  🥇         🥈         🥉
  24         28         32
  EMAS      PERAK    GANGSA
```

```javascript
// Animate count up on panel entry
function animateCounter(el, target, duration = 1500) {
  let start = 0;
  const step = target / (duration / 16);
  const interval = setInterval(() => {
    start += step;
    el.textContent = Math.floor(start);
    if (start >= target) {
      el.textContent = target;
      clearInterval(interval);
    }
  }, 16);
}
```

---

### Panel 10 — VENUE (LOKASI PERTANDINGAN)
**ID:** `panel-venue`  
**Background:** `--ice`

**Heading:** `LOKASI PERTANDINGAN`  
**Sub:** `Kuching, Sarawak · Jun 2026`

**Layout: Two columns**
- **LEFT (40%):** Venue selector list
- **RIGHT (60%):** Venue detail card + embedded Google Maps static-style placeholder

**Venues:**

| # | Venue | Sports | Address |
|---|---|---|---|
| 1 | Stadium Perpaduan Sarawak | Bola Sepak, Olahraga | Petra Jaya, Kuching |
| 2 | Dewan Sukan Darul Hana | Badminton, Pingpong | Kuching Waterfront |
| 3 | Kolam Renang Jalan Padungan | Akuatik | Padungan, Kuching |
| 4 | Dewan Majlis Bandaraya Kuching Utara | Bola Keranjang, Bola Tampar | MBKS, Kuching |
| 5 | Cybercafe Arena Kuching | E-Sukan | Saradise, Kuching |
| 6 | Padang Majlis Perbandaran Kuching Selatan | Futsal, Petanque | MBKS |
| 7 | Pusat Rekreasi Memanah Sarawak | Memanah | Petra Jaya |
| 8 | Dewan Catur Sarawak | Catur | Kuching Town |

**Venue detail card (right panel):**
```
┌──────────────────────────────────────────────┐
│  [Placeholder map image: 560x280,            │
│   navy/grey, label: STADIUM PERPADUAN]       │
├──────────────────────────────────────────────┤
│  📍 Stadium Perpaduan Sarawak                │
│  Petra Jaya, Kuching, Sarawak                │
│                                              │
│  Kapasiti: 30,000 penonton                   │
│  Tempat Letak Kereta: ✓ Tersedia             │
│  Kemudahan OKU: ✓ Tersedia                   │
│                                              │
│  Sukan: Bola Sepak · Olahraga                │
│                                              │
│  [🗓 Aktif: 12–16 Jun 2026]                  │
└──────────────────────────────────────────────┘
```

Venue detail CSS:
```css
.venue-card {
  background: white;
  border-radius: var(--radius-md);
  overflow: hidden;
  box-shadow: 0 4px 24px rgba(11,31,58,0.10);
}

.venue-info {
  padding: 24px;
}

.venue-meta-row {
  display: flex;
  align-items: center;
  gap: 10px;
  font-family: 'Inter', sans-serif;
  font-size: 14px;
  color: var(--text-mid);
  margin-bottom: 8px;
}

.venue-meta-row i {
  color: var(--red);
  width: 16px;
}
```

---

### Panel 11 — GALERI ACARA (EVENT GALLERY)
**ID:** `panel-gallery`  
**Background:** `--navy`

**Heading:** `GALERI ACARA`

**Dynamic Rendering Constraint for AI:** Do not hardcode `<img>` tags inside the grid container `#public-gallery-grid`. The JS hydration function must parse `localStorage.getItem('sukipt_db')`, loop over its default + custom media items, and inject them into this masonry layout dynamically:

```css
.gallery-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-auto-rows: 180px;
  gap: 12px;
  padding-top: 24px;
}

.gallery-item {
  border-radius: var(--radius-md);
  overflow: hidden;
  position: relative;
  cursor: pointer;
}

.gallery-item.tall {
  grid-row: span 2;
}

.gallery-item.wide {
  grid-column: span 2;
}

.gallery-item img {
  width: 100%; height: 100%;
  object-fit: cover;
  transition: transform 0.4s ease;
  display: block;
}

.gallery-item:hover img {
  transform: scale(1.06);
}

.gallery-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    to top,
    rgba(11,31,58,0.85) 0%,
    transparent 50%
  );
  display: flex;
  align-items: flex-end;
  padding: 16px;
  opacity: 0;
  transition: opacity 0.3s;
}

.gallery-item:hover .gallery-overlay {
  opacity: 1;
}

.gallery-caption {
  font-family: 'Inter', sans-serif;
  font-size: 13px;
  color: white;
  font-weight: 500;
}
```

**12 default placeholder gallery items to store in the JS Initial State:**

Use pattern: `https://placehold.co/{W}x{H}/0B1F3A/F5A800?text={Label}`

| # | Size | Grid span | Caption |
|---|---|---|---|
| 1 | 400x400 | `tall` | Pertandingan Bola Sepak |
| 2 | 400x200 | normal | Upacara Perasmian |
| 3 | 800x200 | `wide` | Majlis Penyampaian Pingat |
| 4 | 400x200 | normal | Aksi Badminton |
| 5 | 400x400 | `tall` | Renang Pecut 100m |
| 6 | 400x200 | normal | E-Sukan Arena |
| 7 | 800x200 | `wide` | Semangat Atlet SukIPT |
| 8 | 400x200 | normal | Memanah Sarawak |
| 9 | 400x200 | normal | Penutup Rasmi |

**Lightbox on click** — simple overlay lightbox:
```javascript
function openLightbox(src, caption) {
  const lb = document.getElementById('lightbox');
  lb.querySelector('img').src = src;
  lb.querySelector('.lb-caption').textContent = caption;
  lb.classList.add('open');
}

document.getElementById('lightbox').addEventListener('click', function(e) {
  if (e.target === this) this.classList.remove('open');
});
```

Lightbox HTML (append to body):
```html
<div id="lightbox">
  <img src="" alt="">
  <p class="lb-caption"></p>
</div>
```

Lightbox CSS:
```css
#lightbox {
  position: fixed;
  inset: 0;
  background: rgba(11,31,58,0.95);
  z-index: 9999;
  display: none;
  align-items: center;
  justify-content: center;
  flex-direction: column;
  gap: 16px;
}

#lightbox.open { display: flex; }

#lightbox img {
  max-width: 90vw;
  max-height: 80vh;
  border-radius: var(--radius-md);
  object-fit: contain;
}

.lb-caption {
  color: var(--text-muted);
  font-family: 'Inter', sans-serif;
  font-size: 14px;
}
```

---

### Panel 12 — JAWATANKUASA (COMMITTEE)
**ID:** `panel-committee`  
**Background:** `--ice`

**Heading:** `JAWATANKUASA`  
**Sub:** `Pasukan Penganjur SukIPT Sarawak 2026`

**Layout: Three-tier structure**

#### Tier 1 — Penaung & Pengerusi (centered, 2 large cards)
```
┌──────────────────┐     ┌──────────────────┐
│  [Avatar 120x120]│     │  [Avatar 120x120]│
│  YBhg. Dato' ... │     │  Prof. Dato' ... │
│  PENAUNG         │     │  PENGERUSI       │
└──────────────────┘     └──────────────────┘
```

#### Tier 2 — Timbalan Pengerusi & Setiausaha (3 medium cards)
```
┌────────┐   ┌────────┐   ┌────────┐
│ [80px] │   │ [80px] │   │ [80px] │
│ Name   │   │ Name   │   │ Name   │
│ T.Peng.│   │ Setiaus│   │ Bendah.│
└────────┘   └────────┘   └────────┘
```

#### Tier 3 — Ahli Jawatankuasa (grid, 4 columns)
Display 8 committee members in a 4×2 grid with small avatar, name, role.

**Committee card CSS:**
```css
.committee-card {
  background: white;
  border-radius: var(--radius-md);
  padding: 24px 20px;
  text-align: center;
  box-shadow: 0 2px 12px rgba(11,31,58,0.08);
  transition: transform 0.2s;
}

.committee-card:hover {
  transform: translateY(-4px);
}

.committee-avatar {
  border-radius: 50%;
  object-fit: cover;
  border: 3px solid var(--red);
  display: block;
  margin: 0 auto 14px;
}

.committee-name {
  font-family: 'Inter', sans-serif;
  font-weight: 700;
  font-size: 15px;
  color: var(--text-dark);
  margin-bottom: 4px;
}

.committee-role {
  font-family: 'Inter', sans-serif;
  font-size: 11px;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  color: var(--red);
}

.committee-org {
  font-family: 'Inter', sans-serif;
  font-size: 12px;
  color: var(--text-muted);
  margin-top: 4px;
}
```

**Connector lines between tiers** — use CSS borders/pseudo-elements to draw org-chart connector lines between tier 1 → tier 2:
```css
.tier-connector {
  width: 2px;
  height: 32px;
  background: var(--red);
  margin: 0 auto;
}
```

**Footer strip** (bottom of this panel):
```
┌──────────────────────────────────────────────────────────────┐
│  © 2026 SukIPT Sarawak · Dianjurkan oleh MASUM & IPT Sarawak │
│  Hubungi: sukipt2026sarawak@gmail.com · +60 82-XXX XXXX       │
│  [Facebook] [Instagram] [Twitter/X] [YouTube]                 │
└──────────────────────────────────────────────────────────────┘
```

Footer CSS:
```css
.site-footer {
  background: var(--navy);
  color: var(--text-muted);
  text-align: center;
  padding: 24px var(--panel-pad);
  font-family: 'Inter', sans-serif;
  font-size: 13px;
  margin-top: 40px;
  border-top: 3px solid var(--red);
}

.social-icons a {
  color: var(--text-muted);
  font-size: 18px;
  margin: 0 10px;
  transition: color 0.2s;
}

.social-icons a:hover {
  color: var(--gold);
}
```

---

### Panel 13 — PAPAN PEMUKA PENTADBIR (ADMIN DASHBOARD)
**ID:** `panel-admin`  
**Background:** `--navy`

**Architecture Constraint for AI:** Because this is a static site, this dashboard acts as a **LocalStorage GUI**. Hardcode a demo password in the JS: `sarawak2026`. 

```
┌─────────────────────────────────────────────────────────────────┐
│ [STATE A: TERKUNCI / LOCKED VIEW]                               │
│                                                                 │
│         ┌─────────────────────────────────────────────┐         │
│         │ 🔒 KAWALAN PENTADBIR                        │         │
│         │ Sila masukkan kata laluan untuk pengesahan  │         │
│         │                                             │         │
│         │  [ Input: ************ ]                    │         │
│         │  [ Tombol: LOG MASUK ]                      │         │
│         │                                             │         │
│         │  (Ralat: Kata laluan salah dipaparkan sini) │         │
│         └─────────────────────────────────────────────┘         │
├─────────────────────────────────────────────────────────────────┤
│ [STATE B: TERBUKA / UNLOCKED VIEW]                              │
│                                                                 │
│  PAPAN PEMUKA PENTADBIR                         [🚪 LOG KELUAR] │
│                                                                 │
│  [ TAB 1: KEMAS KINI PINGAT ]  [ TAB 2: PEMENANG ]  [ TAB 3: MEDIA ]
│                                                                 │
│  ▼ (TABS DIBAWAH BERTUKAR MENGIKUT PILIHAN DI ATAS)             │
└─────────────────────────────────────────────────────────────────┘
```

#### State A: Locked (HTML view inside `#panel-admin .admin-lock-screen`)
A centered, `--navy-80` glassmorphism card. 
- Input: `type="password"`, placeholder: `"Kata Laluan (Demo: sarawak2026)"`
- Button: `class="btn-admin-login"`, text: `"Sahkan Akses"`
- Error `<small>`: Hidden by default, turns red and says *"Akses Ditolak: Kata laluan tidak sah"* on failed match.

---

#### State B: Unlocked (HTML view inside `#panel-admin .admin-workspace`, hidden by default via `display: none`)

A 3-Tab interface. When an admin clicks a tab button, show the respective wrapper:

##### Tab 1 Wrapper: Pengurusan Pingat (Medal Tally Manager)
Renders an HTML `<form>` grid containing 8 rows (one for each University).
```
[ UNIMAS ]         🥇 [input: 5]   🥈 [input: 3]   🥉 [input: 2]
[ UITM Sarawak ]   🥇 [input: 4]   🥈 [input: 4]   🥉 [input: 3]
... (all 8)
[ Tombol Besar: SIMPAN KEDUDUKAN PINGAT ]
```

##### Tab 2 Wrapper: Pemenang Perlawanan (Match Winner Input)
A form to append a new live match result to Panel 7's "Pemenang Perlawanan" feed.
- **Pilih Sukan:** `<select>` (Bola Sepak, Bola Keranjang, etc.)
- **Peringkat:** `<input type="text" placeholder="Ctth: SEPARUH AKHIR / KUMPULAN A">`
- **Pasukan A:** `<select>` (List the 8 Unis)  |  **Skor A:** `<input type="number">`
- **Pasukan B:** `<select>` (List the 8 Unis)  |  **Skor B:** `<input type="number">`
- **Pemenang:** `<select>` (List the 8 Unis + "Seri")
- Button: `"TAMBAH REKOD PERLAWANAN"`

##### Tab 3 Wrapper: Media Laman Utama (Homepage Banner / Gallery Publisher)
A form that injects a new card into the **Panel 1 (Home) Sport Banners** or **Panel 11 Gallery**.
- **Pilih Destinasi:** `<select>` (Option A: "Banner Bawah Hero (Home)", Option B: "Galeri Utama")
- **URL Gambar:** `<input type="url" placeholder="https://placehold.co/600x400/0B1F3A/C8102E">`
- **Tajuk / Kapsyen:** `<input type="text" placeholder="Aksi mendebarkan Skuad Futsal...">`
- Button: `"TERBITKAN KE LAMAN AWAM"`

---

#### Admin CSS Rules to append:

```css
.admin-lock-screen {
  max-width: 420px;
  margin: 12vh auto 0;
  background: var(--navy);
  border: 2px solid var(--red);
  padding: 40px 30px;
  border-radius: var(--radius-lg);
  text-align: center;
  box-shadow: 0 10px 30px rgba(0,0,0,0.5);
}

.admin-workspace {
  background: white;
  border-radius: var(--radius-md);
  padding: 30px;
  color: var(--text-dark);
}

.admin-tab-nav {
  display: flex;
  gap: 10px;
  border-bottom: 2px solid var(--ice);
  margin-bottom: 24px;
  padding-bottom: 10px;
}

.admin-tab-btn {
  background: var(--ice);
  border: none;
  padding: 10px 20px;
  font-family: 'Inter', sans-serif;
  font-weight: 600;
  border-radius: var(--radius-sm);
  cursor: pointer;
}

.admin-tab-btn.active {
  background: var(--red);
  color: white;
}

.admin-input-grid {
  display: grid;
  grid-template-columns: 200px repeat(3, 1fr);
  gap: 12px;
  align-items: center;
  margin-bottom: 12px;
}

.admin-input-grid input[type="number"] {
  width: 100%;
  padding: 8px;
  border: 1px solid var(--text-muted);
  border-radius: var(--radius-sm);
  font-family: 'Roboto Mono', monospace;
  font-weight: 600;
}
```

---

#### The LocalStorage Data Engine (Crucial JS Instruction)

In your `<script>`, the AI must instantiate a master JSON object called `SukiptDataStore`:

```javascript
const defaultDB = {
  medals: [
    { name: "UNIMAS", gold: 5, silver: 3, bronze: 2 },
    { name: "UITM Sarawak", gold: 4, silver: 4, bronze: 3 },
    { name: "CURTIN Malaysia", gold: 3, silver: 2, bronze: 4 },
    { name: "UCTS", gold: 2, silver: 3, bronze: 2 },
    { name: "SWINBURNE Sarawak", gold: 1, silver: 2, bronze: 3 },
    { name: "POLISAS", gold: 1, silver: 1, bronze: 2 },
    { name: "POLIKU", gold: 0, silver: 2, bronze: 2 },
    { name: "KOPERASI", gold: 0, silver: 0, bronze: 1 }
  ],
  matches: [
    { sport: "Bola Sepak", stage: "FINAL", teamA: "UNIMAS", scoreA: 3, teamB: "UITM", scoreB: 1, winner: "UNIMAS" },
    { sport: "Bola Sepak", stage: "SEPARUH", teamA: "UNIMAS", scoreA: 2, teamB: "CURTIN", scoreB: 0, winner: "UNIMAS" }
  ],
  customBanners: [],
  customGallery: []
};
```

**The Data Lifecycle Rule:**
1. On `window.onload`, check `localStorage.getItem('sukipt_db')`. If it returns `null`, set it to `JSON.stringify(defaultDB)`.
2. Write three JS re-render functions: `renderPublicMedals()`, `renderPublicMatches()`, and `renderPublicMedia()`.
3. These functions grab `JSON.parse(localStorage.getItem('sukipt_db'))`, sort/format the arrays, and write them directly into the `.innerHTML` of `#public-medal-tbody`, `#public-match-results`, `#public-hero-banners`, and `#public-gallery-grid`.
4. When the Admin hits "Simpan" inside Tab 1, 2, or 3, grab the form inputs, update the parsed `localStorage` object, call `localStorage.setItem('sukipt_db', updatedJSON)`, and immediately trigger the `renderPublic...()` functions so the user sees the public panels update instantly.

---

## 5. Mobile Responsiveness

At `max-width: 900px`:
- Sidebar collapses to **bottom tab bar** (fixed bottom, horizontal, icon-only)
- Stage becomes **vertical scroll** instead of horizontal slide (`flex-direction: column`, `height: auto`)
- Each panel becomes `min-height: 100vh`, `width: 100%`, scrolls naturally
- Grid layouts collapse to 1–2 columns
- Hero diagonal becomes top/bottom split instead of left/right

```css
@media (max-width: 900px) {
  #sidebar {
    top: auto; bottom: 0; left: 0;
    width: 100%; height: 56px;
    flex-direction: row;
    justify-content: space-around;
    border-right: none;
    border-top: 3px solid var(--red);
    overflow-x: auto;
  }

  .sidebar-logo { display: none; }
  .nav-item { flex-direction: column; gap: 2px; padding: 8px 12px; font-size: 9px; }

  #stage {
    flex-direction: column;
    width: 100%;
    transform: none !important;
    transition: none;
    margin-left: 0;
    padding-bottom: 56px;
  }

  .panel {
    width: 100%;
    height: auto;
    min-height: 100vh;
    overflow-y: visible;
  }
}
```

On mobile, `goTo()` scrolls to the panel using `scrollIntoView({ behavior: 'smooth' })` instead of translating the stage.

---

## 6. Animations & Interactions

### 6.1 Panel Entry Animation
When navigating to a panel, animate its children in:
```css
.panel.entering .animate-in {
  animation: slide-up 0.5s ease forwards;
}

@keyframes slide-up {
  from { opacity: 0; transform: translateY(24px); }
  to   { opacity: 1; transform: translateY(0); }
}
```

Stagger with nth-child delays:
```css
.animate-in:nth-child(1) { animation-delay: 0.05s; }
.animate-in:nth-child(2) { animation-delay: 0.15s; }
.animate-in:nth-child(3) { animation-delay: 0.25s; }
/* etc. */
```

### 6.2 Keyboard Navigation
```javascript
document.addEventListener('keydown', (e) => {
  if (e.key === 'ArrowRight' && currentPanel < panels.length - 1) goTo(currentPanel + 1);
  if (e.key === 'ArrowLeft'  && currentPanel > 0)                  goTo(currentPanel - 1);
});
```

### 6.3 Touch/Swipe (Mobile horizontal swipe within a panel)
Since mobile is vertical, skip swipe. Add swipe only if implementing horizontal on mobile:
```javascript
let touchStartX = 0;
document.addEventListener('touchstart', e => { touchStartX = e.touches[0].clientX; });
document.addEventListener('touchend', e => {
  const dx = e.changedTouches[0].clientX - touchStartX;
  if (Math.abs(dx) > 50) dx < 0 ? goTo(currentPanel + 1) : goTo(currentPanel - 1);
});
```

### 6.4 Reduced Motion
```css
@media (prefers-reduced-motion: reduce) {
  #stage { transition: none; }
  .animate-in { animation: none; opacity: 1; }
  .ticker-inner { animation: none; }
}
```

---

## 7. Active State Logic

```javascript
function updateNavActive(index) {
  document.querySelectorAll('.nav-item').forEach((item, i) => {
    item.classList.toggle('active', i === index);
  });
}
```

Sidebar logo also links to panel 0 (Home) on click.

---

## 8. Diagonal Accent Motif (Repeated)

Every panel heading uses a subtle diagonal accent. Add after each `<h2>` panel heading:
```html
<div class="section-accent"></div>
```

```css
.section-accent {
  width: 64px;
  height: 5px;
  background: var(--red);
  margin: 8px 0 28px;
  position: relative;
}

.section-accent::after {
  content: '';
  position: absolute;
  right: -10px; top: 0;
  width: 5px; height: 5px;
  background: var(--gold);
}
```

This red bar + gold dot motif is lightweight but consistent — it echoes the hero diagonal in every panel without repeating the full treatment.

---

## 9. HTML Document Head

```html
<!DOCTYPE html>
<html lang="ms">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>SukIPT Sarawak 2026</title>
  <meta name="description" content="Laman rasmi SukIPT Sarawak 2026 — Sukan Institut Pengajian Tinggi Sarawak. 12 sukan, 8 universiti, Kuching Sarawak.">
  <meta property="og:title" content="SukIPT Sarawak 2026">
  <meta property="og:description" content="Bersaing. Bersatu. Berjaya.">

  <!-- Fonts -->
  <link rel="preconnect" href="[https://fonts.googleapis.com](https://fonts.googleapis.com)">
  <link href="[https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Inter:wght@400;500;600;700&family=Roboto+Mono:wght@400;600&display=swap](https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Inter:wght@400;500;600;700&family=Roboto+Mono:wght@400;600&display=swap)" rel="stylesheet">

  <!-- Icons -->
  <link rel="stylesheet" href="[https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css](https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css)">

  <!-- CSS embedded here -->
  <style>
    /* ALL CSS here — in order: reset → variables → layout → sidebar → panels → components → animations → responsive */
  </style>
</head>
```

---

## 10. Build Order for AI Agent

Execute in this exact order:

1. **Write the `<head>`** with meta, font links, icon CDN
2. **Write CSS variables block** (Section 2.1)
3. **Write global reset** (`*, body, html` — `margin:0; padding:0; box-sizing:border-box; overflow:hidden on body for desktop`)
4. **Write sidebar HTML + CSS** completely
5. **Write `#stage` layout CSS**
6. **Write Panel 1 (Home)** fully — HTML + any panel-specific CSS
7. **Write Panels 2–13** in sequence, each fully before moving to next
8. **Write all shared component CSS** (cards, tables, accordions, chips) — after all panels drafted, consolidate common styles
9. **Write JavaScript** — `goTo()`, nav logic, accordion, sport selectors, tab switching, counters, lightbox, keyboard nav, touch, resize handler
9.5 **Write the `localStorage` JSON hydration store.** Wire the public facing panels (1, 7 & 11) to pull their dynamic render states from this store. Wire the Panel 13 Admin Forms to push updates into this store.
10. **Final check:** Ensure no CSS class name collisions between panels; prefix panel-specific classes if needed (e.g. `.results-table` not `.table`)

---

## 11. CSS Architecture Notes

- **No `!important`** unless overriding a CDN default
- **Class naming:** BEM-lite — `block-element` (e.g. `.medal-table`, `.medal-table__rank`, `.nav-item`, `.sport-card`)
- **Z-index stack:**
  - Sidebar: `z-index: 1000`
  - Lightbox: `z-index: 9999`
  - Ticker: `z-index: 10`
  - Hero stripe: `z-index: 2`
  - Hero content: `z-index: 3`
- **Avoid margin collapsing issues:** use `padding` on panels, not `margin` between children where possible
- **Images:** Always set `display: block` on `<img>` and `width: 100%; height: 100%; object-fit: cover` inside fixed-height containers

---

## 12. Content — All Bahasa Malaysia

All visible text on the site must be in **Bahasa Malaysia** (Malay). Section headings, button labels, table headers, alt text, aria labels — all in BM. English is acceptable for:
- Proper nouns (university names, brand names)
- Technical sport terms with no direct BM equivalent (e.g. "e-Sukan", "petanque")
- Footer copyright line (bilingual acceptable)

**Key BM Terms Reference:**

| English | Bahasa Malaysia |
|---|---|
| Schedule | Jadual |
| Results | Keputusan |
| Participants | Peserta |
| Sports | Sukan |
| Committee | Jawatankuasa |
| Rules & Regulations | Peraturan & Undang-Undang |
| Venue | Lokasi / Venue |
| Gallery | Galeri |
| Medal Tally | Kedudukan Pingat |
| Match Winner | Pemenang Perlawanan |
| Gold / Silver / Bronze | Emas / Perak / Gangsa |
| Round | Pusingan |
| Group Stage | Peringkat Kumpulan |
| Semifinals | Separuh Akhir |
| Final | Perlawanan Akhir |
| Opening Ceremony | Majlis Perasmian |
| Closing Ceremony | Majlis Penutup |

---

*End of spec. Build `index.html` in its entirety. All panels are part of one single HTML file. No external CSS or JS files.*
```