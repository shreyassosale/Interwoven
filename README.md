<!DOCTYPE html>
<html lang="en">
<head>


<!-- ============================================
     PAGE SETUP
============================================ -->
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="Interwoven — a shared student portfolio exploring technology, ideas, creative work and everything in between.">
<meta name="theme-color" content="#090b10">

<title>Interwoven — A Student Portfolio</title>

<!-- Fonts -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=DM+Mono:wght@400;500&family=DM+Sans:wght@400;500;600;700;800;900&family=Playfair+Display:ital,wght@1,500;1,600&display=swap" rel="stylesheet">

<!-- ============================================
     CSS
============================================ -->
<style>

/* --------------------------------------------
   1. DESIGN VARIABLES
-------------------------------------------- */
:root {
  color-scheme: dark;

  --bg: #090b10;
  --surface: #10141d;
  --surface-2: #151b27;
  --surface-3: #1b2331;

  --text: #edf0f6;
  --muted: #9ba5b5;
  --faint: #687386;
  --line: #293244;

  --accent: #a7f36b;
  --accent-2: #8e9cff;
  --warm: #ff9b72;

  --mono: "DM Mono", monospace;
  --sans: "DM Sans", sans-serif;
  --serif: "Playfair Display", serif;

  --nav-h: 78px;
  --radius: 20px;
  --max: 1240px;
}


/* --------------------------------------------
   2. BASE STYLES
-------------------------------------------- */
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

html {
  scroll-behavior: smooth;
  scroll-padding-top: calc(var(--nav-h) + 20px);
}

body {
  background: var(--bg);
  color: var(--text);
  font-family: var(--sans);
  line-height: 1.6;
  overflow-x: hidden;
}

body::before {
  content: "";
  position: fixed;
  inset: 0;
  pointer-events: none;
  z-index: -1;
  opacity: .16;
  background-image: radial-gradient(#71809b 0.6px, transparent .6px);
  background-size: 22px 22px;
}

a {
  color: inherit;
  text-decoration: none;
}

button {
  font: inherit;
  color: inherit;
  cursor: pointer;
}

img {
  display: block;
  max-width: 100%;
}

::selection {
  background: var(--accent);
  color: #10140d;
}


/* --------------------------------------------
   3. ACCESSIBILITY
-------------------------------------------- */
.skip-link {
  position: fixed;
  top: -60px;
  left: 16px;
  z-index: 999;
  background: var(--accent);
  color: #10140d;
  padding: 10px 16px;
  border-radius: 8px;
}

.skip-link:focus {
  top: 12px;
}


/* --------------------------------------------
   4. PAGE PROGRESS BAR
-------------------------------------------- */
.progress {
  position: fixed;
  z-index: 200;
  top: 0;
  left: 0;
  height: 3px;
  width: 0;
  background: var(--accent);
}


/* --------------------------------------------
   5. NAVIGATION
-------------------------------------------- */
nav {
  height: var(--nav-h);
  position: sticky;
  top: 0;
  z-index: 100;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 max(4%, calc((100% - var(--max)) / 2));
  background: rgba(9, 11, 16, .86);
  backdrop-filter: blur(18px);
  border-bottom: 1px solid rgba(125, 140, 165, .16);
}

.brand {
  font-size: 23px;
  font-weight: 900;
  letter-spacing: -1.5px;
  line-height: 1;
}

.brand span {
  color: var(--accent);
}

.brand small {
  display: block;
  margin-top: 6px;
  font: 9px var(--mono);
  letter-spacing: 3px;
  color: var(--muted);
}

.navlinks {
  display: flex;
  align-items: center;
  gap: 25px;
}

.navlinks a,
.nav-cta {
  font: 10px var(--mono);
  letter-spacing: 1.5px;
  text-transform: uppercase;
  color: var(--muted);
  transition: .2s;
}

.navlinks a:hover,
.navlinks a.active {
  color: var(--accent);
}

.nav-actions {
  display: flex;
  align-items: center;
  gap: 10px;
}

.icon-btn,
.menu-btn {
  width: 40px;
  height: 40px;
  border: 1px solid var(--line);
  background: var(--surface);
  border-radius: 50%;
  display: grid;
  place-items: center;
  font-size: 17px;
  transition: .2s;
}

.icon-btn:hover,
.menu-btn:hover {
  border-color: var(--accent);
  color: var(--accent);
}

.nav-cta {
  padding: 12px 17px;
  border-radius: 30px;
  background: var(--accent);
  color: #10140d;
  font-weight: 500;
}

.menu-btn {
  display: none;
}


/* --------------------------------------------
   6. GENERAL LAYOUT
-------------------------------------------- */
.wrap {
  width: min(var(--max), 92%);
  margin: auto;
}

section {
  padding: 112px 0;
  scroll-margin-top: var(--nav-h);
}

.eyebrow {
  font: 10px var(--mono);
  letter-spacing: 2.5px;
  text-transform: uppercase;
  color: var(--muted);
}

.eyebrow b {
  color: var(--accent);
  font-weight: 400;
}

h2 {
  font-size: clamp(42px, 6vw, 76px);
  line-height: .98;
  letter-spacing: -4px;
  font-weight: 800;
  margin-top: 22px;
}

.section-head {
  display: flex;
  justify-content: space-between;
  align-items: end;
  gap: 30px;
  padding-bottom: 34px;
  margin-bottom: 36px;
  border-bottom: 1px solid var(--line);
}

.section-note {
  max-width: 340px;
  color: var(--muted);
  font-size: 15px;
  line-height: 1.8;
}


/* --------------------------------------------
   7. HERO SECTION
-------------------------------------------- */
.hero {
  min-height: calc(100svh - var(--nav-h));
  display: grid;
  grid-template-columns: 1.1fr .9fr;
  align-items: center;
  gap: 5%;
  padding-top: 72px;
  padding-bottom: 82px;
}

.hero-copy {
  padding: 25px 0;
}

.status {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  padding: 9px 14px;
  border: 1px solid var(--line);
  border-radius: 30px;
  font: 10px var(--mono);
  letter-spacing: 1.4px;
  color: var(--muted);
}

.status-dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: var(--accent);
  box-shadow: 0 0 14px var(--accent);
}

.hero h1 {
  font-size: clamp(65px, 10vw, 132px);
  line-height: .84;
  letter-spacing: -9px;
  font-weight: 900;
  margin: 34px 0 22px;
}

.hero h1 span {
  color: var(--accent);
}

.hero-tag {
  font: italic clamp(24px, 3vw, 38px) var(--serif);
  color: var(--accent-2);
  line-height: 1.3;
}

.hero-desc {
  max-width: 610px;
  color: #b5bdca;
  font-size: 17px;
  line-height: 1.9;
  margin-top: 25px;
}

.hero-meta {
  margin-top: 23px;
  font: 10px var(--mono);
  letter-spacing: 2px;
  color: var(--faint);
}

.hero-meta strong {
  color: var(--warm);
  font-weight: 400;
}

.hero-actions {
  display: flex;
  align-items: center;
  gap: 18px;
  flex-wrap: wrap;
  margin-top: 32px;
}

.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  padding: 14px 21px;
  border-radius: 40px;
  border: 1px solid var(--line);
  font: 10px var(--mono);
  letter-spacing: 1.4px;
  text-transform: uppercase;
  transition: .25s;
}

.btn-primary {
  background: var(--accent);
  border-color: var(--accent);
  color: #10140d;
  font-weight: 500;
}

.btn:hover {
  transform: translateY(-3px);
  border-color: var(--accent);
}

.btn-primary:hover {
  background: #c0ff91;
}


/* --------------------------------------------
   8. HERO VISUAL
-------------------------------------------- */
.hero-visual {
  min-height: 530px;
  position: relative;
  border: 1px solid #303a4c;
  border-radius: 28px;
  overflow: hidden;
  background: linear-gradient(145deg, #1b2940, #101722 60%, #1a2030);
  isolation: isolate;
}

.hero-visual::before,
.hero-visual::after {
  content: "";
  position: absolute;
  border-radius: 50%;
  filter: blur(1px);
  z-index: -1;
}

.hero-visual::before {
  width: 380px;
  height: 380px;
  right: -80px;
  top: -90px;
  background: radial-gradient(circle at 35% 35%, rgba(167, 243, 107, .7), rgba(142, 156, 255, .12) 55%, transparent 70%);
}

.hero-visual::after {
  width: 340px;
  height: 340px;
  left: -100px;
  bottom: -100px;
  background: radial-gradient(circle, rgba(255, 155, 114, .25), transparent 70%);
}

.visual-grid {
  position: absolute;
  inset: 0;
  background-image:
    linear-gradient(rgba(180, 195, 220, .07) 1px, transparent 1px),
    linear-gradient(90deg, rgba(180, 195, 220, .07) 1px, transparent 1px);
  background-size: 38px 38px;
  mask-image: linear-gradient(to bottom, black, transparent);
}

.visual-label {
  position: absolute;
  top: 25px;
  left: 27px;
  font: 10px var(--mono);
  letter-spacing: 2px;
  color: #b9c3d3;
}

.visual-index {
  position: absolute;
  right: 27px;
  top: 25px;
  font: 10px var(--mono);
  color: var(--accent);
}

.orbit {
  position: absolute;
  width: min(70%, 350px);
  aspect-ratio: 1;
  border: 1px solid rgba(167, 243, 107, .4);
  border-radius: 50%;
  left: 50%;
  top: 48%;
  transform: translate(-50%, -50%);
  animation: rotate 28s linear infinite;
}

.orbit::before,
.orbit::after {
  content: "";
  position: absolute;
  border: 1px solid rgba(142, 156, 255, .45);
  border-radius: 50%;
  inset: 12%;
  transform: rotate(55deg) scaleX(.55);
}

.orbit::after {
  inset: 25%;
  transform: rotate(-35deg) scaleX(.65);
  border-color: rgba(255, 155, 114, .45);
}

.orbit-core {
  position: absolute;
  left: 50%;
  top: 48%;
  transform: translate(-50%, -50%);
  width: 116px;
  height: 116px;
  border-radius: 32px;
  display: grid;
  place-items: center;
  background: linear-gradient(145deg, #c4ff91, #78b94d);
  color: #10140d;
  font-size: 42px;
  box-shadow: 0 0 80px rgba(167, 243, 107, .25);
}

.orbit-dot {
  position: absolute;
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: var(--warm);
  top: 14%;
  left: 25%;
  box-shadow: 0 0 20px var(--warm);
}

.visual-bottom {
  position: absolute;
  bottom: 25px;
  left: 27px;
  right: 27px;
  display: flex;
  justify-content: space-between;
  align-items: end;
  font: 10px var(--mono);
  letter-spacing: 1.5px;
  color: #aab4c5;
}

.visual-bottom strong {
  display: block;
  color: var(--text);
  font: 600 20px var(--sans);
  letter-spacing: -.5px;
  margin-top: 5px;
}

.float-note {
  position: absolute;
  right: 20px;
  bottom: 100px;
  padding: 13px 16px;
  background: rgba(9, 11, 16, .8);
  border: 1px solid #3b4659;
  border-radius: 12px;
  font: 10px var(--mono);
  color: var(--accent);
  backdrop-filter: blur(10px);
}


/* --------------------------------------------
   9. MARQUEE
-------------------------------------------- */
.marquee {
  overflow: hidden;
  border-block: 1px solid var(--line);
  background: #0d1119;
  padding: 19px 0;
  white-space: nowrap;
}

.marquee-track {
  display: inline-flex;
  align-items: center;
  animation: marquee 32s linear infinite;
}

.marquee span {
  font: 700 17px var(--sans);
  letter-spacing: 1px;
  margin: 0 25px;
  color: #c4cbd6;
}

.marquee i {
  font-style: normal;
  color: var(--accent);
  font-size: 18px;
}

@keyframes marquee {
  to {
    transform: translateX(-50%);
  }
}

@keyframes rotate {
  to {
    transform: translate(-50%, -50%) rotate(360deg);
  }
}


/* --------------------------------------------
   10. JOURNEY / TIMELINE
-------------------------------------------- */
.filters {
  display: flex;
  gap: 9px;
  flex-wrap: wrap;
  margin-bottom: 26px;
}

.filter {
  border: 1px solid var(--line);
  border-radius: 30px;
  padding: 10px 15px;
  background: transparent;
  color: var(--muted);
  font: 9px var(--mono);
  letter-spacing: 1px;
  transition: .2s;
}

.filter:hover,
.filter.active {
  background: var(--accent);
  color: #10140d;
  border-color: var(--accent);
}

.timeline {
  border-top: 1px solid var(--line);
}

.entry {
  display: grid;
  grid-template-columns: 55px 1fr auto 42px;
  gap: 22px;
  align-items: center;
  padding: 25px 0;
  border-bottom: 1px solid var(--line);
}

.entry-num {
  font: 11px var(--mono);
  color: var(--faint);
}

.entry h3 {
  font-size: clamp(18px, 2.5vw, 27px);
  letter-spacing: -.8px;
  font-weight: 700;
}

.entry small {
  display: block;
  margin-top: 5px;
  font: 9px var(--mono);
  letter-spacing: 1.4px;
  color: var(--muted);
}

.entry-cat {
  font: 9px var(--mono);
  letter-spacing: 1.3px;
  color: var(--muted);
  white-space: nowrap;
}

.entry-cat::before {
  content: "";
  display: inline-block;
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: var(--accent-2);
  margin: 0 9px 1px 0;
}

.expand {
  width: 38px;
  height: 38px;
  border: 1px solid var(--line);
  border-radius: 50%;
  background: transparent;
  font-size: 20px;
  color: var(--muted);
  transition: .2s;
}

.expand:hover {
  background: var(--accent);
  color: #10140d;
  border-color: var(--accent);
}

.entry-details {
  grid-column: 2 / 5;
  display: none;
  max-width: 760px;
  padding: 0 0 8px;
  color: var(--muted);
  font-size: 14px;
  line-height: 1.85;
}

.entry.open .entry-details {
  display: block;
}

.entry.hidden {
  display: none;
}


/* --------------------------------------------
   11. WORK / PROJECT CAROUSEL
-------------------------------------------- */
.work-section {
  background: linear-gradient(180deg, #0d1119, #0a0d13);
  border-block: 1px solid var(--line);
}

.work-head {
  display: flex;
  justify-content: space-between;
  align-items: end;
  gap: 25px;
}

.work-head p {
  max-width: 390px;
  color: var(--muted);
  line-height: 1.8;
}

.carousel-controls {
  display: flex;
  gap: 9px;
  margin-top: 20px;
}

.carousel-controls button {
  width: 42px;
  height: 42px;
  border: 1px solid var(--line);
  border-radius: 50%;
  background: var(--surface);
  font-size: 18px;
}

.carousel-controls button:hover {
  border-color: var(--accent);
  color: var(--accent);
}

.work-track {
  display: grid;
  grid-auto-flow: column;
  grid-auto-columns: calc(33.333% - 16px);
  gap: 22px;
  overflow-x: auto;
  scroll-snap-type: x mandatory;
  scrollbar-width: none;
  margin-top: 45px;
  padding-bottom: 8px;
}

.work-track::-webkit-scrollbar {
  display: none;
}

.work-card {
  scroll-snap-align: start;
  background: var(--surface);
  border: 1px solid var(--line);
  border-radius: 17px;
  overflow: hidden;
  transition: .25s;
}

.work-card:hover {
  transform: translateY(-6px);
  border-color: #58667e;
}

.card-art {
  height: 205px;
  display: grid;
  place-items: center;
  position: relative;
  overflow: hidden;
  background: linear-gradient(135deg, #1d2b40, #111a28);
}

.card-art::before {
  content: "";
  position: absolute;
  width: 180px;
  height: 180px;
  border: 1px solid rgba(167, 243, 107, .45);
  border-radius: 50%;
  box-shadow:
    0 0 0 25px rgba(167, 243, 107, .04),
    0 0 0 50px rgba(167, 243, 107, .025);
}

.card-art span {
  font-size: 53px;
  z-index: 1;
  color: var(--accent);
}

.card-art.purple {
  background: linear-gradient(135deg, #29223d, #121522);
}

.card-art.orange {
  background: linear-gradient(135deg, #38251f, #171820);
}

.card-art.blue {
  background: linear-gradient(135deg, #1b3040, #121722);
}

.card-content {
  padding: 23px;
}

.card-content small {
  font: 9px var(--mono);
  letter-spacing: 1.5px;
  color: var(--accent);
}

.card-content h3 {
  font-size: 22px;
  letter-spacing: -.7px;
  margin: 10px 0;
}

.card-content p {
  font-size: 13px;
  line-height: 1.8;
  color: var(--muted);
}

.card-status {
  display: inline-block;
  margin-top: 18px;
  padding: 6px 9px;
  border: 1px solid var(--line);
  border-radius: 20px;
  font: 8px var(--mono);
  letter-spacing: 1px;
  color: var(--muted);
}


/* --------------------------------------------
   12. WRITING SECTION
-------------------------------------------- */
.writing-feature {
  display: grid;
  grid-template-columns: .9fr 1.1fr;
  gap: 7%;
  align-items: center;
  margin-top: 50px;
}

.writing-art {
  min-height: 390px;
  border: 1px solid var(--line);
  border-radius: 20px;
  position: relative;
  overflow: hidden;
  background: linear-gradient(145deg, #202a3d, #111722);
  display: grid;
  place-items: center;
}

.writing-art::before {
  content: "";
  position: absolute;
  width: 260px;
  height: 260px;
  border: 1px solid rgba(142, 156, 255, .55);
  border-radius: 50%;
  box-shadow:
    0 0 0 35px rgba(142, 156, 255, .05),
    0 0 0 70px rgba(142, 156, 255, .03);
}

.writing-art span {
  font: italic 90px var(--serif);
  color: var(--accent);
  z-index: 1;
}

.writing-content small {
  font: 9px var(--mono);
  letter-spacing: 2px;
  color: var(--accent-2);
}

.writing-content h3 {
  font-size: clamp(32px, 4.5vw, 55px);
  line-height: 1.08;
  letter-spacing: -2px;
  margin: 18px 0;
}

.writing-content p {
  color: var(--muted);
  font-size: 15px;
  line-height: 1.9;
  margin-bottom: 24px;
}


/* --------------------------------------------
   13. OFF-CLOCK SECTION
-------------------------------------------- */
.off-section {
  background: #0d1119;
  border-block: 1px solid var(--line);
}

.off-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 17px;
  margin-top: 42px;
}

.off-card {
  padding: 27px;
  border: 1px solid var(--line);
  border-radius: 16px;
  background: var(--surface);
  min-height: 190px;
}

.off-card .symbol {
  font-size: 27px;
  color: var(--accent);
}

.off-card h3 {
  font-size: 20px;
  margin: 14px 0 7px;
}

.off-card p {
  font-size: 13px;
  line-height: 1.8;
  color: var(--muted);
}


/* --------------------------------------------
   14. ABOUT SECTION
-------------------------------------------- */
.about-grid {
  display: grid;
  grid-template-columns: .85fr 1.15fr;
  gap: 7%;
  margin-top: 45px;
}

.glance {
  border: 1px solid var(--line);
  border-radius: 17px;
  padding: 26px;
  background: var(--surface);
}

.glance-title {
  font: 9px var(--mono);
  letter-spacing: 2px;
  color: var(--muted);
  margin-bottom: 10px;
}

.glance-row {
  display: flex;
  justify-content: space-between;
  gap: 15px;
  padding: 16px 0;
  border-bottom: 1px solid var(--line);
  font-size: 13px;
}

.glance-row:last-child {
  border: 0;
}

.glance-row span:first-child {
  font: 9px var(--mono);
  letter-spacing: 1px;
  color: var(--muted);
}

.glance-row span:last-child {
  text-align: right;
}

.about-quote {
  font: italic clamp(27px, 3.5vw, 43px) / 1.35 var(--serif);
  color: #e2e8f1;
}

.about-quote em {
  color: var(--accent);
  font-style: italic;
}

.about-description {
  margin-top: 22px;
  color: var(--muted);
  font-size: 14px;
  line-height: 1.9;
}


/* --------------------------------------------
   15. CONTACT SECTION
-------------------------------------------- */
.contact {
  padding: 105px 0 25px;
  background: #07090e;
  border-top: 1px solid var(--line);
}

.contact h2 {
  font-size: clamp(55px, 10vw, 120px);
  letter-spacing: -7px;
  line-height: .9;
}

.contact h2 em {
  font: italic .95em var(--serif);
  color: var(--accent);
  text-transform: none;
}

.contact-grid {
  display: grid;
  grid-template-columns: 1.2fr .8fr;
  gap: 10%;
  border-top: 1px solid var(--line);
  margin-top: 55px;
  padding: 38px 0;
}

.contact-grid p {
  max-width: 490px;
  color: var(--muted);
  font-size: 15px;
  line-height: 1.9;
}

.email {
  display: inline-block;
  margin-top: 23px;
  font-size: clamp(20px, 3vw, 32px);
  font-weight: 800;
  letter-spacing: -1px;
  word-break: break-word;
}

.email:hover {
  color: var(--accent);
}

.socials a {
  display: flex;
  justify-content: space-between;
  padding: 13px 0;
  border-bottom: 1px solid var(--line);
  color: #cbd2dd;
}

.socials a:hover {
  color: var(--accent);
}

footer {
  display: flex;
  justify-content: space-between;
  gap: 20px;
  border-top: 1px solid var(--line);
  padding: 23px 0;
  color: var(--faint);
  font: 9px var(--mono);
  letter-spacing: 1px;
}


/* --------------------------------------------
   16. FLOATING ELEMENTS
-------------------------------------------- */
.back-top {
  position: fixed;
  right: 22px;
  bottom: 22px;
  width: 42px;
  height: 42px;
  border-radius: 50%;
  border: 1px solid var(--line);
  background: var(--surface-2);
  display: grid;
  place-items: center;
  opacity: 0;
  pointer-events: none;
  transition: .2s;
  z-index: 50;
}

.back-top.show {
  opacity: 1;
  pointer-events: auto;
}

.reveal {
  opacity: 0;
  transform: translateY(22px);
  transition: opacity .7s ease, transform .7s ease;
}

.reveal.visible {
  opacity: 1;
  transform: none;
}

.toast {
  position: fixed;
  bottom: 25px;
  left: 50%;
  transform: translate(-50%, 20px);
  padding: 11px 17px;
  border-radius: 30px;
  background: var(--accent);
  color: #10140d;
  font: 10px var(--mono);
  opacity: 0;
  pointer-events: none;
  transition: .25s;
  z-index: 300;
}

.toast.show {
  opacity: 1;
  transform: translate(-50%, 0);
}


/* --------------------------------------------
   17. TABLET RESPONSIVENESS
-------------------------------------------- */
@media (max-width: 900px) {

  .navlinks {
    gap: 14px;
  }

  .navlinks a {
    font-size: 9px;
  }

  .hero {
    grid-template-columns: 1fr .85fr;
    gap: 3%;
  }

  .hero-visual {
    min-height: 450px;
  }

  .work-track {
    grid-auto-columns: calc(50% - 11px);
  }
}


/* --------------------------------------------
   18. MOBILE RESPONSIVENESS
-------------------------------------------- */
@media (max-width: 700px) {

  :root {
    --nav-h: 68px;
  }

  nav {
    padding: 0 4%;
  }

  .menu-btn {
    display: grid;
  }

  .nav-cta {
    display: none;
  }

  .navlinks {
    display: none;
    position: absolute;
    top: var(--nav-h);
    left: 0;
    right: 0;
    padding: 20px 5% 25px;
    background: rgba(9, 11, 16, .98);
    border-bottom: 1px solid var(--line);
    flex-direction: column;
    align-items: flex-start;
    gap: 20px;
  }

  .navlinks.open {
    display: flex;
  }

  .navlinks a {
    font-size: 11px;
  }

  section {
    padding: 80px 0;
  }

  .hero {
    grid-template-columns: 1fr;
    padding-top: 55px;
    gap: 35px;
  }

  .hero h1 {
    letter-spacing: -6px;
  }

  .hero-visual {
    min-height: 390px;
  }

  .section-head,
  .work-head {
    align-items: flex-start;
    flex-direction: column;
  }

  .entry {
    grid-template-columns: 32px 1fr 38px;
    gap: 10px;
  }

  .entry-cat {
    display: none;
  }

  .entry-details {
    grid-column: 2 / 4;
  }

  .work-track {
    grid-auto-columns: 85%;
  }

  .writing-feature,
  .about-grid,
  .contact-grid {
    grid-template-columns: 1fr;
  }

  .writing-art {
    min-height: 300px;
  }

  .off-grid {
    grid-template-columns: 1fr 1fr;
  }

  h2 {
    letter-spacing: -2.5px;
  }

  .contact h2 {
    letter-spacing: -4px;
  }
}


/* --------------------------------------------
   19. SMALL PHONE RESPONSIVENESS
-------------------------------------------- */
@media (max-width: 430px) {

  .off-grid {
    grid-template-columns: 1fr;
  }

  .hero h1 {
    font-size: 61px;
    letter-spacing: -5px;
  }

  .hero-visual {
    min-height: 340px;
  }

  .visual-bottom {
    font-size: 8px;
  }

  footer {
    flex-direction: column;
  }
}


/* --------------------------------------------
   20. REDUCED MOTION
-------------------------------------------- */
@media (prefers-reduced-motion: reduce) {

  *,
  *::before,
  *::after {
    scroll-behavior: auto !important;
    animation-duration: .01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: .01ms !important;
  }

  .reveal {
    opacity: 1;
    transform: none;
  }
}

</style>
</head>


<!-- ============================================
     PAGE CONTENT
============================================ -->
<body>

<a class="skip-link" href="#main">Skip to content</a>

<div class="progress" id="progress"></div>


<!-- ============================================
     NAVIGATION
============================================ -->
<nav aria-label="Main navigation">

  <a class="brand" href="#home">
    interwoven<span>.</span>
    <small>A SHARED STUDENT PORTFOLIO</small>
  </a>

  <div class="navlinks" id="navlinks">
    <a href="#journey">01 Journey</a>
    <a href="#work">02 Work</a>
    <a href="#writing">03 Writing</a>
    <a href="#offclock">04 Off-clock</a>
    <a href="#about">05 About</a>
  </div>

  <div class="nav-actions">
    <a class="nav-cta" href="#contact">Let's connect ↗</a>

    <button
      class="menu-btn"
      id="menuBtn"
      aria-label="Open navigation"
      aria-expanded="false"
    >
      ☰
    </button>
  </div>

</nav>


<main id="main">


<!-- ============================================
     HERO
============================================ -->
<section class="hero wrap" id="home">

  <div class="hero-copy">

    <div class="status">
      <span class="status-dot"></span>
      TWO MINDS · MANY THREADS · ALWAYS LEARNING
    </div>

    <h1>
      INTER<br>
      WOVEN<span>.</span>
    </h1>

    <div class="hero-tag">
      Different interests. Shared curiosity.
    </div>

    <p class="hero-desc">
      A small corner of the internet where technology meets creativity,
      questions become experiments, and the work-in-progress is part of the
      story. We’re Shreya and Sashmitha — students figuring things out,
      building along the way, and documenting what we learn.
    </p>

    <div class="hero-meta">
      RV UNIVERSITY &nbsp;|&nbsp;
      <strong>COMPUTER APPLICATIONS · 2026</strong>
    </div>

    <div class="hero-actions">
      <a class="btn btn-primary" href="#work">Explore our work ↘</a>
      <a class="btn" href="#about">Get to know us ↗</a>
    </div>

  </div>

  <div
    class="hero-visual"
    aria-label="Abstract orbital artwork representing connected ideas"
  >
    <div class="visual-grid"></div>

    <div class="visual-label">A STUDY IN CONNECTIONS / 001</div>
    <div class="visual-index">EST. 2026</div>

    <div class="orbit">
      <span class="orbit-dot"></span>
    </div>

    <div class="orbit-core">✳</div>

    <div class="float-note">IDEAS IN MOTION ↗</div>

    <div class="visual-bottom">
      <div>
        BUILT THREAD<br>
        <strong>by thread.</strong>
      </div>

      <div>
        01 — 02<br>
        PEOPLE / PERSPECTIVES
      </div>
    </div>

  </div>

</section>


<!-- ============================================
     MARQUEE
============================================ -->
<div class="marquee" aria-label="Areas of interest">

  <div class="marquee-track">
    <span>COMPUTING</span><i>✳</i>
    <span>CREATIVITY</span><i>✳</i>
    <span>AI & AUTOMATION</span><i>✳</i>
    <span>HUMAN BEHAVIOUR</span><i>✳</i>
    <span>DESIGN</span><i>✳</i>
    <span>IDEAS</span><i>✳</i>

    <span>COMPUTING</span><i>✳</i>
    <span>CREATIVITY</span><i>✳</i>
    <span>AI & AUTOMATION</span><i>✳</i>
    <span>HUMAN BEHAVIOUR</span><i>✳</i>
    <span>DESIGN</span><i>✳</i>
    <span>IDEAS</span><i>✳</i>
  </div>

</div>


<!-- ============================================
     01 — JOURNEY
============================================ -->
<section class="wrap" id="journey">

  <div class="section-head reveal">
    <div>
      <div class="eyebrow"><b>01</b> — THE JOURNEY</div>
      <h2>IN THE<br>MAKING.</h2>
    </div>

    <p class="section-note">
      Not a list of invented achievements. A living record of what we’re
      learning, trying, building and still working through.
    </p>
  </div>

  <!-- Filters -->
  <div class="filters" role="group" aria-label="Filter journey entries">
    <button class="filter active" data-filter="all" aria-pressed="true">
      Everything
    </button>

    <button class="filter" data-filter="learning" aria-pressed="false">
      Learning
    </button>

    <button class="filter" data-filter="experience" aria-pressed="false">
      Experience
    </button>

    <button class="filter" data-filter="building" aria-pressed="false">
      Building
    </button>
  </div>

  <!-- Timeline -->
  <div class="timeline">

    <!-- Entry 1 -->
    <article class="entry reveal" data-category="experience">
      <div class="entry-num">01</div>

      <div>
        <h3>Microsoft CSR · AI Innovation for Social Impact</h3>
        <small>SASHMITHA · TECHNICAL INTERN · 2026</small>
      </div>

      <div class="entry-cat">EXPERIENCE</div>

      <button
        class="expand"
        aria-label="Expand Microsoft internship details"
        aria-expanded="false"
      >
        +
      </button>

      <div class="entry-details">
        Working across learning initiatives and social-impact projects —
        including course coordination on Skill India Digital, Microsoft Learn
        pathways, and research support connected to HelpAge India. This is an
        ongoing learning experience, not a claim of a finished product.
      </div>
    </article>

    <!-- Entry 2 -->
    <article class="entry reveal" data-category="building">
      <div class="entry-num">02</div>

      <div>
        <h3>GeoAI & drone imagery exploration</h3>
        <small>SASHMITHA · RESEARCH-ORIENTED PROJECT · IN PROGRESS</small>
      </div>

      <div class="entry-cat">BUILDING</div>

      <button
        class="expand"
        aria-label="Expand GeoAI project details"
        aria-expanded="false"
      >
        +
      </button>

      <div class="entry-details">
        Exploring how multispectral drone imagery, field data and
        machine-learning workflows can support image classification on Azure.
        The prototype is a work in progress; methods and results will be added
        as they are validated.
      </div>
    </article>

    <!-- Entry 3 -->
    <article class="entry reveal" data-category="building">
      <div class="entry-num">03</div>

      <div>
        <h3>Interwoven — this portfolio</h3>
        <small>SHARED PROJECT · HTML · CSS · JAVASCRIPT</small>
      </div>

      <div class="entry-cat">BUILDING</div>

      <button
        class="expand"
        aria-label="Expand portfolio details"
        aria-expanded="false"
      >
        +
      </button>

      <div class="entry-details">
        A shared digital portfolio designed to bring projects, interests,
        writing and personal context into one place. Built as a responsive,
        single-page front-end project with interactive navigation, filters,
        expandable entries and a project carousel.
      </div>
    </article>

    <!-- Entry 4 -->
    <article class="entry reveal" data-category="learning">
      <div class="entry-num">04</div>

      <div>
        <h3>Learning the foundations of computing</h3>
        <small>SHARED · BCA · RV UNIVERSITY</small>
      </div>

      <div class="entry-cat">LEARNING</div>

      <button
        class="expand"
        aria-label="Expand learning details"
        aria-expanded="false"
      >
        +
      </button>

      <div class="entry-details">
        From programming and web development to systems, data and mathematics —
        building a foundation by understanding how things work, not just how
        to use them.
      </div>
    </article>

    <!-- Entry 5 -->
    <article class="entry reveal" data-category="experience">
      <div class="entry-num">05</div>

      <div>
        <h3>Social-impact learning & outreach</h3>
        <small>SASHMITHA · HELPAGE INDIA COLLABORATION · 2026</small>
      </div>

      <div class="entry-cat">EXPERIENCE</div>

      <button
        class="expand"
        aria-label="Expand social impact details"
        aria-expanded="false"
      >
        +
      </button>

      <div class="entry-details">
        Supporting outreach and research activities connected to senior-citizen
        wellbeing and technology for social impact. The focus is on
        understanding real needs before proposing solutions.
      </div>
    </article>

  </div>

</section>


<!-- ============================================
     02 — SELECTED WORK
============================================ -->
<section class="work-section" id="work">

  <div class="wrap">

    <div class="work-head reveal">

      <div>
        <div class="eyebrow"><b>02</b> — SELECTED WORK</div>
        <h2>IDEAS, MADE<br>TANGIBLE.</h2>
      </div>

      <div>
        <p>
          A few projects and explorations. Some are active builds; others are
          learning-in-public experiments. We’ll keep adding evidence, outcomes
          and links as they become available.
        </p>

        <div class="carousel-controls">
          <button id="prev" aria-label="Previous projects">←</button>
          <button id="next" aria-label="Next projects">→</button>
        </div>
      </div>

    </div>

    <!-- Project cards -->
    <div
      class="work-track"
      id="workTrack"
      tabindex="0"
      aria-label="Project cards"
    >

      <!-- Card 1 -->
      <article class="work-card">
        <div class="card-art"><span>⌘</span></div>

        <div class="card-content">
          <small>01 / WEB DEVELOPMENT</small>
          <h3>Interwoven</h3>
          <p>
            A responsive portfolio that connects people, projects, writing and
            interests through one visual identity.
          </p>
          <span class="card-status">ACTIVE BUILD · FRONT-END</span>
        </div>
      </article>

      <!-- Card 2 -->
      <article class="work-card">
        <div class="card-art purple"><span>◉</span></div>

        <div class="card-content">
          <small>02 / GEOAI · EXPLORATION</small>
          <h3>Drone imagery classification</h3>
          <p>
            Exploring a workflow for classifying multispectral imagery with
            Azure, machine learning and field context.
          </p>
          <span class="card-status">IN PROGRESS · PROTOTYPE</span>
        </div>
      </article>

      <!-- Card 3 -->
      <article class="work-card">
        <div class="card-art orange"><span>↗</span></div>

        <div class="card-content">
          <small>03 / SOCIAL IMPACT</small>
          <h3>Learning & outreach workflows</h3>
          <p>
            Supporting digital learning and social-impact coordination through
            structured information and practical tools.
          </p>
          <span class="card-status">EXPERIENCE · ITERATING</span>
        </div>
      </article>

      <!-- Card 4 -->
      <article class="work-card">
        <div class="card-art blue"><span>⌁</span></div>

        <div class="card-content">
          <small>04 / PERSONAL RESEARCH</small>
          <h3>Questions worth following</h3>
          <p>
            An evolving collection of questions around technology, human
            behaviour, learning and the way we live.
          </p>
          <span class="card-status">ONGOING EXPLORATION</span>
        </div>
      </article>

    </div>

  </div>

</section>


<!-- ============================================
     03 — WRITING
============================================ -->
<section class="wrap" id="writing">

  <div class="eyebrow reveal">
    <b>03</b> — NOTES & REFLECTIONS
  </div>

  <h2 class="reveal">
    THOUGHTS THAT<br>
    DON’T FIT IN A CV.
  </h2>

  <div class="writing-feature reveal">

    <div class="writing-art" aria-hidden="true">
      <span>“</span>
    </div>

    <div class="writing-content">
      <small>WRITING · QUESTIONS · OBSERVATIONS</small>

      <h3>
        Are we living — or just managing our lives?
      </h3>

      <p>
        A question about routines, ambition, attention and the strange feeling
        of being busy without always feeling present. This space is for essays
        that begin with curiosity rather than a conclusion.
      </p>

      <a
        class="btn"
        href="mailto:sashmithasoniyaravi@gmail.com?subject=Interwoven%20%E2%80%94%20Writing"
      >
        Talk about an idea ↗
      </a>
    </div>

  </div>

</section>


<!-- ============================================
     04 — OFF THE CLOCK
============================================ -->
<section class="off-section" id="offclock">

  <div class="wrap">

    <div class="eyebrow reveal">
      <b>04</b> — OFF THE CLOCK
    </div>

    <h2 class="reveal">
      THE REST OF<br>
      THE STORY.
    </h2>

    <div class="off-grid">

      <article class="off-card reveal">
        <div class="symbol">✳</div>
        <h3>Art & expression</h3>
        <p>
          Dance, music, photography and the satisfaction of making something
          simply because it matters.
        </p>
      </article>

      <article class="off-card reveal">
        <div class="symbol">⌂</div>
        <h3>Ideas & inner life</h3>
        <p>
          Philosophy, psychology, books and questions about what it means to
          be human.
        </p>
      </article>

      <article class="off-card reveal">
        <div class="symbol">☼</div>
        <h3>Outside the screen</h3>
        <p>
          Nature, travel, quiet places and conversations that open up a
          different perspective.
        </p>
      </article>

    </div>

  </div>

</section>


<!-- ============================================
     05 — ABOUT
============================================ -->
<section class="wrap" id="about">

  <div class="eyebrow reveal">
    <b>05</b> — A LITTLE CONTEXT
  </div>

  <h2 class="reveal">
    CURIOUS BY<br>
    DEFAULT.
  </h2>

  <div class="about-grid reveal">

    <div>
      <div class="glance">
        <div class="glance-title">AT A GLANCE</div>

        <div class="glance-row">
          <span>PEOPLE</span>
          <span>Shreya & Sashmitha</span>
        </div>

        <div class="glance-row">
          <span>STUDYING</span>
          <span>BCA · RV University</span>
        </div>

        <div class="glance-row">
          <span>INTERESTS</span>
          <span>Technology · Ideas · Creativity</span>
        </div>

        <div class="glance-row">
          <span>BUILDING</span>
          <span>Interwoven</span>
        </div>

        <div class="glance-row">
          <span>BASED IN</span>
          <span>Bengaluru, India</span>
        </div>
      </div>
    </div>

    <div>
      <div class="about-quote">
        “We’re not trying to look like we have it all figured out. We’re here
        to <em>learn, make, question</em> and get a little better with every
        iteration.”
      </div>

      <p class="about-description">
        Interwoven is a shared space, but not a claim that we have identical
        experiences. Some work belongs to one person; some belongs to both.
        We’ll label it clearly, give credit where it’s due, and let the
        portfolio grow with the work.
      </p>
    </div>

  </div>

</section>


<!-- ============================================
     CONTACT
============================================ -->
<section class="contact" id="contact">

  <div class="wrap">

    <div class="eyebrow">
      ELSEWHERE · LET’S CONNECT
    </div>

    <h2>
      HAVE A<br>
      <em>good question?</em>
    </h2>

    <div class="contact-grid">

      <div>
        <p>
          Have a project, collaboration, opportunity or an interesting
          question? We’re always glad to connect with people who are curious
          and thoughtful about what they build.
        </p>

        <a class="email" href="mailto:sashmithasoniyaravi@gmail.com">
          sashmithasoniyaravi@gmail.com ↗
        </a>

        <div style="margin-top: 16px;">
          <button class="btn" id="copyEmail" type="button">
            Copy email address ⧉
          </button>
        </div>
      </div>

      <div class="socials">
        <div class="eyebrow">FIND US ONLINE</div>

        <a href="https://github.com/" target="_blank" rel="noopener noreferrer">
          GitHub <span>↗</span>
        </a>

        <a href="https://www.linkedin.com/" target="_blank" rel="noopener noreferrer">
          LinkedIn <span>↗</span>
        </a>
      </div>

    </div>

    <footer>
      <span>
        © <span id="year"></span> SHREYA & SASHMITHA ·
        BUILT THREAD BY THREAD
      </span>

      <span>
        MADE WITH HTML · CSS · JAVASCRIPT
      </span>
    </footer>

  </div>

</section>


</main>


<!-- ============================================
     FLOATING UI
============================================ -->
<button class="back-top" id="backTop" aria-label="Back to top">
  ↑
</button>

<div class="toast" id="toast" role="status" aria-live="polite">
  Email copied
</div>


<!-- ============================================
     JAVASCRIPT
============================================ -->
<script>
"use strict";


/* --------------------------------------------
   1. MOBILE NAVIGATION
-------------------------------------------- */
const menuBtn = document.getElementById("menuBtn");
const navlinks = document.getElementById("navlinks");

menuBtn.addEventListener("click", () => {
  const isOpen = navlinks.classList.toggle("open");

  menuBtn.setAttribute("aria-expanded", String(isOpen));
  menuBtn.setAttribute(
    "aria-label",
    isOpen ? "Close navigation" : "Open navigation"
  );

  menuBtn.textContent = isOpen ? "×" : "☰";
});

navlinks.querySelectorAll("a").forEach((link) => {
  link.addEventListener("click", () => {
    navlinks.classList.remove("open");

    menuBtn.setAttribute("aria-expanded", "false");
    menuBtn.setAttribute("aria-label", "Open navigation");
    menuBtn.textContent = "☰";
  });
});


/* --------------------------------------------
   2. JOURNEY FILTERS
-------------------------------------------- */
const filterButtons = document.querySelectorAll(".filter");
const entries = document.querySelectorAll(".entry");

filterButtons.forEach((button) => {
  button.addEventListener("click", () => {
    const category = button.dataset.filter;

    filterButtons.forEach((item) => {
      const active = item === button;

      item.classList.toggle("active", active);
      item.setAttribute("aria-pressed", String(active));
    });

    entries.forEach((entry) => {
      const shouldHide =
        category !== "all" &&
        entry.dataset.category !== category;

      entry.classList.toggle("hidden", shouldHide);
    });
  });
});


/* --------------------------------------------
   3. EXPANDABLE JOURNEY ENTRIES
-------------------------------------------- */
document.querySelectorAll(".expand").forEach((button) => {
  button.addEventListener("click", () => {
    const entry = button.closest(".entry");
    const isOpen = entry.classList.toggle("open");

    button.textContent = isOpen ? "−" : "+";
    button.setAttribute("aria-expanded", String(isOpen));
  });
});


/* --------------------------------------------
   4. PROJECT CAROUSEL
-------------------------------------------- */
const track = document.getElementById("workTrack");

document.getElementById("next").addEventListener("click", () => {
  track.scrollBy({
    left: track.clientWidth * 0.82,
    behavior: "smooth"
  });
});

document.getElementById("prev").addEventListener("click", () => {
  track.scrollBy({
    left: -track.clientWidth * 0.82,
    behavior: "smooth"
  });
});


/* --------------------------------------------
   5. SCROLL PROGRESS + BACK TO TOP
-------------------------------------------- */
const progress = document.getElementById("progress");
const backTop = document.getElementById("backTop");

function updateScrollUI() {
  const scrollable =
    document.documentElement.scrollHeight - window.innerHeight;

  const percent =
    scrollable > 0
      ? (window.scrollY / scrollable) * 100
      : 0;

  progress.style.width = percent + "%";

  backTop.classList.toggle("show", window.scrollY > 500);
}

window.addEventListener("scroll", updateScrollUI, { passive: true });

updateScrollUI();

backTop.addEventListener("click", () => {
  window.scrollTo({
    top: 0,
    behavior: "smooth"
  });
});


/* --------------------------------------------
   6. SCROLL REVEAL ANIMATIONS
-------------------------------------------- */
const revealItems = document.querySelectorAll(".reveal");

if (
  "IntersectionObserver" in window &&
  !window.matchMedia("(prefers-reduced-motion: reduce)").matches
) {
  const observer = new IntersectionObserver(
    (items, obs) => {
      items.forEach((item) => {
        if (item.isIntersecting) {
          item.target.classList.add("visible");
          obs.unobserve(item.target);
        }
      });
    },
    { threshold: 0.12 }
  );

  revealItems.forEach((item) => observer.observe(item));

} else {
  revealItems.forEach((item) => item.classList.add("visible"));
}


/* --------------------------------------------
   7. COPY EMAIL BUTTON
-------------------------------------------- */
const toast = document.getElementById("toast");
let toastTimer;

document.getElementById("copyEmail").addEventListener("click", async () => {
  try {
    await navigator.clipboard.writeText(
      "sashmithasoniyaravi@gmail.com"
    );

    toast.textContent = "Email copied";

  } catch (error) {
    toast.textContent = "Copy unavailable — use the email link";
  }

  toast.classList.add("show");

  clearTimeout(toastTimer);

  toastTimer = setTimeout(() => {
    toast.classList.remove("show");
  }, 2200);
});


/* --------------------------------------------
   8. AUTOMATIC FOOTER YEAR
-------------------------------------------- */
document.getElementById("year").textContent =
  new Date().getFullYear();

</script>

</body>
</html>

On Mon, Nov 30, 2026 at 11:18 AM Sashmitha . <sashmithabca26@blr.rvu.edu.in> wrote:
write-up

INTERWOVEN — A STUDENT PORTFOLIO

Web Development Practical Examination

1. Introduction

Interwoven is a responsive, dark-themed student portfolio website developed to showcase our academic journey, projects, experiences, interests and creative work. The website is designed as a shared digital space for Shreya and Sashmitha, bringing together technology, creativity and personal expression.

2. Objectives

To create a professional and visually appealing student portfolio.

To showcase academic experiences, projects and skills.

To provide an interactive and user-friendly browsing experience.

To develop a responsive website accessible across different screen sizes.

To demonstrate practical implementation of HTML, CSS and JavaScript.

3. Technologies Used

HTML5: Used to structure the website using semantic elements such as header, nav, section, article and footer.

CSS3: Used for styling, dark-mode design, typography, colours, layouts, animations and responsive design through media queries.

JavaScript: Used to add interactivity through event listeners, navigation controls, project scrolling, filtering and expandable content.

4. Main Sections of the Website

Home: Introduces the portfolio, its creators and the purpose of the website.

Journey: Displays learning experiences and milestones with category-based filtering and expandable descriptions.

Work: Showcases projects through horizontally scrollable project cards.

Writing: Provides a space for essays, reflections and personal ideas.

Off-clock: Highlights creative interests and activities beyond academics.

About: Provides information about the creators, education and interests.

Contact: Displays contact information and links to external profiles.

5. Functionalities Implemented

Responsive navigation menu for mobile devices.

Interactive filters to categorise journey entries.

Expandable sections to display additional information.

Horizontal project carousel with previous and next buttons.

Smooth scrolling and scroll progress indicator.

Scroll-triggered reveal animations.

Back-to-top button.

Copy-email functionality.

Responsive layouts using CSS Grid, Flexbox and media queries.

6. Conclusion

Interwoven demonstrates how HTML, CSS and JavaScript can be combined to create a modern, interactive and responsive website. The project helped us understand website structure, styling, DOM manipulation, event handling and responsive web design. It also provided practical experience in developing a complete front-end website with a clear visual identity and user-friendly interface.


On Mon, Nov 30, 2026 at 11:15 AM Sashmitha . <sashmithabca26@blr.rvu.edu.in> wrote:
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="Interwoven — a shared student portfolio exploring technology, ideas, creative work and everything in between.">
<meta name="theme-color" content="#090b10">
<title>Interwoven — A Student Portfolio</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=DM+Mono:wght@400;500&family=DM+Sans:wght@400;500;600;700;800;900&family=Playfair+Display:ital,wght@1,500;1,600&display=swap" rel="stylesheet">
<style>
:root{
  color-scheme:dark;
  --bg:#090b10;--surface:#10141d;--surface-2:#151b27;--surface-3:#1b2331;
  --text:#edf0f6;--muted:#9ba5b5;--faint:#687386;--line:#293244;
  --accent:#a7f36b;--accent-2:#8e9cff;--warm:#ff9b72;
  --mono:"DM Mono",monospace;--sans:"DM Sans",sans-serif;--serif:"Playfair Display",serif;
  --nav-h:78px;--radius:20px;--max:1240px;
}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth;scroll-padding-top:calc(var(--nav-h) + 20px)}
body{background:var(--bg);color:var(--text);font-family:var(--sans);line-height:1.6;overflow-x:hidden}
body::before{content:"";position:fixed;inset:0;pointer-events:none;z-index:-1;opacity:.16;background-image:radial-gradient(#71809b 0.6px,transparent .6px);background-size:22px 22px}
a{color:inherit;text-decoration:none}
button{font:inherit;color:inherit;cursor:pointer}
img{display:block;max-width:100%}
::selection{background:var(--accent);color:#10140d}
.skip-link{position:fixed;top:-60px;left:16px;z-index:999;background:var(--accent);color:#10140d;padding:10px 16px;border-radius:8px}
.skip-link:focus{top:12px}
.progress{position:fixed;z-index:200;top:0;left:0;height:3px;width:0;background:var(--accent)}
nav{height:var(--nav-h);position:sticky;top:0;z-index:100;display:flex;align-items:center;justify-content:space-between;padding:0 max(4%,calc((100% - var(--max))/2));background:rgba(9,11,16,.86);backdrop-filter:blur(18px);border-bottom:1px solid rgba(125,140,165,.16)}
.brand{font-size:23px;font-weight:900;letter-spacing:-1.5px;line-height:1}
.brand span{color:var(--accent)}
.brand small{display:block;margin-top:6px;font:9px var(--mono);letter-spacing:3px;color:var(--muted)}
.navlinks{display:flex;align-items:center;gap:25px}
.navlinks a,.nav-cta{font:10px var(--mono);letter-spacing:1.5px;text-transform:uppercase;color:var(--muted);transition:.2s}
.navlinks a:hover,.navlinks a.active{color:var(--accent)}
.nav-actions{display:flex;align-items:center;gap:10px}
.icon-btn,.menu-btn{width:40px;height:40px;border:1px solid var(--line);background:var(--surface);border-radius:50%;display:grid;place-items:center;font-size:17px;transition:.2s}
.icon-btn:hover,.menu-btn:hover{border-color:var(--accent);color:var(--accent)}
.nav-cta{padding:12px 17px;border-radius:30px;background:var(--accent);color:#10140d;font-weight:500}
.menu-btn{display:none}
.wrap{width:min(var(--max),92%);margin:auto}
section{padding:112px 0;scroll-margin-top:var(--nav-h)}
.eyebrow{font:10px var(--mono);letter-spacing:2.5px;text-transform:uppercase;color:var(--muted)}
.eyebrow b{color:var(--accent);font-weight:400}
h2{font-size:clamp(42px,6vw,76px);line-height:.98;letter-spacing:-4px;font-weight:800;margin-top:22px}
.section-head{display:flex;justify-content:space-between;align-items:end;gap:30px;padding-bottom:34px;margin-bottom:36px;border-bottom:1px solid var(--line)}
.section-note{max-width:340px;color:var(--muted);font-size:15px;line-height:1.8}
.hero{min-height:calc(100svh - var(--nav-h));display:grid;grid-template-columns:1.1fr .9fr;align-items:center;gap:5%;padding-top:72px;padding-bottom:82px}
.hero-copy{padding:25px 0}
.status{display:inline-flex;align-items:center;gap:10px;padding:9px 14px;border:1px solid var(--line);border-radius:30px;font:10px var(--mono);letter-spacing:1.4px;color:var(--muted)}
.status-dot{width:7px;height:7px;border-radius:50%;background:var(--accent);box-shadow:0 0 14px var(--accent)}
.hero h1{font-size:clamp(65px,10vw,132px);line-height:.84;letter-spacing:-9px;font-weight:900;margin:34px 0 22px}
.hero h1 span{color:var(--accent)}
.hero-tag{font:italic clamp(24px,3vw,38px) var(--serif);color:var(--accent-2);line-height:1.3}
.hero-desc{max-width:610px;color:#b5bdca;font-size:17px;line-height:1.9;margin-top:25px}
.hero-meta{margin-top:23px;font:10px var(--mono);letter-spacing:2px;color:var(--faint)}
.hero-meta strong{color:var(--warm);font-weight:400}
.hero-actions{display:flex;align-items:center;gap:18px;flex-wrap:wrap;margin-top:32px}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:10px;padding:14px 21px;border-radius:40px;border:1px solid var(--line);font:10px var(--mono);letter-spacing:1.4px;text-transform:uppercase;transition:.25s}
.btn-primary{background:var(--accent);border-color:var(--accent);color:#10140d;font-weight:500}
.btn:hover{transform:translateY(-3px);border-color:var(--accent)}
.btn-primary:hover{background:#c0ff91}
.hero-visual{min-height:530px;position:relative;border:1px solid #303a4c;border-radius:28px;overflow:hidden;background:linear-gradient(145deg,#1b2940,#101722 60%,#1a2030);isolation:isolate}
.hero-visual::before,.hero-visual::after{content:"";position:absolute;border-radius:50%;filter:blur(1px);z-index:-1}
.hero-visual::before{width:380px;height:380px;right:-80px;top:-90px;background:radial-gradient(circle at 35% 35%,rgba(167,243,107,.7),rgba(142,156,255,.12) 55%,transparent 70%)}
.hero-visual::after{width:340px;height:340px;left:-100px;bottom:-100px;background:radial-gradient(circle,rgba(255,155,114,.25),transparent 70%)}
.visual-grid{position:absolute;inset:0;background-image:linear-gradient(rgba(180,195,220,.07) 1px,transparent 1px),linear-gradient(90deg,rgba(180,195,220,.07) 1px,transparent 1px);background-size:38px 38px;mask-image:linear-gradient(to bottom,black,transparent)}
.visual-label{position:absolute;top:25px;left:27px;font:10px var(--mono);letter-spacing:2px;color:#b9c3d3}
.visual-index{position:absolute;right:27px;top:25px;font:10px var(--mono);color:var(--accent)}
.orbit{position:absolute;width:min(70%,350px);aspect-ratio:1;border:1px solid rgba(167,243,107,.4);border-radius:50%;left:50%;top:48%;transform:translate(-50%,-50%);animation:rotate 28s linear infinite}
.orbit::before,.orbit::after{content:"";position:absolute;border:1px solid rgba(142,156,255,.45);border-radius:50%;inset:12%;transform:rotate(55deg) scaleX(.55)}
.orbit::after{inset:25%;transform:rotate(-35deg) scaleX(.65);border-color:rgba(255,155,114,.45)}
.orbit-core{position:absolute;left:50%;top:48%;transform:translate(-50%,-50%);width:116px;height:116px;border-radius:32px;display:grid;place-items:center;background:linear-gradient(145deg,#c4ff91,#78b94d);color:#10140d;font-size:42px;box-shadow:0 0 80px rgba(167,243,107,.25)}
.orbit-dot{position:absolute;width:12px;height:12px;border-radius:50%;background:var(--warm);top:14%;left:25%;box-shadow:0 0 20px var(--warm)}
.visual-bottom{position:absolute;bottom:25px;left:27px;right:27px;display:flex;justify-content:space-between;align-items:end;font:10px var(--mono);letter-spacing:1.5px;color:#aab4c5}
.visual-bottom strong{display:block;color:var(--text);font:600 20px var(--sans);letter-spacing:-.5px;margin-top:5px}
.float-note{position:absolute;right:20px;bottom:100px;padding:13px 16px;background:rgba(9,11,16,.8);border:1px solid #3b4659;border-radius:12px;font:10px var(--mono);color:var(--accent);backdrop-filter:blur(10px)}
.marquee{overflow:hidden;border-block:1px solid var(--line);background:#0d1119;padding:19px 0;white-space:nowrap}
.marquee-track{display:inline-flex;align-items:center;animation:marquee 32s linear infinite}
.marquee span{font:700 17px var(--sans);letter-spacing:1px;margin:0 25px;color:#c4cbd6}
.marquee i{font-style:normal;color:var(--accent);font-size:18px}
@keyframes marquee{to{transform:translateX(-50%)}}
@keyframes rotate{to{transform:translate(-50%,-50%) rotate(360deg)}}
.filters{display:flex;gap:9px;flex-wrap:wrap;margin-bottom:26px}
.filter{border:1px solid var(--line);border-radius:30px;padding:10px 15px;background:transparent;color:var(--muted);font:9px var(--mono);letter-spacing:1px;transition:.2s}
.filter:hover,.filter.active{background:var(--accent);color:#10140d;border-color:var(--accent)}
.timeline{border-top:1px solid var(--line)}
.entry{display:grid;grid-template-columns:55px 1fr auto 42px;gap:22px;align-items:center;padding:25px 0;border-bottom:1px solid var(--line)}
.entry-num{font:11px var(--mono);color:var(--faint)}
.entry h3{font-size:clamp(18px,2.5vw,27px);letter-spacing:-.8px;font-weight:700}
.entry small{display:block;margin-top:5px;font:9px var(--mono);letter-spacing:1.4px;color:var(--muted)}
.entry-cat{font:9px var(--mono);letter-spacing:1.3px;color:var(--muted);white-space:nowrap}
.entry-cat::before{content:"";display:inline-block;width:6px;height:6px;border-radius:50%;background:var(--accent-2);margin:0 9px 1px 0}
.expand{width:38px;height:38px;border:1px solid var(--line);border-radius:50%;background:transparent;font-size:20px;color:var(--muted);transition:.2s}
.expand:hover{background:var(--accent);color:#10140d;border-color:var(--accent)}
.entry-details{grid-column:2/5;display:none;max-width:760px;padding:0 0 8px;color:var(--muted);font-size:14px;line-height:1.85}
.entry.open .entry-details{display:block}
.entry.hidden{display:none}
.work-section{background:linear-gradient(180deg,#0d1119,#0a0d13);border-block:1px solid var(--line)}
.work-head{display:flex;justify-content:space-between;align-items:end;gap:25px}
.work-head p{max-width:390px;color:var(--muted);line-height:1.8}
.carousel-controls{display:flex;gap:9px;margin-top:20px}
.carousel-controls button{width:42px;height:42px;border:1px solid var(--line);border-radius:50%;background:var(--surface);font-size:18px}
.carousel-controls button:hover{border-color:var(--accent);color:var(--accent)}
.work-track{display:grid;grid-auto-flow:column;grid-auto-columns:calc(33.333% - 16px);gap:22px;overflow-x:auto;scroll-snap-type:x mandatory;scrollbar-width:none;margin-top:45px;padding-bottom:8px}
.work-track::-webkit-scrollbar{display:none}
.work-card{scroll-snap-align:start;background:var(--surface);border:1px solid var(--line);border-radius:17px;overflow:hidden;transition:.25s}
.work-card:hover{transform:translateY(-6px);border-color:#58667e}
.card-art{height:205px;display:grid;place-items:center;position:relative;overflow:hidden;background:linear-gradient(135deg,#1d2b40,#111a28)}
.card-art::before{content:"";position:absolute;width:180px;height:180px;border:1px solid rgba(167,243,107,.45);border-radius:50%;box-shadow:0 0 0 25px rgba(167,243,107,.04),0 0 0 50px rgba(167,243,107,.025)}
.card-art span{font-size:53px;z-index:1;color:var(--accent)}
.card-art.purple{background:linear-gradient(135deg,#29223d,#121522)}
.card-art.orange{background:linear-gradient(135deg,#38251f,#171820)}
.card-art.blue{background:linear-gradient(135deg,#1b3040,#121722)}
.card-content{padding:23px}
.card-content small{font:9px var(--mono);letter-spacing:1.5px;color:var(--accent)}
.card-content h3{font-size:22px;letter-spacing:-.7px;margin:10px 0}
.card-content p{font-size:13px;line-height:1.8;color:var(--muted)}
.card-status{display:inline-block;margin-top:18px;padding:6px 9px;border:1px solid var(--line);border-radius:20px;font:8px var(--mono);letter-spacing:1px;color:var(--muted)}
.writing-feature{display:grid;grid-template-columns:.9fr 1.1fr;gap:7%;align-items:center;margin-top:50px}
.writing-art{min-height:390px;border:1px solid var(--line);border-radius:20px;position:relative;overflow:hidden;background:linear-gradient(145deg,#202a3d,#111722);display:grid;place-items:center}
.writing-art::before{content:"";position:absolute;width:260px;height:260px;border:1px solid rgba(142,156,255,.55);border-radius:50%;box-shadow:0 0 0 35px rgba(142,156,255,.05),0 0 0 70px rgba(142,156,255,.03)}
.writing-art span{font:italic 90px var(--serif);color:var(--accent);z-index:1}
.writing-content small{font:9px var(--mono);letter-spacing:2px;color:var(--accent-2)}
.writing-content h3{font-size:clamp(32px,4.5vw,55px);line-height:1.08;letter-spacing:-2px;margin:18px 0}
.writing-content p{color:var(--muted);font-size:15px;line-height:1.9;margin-bottom:24px}
.off-section{background:#0d1119;border-block:1px solid var(--line)}
.off-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:17px;margin-top:42px}
.off-card{padding:27px;border:1px solid var(--line);border-radius:16px;background:var(--surface);min-height:190px}
.off-card .symbol{font-size:27px;color:var(--accent)}
.off-card h3{font-size:20px;margin:14px 0 7px}
.off-card p{font-size:13px;line-height:1.8;color:var(--muted)}
.about-grid{display:grid;grid-template-columns:.85fr 1.15fr;gap:7%;margin-top:45px}
.glance{border:1px solid var(--line);border-radius:17px;padding:26px;background:var(--surface)}
.glance-title{font:9px var(--mono);letter-spacing:2px;color:var(--muted);margin-bottom:10px}
.glance-row{display:flex;justify-content:space-between;gap:15px;padding:16px 0;border-bottom:1px solid var(--line);font-size:13px}
.glance-row:last-child{border:0}
.glance-row span:first-child{font:9px var(--mono);letter-spacing:1px;color:var(--muted)}
.glance-row span:last-child{text-align:right}
.about-quote{font:italic clamp(27px,3.5vw,43px)/1.35 var(--serif);color:#e2e8f1}
.about-quote em{color:var(--accent);font-style:italic}
.about-description{margin-top:22px;color:var(--muted);font-size:14px;line-height:1.9}
.contact{padding:105px 0 25px;background:#07090e;border-top:1px solid var(--line)}
.contact h2{font-size:clamp(55px,10vw,120px);letter-spacing:-7px;line-height:.9}
.contact h2 em{font:italic .95em var(--serif);color:var(--accent);text-transform:none}
.contact-grid{display:grid;grid-template-columns:1.2fr .8fr;gap:10%;border-top:1px solid var(--line);margin-top:55px;padding:38px 0}
.contact-grid p{max-width:490px;color:var(--muted);font-size:15px;line-height:1.9}
.email{display:inline-block;margin-top:23px;font-size:clamp(20px,3vw,32px);font-weight:800;letter-spacing:-1px;word-break:break-word}
.email:hover{color:var(--accent)}
.socials a{display:flex;justify-content:space-between;padding:13px 0;border-bottom:1px solid var(--line);color:#cbd2dd}
.socials a:hover{color:var(--accent)}
footer{display:flex;justify-content:space-between;gap:20px;border-top:1px solid var(--line);padding:23px 0;color:var(--faint);font:9px var(--mono);letter-spacing:1px}
.back-top{position:fixed;right:22px;bottom:22px;width:42px;height:42px;border-radius:50%;border:1px solid var(--line);background:var(--surface-2);display:grid;place-items:center;opacity:0;pointer-events:none;transition:.2s;z-index:50}
.back-top.show{opacity:1;pointer-events:auto}
.reveal{opacity:0;transform:translateY(22px);transition:opacity .7s ease,transform .7s ease}
.reveal.visible{opacity:1;transform:none}
.toast{position:fixed;bottom:25px;left:50%;transform:translate(-50%,20px);padding:11px 17px;border-radius:30px;background:var(--accent);color:#10140d;font:10px var(--mono);opacity:0;pointer-events:none;transition:.25s;z-index:300}
.toast.show{opacity:1;transform:translate(-50%,0)}
@media(max-width:900px){
  .navlinks{gap:14px}.navlinks a{font-size:9px}
  .hero{grid-template-columns:1fr  .85fr;gap:3%}.hero-visual{min-height:450px}
  .work-track{grid-auto-columns:calc(50% - 11px)}
}
@media(max-width:700px){
  :root{--nav-h:68px}
  nav{padding:0 4%}.menu-btn{display:grid}
  .nav-cta{display:none}
  .navlinks{display:none;position:absolute;top:var(--nav-h);left:0;right:0;padding:20px 5% 25px;background:rgba(9,11,16,.98);border-bottom:1px solid var(--line);flex-direction:column;align-items:flex-start;gap:20px}
  .navlinks.open{display:flex}.navlinks a{font-size:11px}
  section{padding:80px 0}
  .hero{grid-template-columns:1fr;padding-top:55px;gap:35px}
  .hero h1{letter-spacing:-6px}.hero-visual{min-height:390px}
  .section-head,.work-head{align-items:flex-start;flex-direction:column}
  .entry{grid-template-columns:32px 1fr 38px;gap:10px}
  .entry-cat{display:none}.entry-details{grid-column:2/4}
  .work-track{grid-auto-columns:85%}
  .writing-feature,.about-grid,.contact-grid{grid-template-columns:1fr}
  .writing-art{min-height:300px}
  .off-grid{grid-template-columns:1fr 1fr}
  h2{letter-spacing:-2.5px}
  .contact h2{letter-spacing:-4px}
}
@media(max-width:430px){
  .off-grid{grid-template-columns:1fr}
  .hero h1{font-size:61px;letter-spacing:-5px}
  .hero-visual{min-height:340px}
  .visual-bottom{font-size:8px}
  footer{flex-direction:column}
}
@media(prefers-reduced-motion:reduce){
  *,*::before,*::after{scroll-behavior:auto!important;animation-duration:.01ms!important;animation-iteration-count:1!important;transition-duration:.01ms!important}
  .reveal{opacity:1;transform:none}
}
</style>
</head>
<body>
<a class="skip-link" href="#main">Skip to content</a>
<div class="progress" id="progress"></div>
<nav aria-label="Main navigation">
  <a class="brand" href="#home">interwoven<span>.</span><small>A SHARED STUDENT PORTFOLIO</small></a>
  <div class="navlinks" id="navlinks">
    <a href="#journey">01 Journey</a><a href="#work">02 Work</a><a href="#writing">03 Writing</a><a href="#offclock">04 Off-clock</a><a href="#about">05 About</a>
  </div>
  <div class="nav-actions">
    <a class="nav-cta" href="#contact">Let's connect ↗</a>
    <button class="menu-btn" id="menuBtn" aria-label="Open navigation" aria-expanded="false">☰</button>
  </div>
</nav>

<main id="main">
<section class="hero wrap" id="home">
  <div class="hero-copy">
    <div class="status"><span class="status-dot"></span> TWO MINDS · MANY THREADS · ALWAYS LEARNING</div>
    <h1>INTER<br>WOVEN<span>.</span></h1>
    <div class="hero-tag">Different interests. Shared curiosity.</div>
    <p class="hero-desc">A small corner of the internet where technology meets creativity, questions become experiments, and the work-in-progress is part of the story. We’re Shreya and Sashmitha — students figuring things out, building along the way, and documenting what we learn.</p>
    <div class="hero-meta">RV UNIVERSITY &nbsp;|&nbsp; <strong>COMPUTER APPLICATIONS · 2026</strong></div>
    <div class="hero-actions"><a class="btn btn-primary" href="#work">Explore our work ↘</a><a class="btn" href="#about">Get to know us ↗</a></div>
  </div>
  <div class="hero-visual" aria-label="Abstract orbital artwork representing connected ideas">
    <div class="visual-grid"></div><div class="visual-label">A STUDY IN CONNECTIONS / 001</div><div class="visual-index">EST. 2026</div>
    <div class="orbit"><span class="orbit-dot"></span></div><div class="orbit-core">✳</div>
    <div class="float-note">IDEAS IN MOTION ↗</div>
    <div class="visual-bottom"><div>BUILT THREAD<br><strong>by thread.</strong></div><div>01 — 02<br>PEOPLE / PERSPECTIVES</div></div>
  </div>
</section>

<div class="marquee" aria-label="Areas of interest"><div class="marquee-track">
  <span>COMPUTING</span><i>✳</i><span>CREATIVITY</span><i>✳</i><span>AI & AUTOMATION</span><i>✳</i><span>HUMAN BEHAVIOUR</span><i>✳</i><span>DESIGN</span><i>✳</i><span>IDEAS</span><i>✳</i>
  <span>COMPUTING</span><i>✳</i><span>CREATIVITY</span><i>✳</i><span>AI & AUTOMATION</span><i>✳</i><span>HUMAN BEHAVIOUR</span><i>✳</i><span>DESIGN</span><i>✳</i><span>IDEAS</span><i>✳</i>
</div></div>

<section class="wrap" id="journey">
  <div class="section-head reveal"><div><div class="eyebrow"><b>01</b> — THE JOURNEY</div><h2>IN THE<br>MAKING.</h2></div><p class="section-note">Not a list of invented achievements. A living record of what we’re learning, trying, building and still working through.</p></div>
  <div class="filters" role="group" aria-label="Filter journey entries">
    <button class="filter active" data-filter="all" aria-pressed="true">Everything</button>
    <button class="filter" data-filter="learning" aria-pressed="false">Learning</button>
    <button class="filter" data-filter="experience" aria-pressed="false">Experience</button>
    <button class="filter" data-filter="building" aria-pressed="false">Building</button>
  </div>
  <div class="timeline">
    <article class="entry reveal" data-category="experience">
      <div class="entry-num">01</div><div><h3>Microsoft CSR · AI Innovation for Social Impact</h3><small>SASHMITHA · TECHNICAL INTERN · 2026</small></div><div class="entry-cat">EXPERIENCE</div><button class="expand" aria-label="Expand Microsoft internship details" aria-expanded="false">+</button>
      <div class="entry-details">Working across learning initiatives and social-impact projects — including course coordination on Skill India Digital, Microsoft Learn pathways, and research support connected to HelpAge India. This is an ongoing learning experience, not a claim of a finished product.</div>
    </article>
    <article class="entry reveal" data-category="building">
      <div class="entry-num">02</div><div><h3>GeoAI & drone imagery exploration</h3><small>SASHMITHA · RESEARCH-ORIENTED PROJECT · IN PROGRESS</small></div><div class="entry-cat">BUILDING</div><button class="expand" aria-label="Expand GeoAI project details" aria-expanded="false">+</button>
      <div class="entry-details">Exploring how multispectral drone imagery, field data and machine-learning workflows can support image classification on Azure. The prototype is a work in progress; methods and results will be added as they are validated.</div>
    </article>
    <article class="entry reveal" data-category="building">
      <div class="entry-num">03</div><div><h3>Interwoven — this portfolio</h3><small>SHARED PROJECT · HTML · CSS · JAVASCRIPT</small></div><div class="entry-cat">BUILDING</div><button class="expand" aria-label="Expand portfolio details" aria-expanded="false">+</button>
      <div class="entry-details">A shared digital portfolio designed to bring projects, interests, writing and personal context into one place. Built as a responsive, single-page front-end project with interactive navigation, filters, expandable entries and a project carousel.</div>
    </article>
    <article class="entry reveal" data-category="learning">
      <div class="entry-num">04</div><div><h3>Learning the foundations of computing</h3><small>SHARED · BCA · RV UNIVERSITY</small></div><div class="entry-cat">LEARNING</div><button class="expand" aria-label="Expand learning details" aria-expanded="false">+</button>
      <div class="entry-details">From programming and web development to systems, data and mathematics — building a foundation by understanding how things work, not just how to use them.</div>
    </article>
    <article class="entry reveal" data-category="experience">
      <div class="entry-num">05</div><div><h3>Social-impact learning & outreach</h3><small>SASHMITHA · HELPAGE INDIA COLLABORATION · 2026</small></div><div class="entry-cat">EXPERIENCE</div><button class="expand" aria-label="Expand social impact details" aria-expanded="false">+</button>
      <div class="entry-details">Supporting outreach and research activities connected to senior-citizen wellbeing and technology for social impact. The focus is on understanding real needs before proposing solutions.</div>
    </article>
  </div>
</section>

<section class="work-section" id="work">
 <div class="wrap">
  <div class="work-head reveal"><div><div class="eyebrow"><b>02</b> — SELECTED WORK</div><h2>IDEAS, MADE<br>TANGIBLE.</h2></div><div><p>A few projects and explorations. Some are active builds; others are learning-in-public experiments. We’ll keep adding evidence, outcomes and links as they become available.</p><div class="carousel-controls"><button id="prev" aria-label="Previous projects">←</button><button id="next" aria-label="Next projects">→</button></div></div></div>
  <div class="work-track" id="workTrack" tabindex="0" aria-label="Project cards">
    <article class="work-card"><div class="card-art"><span>⌘</span></div><div class="card-content"><small>01 / WEB DEVELOPMENT</small><h3>Interwoven</h3><p>A responsive portfolio that connects people, projects, writing and interests through one visual identity.</p><span class="card-status">ACTIVE BUILD · FRONT-END</span></div></article>
    <article class="work-card"><div class="card-art purple"><span>◉</span></div><div class="card-content"><small>02 / GEOAI · EXPLORATION</small><h3>Drone imagery classification</h3><p>Exploring a workflow for classifying multispectral imagery with Azure, machine learning and field context.</p><span class="card-status">IN PROGRESS · PROTOTYPE</span></div></article>
    <article class="work-card"><div class="card-art orange"><span>↗</span></div><div class="card-content"><small>03 / SOCIAL IMPACT</small><h3>Learning & outreach workflows</h3><p>Supporting digital learning and social-impact coordination through structured information and practical tools.</p><span class="card-status">EXPERIENCE · ITERATING</span></div></article>
    <article class="work-card"><div class="card-art blue"><span>⌁</span></div><div class="card-content"><small>04 / PERSONAL RESEARCH</small><h3>Questions worth following</h3><p>An evolving collection of questions around technology, human behaviour, learning and the way we live.</p><span class="card-status">ONGOING EXPLORATION</span></div></article>
  </div>
 </div>
</section>

<section class="wrap" id="writing">
 <div class="eyebrow reveal"><b>03</b> — NOTES & REFLECTIONS</div><h2 class="reveal">THOUGHTS THAT<br>DON’T FIT IN A CV.</h2>
 <div class="writing-feature reveal">
  <div class="writing-art" aria-hidden="true"><span>“</span></div>
  <div class="writing-content"><small>WRITING · QUESTIONS · OBSERVATIONS</small><h3>Are we living — or just managing our lives?</h3><p>A question about routines, ambition, attention and the strange feeling of being busy without always feeling present. This space is for essays that begin with curiosity rather than a conclusion.</p><a class="btn" href="mailto:sashmithasoniyaravi@gmail.com?subject=Interwoven%20%E2%80%94%20Writing">Talk about an idea ↗</a></div>
 </div>
</section>

<section class="off-section" id="offclock">
 <div class="wrap"><div class="eyebrow reveal"><b>04</b> — OFF THE CLOCK</div><h2 class="reveal">THE REST OF<br>THE STORY.</h2>
  <div class="off-grid">
   <article class="off-card reveal"><div class="symbol">✳</div><h3>Art & expression</h3><p>Dance, music, photography and the satisfaction of making something simply because it matters.</p></article>
   <article class="off-card reveal"><div class="symbol">⌂</div><h3>Ideas & inner life</h3><p>Philosophy, psychology, books and questions about what it means to be human.</p></article>
   <article class="off-card reveal"><div class="symbol">☼</div><h3>Outside the screen</h3><p>Nature, travel, quiet places and conversations that open up a different perspective.</p></article>
  </div>
 </div>
</section>

<section class="wrap" id="about">
 <div class="eyebrow reveal"><b>05</b> — A LITTLE CONTEXT</div><h2 class="reveal">CURIOUS BY<br>DEFAULT.</h2>
 <div class="about-grid reveal">
  <div><div class="glance"><div class="glance-title">AT A GLANCE</div>
   <div class="glance-row"><span>PEOPLE</span><span>Shreya & Sashmitha</span></div>
   <div class="glance-row"><span>STUDYING</span><span>BCA · RV University</span></div>
   <div class="glance-row"><span>INTERESTS</span><span>Technology · Ideas · Creativity</span></div>
   <div class="glance-row"><span>BUILDING</span><span>Interwoven</span></div>
   <div class="glance-row"><span>BASED IN</span><span>Bengaluru, India</span></div>
  </div></div>
  <div><div class="about-quote">“We’re not trying to look like we have it all figured out. We’re here to <em>learn, make, question</em> and get a little better with every iteration.”</div>
   <p class="about-description">Interwoven is a shared space, but not a claim that we have identical experiences. Some work belongs to one person; some belongs to both. We’ll label it clearly, give credit where it’s due, and let the portfolio grow with the work.</p>
  </div>
 </div>
</section>

<section class="contact" id="contact">
 <div class="wrap">
  <div class="eyebrow">ELSEWHERE · LET’S CONNECT</div><h2>HAVE A<br><em>good question?</em></h2>
  <div class="contact-grid">
   <div><p>Have a project, collaboration, opportunity or an interesting question? We’re always glad to connect with people who are curious and thoughtful about what they build.</p>
    <a class="email" href="mailto:sashmithasoniyaravi@gmail.com">sashmithasoniyaravi@gmail.com ↗</a>
    <div style="margin-top:16px"><button class="btn" id="copyEmail" type="button">Copy email address ⧉</button></div>
   </div>
   <div class="socials"><div class="eyebrow">FIND US ONLINE</div>
    <a href="https://github.com/" target="_blank" rel="noopener noreferrer">GitHub <span>↗</span></a>
    <a href="https://www.linkedin.com/" target="_blank" rel="noopener noreferrer">LinkedIn <span>↗</span></a>
   </div>
  </div>
  <footer><span>© <span id="year"></span> SHREYA & SASHMITHA · BUILT THREAD BY THREAD</span><span>MADE WITH HTML · CSS · JAVASCRIPT</span></footer>
 </div>
</section>
</main>
<button class="back-top" id="backTop" aria-label="Back to top">↑</button>
<div class="toast" id="toast" role="status" aria-live="polite">Email copied</div>

<script>
"use strict";

// Mobile navigation: open/close and close after choosing a section.
const menuBtn = document.getElementById("menuBtn");
const navlinks = document.getElementById("navlinks");
menuBtn.addEventListener("click", () => {
  const isOpen = navlinks.classList.toggle("open");
  menuBtn.setAttribute("aria-expanded", String(isOpen));
  menuBtn.setAttribute("aria-label", isOpen ? "Close navigation" : "Open navigation");
  menuBtn.textContent = isOpen ? "×" : "☰";
});
navlinks.querySelectorAll("a").forEach(link => link.addEventListener("click", () => {
  navlinks.classList.remove("open");
  menuBtn.setAttribute("aria-expanded", "false");
  menuBtn.setAttribute("aria-label", "Open navigation");
  menuBtn.textContent = "☰";
}));

// Journey filters.
const filterButtons = document.querySelectorAll(".filter");
const entries = document.querySelectorAll(".entry");
filterButtons.forEach(button => {
  button.addEventListener("click", () => {
    const category = button.dataset.filter;
    filterButtons.forEach(item => {
      const active = item === button;
      item.classList.toggle("active", active);
      item.setAttribute("aria-pressed", String(active));
    });
    entries.forEach(entry => {
      entry.classList.toggle("hidden", category !== "all" && entry.dataset.category !== category);
    });
  });
});

// Expandable journey entries; update the accessible state as well.
document.querySelectorAll(".expand").forEach(button => {
  button.addEventListener("click", () => {
    const entry = button.closest(".entry");
    const isOpen = entry.classList.toggle("open");
    button.textContent = isOpen ? "−" : "+";
    button.setAttribute("aria-expanded", String(isOpen));
  });
});

// Horizontal project carousel.
const track = document.getElementById("workTrack");
document.getElementById("next").addEventListener("click", () => {
  track.scrollBy({left: track.clientWidth * 0.82, behavior: "smooth"});
});
document.getElementById("prev").addEventListener("click", () => {
  track.scrollBy({left: -track.clientWidth * 0.82, behavior: "smooth"});
});

// Reading progress and back-to-top control.
const progress = document.getElementById("progress");
const backTop = document.getElementById("backTop");
function updateScrollUI() {
  const scrollable = document.documentElement.scrollHeight - window.innerHeight;
  const percent = scrollable > 0 ? (window.scrollY / scrollable) * 100 : 0;
  progress.style.width = percent + "%";
  backTop.classList.toggle("show", window.scrollY > 500);
}
window.addEventListener("scroll", updateScrollUI, {passive: true});
updateScrollUI();
backTop.addEventListener("click", () => window.scrollTo({top: 0, behavior: "smooth"}));

// Reveal sections as they enter the viewport. Respect reduced-motion preferences.
const revealItems = document.querySelectorAll(".reveal");
if ("IntersectionObserver" in window && !window.matchMedia("(prefers-reduced-motion: reduce)").matches) {
  const observer = new IntersectionObserver((items, obs) => {
    items.forEach(item => {
      if (item.isIntersecting) {
        item.target.classList.add("visible");
        obs.unobserve(item.target);
      }
    });
  }, {threshold: 0.12});
  revealItems.forEach(item => observer.observe(item));
} else {
  revealItems.forEach(item => item.classList.add("visible"));
}

// Copy contact email and show a small status message.
const toast = document.getElementById("toast");
let toastTimer;
document.getElementById("copyEmail").addEventListener("click", async () => {
  try {
    await navigator.clipboard.writeText("sashmithasoniyaravi@gmail.com");
    toast.textContent = "Email copied";
  } catch (error) {
    toast.textContent = "Copy unavailable — use the email link";
  }
  toast.classList.add("show");
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => toast.classList.remove("show"), 2200);
});

document.getElementById("year").textContent = new Date().getFullYear();
</script>
</body>
</html>
