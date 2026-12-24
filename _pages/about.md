---
permalink: /
excerpt: "Connor Magoon is an Applied Mathematics PhD student at UNC Chapel Hill."
redirect_from:
  - /about/
  - /about.html
---

<style>
  html {
    scroll-behavior: smooth;
    scrollbar-gutter: stable;
  }

  * {
    font-family: "Times New Roman", Times, serif !important;
  }

  html, body {
    background: #f5f5f5;
    overflow-x: clip;  /* full-width strips (desktop gallery, phone mini gallery) never add a sideways scroll */
  }

  body {
    margin: 0;
    padding: 0;
  }

  /* All text black (poster arrows stay white on their dark buttons) */
  body, body *:not(.poster-nav) {
    color: #000 !important;
  }
  .pill, .pill-blue, .figure-badge {
    background: #e9e9e9 !important;
    border-color: #c4c4c4 !important;
  }
  .pill:hover, .pill-blue:hover {
    background: #dadada !important;
    box-shadow: 0 1px 4px rgba(0,0,0,0.12) !important;
  }

  @media (prefers-reduced-motion: reduce) {
    html {
      scroll-behavior: auto;
    }
  }

  a {
    text-decoration: none;
    color: inherit;
  }

  .main-wrap {
    max-width: min(1500px, 92vw);
    margin: 0.25rem auto 1rem auto;
  }

  .section {
    padding: 0.75rem;
    margin: 1rem 0;
    border-radius: 14px;
    background: #f3f3f3;
  }

  .section-accent-gray {
    border-left: 4px solid #8d8d8d;
  }

  .section-header {
    padding: 0.75rem;
    margin: 1rem 0 1.25rem 0;
  }

  .section-header a:not(.pill):not(.pill-blue) {
    text-decoration: underline;
    text-decoration-color: #999;
    text-underline-offset: 2px;
  }

  .section-header a:not(.pill):not(.pill-blue):hover {
    text-decoration-color: #000;
  }

  .section h2 {
    font-family: Helvetica, Arial, sans-serif !important;
    font-weight: bold;
    margin-top: 0;
  }

  .section h3 {
    font-weight: bold;
    text-align: center;
    }
 

  /* Header: photo on the left; name with pills beside it, then the about text, on the right.
     The name's top lines up with the photo's top. */
  .header-row {
    display: grid;
    grid-template-columns: 220px 1fr;
    grid-template-rows: auto 1fr;
    gap: 0.3rem 2rem;
    align-items: start;
  }

  .header-photo { grid-column: 1; grid-row: 1 / span 2; }
  .header-intro { grid-column: 2; grid-row: 1; min-width: 0; }
  .header-title {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 0.5rem 1.2rem;
  }
  .header-title h1 {
    white-space: nowrap;
    margin: 0;
    font-size: 2rem;
    line-height: 1;
    font-family: Helvetica, Arial, sans-serif !important;
  }

  .header-photo {
    width: 100%;
    height: auto;
    border-radius: 10px;
    display: block;
    box-shadow: 0 6px 24px rgba(0,0,0,0.25), 0 2px 6px rgba(0,0,0,0.12);
  }

  /* Script adjusts --about-size (on the row) to fit beside the photo where space allows. */
  .header-lead, .header-about {
    font-size: var(--about-size, 1.275rem);
    line-height: 1.35;
  }
  .header-lead { margin: 0.9rem 0 0; }
  .header-about {
    grid-column: 2;
    grid-row: 2;
    min-width: 0;
  }
  .header-about > p:first-child { margin-top: 0 !important; }
  .header-about > p { text-indent: 1.5em; }

  /* One column: beside the photo and as tall as it, the name at its top, the evenly spaced links centred on it and
     the first sentence ending at its bottom; the rest of the text runs the full width beneath. */
  @media (max-width: 1100px) {
    .header-row {
      grid-template-columns: clamp(110px, 26%, 165px) minmax(0, 1fr);
      grid-template-rows: auto auto;
      gap: 1.1rem clamp(0.9rem, 3vw, 1.6rem);
    }
    .header-photo { grid-row: 1; align-self: start; }
    .header-intro {
      align-self: stretch;
      container-type: inline-size;
      display: grid;
      grid-template-rows: auto 1fr auto;  /* the links sit in the middle of the space between name and sentence */
      row-gap: 0.7rem;
    }
    .header-title { display: contents; }
    .header-title h1 { white-space: normal; font-size: clamp(1.65rem, 6.2vw, 2.4rem); line-height: 1.05; }
    .header-title .pill-links { align-self: center; display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); }
    .header-title .pill { text-align: center; white-space: nowrap; }
    /* small enough that the first project card starts on the first screen (windows 768 px tall and up, modern phones) */
    .header-lead, .header-about { font-size: 0.95rem; }
    .header-lead { margin: 0; }
    .header-about { grid-column: 1 / -1; grid-row: 2; }
  }
  @media (max-width: 600px) {
    .header-lead, .header-about { font-size: 0.9rem; }
  }
  @container (max-width: 360px) {
    .header-title .pill-links { grid-template-columns: repeat(2, minmax(0, 1fr)); }
  }

  /* Mini gallery: one column only, full width above the header. The track holds the videos twice and the script
     slides it by one set, so the loop has no seam; it can also be dragged sideways. */
  .mini-gallery { display: none; }
  @media (max-width: 1100px) {
    .mini-gallery {
      display: block;
      --mini-h: clamp(60px, 9vw, 84px);
      width: 100vw;
      margin: 0.4rem 0 1rem calc(50% - 50vw);
      padding: 2px 0 6px;  /* room for the thumbnails' shadow */
      overflow: hidden;
      touch-action: pan-y;  /* sideways drags move the strip; vertical ones still scroll the page */
      user-select: none;
      -webkit-user-select: none;
    }
    .mini-gallery.is-dragging, .mini-gallery.is-dragging .mini-item { cursor: grabbing; }
    .mini-track {
      display: flex;
      width: max-content;
      will-change: transform;
    }
    .mini-item {
      flex: none;
      height: var(--mini-h);
      width: calc(var(--mini-h) * 16 / 9);  /* explicit: iOS Safari ignores aspect-ratio on a button */
      margin: 0 6px 0 0;  /* margins, not gap, so the two halves of the track are exactly equal */
      padding: 0;
      border: 0;
      border-radius: 6px;
      overflow: hidden;
      background: #111 center / cover no-repeat;  /* the script puts the poster here, behind the video */
      box-shadow: 0 1px 4px rgba(0, 0, 0, 0.18);  /* white-background videos keep an edge on the light page */
      cursor: pointer;
    }
    .mini-item video { display: block; width: 100%; height: 100%; object-fit: cover; pointer-events: none; }
    .mini-item:focus-visible { outline: 2px solid #4b8fd6; outline-offset: -2px; }
  }

  /* Pills */
  .pill-links {
    display: flex;
    flex-wrap: wrap;
    gap: 0.4rem;
    margin-bottom: 0.4rem;
  }

  .pill {
    padding: 0.17em 0.64em;
    font-size: 0.7rem;
    line-height: 1.15;
    white-space: nowrap;
    border-radius: 4px;
    background: #e6dbff;
    color: #4b2ca3;
    border: 1px solid #d1c2ff;
    display: inline-block;
    transition: background 0.15s, box-shadow 0.15s;
  }

  .pill:hover {
    background: #d4c4ff;
    box-shadow: 0 1px 4px rgba(75,44,163,0.15);
  }

  .pill-blue {
    padding: 0.17em 0.64em;
    font-size: 0.7rem;
    line-height: 1.15;
    white-space: nowrap;
    border-radius: 4px;
    background: #cce5ff;
    color: #004085;
    border: 1px solid #99ccff;
    display: inline-block;
    transition: background 0.15s, box-shadow 0.15s;
  }

  .pill-blue:hover {
    background: #b3d7ff;
    box-shadow: 0 1px 4px rgba(0,64,133,0.15);
  }

  /* Centre the capitals in the pill, not the line box, which leaves room below for descenders */
  @supports (text-box: trim-both cap alphabetic) {
    .pill, .pill-blue { text-box: trim-both cap alphabetic; padding-top: 0.42em; padding-bottom: 0.42em; }
  }

  .email-line {
    font-size: 0.85rem;
  }

  /* Each group of project cards: its title reads upward in a narrow column on the left, centred on the row */
  .project-group {
    display: grid;
    grid-template-columns: auto minmax(0, 1fr);
    gap: 0.7rem;
    margin-top: 0.9rem;
  }
  .project-group:first-child { margin-top: 0.4rem; }
  .project-group:has(> .card-stack-label) {
    position: relative;
    --series-width: calc((100% - 1.5rem) / 2);
  }
  .project-group:has(> .card-stack-label)::before {
    content: "";
    position: absolute;
    grid-area: 1 / 2 / 3 / 3;
    inset: 0 auto -5px 50%;
    width: calc(var(--series-width) + 8px);
    transform: translateX(-50%);
    box-sizing: border-box;
    border-radius: 12px;
    border: 1px solid rgba(0, 0, 0, 0.08);
    background: linear-gradient(105deg, #d6f1ff, #f0e7ff 52%, #ffe0f1);
    box-shadow: 0 3px 14px rgba(166, 145, 240, 0.2);
    pointer-events: none;
  }
  .group-title, .card-stack-label {
    font-family: Helvetica, Arial, sans-serif !important;
  }
  .group-title {
    border-radius: 12px;
    background: rgba(255, 255, 255, 0.88);
    border: 1px solid rgba(0, 0, 0, 0.08) !important;
  }
  .group-title {
    font-size: min(1.15rem, 1.17vw);  /* shorter than the cards beside it, so it never stretches their row */
    font-weight: bold;
    margin: 0;
    padding: 1rem 0.55rem;
    letter-spacing: 0.01em;
    writing-mode: vertical-rl;
    transform: rotate(180deg);
    text-align: center;
    align-self: stretch;  /* the box spans its row of cards; the words stay centred in it */
    box-shadow: 0 -6px 20px rgba(0, 0, 0, 0.08), 0 -1px 3px rgba(0, 0, 0, 0.06);  /* negative: the box is turned 180° */
  }
  .card-stack-label {
    grid-column: 2;
    justify-self: center;
    position: relative;
    display: grid;
    place-items: center;
    box-sizing: border-box;
    width: var(--series-width);
    margin: 0;
    padding: 0.35rem 0.75rem;
    text-align: center;
    font-size: var(--series-title-size, 1.125rem);
    font-weight: 700;
    line-height: 1.2;
    transform: translateY(0.35rem);
  }
  .card-stack-label ~ .group-title { grid-row: 2; }
  .card-stack-label ~ .projects-grid { grid-area: 2 / 2; }

  /* Keep layout changes in the gallery from moving the page's scroll position. */
  #research { overflow-anchor: none; }
  /* The gallery runs the full width of the window; it starts with its first card in line with the page text
     (--strip-inset, set by script) and the cards pass out of view at the window's edges */
  .research-strip .research-groups {
    display: flex;
    align-items: end;
    gap: 1.5rem;
    box-sizing: border-box;
    width: var(--strip-full-width, 100vw);
    margin-left: calc(-1 * var(--strip-inset, 0px));
    padding: 0.5rem var(--strip-inset, 0.5rem) 0.75rem;
    overflow: auto hidden;
    overflow-anchor: none;
    overscroll-behavior-x: contain;
    scrollbar-width: none;
  }
  .research-strip .project-group {
    position: relative;
    flex: none;
    grid-template-columns: max-content;
    grid-template-rows: calc(1.2 * var(--series-title-size, 1.125rem) + 0.7rem) auto;
    margin: 0;
    align-self: end;
  }
  .research-strip .group-title {
    position: absolute;
    width: 1px;
    height: 1px;
    padding: 0;
    overflow: hidden;
    clip-path: inset(50%);
  }
  .research-strip .card-stack-label { grid-area: 1 / 1; }
  .research-strip .project-group:has(> .card-stack-label)::before { grid-area: 1 / 1 / 3 / 2; }
  .research-strip .projects-grid {
    grid-area: 2 / 1;
    grid-template-columns: none;
    grid-auto-flow: column;
    grid-auto-columns: var(--strip-card-width);
  }
  .research-strip .project-group { min-height: var(--strip-group-height, auto); }
  .research-strip .research-groups { cursor: grab; }
  .research-strip .research-groups.is-dragging, .research-strip .research-groups.is-dragging * { cursor: grabbing; user-select: none; }
  /* Arrows at the window's edges, level with the middle of the cards: each press moves the gallery by one card */
  .research-strip { position: relative; }
  .strip-arrow { display: none; }
  .research-strip .strip-arrow {
    --edge: calc(0.75rem - var(--strip-inset, 0px));  /* the window's left edge, from inside #research's padding */
    display: grid;
    place-items: center;
    position: absolute;
    top: calc(0.5rem + var(--strip-group-height, 24rem) / 2);
    left: calc(var(--edge) + 0.6rem);
    z-index: 4;
    width: 2.75rem;
    height: 2.75rem;
    padding: 0;
    transform: translateY(-50%);
    border: 1px solid #c9c9cf;
    border-radius: 50%;
    background: rgba(255,255,255,0.94);
    box-shadow: 0 2px 8px rgba(0,0,0,0.16);
    cursor: pointer;
  }
  .research-strip .strip-arrow-next { left: calc(var(--edge) + var(--strip-full-width, 100vw) - 3.35rem); }
  .strip-arrow:hover { border-color: #55555c; box-shadow: 0 3px 12px rgba(0,0,0,0.26); }
  .strip-arrow:focus-visible { outline: 2px solid #1a73e8; outline-offset: 2px; }
  .strip-arrow svg { width: 20px; height: 20px; fill: none; stroke: #333; stroke-width: 1.8; stroke-linecap: round; stroke-linejoin: round; }
  /* While the gallery shows: a quiet note near the bottom of the window, centred, that scrolling down turns it into
     the grid. Not a control. */
  .research-grid-hint { display: none; }
  .research-strip .research-grid-hint {
    display: flex;
    flex-direction: column;
    align-items: center;
    position: fixed;
    left: 50%;
    bottom: 1.4rem;
    transform: translateX(-50%);
    z-index: 5;
    margin: 0;
    color: #8a8a94 !important;  /* the page forces black text everywhere */
    font: 600 0.72rem/1.1 Helvetica, Arial, sans-serif !important;
    letter-spacing: 0.05em;
    pointer-events: none;
    user-select: none;
  }
  .research-grid-hint svg { width: 14px; height: 14px; fill: none; stroke: #8a8a94; stroke-width: 1.8; stroke-linecap: round; stroke-linejoin: round; }
  @media (prefers-reduced-motion: no-preference) {
    .research-grid-hint svg { animation: grid-hint-nudge 2.4s ease-in-out infinite; }
  }
  @keyframes grid-hint-nudge { 0%, 70%, 100% { transform: translateY(0); } 35% { transform: translateY(3px); } }
  [data-bio-topic] {
    background: linear-gradient(105deg, #d6f1ff, #ffe0f1) no-repeat;
    background-size: var(--bio-progress, 0%) 100%;
    border-radius: 3px;
    box-decoration-break: slice;
  }
  @media (prefers-reduced-motion: no-preference) {
    .research-rows .project-group {
      animation: show-research-row 170ms ease-out both;
    }
    .research-rows .project-group:nth-child(2) { animation-delay: 35ms; }
    .research-rows .project-group:nth-child(3) { animation-delay: 70ms; }
  }
  @keyframes show-research-row {
    from { opacity: 0.15; transform: translateY(10px); }
    to { opacity: 1; transform: none; }
  }
  /* One card per row: the title becomes a frosted label above the cards that stays at the top of the screen while
     its group scrolls past, until the next group's label takes its place */
  @media (max-width: 1100px) {
    html { overflow-x: clip; }
    .project-group {
      grid-template-columns: minmax(0, 1fr);
      gap: 0.9rem;
      width: 100%;
      max-width: var(--single-column-width);
      margin: 1.6rem auto 0 auto;
    }
    .project-group:first-child { margin-top: 0.4rem; }
    /* The series block is as wide as the other cards in the column */
    .project-group:has(> .card-stack-label) {
      container-type: inline-size;
      --series-width: 100%;
    }
    .project-group:has(> .card-stack-label)::before {
      grid-area: 3 / 1 / 5 / 2;
      width: var(--series-width);
    }
    .card-stack-label { grid-area: 3 / 1; transform: translateY(0.45rem); }
    .card-stack-label ~ .group-title { grid-row: 1; }
    .card-stack-label ~ .projects-grid { display: contents; }
    .group-title {
      writing-mode: horizontal-tb;
      transform: none;
      position: sticky;
      top: 0.6rem;
      z-index: 200;
      align-self: start;
      text-align: center;
      font-size: clamp(1.05rem, 0.95rem + 0.6vw, 1.2rem);
      letter-spacing: 0.01em;
      line-height: 1.25;
      padding: 0.6rem 1rem;
      border-radius: 12px;
      background: #fff;  /* opaque, no backdrop blur: re-blurring the videos beneath every frame stutters phones */
      box-shadow: 0 6px 20px rgba(0, 0, 0, 0.08), 0 1px 3px rgba(0, 0, 0, 0.06);
    }
  }

  /* Grid */
  .projects-grid {
    display: grid;
    grid-template-columns: repeat(4, minmax(0, 1fr));
    gap: 1.5rem;
  }

  @media (max-width: 1400px) {
    .main-wrap { max-width: min(1280px, 90vw); }
  }

  @media (max-width: 1100px) {
    .projects-grid { grid-template-columns: minmax(0, 1fr); gap: 1.25rem; }
    .main-wrap {
      --single-column-width: 620px;
      max-width: min(92vw, calc(var(--single-column-width) + 1.5rem));
    }
    .project-card { padding: 1.1rem 1.2rem; }
    .project-card .authors { font-size: 0.88rem; margin-top: 0.55rem; }
    .project-card .venue { font-size: 0.8rem; }
    .project-card { --pill-size: 0.78rem; }
  }

  @media (max-width: 600px) {
    .main-wrap { max-width: none; margin: 0.25rem 1rem 1rem 1rem; }
    #research { padding: 0 !important; }
    .section-header { padding-left: 0; padding-right: 0; }
  }

  .project-card {
    background: #fff;
    border: 1px solid #e0e0e0;
    border-radius: 10px;
    padding: 1rem;
    transition: transform 0.2s ease, box-shadow 0.2s ease;
    container-type: inline-size;
    display: flex;
    flex-direction: column;
    position: relative;
    overflow: visible;
  }

  .project-card:hover {
    transform: translateY(-8px) scale(1.015);
    box-shadow: 0 18px 40px rgba(0,0,0,0.2), 0 8px 18px rgba(0,0,0,0.12);
  }

  .project-card h3 {
    font-family: Helvetica, Arial, sans-serif !important;
    font-size: 5.1cqi; /* the script's fit, approximately, so the first frame already has it */
    margin: 0 0 0.4rem 0;
    font-weight: bold;
    line-height: 1.3;
    white-space: nowrap;
    overflow-wrap: normal;
    overflow: hidden;
    text-overflow: clip;
  }
  @media (max-width: 1100px) {
    .project-card h3 { font-size: 17px; }
    #research { --series-title-size: 21px; }
  }
  @media (max-width: 600px) {
    .project-card h3 { font-size: min(17px, calc(4.8vw - 3.5px)); }
    #research { --series-title-size: max(18px, calc(4.8vw + 0.5px)); }
  }

  /* Clickable figures */
  .figure-with-text {
    position: relative;
  }

  .clickable-figure {
    width: 100%;
    border-radius: 6px;
    cursor: pointer;
    transition: opacity 0.15s;
  }

  video.clickable-figure { display: block; aspect-ratio: 16 / 9; object-fit: cover; background: #111; }
  /* Clip on the compositor, so phones do not flash black while a zoomed video plays inside a rounded frame */
  .video-player { isolation: isolate; -webkit-mask-image: -webkit-radial-gradient(white, black); }
  /* Card videos are zoomed toward the bubbles; the frame clips the rest */
  .figure-with-text:has(> video), .video-player { overflow: hidden; border-radius: 6px; }
  .project-card video.clickable-figure.zoom-pair { transform: scale(1.5); transform-origin: 46% 42%; }
  .figure-with-text.video-in-panel { aspect-ratio: 16 / 9; }
  .video-player { position: relative; width: 100%; min-width: 0; }
  @property --video-progress {
    syntax: "<percentage>";
    inherits: true;
    initial-value: 0%;
  }
  .video-scrubber {
    position: absolute;
    z-index: 1;
    inset: auto 5% 0;
    width: 90%;
    height: 24px;
    margin: 0;
    appearance: none;
    background: transparent;
    border: 0;
    padding: 0;
    outline: none;
    box-shadow: none;
    -webkit-tap-highlight-color: transparent;
    --video-ink: #fff;
    --video-progress: 0%;
    --video-track: linear-gradient(to right, var(--video-ink) var(--video-progress),
      color-mix(in srgb, var(--video-ink) 40%, transparent) var(--video-progress));
    opacity: 0;
    cursor: pointer;
    touch-action: none;
    transition: opacity 0.16s ease, --video-progress 0.22s linear;
  }
  .video-player:has(.light-video) .video-scrubber { --video-ink: #181818; }
  .project-card:hover .video-scrubber,
  .modal-content:hover .video-scrubber { opacity: 0.85; }
  .video-scrubber:focus-visible { opacity: 1; }
  @media (any-pointer: coarse) {
    .video-scrubber { height: 44px; }
    .video-scrubber:active { opacity: 1; }
  }
  .video-scrubber::-webkit-slider-runnable-track {
    height: 3px;
    border-radius: 2px;
    background: var(--video-track);
  }
  .video-scrubber::-webkit-slider-thumb {
    appearance: none;
    width: 0;
    height: 2px;
    background: transparent;
  }
  .video-scrubber::-moz-range-track { height: 3px; border-radius: 2px; background: var(--video-track); }
  .video-scrubber::-moz-range-thumb { width: 0; height: 2px; border: 0; background: transparent; }
  .video-scrubber:disabled { visibility: hidden; }
  .card-stack .is-side .video-scrubber { visibility: hidden; }
  .modal-media video.clickable-figure {
    width: 100%;
    max-height: min(640px, 62vh);
    object-fit: contain;
    cursor: default;
    opacity: 1;
  }
  #modal-img[hidden] { display: none; }

  img.clickable-figure:hover {
    opacity: 0.85;
  }

  .figure-text {
    display: none;
  }

  /* Status badges */
  .figure-badge {
    position: absolute;
    top: 0;
    right: 0;
    padding: 0.12rem 0.45rem;
    font-size: 0.7rem;
    border-radius: 4px;
    background: #e6dbff;
    color: #4b2ca3;
    border: 1px solid #d1c2ff;
    display: inline-block;
    z-index: 50;
    transform: translate(50%, -50%);
  }

  /* Modal overlay */
  .modal-overlay {
    position: fixed;
    top: 0; left: 0; right: 0; bottom: 0;
    background: rgba(0,0,0,0.6);
    z-index: 10000;
    justify-content: center;
    align-items: center;
    padding: 1.5rem;
    display: flex;
    opacity: 0;
    visibility: hidden;
    pointer-events: none;
    transition: opacity 0.18s ease, visibility 0.18s ease;
  }

  .modal-overlay.active {
    opacity: 1;
    visibility: visible;
    pointer-events: auto;
  }

  .modal-content {
    background: #fff;
    border-radius: 18px;
    width: min(1020px, 92vw);
    max-height: 86vh;
    padding: 0.5rem 2.1rem 1.8rem;
    position: relative;
    box-sizing: border-box;
    transform-origin: top left;
    overflow: hidden;
    box-shadow: 0 28px 80px rgba(0,0,0,0.24);
    will-change: transform, opacity;
  }

  .modal-body {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1.5rem;
    align-items: center;
  }

  .modal-media {
    display: flex;
    align-items: center;
    justify-content: center;
    min-height: 0;
  }

  .modal-content img {
    width: 100%;
    max-height: min(640px, 62vh);
    object-fit: contain;
    border-radius: 10px;
    margin: 0;
    display: block;
    will-change: transform, opacity;
  }

  .modal-copy {
    display: flex;
    flex-direction: column;
    justify-content: flex-start;
    min-width: 0;
    padding: 0.1rem 0.2rem 0 0;
    font-size: 0.9rem;
    line-height: 1.5;
    color: #222;
  }

  .modal-copy > *:last-child {
    margin-bottom: 0;
  }

  .modal-content[data-animating="true"] .modal-copy {
    opacity: 0;
  }

  .modal-content[data-animating="false"] .modal-copy {
    opacity: 1;
    transition: opacity 0.01s linear;
  }

  .modal-content[data-reveal-copy="true"] .modal-copy {
    opacity: 1;
    transition: opacity 0.01s linear;
  }

  /* Briefly forces the title/author lines onto a single line so JS can measure
     the width they need, before restoring normal (wrappable) layout. */
  .modal-content.measuring-width .modal-title,
  .modal-content.measuring-width .modal-paper-title,
  .modal-content.measuring-width .modal-venue,
  .modal-content.measuring-width .modal-authors,
  .modal-content.measuring-width .modal-authors p {
    white-space: nowrap;
  }

  .modal-close {
    position: sticky;
    top: 0;
    z-index: 2;
    display: grid;
    place-items: center;
    width: 44px;
    height: 44px;
    margin: 0 0 0.15rem auto;
    padding: 0;
    background: #fff;
    border: none;
    border-radius: 50%;
    font-size: 2.15rem;
    cursor: pointer;
    color: #666;
    line-height: 1;
  }

  .modal-close:hover {
    color: #111;
  }

  .authors { font-size: 0.75rem; margin: 0.25rem 0 0 0; }
  .author-name { white-space: nowrap; }
  .venue, .series-venue { font-size: 0.7rem; font-style: italic; margin: 0; }
  /* Equal-contribution asterisks: tucked against the name with their tops level with the capitals, without opening up
     the line spacing. The theme's own lift (position: relative; top: -0.5em) is cancelled so it does not add to this. */
  sup {
    position: static;
    top: auto;
    font-size: 0.8em;
    font-weight: normal;
    line-height: 0;
    vertical-align: 0.3em;
    margin: 0 0 0 0.01em;
    letter-spacing: 0;
  }
  .equal-note sup { margin: 0 0.05em 0 0.15em; }  /* a little air after the italic "(" */
  .modal-equal sup { margin: 0 0.05em 0 0; }
  .venue:has(.equal-note) { display: flex; justify-content: space-between; align-items: baseline; gap: 0.5em; }
  .venue .equal-note { font-style: italic; white-space: nowrap; opacity: 0.7; }
  .modal-venue .equal-note { display: none; }
  .links { padding-top: 0.5rem; }

  /* Links sit at the foot of the card, so they line up across cards whatever is above them */
  .project-card .links.pill-links {
    flex-wrap: nowrap;
    gap: min(0.4rem, 3cqi);
    overflow: hidden;
    margin-top: auto;
  }
  /* Pills shrink with the card, so that four of them always fit on one line */
  .project-card .pill, .project-card .pill-blue {
    font-size: min(var(--pill-size, 0.7rem), 5.2cqi);
    padding-left: 0.5em;
    padding-right: 0.5em;
    will-change: transform;  /* its own layer: the text keeps its place in the pill at fractional display scalings */
  }

  /* Scale text only when a card is narrower than 260px (window squished) */
  @container (max-width: 260px) {
    .authors,
    .series-authors { font-size: clamp(0.45rem, 4.5cqi, 0.75rem); }
    .venue, .series-venue { font-size: clamp(0.4rem, 4.2cqi, 0.7rem); }
  }

  .modal-title { font-size: 1.08rem; font-weight: bold; margin: 0 0 0.45rem 0; line-height: 1.3; }
  .modal-paper-title { font-size: 0.85rem; color: #555; margin: -0.25rem 0 0.5rem 0; line-height: 1.3; }
  .modal-authors { font-size: 0.87rem; margin: 0 0 0.28rem 0; color: #444; }
  .modal-venue { font-size: 0.82rem; font-style: italic; margin: 0 0 0.85rem 0; color: #666; }
  .modal-desc { margin-bottom: 0.85rem; }
  .modal-desc p:first-child { margin-top: 0; }
  .modal-desc p:last-child { margin-bottom: 0; }
  .modal-equal { font-size: 0.78rem; font-style: italic; color: #888; margin-top: 0.55rem; }
  .modal-pills { display: flex; flex-wrap: wrap; gap: 0.45rem; margin-top: 0.7rem; }

  /* A paper series opens as one panel: every part side by side on the series' own background */
  .modal-series[hidden] { display: none; }
  .modal-content.is-series {
    width: min(1500px, 96vw);
    max-height: 92vh;
    overflow-y: auto;
    overscroll-behavior: contain;
    padding: 0.5rem 1.4rem 1.4rem;
    background: linear-gradient(105deg, #d6f1ff, #f0e7ff 52%, #ffe0f1);
  }
  .modal-content.is-series .modal-body,
  .modal-content.is-series .modal-previews { display: none; }
  .modal-series-title {
    margin: -2.6rem 3.4rem 0.9rem;
    text-align: center;
    font: 700 1.2rem/1.3 Helvetica, Arial, sans-serif !important;
  }
  /* Each part takes eight rows of the shared grid (media, title, paper title, authors, venue, description, note,
     links) through subgrid, so every slot lines up across the parts and all parts are equally tall. */
  .modal-series-parts {
    display: grid;
    grid-template-columns: repeat(4, minmax(0, 1fr));
    column-gap: 1rem;
    row-gap: 0;
  }
  .series-part-panel {
    display: grid;
    grid-row: span 8;
    grid-template-rows: subgrid;
    align-content: start;
    margin-bottom: 1rem;  /* space between rows of parts when they wrap */
    min-width: 0;
    padding: 0.8rem;
    border-radius: 12px;
    background: #fff;
    border: 1px solid rgba(0, 0, 0, 0.08);
    box-shadow: 0 3px 14px rgba(166, 145, 240, 0.2);
    font-size: 0.84rem;
    line-height: 1.45;
    color: #222;
  }
  .series-part-panel .video-player { border-radius: 8px; margin-bottom: 0.7rem; }
  .series-part-panel video.clickable-figure {
    width: 100%;
    aspect-ratio: 16 / 9;
    object-fit: contain;
    cursor: default;
    opacity: 1;
  }
  .series-part-panel video.light-video { background: #fff; }  /* no dark sliver at a rounded edge */
  .series-part-panel .modal-title { font-size: 1rem; }
  .series-part-panel .modal-authors { font-size: 0.82rem; }
  .series-part-panel .modal-venue { font-size: 0.78rem; margin-bottom: 0.6rem; }
  .series-part-panel .modal-desc { margin-bottom: 0; }
  .series-part-panel .modal-equal { margin: 0.55rem 0 0; }
  .series-part-panel .modal-pills { margin: 0; padding-top: 0.7rem; align-self: end; }
  .series-part-panel > :empty { margin: 0; padding: 0; }  /* an empty slot keeps its row but takes no space */
  @media (max-width: 1100px) {
    .modal-series-parts { grid-template-columns: repeat(2, minmax(0, 1fr)); }
  }
  @media (max-width: 820px) {
    .modal-content.is-series { max-height: 86dvh; padding: 0.35rem 0.75rem 0.9rem; }
    .modal-series-parts { grid-template-columns: minmax(0, 1fr); }
    .modal-series-title { margin: -2.5rem 3rem 0.7rem; font-size: 1.05rem !important; }
  }

  /* Series parts copied into the modal lose their flex parent, so lay
     them out as spaced inline blocks (name over its own "Submitted"). */
  .modal-authors .series-part {
    display: inline-block;
    vertical-align: top;
    margin-right: 1.4rem;
  }
  .modal-authors .series-part:last-child { margin-right: 0; }
  .modal-authors .series-part .series-venue { color: #666; }

  /* Full paper title + author list for each part of a series, shown in the modal */
  .series-part-full { margin-bottom: 0.6rem; }
  .series-part-full:last-child { margin-bottom: 0; }
  .series-full-title { margin: 0 0 0.15rem 0; }
  .series-full-authors { margin: 0; color: #444; }
  .series-full-venue { font-style: italic; font-size: 0.82rem; color: #666; margin: 0.15rem 0 0 0; }

  /* Three-part series authors grid */
  .series-authors {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 0.05rem 0;
    font-size: 0.75rem;
    margin: 0.25rem 0 0 0;
  }
  .series-authors .label { font-style: normal; }
  #research .series-authors .label { display: none; }

  /* Three-part series: each "Name + Submitted" is one non-breaking block
     that wraps as a whole unit, so names never split mid-phrase. */
  .series-parts {
    display: flex;
    flex-wrap: wrap;
    gap: 0.3rem 1rem;
  }
  .series-part {
    white-space: nowrap;
    line-height: 1.3;
  }

  /* Previews (paper/video/poster): side-by-side on desktop, stacked on mobile */
  .modal-previews {
    display: none;
    grid-template-columns: 1fr 1fr;
    gap: 1.5rem;
    margin-top: 1.5rem;
  }

  .modal-content.has-previews .modal-previews {
    display: grid;
  }

  /* A single preview (e.g. just a poster) keeps the same width it would
     have had as one half of the two-column grid, just centered. */
  .modal-previews.single-preview {
    grid-template-columns: 1fr;
  }

  .modal-previews.single-preview .preview-box {
    width: 100%;
    max-width: calc((100% - 1.5rem) / 2);
    margin: 0 auto;
  }

  @media (min-width: 821px) {
    .modal-content.has-previews {
      width: min(1500px, 96vw);
      overflow-y: auto;
      max-height: 94vh;
    }
  }
  /* One column (and phones): the page always shows around the popout, so there is somewhere to tap to close it */
  @media (max-width: 1100px) {
    .modal-overlay { padding: 2.5rem 1.25rem; }
    .modal-content, .modal-content.has-previews, .modal-content.is-series {
      max-width: calc(100vw - 2.5rem);
      max-height: calc(100dvh - 5rem);
    }
    .modal-content.is-series { width: calc(100vw - 2.5rem); }
  }
  @media (min-width: 1101px) {
    /* Wide screens, one row: media, text, then each preview in a 16:9 frame like the media, so the popout is only as
       tall as that row. Narrower screens keep previews in a row beneath, at a usable size. The poster's zoomed
       panels (poster-focus) keep their own full-width view. */
    .modal-content.has-previews:not(.poster-focus) {
      display: grid;
      grid-template-columns: minmax(0, 1fr) minmax(0, 1.4fr) repeat(var(--previews, 1), minmax(0, 1fr));
      column-gap: 1.2rem;
      align-items: center;
      padding: 3.2rem 1.6rem 1.6rem;  /* the close button sits in the top margin, clear of the row */
    }
    .modal-content.has-previews:not(.poster-focus) .modal-close { position: absolute; top: 0.3rem; right: 0.5rem; margin: 0; }
    .modal-content.has-previews:not(.poster-focus) .modal-body,
    .modal-content.has-previews:not(.poster-focus) .modal-previews { display: contents; }
    .modal-content.has-previews:not(.poster-focus) .modal-previews .preview-box {
      width: 100%;
      max-width: none;
      margin: 0;
      aspect-ratio: 16 / 9;
      min-height: 0;
      padding-top: 0;
      height: auto;
      position: relative;
    }
    .modal-content.has-previews:not(.poster-focus) .preview-box > a { height: 100%; }
    .modal-content.has-previews:not(.poster-focus) .preview-box img {
      width: 100%;
      height: 100%;
      object-fit: contain;
    }
    .modal-content.has-previews:not(.poster-focus) .modal-copy { font-size: 0.85rem; }
  }

  .preview-box {
    display: block;
    border-radius: 10px;
    overflow: hidden;
    background: #f6f8fa;
    border: 1px solid #e0e0e0;
  }

  .preview-video {
    position: relative;
    padding-top: 56.25%; /* 16:9 */
    height: 0;
  }

  .preview-video iframe {
    position: absolute;
    top: 0; left: 0;
    width: 100%;
    height: 100%;
    border: 0;
  }

  .preview-poster {
    display: flex;
    align-items: flex-start;
    justify-content: center;
    min-height: 160px;
    cursor: pointer;
  }

  .preview-poster {
    position: relative;
  }

  .preview-poster > a {
    display: block;
    width: 100%;
  }

  .preview-poster img {
    width: 100%;
    height: auto;
    max-height: none;
    object-fit: fill;
    will-change: auto;
    display: block;
  }

  .poster-nav {
    position: absolute;
    top: 50%;
    transform: translateY(-50%);
    width: 2.4rem;
    height: 2.4rem;
    border: 0;
    border-radius: 50%;
    background: rgba(30, 30, 40, 0.62);
    color: #fff;
    font-size: 1.7rem;
    line-height: 1;
    padding: 0 0 0.2rem;
    cursor: pointer;
    opacity: 0.85;
    transition: opacity 0.15s, background 0.15s;
  }

  .poster-nav[hidden] { display: none; }
  .poster-nav:hover { opacity: 1; background: rgba(30, 30, 40, 0.85); }
  .poster-prev { left: 0.6rem; }
  .poster-next { right: 0.6rem; }

{% include poster_pan.css %}

  /* Touch: larger arrow hitboxes */
  .poster-nav::after {
    content: "";
    position: absolute;
    inset: -0.6rem;
  }
  @media (pointer: coarse) {
    .poster-nav { width: 3rem; height: 3rem; }
    .poster-nav::after { inset: -0.8rem; }
  }

  .modal-previews .preview-box.poster-expanded {
    grid-column: 1 / -1;
    width: 100%;
    max-width: 100% !important;
  }

  .modal-content.poster-focus .modal-body,
  .modal-content.poster-focus .modal-previews > :not(.poster-expanded) {
    display: none;
  }

  .modal-content.poster-focus .modal-previews {
    margin-top: 0;
  }

  .preview-paper {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 0.5rem;
    min-height: 220px;
    color: #666;
    font-size: 0.85rem;
    text-align: center;
    border-style: dashed;
    cursor: pointer;
    transition: background 0.15s;
  }

  .preview-paper:hover {
    background: #eef1f4;
  }

  .preview-paper-icon {
    font-size: 1.8rem;
  }

  .preview-paper-img {
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
  }

  .preview-paper-img img {
    width: 100%;
    height: auto;
    display: block;
  }

  @media (max-width: 700px) {
    .modal-previews {
      grid-template-columns: 1fr;
    }

    .modal-previews.single-preview .preview-box {
      max-width: 100%;
    }
  }

  @media (max-width: 820px) {
    .modal-overlay {
      padding: 0.75rem;
    }

    .modal-content {
      width: min(92vw, 640px);
      min-height: auto;
      max-height: 78vh;
      max-height: 78dvh;
      padding: 0.35rem 1rem 1rem;
      overscroll-behavior: contain;
      overflow-y: auto;
    }

    .modal-body {
      grid-template-columns: 1fr;
      gap: 1rem;
    }

    .modal-content img, .modal-media video.clickable-figure {
      max-height: 40vh;
    }

    .modal-copy {
      max-width: none;
      padding-right: 0;
    }
  }

  /* A stack of cards over two grid columns: the front card faces the viewer in the middle, its neighbours in the
     order sit behind it to either side and turn away. Every card has the width of one column. */
  .card-stack {
    grid-column: span 2;
    display: grid;
    grid-template-columns: minmax(0, 1fr);
    min-width: 0;
    position: relative;
    z-index: 0;
    cursor: grab;
    touch-action: pan-y;  /* horizontal drags turn the stack; vertical ones scroll the page */
    outline: none;
  }
  .project-card h3 .project-title,
  .project-card h3 .series-number { font-family: inherit !important; }
  .card-stack.is-dragging, .card-stack.is-dragging .project-card { cursor: grabbing; user-select: none; }
  .card-stack > .project-card {
    grid-area: 1 / 1;
    justify-self: center;
    width: calc((100% - 1.5rem) / 2);  /* one column of the grid */
    box-sizing: border-box;
    min-width: 0;
    transition: box-shadow 0.2s ease, opacity 0.2s ease;  /* position is driven frame by frame from script */
  }
  /* Cards behind fade toward the page colour (opaque, so cards farther back never show through) */
  .card-stack > .project-card::after {
    content: "";
    position: absolute;
    inset: -1px;
    border-radius: 10px;
    background: #f5f5f5;
    opacity: var(--fade, 0);
    pointer-events: none;
  }
  @media (hover: hover) {
    .card-stack:not(.is-dragging):has(> .project-card:hover) > .project-card:not(:hover) { opacity: 0.18; }
    .card-stack:not(.is-dragging) > .project-card:hover::after { opacity: 0; }
  }
  .card-stack > .project-card.is-side { cursor: pointer; box-shadow: 0 6px 18px rgba(0,0,0,0.14); }
  .card-stack > .project-card.is-side * { pointer-events: none; }
  .card-stack > .project-card.is-side a.pill { pointer-events: auto; }
  @media (max-width: 1100px) {
    /* The stack fills the column; the front card takes 62% of it and the side cards turn as on desktop, so all four
       parts show inside the series box */
    .card-stack { grid-column: auto; justify-self: stretch; width: 100%; }
    .card-stack > .project-card { width: 62%; }
  }
  .card-stack img.clickable-figure { display: block; aspect-ratio: 16 / 9; object-fit: contain; background: #fff; }
</style>

<div class="modal-overlay" id="desc-modal">
  <div class="modal-content">
    <button class="modal-close" aria-label="Close">&times;</button>
    <div class="modal-body">
      <div class="modal-media">
        <img id="modal-img" src="" alt="">
      </div>
      <div class="modal-copy">
        <p class="modal-title" id="modal-title"></p>
        <p class="modal-paper-title" id="modal-paper-title" style="display:none;"></p>
        <div class="modal-authors" id="modal-authors"></div>
        <p class="modal-venue" id="modal-venue"></p>
        <div class="modal-desc" id="modal-text"></div>
        <p class="modal-equal" id="modal-equal" style="display:none;"><sup>*</sup>Equal contribution</p>
        <div class="modal-pills" id="modal-pills"></div>
      </div>
    </div>
    <div class="modal-previews" id="modal-previews"></div>
    <div class="modal-series" id="modal-series" hidden>
      <p class="modal-series-title"></p>
      <div class="modal-series-parts"></div>
    </div>
  </div>
</div>

<script>
/* Author homepage links — edit URLs here; leave "" to skip linking */
const authorLinks = {
  "Magoon":   "",
  "Liu":      "https://xinyunliux.github.io/",
  "Guan":     "https://www.hull.ac.uk/staff-directory/jian-hui-guan",
  "Tamim":    "https://saiful-tamim.github.io/",
  "Stone":    "https://stonelab.princeton.edu/index.php?id=people",
  "Sáenz":    "https://www.pml.unc.edu/about-me",
  "Yang":     "https://fengyuyang25.github.io/",
  "Aigerman": "https://noamaig.github.io/",
  "Kovalsky": "https://shaharkov.github.io/",
  "Durey":    "https://www.gla.ac.uk/schools/mathematicsstatistics/staff/matthewdurey/",
  "Camassa":  "https://math.unc.edu/faculty-member/camassa-roberto/",
  "Stein":    "David B. Stein",
  "Stein":    "https://users.flatironinstitute.org/~dstein/",
  "Weady":    "https://users.flatironinstitute.org/~sweady/",
  "Watts":    "https://www.linkedin.com/in/tyler-watts-ty12"
};

/* Full names for each author, keyed by the short last name used in authorLinks.
   Used so links/highlighting apply to the full name too when it's spelled out. */
const authorFullNames = {
  "Magoon":   "Connor W. Magoon",
  "Liu":      "Xinyun Liu",
  "Guan":     "Jian H. Guan",
  "Tamim":    "Saiful I. Tamim",
  "Stone":    "Howard A. Stone",
  "Sáenz":    "Pedro J. Sáenz",
  "Yang":     "Fengyu Yang",
  "Aigerman": "Noam Aigerman",
  "Kovalsky": "Shahar Z. Kovalsky",
  "Durey":    "Matthew Durey",
  "Camassa":  "Roberto Camassa",
  "Watts":    "Tyler Watts"
};

/* Previews shown under the modal (side-by-side on desktop, stacked on mobile).
   "paper" falls back to a placeholder box when no preview image exists. */
const paperPreviewImages = {
  "Galloping Bubbles": "/images/paper_previews/nat_com.png",
  "dQP: Differentiating Quadratic Programs": "/images/paper_previews/dqp.png",
  "dOPT: Differentiating Conic Optimization": "/images/paper_previews/dopt.png",
  "Traveling Faraday Waves": "/images/paper_previews/faraday.png"
};

const modalPreviewConfig = {
  "dOPT: Differentiating Conic Optimization": [
    { type: "paper", label: "Preprint" }
  ],
  "dQP: Differentiating Quadratic Programs": [
    { type: "paper", label: "Paper" },
    { type: "poster", label: "Poster" }
  ],
  "Galloping Bubbles": [
    { type: "paper", label: "Paper" },
    { type: "video", label: "Video" }
  ],
  "Traveling Faraday Waves": [
    { type: "paper", label: "Gallery Paper" },
    { type: "video", label: "Video" }
  ],
  "Adaptive Polar Closure": [
    { type: "poster", label: "Poster" }
  ]
};

{% include poster_panels.js %}

/* Local downscaled copies: iOS blurs very large images when zoomed */
const posterPreviewSrc = {
  "dQP: Differentiating Quadratic Programs": "/images/dqp_neurips_2025_poster_preview.jpg",
  "Adaptive Polar Closure": "/images/connor_flatiron_2026_poster_preview.jpg"
};

/* Step -1 shows the whole poster; step i zooms to panel i */
function setPosterStep(box, step) {
  var panels = posterPanels[box.dataset.poster];
  var img = box.querySelector('img');
  if (!panels || !img) return;
  var n = panels.length;
  if (step >= n) step = -1;
  if (step < -1) step = -1;
  box.dataset.step = step;
  var prev = box.querySelector('.poster-prev');
  if (prev) prev.hidden = step < 0;
  var bar = box.querySelector('.poster-pan');
  if (bar && !box._panReady) { posterPanSetup(box, img, bar); box._panReady = true; }
  box._pan = null;
  if (bar) bar.hidden = true;
  /* Zoomed panels hide the rest of the popout; the poster becomes its only content */
  box.classList.toggle('poster-expanded', step >= 0);
  var mc = box.closest('.modal-content');
  if (mc) mc.classList.toggle('poster-focus', step >= 0);
  var W = img.clientWidth, H0 = W * img.naturalHeight / img.naturalWidth;
  var ease = 'cubic-bezier(0.22, 0.61, 0.36, 1)';
  img.style.transformOrigin = '0 0';
  img.style.transition = 'transform 0.6s ' + ease;
  if (step < 0) {
    img.style.transform = '';
    box.style.height = '';
    return;
  }
  /* Fixed box for every panel: tall enough for the tallest width-filling panel,
     capped by the window, so the arrows never move */
  var boxH = 0;
  panels.forEach(function (q) { boxH = Math.max(boxH, 0.94 * q[3] * H0 / q[2]); });
  boxH = Math.min(boxH, 0.8 * window.innerHeight);
  box.style.height = boxH + 'px';
  /* Each panel is fit and centred in the box */
  var p = panels[step];
  var sw = 0.94 / p[2], sh = 0.94 * boxH / (p[3] * H0);
  var s = Math.min(sw, sh);
  var tx = W / 2 - (p[0] + p[2] / 2) * s * W;
  if (bar && posterIsWide(p, H0 / W)) {
    s = Math.min(sh, 2 * sw);
    box._pan = posterPanRange(p, s, W, W);
    tx = box._pan.left;
  }
  var ty = boxH / 2 - (p[1] + p[3] / 2) * s * H0;
  if (box._pan) {
    box._pan.ty = ty; box._pan.s = s; box._pan.f = 0;
    bar.value = 0; bar.hidden = false;
  }
  img.style.transform = 'translate(' + tx + 'px,' + ty + 'px) scale(' + s + ')';
}

function getYouTubeEmbedUrl(url, startSeconds) {
  var idMatch = url.match(/(?:youtu\.be\/|[?&]v=)([^&]+)/);
  var id = idMatch ? idMatch[1] : '';
  if (!id) return '';
  var params = 'autoplay=1&mute=1&playsinline=1';
  if (startSeconds) params += '&start=' + startSeconds;
  return 'https://www.youtube.com/embed/' + id + '?' + params;
}

/* Skip past the title card for these videos once they autoplay */
const videoStartSeconds = {
  "Galloping Bubbles": 5,
  "Traveling Faraday Waves": 3
};

/* Full paper title + author list for each part of a multi-paper card, shown in the
   modal in place of the card's terse author line. (None at present.) */
const seriesFullAuthors = {};

/* Actual paper title + full author list, shown in the modal for single-paper
   cards in place of the card's shorthand title/author line. */
const paperFullInfo = {
  "dOPT: Differentiating Conic Optimization": {
    title: "dOPT: Differentiating Conic Optimization via Geometric Reduction",
    authors: "Fengyu Yang, Connor W. Magoon, Tyler Watts, Shahar Z. Kovalsky"
  },
  "Film-Separated Galloping Bubbles": {
    title: "Film-Separated Galloping Bubbles",
    authors: "Jian H. Guan, Xinyun Liu, Saiful I. Tamim, Connor W. Magoon, Pedro J. Sáenz"
  },
  "Comparative Galloping Simulations": {
    title: "Comparative Galloping Simulations",
    authors: "Connor W. Magoon, Saiful I. Tamim, Pedro J. Sáenz"
  },
  "Theory of Sessile Galloping": {
    title: "Theory of Sessile Galloping",
    authors: "Saiful I. Tamim, Connor W. Magoon, Pedro J. Sáenz"
  },
  "dQP: Differentiating Quadratic Programs": {
    title: "Differentiation Through Black-Box Quadratic Programming Solvers",
    authors: "Connor W. Magoon<sup>*</sup>, Fengyu Yang<sup>*</sup>, Noam Aigerman, Shahar Z. Kovalsky"
  },
  "Galloping Bubbles": {
    title: "Galloping Bubbles",
    authors: "Jian H. Guan<sup>*</sup>, Saiful I. Tamim<sup>*</sup>, Connor W. Magoon<sup>*</sup>, Howard A. Stone, Pedro J. Sáenz"
  },
  "Traveling Faraday Waves": {
    title: "Traveling Faraday waves",
    authors: "Jian H. Guan, Connor W. Magoon, Matthew Durey, Roberto Camassa, Pedro J. Sáenz"
  },
  "Adaptive Polar Closure": {
    title: "Adaptive Closure for Polar Active Fluids",
    authors: "Connor W. Magoon, David B. Stein, Scott Weady"
  },
  "Confined Polar Active Suspensions": {
    title: "Confined Polar Active Suspensions",
    authors: "Connor W. Magoon, Scott Weady"
  },
  "Collective Galloping Bubbles": {
    title: "Collective Galloping Bubbles",
    authors: "Connor W. Magoon, Xinyun Liu, Pedro J. Sáenz"
  },
  "Neural Mappings": {
    title: "Neural Mappings",
    authors: "Connor W. Magoon, Noam Aigerman, Shahar Z. Kovalsky"
  }
};

function projectTitle(card) {
  var heading = card && (card.querySelector('h3 .project-title') || card.querySelector('h3'));
  return heading ? heading.textContent.trim() : '';
}

function buildPreviewHTML(card) {
  if (!card) return '';
  var title = projectTitle(card);
  var config = modalPreviewConfig[title];
  var links = card.querySelector('.links.pill-links');
  if (!config || !links) return '';

  var anchors = Array.from(links.querySelectorAll('a'));
  var boxes = config.map(function (item) {
    var anchor = anchors.find(function (a) { return a.textContent.trim() === item.label; });
    if (!anchor) return '';
    var href = anchor.href;

    if (item.type === 'video') {
      var embedUrl = getYouTubeEmbedUrl(href, videoStartSeconds[title]);
      if (!embedUrl) return '';
      return '<div class="preview-box preview-video"><iframe src="' + embedUrl +
        '" title="Video preview" allow="autoplay; accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen loading="lazy"></iframe></div>';
    }
    if (item.type === 'poster') {
      var nav = posterPanels[title] ?
        '<button type="button" class="poster-nav poster-prev" aria-label="Previous panel" hidden>&#8249;</button>' +
        '<button type="button" class="poster-nav poster-next" aria-label="Next panel">&#8250;</button>' +
        '<input type="range" class="poster-pan" min="0" max="1000" value="0" aria-label="Pan across panel" hidden>' : '';
      return '<div class="preview-box preview-poster" data-poster="' + title.replace(/"/g, '&quot;') + '" data-step="-1">' +
        '<a href="' + href + '" target="_blank"><img src="' + (posterPreviewSrc[title] || href) + '" alt="Poster" decoding="async"></a>' + nav + '</div>';
    }
    var paperImg = paperPreviewImages[title];
    if (paperImg) {
      return '<a class="preview-box preview-paper-img" href="' + href + '" target="_blank"><img src="' + paperImg + '" alt="Paper preview"></a>';
    }
    return '<a class="preview-box preview-paper" href="' + href + '" target="_blank">' +
      '<span class="preview-paper-icon">&#128196;</span><span>Paper preview coming soon</span></a>';
  }).filter(Boolean);

  return boxes.join('');
}

document.addEventListener('DOMContentLoaded', function () {
  var modal = document.getElementById('desc-modal');
  var modalContent = modal ? modal.querySelector('.modal-content') : null;
  var modalImg = document.getElementById('modal-img');
  var modalMediaSlot = modalImg.parentElement;
  var modalMedia = modalImg;  /* whichever of the two the open card uses */
  var modalTitle = document.getElementById('modal-title');
  var modalPaperTitle = document.getElementById('modal-paper-title');
  var modalAuthors = document.getElementById('modal-authors');
  var modalVenue = document.getElementById('modal-venue');
  var modalText = document.getElementById('modal-text');
  var modalEqual = document.getElementById('modal-equal');
  var modalPills = document.getElementById('modal-pills');
  var modalPreviews = document.getElementById('modal-previews');
  var modalSeries = document.getElementById('modal-series');
  var closeBtn = modal ? modal.querySelector('.modal-close') : null;
  const research = document.getElementById('research');
  if (!research || !modal || !modalContent || !closeBtn) return;

  function escapeRe(s) {
    return s.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
  }

  function formatAuthorsHTML(html, skipHighlight) {
    if (!skipHighlight) {
      const magoonAlts = [authorFullNames['Magoon'], 'Magoon'].map(escapeRe).join('|');
      const magoonRe = new RegExp('(?<![\\wÀ-ɏ])(' + magoonAlts + ')(?![\\wÀ-ɏ])', 'g');
      html = html.replace(magoonRe, '<span style="color:#4b2ca3;font-weight:bold;">$1</span>');
    }
    /* Link other authors — match the full name first (if spelled out), else the short last name */
    Object.entries(authorLinks).forEach(function ([name, url]) {
      if (!url) return;
      const full = authorFullNames[name];
      const alts = (full ? [full, name] : [name]).map(escapeRe).join('|');
      const re = new RegExp('(?<![\\wÀ-ɏ])(' + alts + ')(?![\\wÀ-ɏ])', 'g');
      html = html.replace(re, '<a href="' + url + '" target="_blank" style="color:inherit;text-decoration:none;cursor:pointer;">$1</a>');
    });
    /* Each name is kept whole: a name that does not fit moves to the next line instead of breaking inside it */
    return html.split(', ').map(function (name) { return '<span class="author-name">' + name + '</span>'; }).join(', ');
  }

  const targets = research.querySelectorAll('.authors, .series-authors span:not(.label):not(.series-venue)');

  targets.forEach(function (el) {
    /* Highlight own name in purple, except on ongoing projects */
    const card = el.closest('.project-card');
    const badge = card && card.querySelector('.figure-badge');
    const isOngoing = badge && badge.textContent.trim() === 'Ongoing';
    el.innerHTML = formatAuthorsHTML(el.innerHTML, isOngoing);
  });

  modalPreviews.addEventListener('click', function (e) {
    var btn = e.target.closest('.poster-nav');
    if (!btn) return;
    var box = btn.closest('.preview-poster');
    var step = parseInt(box.dataset.step, 10);
    setPosterStep(box, btn.classList.contains('poster-next') ? step + 1 : step - 1);
  });

  var activeTrigger = null;
  var activePlayer = null;
  var seriesPlayers = [];  /* players moved into the joint series panel */
  var cardVideos = [];
  var isAnimating = false;
  var animationMs = 520;
  var closeFadeMs = 180;
  var copyRevealTimer = null;

  function updatePlayback() {
    cardVideos.forEach(function (entry) {
      var inPanel = entry.player === activePlayer || seriesPlayers.indexOf(entry.player) !== -1;
      var visible = activeTrigger ? inPanel : entry.visible && entry.card.dataset.stackVisible !== 'false';
      if (!document.hidden && visible) {
        if (entry.video.paused) entry.video.play().catch(function () {});
      } else {
        entry.video.pause();
      }
    });
    pumpPreload();
  }

  /* Play once a quarter of the video is on screen; pause only when it has fully left, so it doesn't flicker at the edge */
  var videoObserver = new IntersectionObserver(function (entries) {
    entries.forEach(function (change) {
      var entry = cardVideos.find(function (item) { return item.frame === change.target; });
      if (!change.isIntersecting) entry.visible = false;
      else if (change.intersectionRatio >= 0.25) entry.visible = true;
    });
    updatePlayback();
  }, { threshold: [0, 0.25] });
  /* Start buffering about a screen before a video scrolls in, so it plays at once; nothing is reloaded or restarted.
     Videos on screen come first: buffering ahead waits until each of them is playing. */
  var preloadQueue = [];
  /* One video at a time, 120 ms apart, so many videos coming near at once (the grid appearing) do not all start
     loading in the same frame */
  var preloadTimer = 0;
  function pumpPreload() {
    if (preloadTimer || !preloadQueue.length) return;
    if (cardVideos.some(function (entry) { return !entry.video.paused && entry.video.readyState < 3; })) return;
    preloadQueue.shift().preload = 'auto';
    preloadTimer = window.setTimeout(function () { preloadTimer = 0; pumpPreload(); }, 120);
  }
  var preloadObserver = new IntersectionObserver(function (entries) {
    entries.forEach(function (change) {
      if (!change.isIntersecting) return;
      /* the frame's own video, wherever its player is now (it may be in the open panel) */
      var entry = cardVideos.find(function (item) { return item.frame === change.target; });
      if (entry) preloadQueue.push(entry.video);
      preloadObserver.unobserve(change.target);
    });
    pumpPreload();
  }, { rootMargin: '100% 0px' });
  var stackObserver = new MutationObserver(updatePlayback);
  document.addEventListener('visibilitychange', updatePlayback);

  /* The poster also sits behind the picture, so a phone that drops and reloads its decoder shows it, not black */
  function posterBehind(video, poster) {
    if (!poster) return;
    video.style.backgroundImage = 'url("' + poster + '")';
    video.style.backgroundSize = 'cover';
    video.style.backgroundPosition = 'center';
  }

  function addVideoPlayer(frame, video) {
    var player = document.createElement('div');
    player.className = 'video-player';
    frame.insertBefore(player, video);
    player.appendChild(video);
    posterBehind(video, video.getAttribute('poster'));

    var scrubber = document.createElement('input');
    scrubber.type = 'range';
    scrubber.className = 'video-scrubber';
    scrubber.setAttribute('aria-label', 'Video position: ' + video.getAttribute('aria-label'));
    scrubber.min = '0';
    scrubber.step = '0.1';
    scrubber.value = '0';
    scrubber.disabled = true;
    player.appendChild(scrubber);

    function syncScrubber() {
      if (!Number.isFinite(video.duration) || video.duration <= 0) return;
      scrubber.max = video.duration;
      scrubber.value = video.currentTime;
      scrubber.style.setProperty('--video-progress', (100 * video.currentTime / video.duration) + '%');
      scrubber.disabled = false;
    }
    video.addEventListener('loadedmetadata', syncScrubber);
    video.addEventListener('timeupdate', syncScrubber);
    scrubber.addEventListener('input', function () {
      video.currentTime = scrubber.valueAsNumber;
      syncScrubber();
    });
    syncScrubber();

    var card = frame.closest('.project-card');
    cardVideos.push({ frame: frame, player: player, video: video, card: card, visible: false });
    videoObserver.observe(frame);
    preloadObserver.observe(frame);
    video.addEventListener('playing', pumpPreload);
    if (card.parentElement.classList.contains('card-stack')) {
      stackObserver.observe(card, { attributeFilter: ['data-stack-visible'] });
    }
  }

  function movePlayer(player, destination, before) {
    if (destination.moveBefore) destination.moveBefore(player, before);
    else destination.insertBefore(player, before);
  }

  function resetModalTransform() {
    if (copyRevealTimer) {
      window.clearTimeout(copyRevealTimer);
      copyRevealTimer = null;
    }
    modalContent.style.transform = '';
    modalContent.style.transition = '';
    modalContent.style.opacity = '';
    modalMedia.style.transform = '';
    modalMedia.style.transition = '';
    modalMedia.style.transformOrigin = '';
    modalContent.dataset.revealCopy = 'false';
  }

  /* Widest single-line width any title/author line in the modal currently needs,
     so fitModalSize() never shrinks the modal enough to force those onto two lines. */
  function naturalTextWidth() {
    var authorLines = modalAuthors.querySelectorAll('p');
    var candidates = [modalTitle, modalPaperTitle, modalVenue];
    candidates = candidates.concat(authorLines.length ? Array.from(authorLines) : [modalAuthors]);

    modalContent.classList.add('measuring-width');
    var width = 0;
    candidates.forEach(function (el) {
      if (!el || getComputedStyle(el).display === 'none') return;
      width = Math.max(width, el.scrollWidth);
    });
    modalContent.classList.remove('measuring-width');
    return width;
  }

  function fitModalSize() {
    if (window.innerWidth <= 820) {
      modalContent.style.width = '';
      modalContent.style.maxHeight = '';
      modalContent.style.overflow = '';
      return;
    }
    /* One column keeps a margin of page around the popout to tap; wide screens use almost all of the window */
    var oneColumn = window.innerWidth <= 1100;
    var maxW = Math.min(1500, oneColumn ? window.innerWidth - 40 : window.innerWidth * 0.96);
    var minW = Math.min(600, maxW);
    var availableH = oneColumn ? window.innerHeight - 80 : window.innerHeight * 0.94;

    modalContent.style.transition = 'none';
    modalContent.style.overflow = 'visible';
    modalContent.style.maxHeight = 'none';

    /* On desktop (two-column layout), never shrink narrower than what the
       longest title/author line needs, so it doesn't wrap unnecessarily. */
    var neededCopyWidth = naturalTextWidth();
    if (neededCopyWidth) {
      var mcStyle = getComputedStyle(modalContent);
      var paddingX = parseFloat(mcStyle.paddingLeft) + parseFloat(mcStyle.paddingRight);
      var bodyEl = modalContent.querySelector('.modal-body');
      var bodyStyle = getComputedStyle(bodyEl);
      var gap = parseFloat(bodyStyle.columnGap || bodyStyle.gap) || 0;
      var neededTotalWidth = Math.min(maxW, 2 * neededCopyWidth + gap + paddingX);
      minW = Math.max(minW, neededTotalWidth);
    }

    function heightAt(w) {
      modalContent.style.width = w + 'px';
      return modalContent.scrollHeight;
    }

    var fitWidth = maxW;
    if (heightAt(maxW) > availableH) {
      var lo = minW, hi = maxW;
      for (var i = 0; i < 8; i++) {
        var mid = (lo + hi) / 2;
        if (heightAt(mid) > availableH) {
          hi = mid;
        } else {
          lo = mid;
        }
      }
      fitWidth = lo;
    }

    modalContent.style.width = fitWidth + 'px';
    modalContent.style.maxHeight = availableH + 'px';
    modalContent.style.overflow = 'hidden';
    modalContent.style.overflowY = 'auto';
  }

  function setModalContent(card, img, text) {
    modalImg.onload = null;
    var isVideo = img.tagName === 'VIDEO';
    modalImg.hidden = isVideo;
    if (isVideo) {
      activePlayer = img.parentElement;
      activePlayer.parentElement.classList.add('video-in-panel');
      movePlayer(activePlayer, modalMediaSlot, null);
      modalMedia = activePlayer;
    } else {
      modalImg.src = img.src;
      modalImg.alt = img.alt || '';
      modalMedia = modalImg;
    }
    modalText.innerHTML = text.innerHTML;
    modalTitle.textContent = projectTitle(card);
    var authors = card ? card.querySelector('.authors') : null;
    var fullSeries = seriesFullAuthors[modalTitle.textContent];
    var paperInfo = paperFullInfo[modalTitle.textContent];
    var finalAuthorsHTML;
    if (fullSeries) {
      modalPaperTitle.style.display = 'none';
      finalAuthorsHTML = fullSeries.map(function (part) {
        return '<div class="series-part-full"><p class="series-full-title">' + part.title +
          '</p><p class="series-full-authors">' + formatAuthorsHTML(part.authors) +
          '</p><p class="series-full-venue">Submitted</p></div>';
      }).join('');
    } else if (paperInfo) {
      if (distinctPaperTitle(paperInfo, modalTitle.textContent)) {
        modalPaperTitle.textContent = paperInfo.title;
        modalPaperTitle.style.display = '';
      } else {
        modalPaperTitle.style.display = 'none';
      }
      finalAuthorsHTML = formatAuthorsHTML(paperInfo.authors);
    } else {
      modalPaperTitle.style.display = 'none';
      finalAuthorsHTML = authors ? authors.innerHTML : '';
    }
    modalAuthors.innerHTML = finalAuthorsHTML;
    var venue = card ? card.querySelector('.venue') : null;
    modalVenue.innerHTML = venue ? venue.innerHTML : '';
    modalVenue.style.display = venue ? '' : 'none';
    var hasEqual = finalAuthorsHTML.indexOf('sup') !== -1;
    modalEqual.style.display = hasEqual ? '' : 'none';
    var links = card ? card.querySelector('.links.pill-links') : null;
    modalPills.innerHTML = links ? links.innerHTML : '';
    modalPills.style.display = links ? '' : 'none';

    var previewHTML = buildPreviewHTML(card);
    modalPreviews.innerHTML = previewHTML;
    modalContent.classList.remove('poster-focus');
    modalContent.classList.toggle('has-previews', !!previewHTML);
    modalContent.style.setProperty('--previews', modalPreviews.children.length || 1);
    modalPreviews.classList.toggle('single-preview', modalPreviews.children.length === 1);

    fitModalSize();
    modalContent.scrollTop = 0;

    var pendingImgs = (isVideo ? [] : [modalImg]).concat(Array.from(modalPreviews.querySelectorAll('img')));
    pendingImgs.forEach(function (im) {
      if (!im.complete) {
        im.addEventListener('load', fitModalSize, { once: true });
      }
    });
  }

  /* The paper title is shown under the card's title only when it says something new: if every word of the card
     title already appears in it (e.g. "Adaptive Polar Closure" in "Adaptive Closure for Polar Active Fluids"), it
     would read as the same title twice and is left out. */
  function distinctPaperTitle(info, title) {
    if (!info || !info.title) return '';
    function words(s) { return s.toLowerCase().match(/[a-z0-9À-ɏ]+/g) || []; }
    var paper = words(info.title);
    var repeats = words(title).every(function (w) { return paper.indexOf(w) !== -1; });
    return repeats ? '' : info.title;
  }

  /* Title, paper title, authors, venue, description, equal-contribution note and links of one card. Every slot is
     always written (empty where the card has nothing), so the parts of a series line up slot by slot. */
  function cardCopyHTML(card) {
    var title = projectTitle(card);
    var info = paperFullInfo[title];
    var authors = card.querySelector('.authors');
    var venue = card.querySelector('.venue');
    var links = card.querySelector('.links.pill-links');
    var text = card.querySelector('.figure-text');
    var number = card.querySelector('h3 .series-number');  /* keep the part's numeral, e.g. "II: " */
    var authorsHTML = info ? formatAuthorsHTML(info.authors) : (authors ? authors.innerHTML : '');
    return '<p class="modal-title">' + (number ? number.textContent : '') + title + '</p>' +
      '<p class="modal-paper-title">' + distinctPaperTitle(info, title) + '</p>' +
      '<div class="modal-authors">' + authorsHTML + '</div>' +
      '<p class="modal-venue">' + (venue ? venue.innerHTML : '') + '</p>' +
      '<div class="modal-desc">' + (text ? text.innerHTML : '') + '</div>' +
      '<p class="modal-equal">' + (authorsHTML.indexOf('sup') !== -1 ? '<sup>*</sup>Equal contribution' : '') + '</p>' +
      '<div class="modal-pills">' + (links ? links.innerHTML.trim() : '') + '</div>';
  }

  /* Every part of a paper series side by side; each card's own video player moves in, so playback carries on */
  function setSeriesContent(stack) {
    var label = stack.getAttribute('aria-labelledby');
    modalSeries.querySelector('.modal-series-title').textContent = label ? document.getElementById(label).textContent : '';
    var parts = modalSeries.querySelector('.modal-series-parts');
    parts.innerHTML = '';
    var cards = Array.from(stack.querySelectorAll(':scope > .project-card'));
    cards.forEach(function (card) {
      var panel = document.createElement('div');
      panel.className = 'series-part-panel';
      panel.innerHTML = cardCopyHTML(card);
      parts.appendChild(panel);
      var entry = cardVideos.find(function (item) { return item.card === card; });
      if (entry) {
        entry.frame.classList.add('video-in-panel');
        movePlayer(entry.player, panel, panel.firstChild);
        seriesPlayers.push(entry.player);
      } else {
        var img = card.querySelector('.figure-with-text img');
        panel.insertBefore(img ? img.cloneNode() : document.createElement('div'), panel.firstChild);
      }
    });
    modalSeries.hidden = false;
    modalContent.classList.add('is-series');
    modalContent.style.width = '';
    modalContent.style.maxHeight = '';
    modalContent.style.overflow = '';
    modalContent.scrollTop = 0;
  }

  function clearSeriesContent() {
    seriesPlayers.forEach(function (player) {
      var frame = cardVideos.find(function (entry) { return entry.player === player; }).frame;
      movePlayer(player, frame, frame.firstChild);
      frame.classList.remove('video-in-panel');
    });
    seriesPlayers = [];
    modalSeries.querySelector('.modal-series-parts').innerHTML = '';
    modalSeries.hidden = true;
    modalContent.classList.remove('is-series');
  }

  function animateOpen(fromImg) {
    modal.classList.add('active');
    updatePlayback();
    if (activePlayer || seriesPlayers.length) {
      modalContent.dataset.animating = 'false';
      isAnimating = false;
      return;
    }
    modalContent.dataset.animating = 'true';
    modalContent.dataset.revealCopy = 'false';
    modalContent.style.transition = 'none';
    modalContent.style.transform = 'none';
    modalContent.style.opacity = '1';
    modalMedia.style.transition = 'none';
    modalMedia.style.transform = 'none';

    var fromRect = fromImg.getBoundingClientRect();
    var toRect = modalContent.getBoundingClientRect();
    var contentScale = Math.min(fromRect.width / toRect.width, fromRect.height / toRect.height);
    var fromCenterX = fromRect.left + (fromRect.width / 2);
    var fromCenterY = fromRect.top + (fromRect.height / 2);
    var toCenterX = toRect.left + (toRect.width / 2);
    var toCenterY = toRect.top + (toRect.height / 2);
    var translateX = fromCenterX - toCenterX;
    var translateY = fromCenterY - toCenterY;

    var modalImgRect = modalMedia.getBoundingClientRect();
    var imgScaleX = fromRect.width / modalImgRect.width;
    var imgScaleY = fromRect.height / modalImgRect.height;
    var imgTranslateX = fromCenterX - (modalImgRect.left + modalImgRect.width / 2);
    var imgTranslateY = fromCenterY - (modalImgRect.top + modalImgRect.height / 2);

    modalContent.style.transform = 'translate(' + translateX + 'px, ' + translateY + 'px) scale(' + contentScale + ')';
    modalContent.style.opacity = '0.7';
    modalMedia.style.transformOrigin = 'center center';
    modalMedia.style.transform = 'translate(' + imgTranslateX + 'px, ' + imgTranslateY + 'px) scale(' + imgScaleX + ', ' + imgScaleY + ')';
    modalContent.getBoundingClientRect();

    requestAnimationFrame(function () {
      modalContent.style.transition = 'transform ' + animationMs + 'ms cubic-bezier(0.2, 0.8, 0.2, 1), opacity ' + animationMs + 'ms ease';
      modalMedia.style.transition = 'transform ' + animationMs + 'ms cubic-bezier(0.2, 0.8, 0.2, 1)';
      modalContent.style.transform = 'translate(0px, 0px) scale(1)';
      modalContent.style.opacity = '1';
      modalMedia.style.transform = 'translate(0px, 0px) scale(1, 1)';
      copyRevealTimer = window.setTimeout(function () {
        modalContent.dataset.revealCopy = 'true';
      }, Math.round(animationMs * 0.68));
      window.setTimeout(function () {
        modalContent.dataset.animating = 'false';
        resetModalTransform();
        isAnimating = false;
      }, animationMs);
    });
  }

  function animateClose() {
    if (isAnimating) return;
    isAnimating = true;
    /* Closed (Escape, the close button, a click outside) with the mouse still on the card it came from: that card
       does not reopen it by hover until the mouse has left it */
    if (openOrigin && mouseAt) {
      var r = openOrigin.getBoundingClientRect();
      if (mouseAt.x >= r.left && mouseAt.x <= r.right && mouseAt.y >= r.top && mouseAt.y <= r.bottom) hoverBlocked = openOrigin;
    }
    openOrigin = null;
    openedByHover = false;
    hoverFrame = null;
    window.clearTimeout(hoverCloseTimer);
    hoverCloseTimer = 0;
    modalContent.dataset.animating = 'true';
    modalContent.style.transition = 'opacity ' + closeFadeMs + 'ms ease';
    modalContent.style.opacity = '0';
    modal.classList.remove('active');

    window.setTimeout(function () {
      modalContent.dataset.animating = 'false';
      resetModalTransform();
      modalPreviews.innerHTML = '';
      modalContent.classList.remove('has-previews');
      clearSeriesContent();
      if (activePlayer) {
        var frame = cardVideos.find(function (entry) { return entry.player === activePlayer; }).frame;
        movePlayer(activePlayer, frame, frame.firstChild);
        frame.classList.remove('video-in-panel');
        activePlayer = null;
      }
      activeTrigger = null;
      updatePlayback();
      isAnimating = false;
    }, closeFadeMs);
  }

  /* With a mouse, resting on a figure opens its panel and moving off the panel closes it; touch keeps tap to open */
  var hoverOpen = window.matchMedia('(hover: hover) and (pointer: fine)');
  var HOVER_OPEN_MS = 180, HOVER_CLOSE_MS = 120;
  var hoverOpenTimer = 0, hoverCloseTimer = 0;
  var openedByHover = false, hoverFrame = null, lastPointer = null;
  var openOrigin = null, hoverBlocked = null, mouseAt = null;
  document.addEventListener('pointermove', function (e) {
    if (e.pointerType === 'mouse') mouseAt = { x: e.clientX, y: e.clientY };
  }, { passive: true });

  /* A card in a series stack opens the whole series; any other card opens its own panel */
  function openPanel(el, img, text) {
    if (isAnimating || activeTrigger) return;
    activeTrigger = img;
    isAnimating = true;
    var stack = el.closest('.card-stack');
    openOrigin = stack || el;
    if (stack) setSeriesContent(stack);
    else setModalContent(el.closest('.project-card'), img, text);
    animateOpen(img);
  }

  /* In the scrolling gallery, resting the mouse on `area` opens the panel; `origin` is the region that counts as
     still on it. The grid and one-column layouts open on click only. */
  function hoverToOpen(area, origin, el, img, text) {
    function inGallery() { return research.classList.contains('research-strip'); }
    if (!origin.dataset.hoverUnblock) {
      origin.dataset.hoverUnblock = '1';
      origin.addEventListener('pointerleave', function () { if (hoverBlocked === origin) hoverBlocked = null; });
    }
    area.addEventListener('pointerenter', function (e) {
      if (e.pointerType !== 'mouse' || !hoverOpen.matches || !inGallery() || hoverBlocked === origin) return;
      if (e.buttons || research.querySelector('.just-dragged')) return;  /* the gallery is being dragged, not read */
      window.clearTimeout(hoverOpenTimer);
      hoverOpenTimer = window.setTimeout(function () {
        if (isAnimating || activeTrigger || !inGallery()) return;
        openedByHover = true;
        hoverFrame = origin;
        lastPointer = null;
        openPanel(el, img, text);
        /* If the pointer is already off the panel when it finishes opening, close on its next move */
        window.setTimeout(checkHoverClose, animationMs + 20);
      }, HOVER_OPEN_MS);
    });
    area.addEventListener('pointerleave', function () { window.clearTimeout(hoverOpenTimer); });
    area.addEventListener('pointerdown', function () { window.clearTimeout(hoverOpenTimer); });
  }

  /* The panel counts as left once the pointer is off both the panel and the figure it grew from */
  function pointerOffPanel(x, y) {
    function inside(r) { return x >= r.left && x <= r.right && y >= r.top && y <= r.bottom; }
    return !inside(modalContent.getBoundingClientRect()) && !(hoverFrame && inside(hoverFrame.getBoundingClientRect()));
  }
  function checkHoverClose() {
    if (!openedByHover || isAnimating || !lastPointer) return;
    if (pointerOffPanel(lastPointer.x, lastPointer.y)) {
      if (!hoverCloseTimer) hoverCloseTimer = window.setTimeout(function () {
        hoverCloseTimer = 0;
        if (openedByHover) animateClose();
      }, HOVER_CLOSE_MS);
    } else {
      window.clearTimeout(hoverCloseTimer);
      hoverCloseTimer = 0;
    }
  }
  modal.addEventListener('pointermove', function (e) {
    if (e.pointerType !== 'mouse') return;
    lastPointer = { x: e.clientX, y: e.clientY };
    checkHoverClose();
  });
  modal.addEventListener('pointerleave', function (e) {  /* pointer left the window */
    if (e.pointerType === 'mouse' && openedByHover && !isAnimating) animateClose();
  });

  var figures = research.querySelectorAll('.figure-with-text');
  for (var i = 0; i < figures.length; i++) {
    (function (el) {
      var img = el.querySelector('img, video');
      var text = el.querySelector('.figure-text');
      if (!img || !text) return;
      if (img.tagName === 'VIDEO') addVideoPlayer(el, img);

      img.addEventListener('click', function (e) {
        e.preventDefault();
        e.stopPropagation();
        window.clearTimeout(hoverOpenTimer);
        openPanel(el, img, text);
      });

      /* In a series stack the whole card counts, so the parts waiting at the sides open the series too */
      var stack = el.closest('.card-stack');
      if (stack) hoverToOpen(el.closest('.project-card'), stack, el, img, text);
      else hoverToOpen(el, el, el, img, text);
    })(figures[i]);
  }

  closeBtn.addEventListener('click', animateClose);

  /* Touch: swipe the panel away, sideways or down (down only when its content is scrolled to the top). It follows
     the finger; past 90 px, or flicked, it flies off and closes, otherwise it settles back. A drag that starts as
     a scroll stays a scroll; sliders and a zoomed poster keep their own gestures. */
  var swipe = null;
  modalContent.addEventListener('touchstart', function (e) {
    swipe = null;
    if (e.touches.length !== 1 || isAnimating || !modal.classList.contains('active')) return;
    if (e.target.closest('input, .poster-expanded')) return;
    var t = e.touches[0];
    swipe = { x0: t.clientX, y0: t.clientY, t0: Date.now(), dir: null, dx: 0, dy: 0, atTop: modalContent.scrollTop <= 0 };
  }, { passive: true });
  modalContent.addEventListener('touchmove', function (e) {
    if (!swipe) return;
    var t = e.touches[0], dx = t.clientX - swipe.x0, dy = t.clientY - swipe.y0;
    if (!swipe.dir) {
      if (Math.abs(dx) < 10 && Math.abs(dy) < 10) return;
      if (Math.abs(dx) > Math.abs(dy)) swipe.dir = 'x';
      else if (dy > 0 && swipe.atTop) swipe.dir = 'y';
      else { swipe = null; return; }  /* an ordinary scroll */
      modalContent.style.transition = 'none';
    }
    e.preventDefault();
    swipe.dx = swipe.dir === 'x' ? dx : 0;
    swipe.dy = swipe.dir === 'y' ? Math.max(0, dy) : 0;
    modalContent.style.transform = 'translate(' + swipe.dx + 'px, ' + swipe.dy + 'px)';
    modalContent.style.opacity = String(1 - Math.min(0.5, Math.hypot(swipe.dx, swipe.dy) / 700));
  }, { passive: false });
  function endSwipe() {
    var s = swipe;
    swipe = null;
    if (!s || !s.dir) return;
    var d = Math.hypot(s.dx, s.dy), speed = d / Math.max(1, Date.now() - s.t0);
    if (d > 90 || speed > 0.6) {
      var k = Math.max(window.innerWidth, window.innerHeight) / Math.max(1, d);
      animateClose();
      modalContent.style.transition = 'transform ' + closeFadeMs + 'ms ease-out, opacity ' + closeFadeMs + 'ms ease-out';
      modalContent.style.transform = 'translate(' + s.dx * k + 'px, ' + s.dy * k + 'px)';
    } else {
      modalContent.style.transition = 'transform 0.2s ease, opacity 0.2s ease';
      modalContent.style.transform = '';
      modalContent.style.opacity = '';
    }
  }
  modalContent.addEventListener('touchend', endSwipe);
  modalContent.addEventListener('touchcancel', endSwipe);
  modal.addEventListener('click', function (e) {
    if (e.target === modal) animateClose();
  });
  document.addEventListener('keydown', function (e) {
    if (e.key === 'Escape' && modal.classList.contains('active')) animateClose();
  });
});
</script>

<div class="main-wrap">

<!-- One column only: the project videos turning slowly across the top; a click scrolls to that project -->
<div class="mini-gallery" aria-label="Project videos"><div class="mini-track"></div></div>

<!-- Header -->
<div class="section-header header-row" id="about">

  <!-- Left column: photo; right column: name, pills and the first sentence, then the rest of the about text -->
  <img class="header-photo" src="/images/profile.jpeg" alt="Connor Magoon" width="1536" height="2048">
  <div class="header-intro">
  <div class="header-title">
    <h1>Connor Magoon</h1>
    <div class="pill-links" style="gap:0.4rem; margin:0;">
      <a class="pill" href="https://cwmagoon.github.io/files/cv.pdf" target="_blank">CV</a>
      <a class="pill" href="https://scholar.google.com/citations?user=18F4sZMAAAAJ&hl=en" target="_blank">Google Scholar</a>
      <a class="pill" href="https://github.com/cwmagoon" target="_blank">GitHub</a>
      <a class="pill" href="mailto:connorwm@live.unc.edu">Email</a>
      <a class="pill" href="https://www.linkedin.com/in/connor-magoon-3189a9384" target="_blank">LinkedIn</a>
      <a class="pill" href="https://orcid.org/0009-0009-1890-3279" target="_blank">ORCID</a>
    </div>
  </div>
  <p class="header-lead">I am a fourth-year Applied Math PhD student at <a href="https://math.unc.edu/" target="_blank">UNC Chapel Hill</a>. Previously, I received my BS in physics and applied math.</p>
  </div>

  <!-- About, continued -->
      <div class="header-about">
        <p style="margin:0.3rem 0 0.3rem 0;">My guiding research objectives are to explain physical phenomena and develop mathematical software for science and applications.
        <span data-bio-topic="interfaces">I investigate the fundamental fluid mechanics of self-propelling interfaces (millimetric bubbles, drops, waves) in the <a href="https://www.pml.unc.edu/" target="_blank">Physical Mathematics Lab</a> under the direction of advisor <a href="https://www.pml.unc.edu/about-me" target="_blank">Pedro Sáenz</a></span>.
        Turning towards viscous microscopic fluid dynamics, in Summer 2026, I interned as a pre-doctoral researcher at the <a href="https://www.simonsfoundation.org/flatiron/" target="_blank">Flatiron Institute</a>, <span data-bio-topic="suspensions">mentored by <a href="https://users.flatironinstitute.org/~sweady/" target="_blank">Scott Weady</a> and <a href="https://users.flatironinstitute.org/~dstein/" target="_blank">David Stein</a> within the <a href="https://users.flatironinstitute.org/~bpm/index.html" target="_blank">biophysical modeling group</a>, developing numerical methods for closure models of active suspensions</span>. <span data-bio-topic="optimization">Contributing to emerging techniques for machine learning, I work with <a href="https://shaharkov.github.io/" target="_blank">Shahar Kovalsky</a> on interpreting and accelerating differentiable optimization methods</span>. </p>
        <p style="margin:0.3rem 0 0.3rem 0;">One unifying thread tying these directions together is <i>geometry</i>. On that note, I hope the exhibition of my and my collaborators' work below excites the viewer's geometric perception: from the abstract shape space governing the swimming of galloping bubbles, to the high-dimensional polyhedral active constraint set of quadratic programs, and the realistic confinement of active suspensions.</p>
      </div>

</div>

<script>
/* Beside the photo, fit the text to its height where possible. */
(function () {
  var row = document.getElementById('about');
  var photo = row.querySelector('.header-photo'), about = row.querySelector('.header-about');
  var MAX = 1.275, MIN = 0.9;
  function fits() { return about.getBoundingClientRect().bottom <= photo.getBoundingClientRect().bottom + 1; }
  /* Set on the row, so the first sentence (beside the name) and the rest of the text share one size */
  function setSize(rem) { row.style.setProperty('--about-size', rem + 'rem'); }
  function fit() {
    if (!photo.offsetHeight) return;
    setSize(MAX);
    if (getComputedStyle(about).gridColumnStart !== '2') return;  /* one column: sizes come from the stylesheet */
    if (fits()) return;
    setSize(MIN);
    if (!fits()) return;
    var lo = MIN, hi = MAX;
    for (var k = 0; k < 8; k++) {
      var mid = (lo + hi) / 2;
      setSize(mid);
      if (fits()) lo = mid; else hi = mid;
    }
    setSize(lo.toFixed(3));
  }
  /* The photo's width/height attributes give its box the final height before it loads, so fit now, before first paint;
     refit whenever the header's width changes (window resize, scrollbar appearing) and once everything has loaded */
  fit();
  var lastW = row.clientWidth;
  if (window.ResizeObserver) new ResizeObserver(function () {
    if (row.clientWidth !== lastW) { lastW = row.clientWidth; fit(); }
  }).observe(row);
  photo.addEventListener('load', fit);
  window.addEventListener('load', fit);
  if (document.fonts) document.fonts.ready.then(fit);
})();
</script>

















<!-- Project panels -->
<div id="research" style="padding:0 0.75rem;">
<div class="research-groups" id="research-groups">

<div class="project-group" data-research-topic="interfaces">
<p class="card-stack-label" id="galloping-series-label">Galloping Bubbles Paper Series</p>
<h2 class="group-title">Self-Propelling Interfaces</h2>
<div class="projects-grid">

<!-- Traveling Faraday Waves -->
<div class="project-card">
<h3>Traveling Faraday Waves</h3>
<div class="figure-with-text">
<video src="/videos/faraday_waves.mp4?v=8467bf53" poster="/images/faraday_waves_poster.jpg" class="clickable-figure" muted loop playsinline preload="none" aria-label="Traveling Faraday waves in a vibrated annular bath"></video>
<div class="figure-text">
We present a Faraday wave instability where a vertically vibrated annular bath spontaneously breaks symmetry from standing waves into fast traveling waves. <br> <br> <b>Awarded an APS DFD Milton van Dyke Award.</b>
</div>
</div>
<p class="authors">Guan, Magoon, Durey, Camassa, Sáenz</p>
<p class="venue">Physical Review Fluids (2023)</p>
<div class="links pill-links">
<a class="pill" href="https://journals.aps.org/prfluids/abstract/10.1103/PhysRevFluids.8.110501" target="_blank">Gallery Paper</a>
<a class="pill" href="https://www.youtube.com/watch?v=0d_D6yvXAFo" target="_blank">Video</a>
</div>
</div>

<div class="card-stack" tabindex="0" aria-roledescription="carousel" aria-labelledby="galloping-series-label">

<!-- Galloping Bubbles -->
<div class="project-card">
<h3><span class="series-number">I: </span><span class="project-title">Galloping Bubbles</span></h3>
<div class="figure-with-text">
<video src="/videos/galloping_bubble.mp4?v=6e197f89" poster="/images/galloping_bubble_poster.jpg" class="clickable-figure" muted loop playsinline preload="none" aria-label="A vibrating bubble galloping along a wall, side view"></video>
<div class="figure-text">
We discover, rationalize, and apply a fluid instability in which a vertically vibrating millimetric-sized bubble spontaneously breaks symmetry and self-propels along a horizontal wall. Applications include bubble removal, bubble sorting, surface cleaning, and even solving mazes! <br> <br> <b>Awarded an APS DFD Gallery of Fluid Motion Award.</b>
</div>
</div>
<p class="authors">Guan<sup>*</sup>, Tamim<sup>*</sup>, Magoon<sup>*</sup>, Stone, Sáenz</p>
<p class="venue">Nature Communications (2025)<span class="equal-note">(<sup>*</sup>Equal Contributor)</span></p>
<div class="links pill-links">
<a class="pill" href="https://www.nature.com/articles/s41467-025-56611-5" target="_blank">Paper</a>
<a class="pill" href="https://doi.org/10.1103/fbdh-fnzv" target="_blank">Gallery Paper</a>
<a class="pill" href="https://www.youtube.com/watch?v=gLbRx5nBpEo" target="_blank">Video</a>
</div>
</div>

<!-- Galloping Series, Part 1 -->
<div class="project-card">
<h3><span class="series-number">II: </span><span class="project-title">Film-Separated Galloping Bubbles</span></h3>
<div class="figure-with-text">
<video src="/videos/galloping_bubbles_1.mp4?v=28568a19" poster="/images/galloping_bubbles_1_poster.jpg" class="clickable-figure light-video" muted loop playsinline preload="none" aria-label="A bubble below a wall settles and is perturbed, its shape modes are followed in Bond number, and its galloping cross-section is shown as approximately its (1,0) plus (2,1) modes"></video>
<div class="figure-text">
A deep-dive experimental, numerical, and theoretical follow-up to our initial discovery of galloping bubbles, which are vertically vibrating millimetric-sized bubbles that spontaneously break symmetry and self-propel along a horizontal wall. At their heart is the parametric excitation of symmetrical and asymmetrical shape modes that together generate a non-reciprocal deformation, enabling the bubble to swim.
</div>
</div>
<p class="authors">Guan, Liu, Tamim, Magoon, Sáenz</p>
<p class="venue">Submitted</p>
<div class="links pill-links">
</div>
</div>

<!-- Galloping Series, Part 2 -->
<div class="project-card">
<h3><span class="series-number">III: </span><span class="project-title">Comparative Galloping Simulations</span></h3>
<div class="figure-with-text">
<video src="/videos/galloping_bubbles_2.mp4?v=8f3906cf" poster="/images/galloping_bubbles_2_poster.jpg?v=8f3906cf" class="clickable-figure light-video" muted loop playsinline preload="none" aria-label="Simulated film-separated and hemispherical sessile bubbles galloping to the right beneath a wall, with a close-up where each meets the wall and the hemispherical bubble's contact line in red"></video>
<div class="figure-text">
</div>
</div>
<p class="authors">Magoon, Tamim, Sáenz</p>
<p class="venue">Submitted</p>
<div class="links pill-links">
</div>
</div>

<!-- Galloping Series, Part 3 -->
<div class="project-card">
<h3><span class="series-number">IV: </span><span class="project-title">Theory of Sessile Galloping</span></h3>
<div class="figure-with-text">
<video src="/videos/galloping_bubbles_3.mp4?v=291716a7" poster="/images/galloping_bubbles_3_poster.jpg?v=e25e7b41" class="clickable-figure light-video" muted loop playsinline preload="none" aria-label="Cross-section of a hemispherical bubble under a vibrated wall: the (3,1) mode grows, mirror-image perturbations gallop in opposite directions, and the shape-mode loop sets the swimming speed"></video>
<div class="figure-text">
</div>
</div>
<p class="authors">Tamim, Magoon, Sáenz</p>
<p class="venue">Submitted</p>
<div class="links pill-links">
</div>
</div>

</div>

<!-- Collective -->
<div class="project-card">
<h3>Collective Galloping Bubbles</h3>
<div class="figure-with-text">
<video src="/videos/collective_sim_experiment.mp4?v=b2492a52" poster="/images/collective_sim_experiment_poster.jpg" class="clickable-figure" muted loop playsinline preload="none" aria-label="A simulated bubble pair seen from below zooms out into an experiment with many bubbles"></video>
<div class="figure-text">
Building on our discovery of galloping bubbles, we comprehensively investigate their collective dynamics in the dilute regime, providing a framework for understanding how shape deformation and hydrodynamic interactions govern many-body dynamics. We thus connect collective hydrodynamic phenomena in deformable, wet active matter systems to the controlled transport of bubbles.
</div>
</div>
<p class="authors">Magoon, Liu, Sáenz</p>
<div class="links pill-links">
</div>
</div>

</div>
</div>

<div class="project-group" data-research-topic="suspensions">
<h2 class="group-title">Active Suspensions</h2>
<div class="projects-grid">

<!-- Confined Polar Active Suspensions -->
<div class="project-card">
<h3>Confined Polar Active Suspensions</h3>
<div class="figure-with-text">
<video src="/videos/confined_suspensions.mp4?v=09d38b83" poster="/images/confined_suspensions_poster.jpg?v=c10acfe1" class="clickable-figure" muted loop playsinline preload="none" aria-label="Simulated flow and swimmers in a confined three-lobed domain, zooming in to one swimming sperm and the flow it creates"></video>
<div class="figure-text">
We model biological systems comprised of microscale active swimmers, which collectively exert large-scale stresses on the fluid in which they swim to generate striking emergent dynamics.
</div>
</div>
<p class="authors">Magoon, Weady</p>
<div class="links pill-links">
</div>
</div>

<!-- Adaptive Polar Closure -->
<div class="project-card">
<h3>Adaptive Polar Closure</h3>
<div class="figure-with-text">
<video src="/videos/adaptive_polar_closure.mp4?v=c4fb2cef" poster="/images/adaptive_polar_closure_poster.jpg" class="clickable-figure light-video" muted loop playsinline preload="none" aria-label="Quasiequilibrium closure distribution and its moments, beside the canonical feasible domain and one Chebyshev leaf of the interpolant"></video>
<div class="figure-text">
An adaptive closure for continuum models of polar active fluids.
</div>
</div>
<p class="authors">Magoon, Stein, Weady</p>
<div class="links pill-links">
<a class="pill" href="/posters/active-closure/" target="_blank">Poster</a>
</div>
</div>

</div>
</div>

<div class="project-group" data-research-topic="optimization">
<h2 class="group-title">Differentiable Optimization</h2>
<div class="projects-grid">

<!-- dQP -->
<div class="project-card">
<h3>dQP: Differentiating Quadratic Programs</h3>
<div class="figure-with-text">
<video src="/videos/dQP_schematic.mp4?v=c831cf6d" poster="/images/dQP_schematic_poster.jpg" class="clickable-figure light-video" style="border-radius:0; background:#fff;" muted loop playsinline preload="none" aria-label="The feasible polygon and active constraint move, and the solution's sensitivity arrow is drawn"></video>
<div class="figure-text">
dQP is a modular framework for differentiating the solution to a quadratic programming problem (QP) with respect to its parameters, enabling the seamless integration of QPs into machine learning architectures and bilevel optimization. dQP supports over 15 state-of-the-art QP solvers.
</div>
</div>
<p class="authors">Magoon<sup>*</sup>, Yang<sup>*</sup>, Aigerman, Kovalsky</p>
<p class="venue">NeurIPS (2025)<span class="equal-note">(<sup>*</sup>Equal Contributor)</span></p>
<div class="links pill-links">
<a class="pill" href="https://papers.nips.cc/paper_files/paper/2025/file/9bd9aa8c2326b67321eb1f5f281ba618-Paper-Conference.pdf" target="_blank">Paper</a>
<a class="pill" href="https://github.com/cwmagoon/dQP" target="_blank">Software</a>
<a class="pill" href="https://neurips.cc/media/PosterPDFs/NeurIPS%202025/119180.png?t=1762316861" target="_blank">Poster</a>
<a class="pill" href="https://neurips.cc/virtual/2025/loc/san-diego/poster/119180" target="_blank">Video</a>
</div>
</div>

<!-- dOPT -->
<div class="project-card">
<h3>dOPT: Differentiating Conic Optimization</h3>
<div class="figure-with-text">
<video src="/videos/dOPT_schematic.mp4?v=6f93bca4" poster="/images/dOPT_schematic_poster.jpg?v=f150c133" class="clickable-figure light-video" style="border-radius:0; background:#fff;" muted loop playsinline preload="none" aria-label="A second-order cone and its cross section; the tangent active constraint's solutions reduce to one when the objective becomes quadratic"></video>
<div class="figure-text">
We expand the active set reduction and equivalent local problem framework of dQP to convex conic programs, systematically characterizing a new key feature that emerges owing to curved geometries: a quadratic constraint Hessian term in the objective.
</div>
</div>
<p class="authors">Yang, Magoon, Watts, Kovalsky</p>
<p class="venue">Submitted</p>
<div class="links pill-links">
<a class="pill" href="https://arxiv.org/pdf/2609.33828" target="_blank">Preprint</a>
</div>
</div>

<!-- Neural Mappings -->
<div class="project-card">
<h3>Neural Mappings</h3>
<div class="figure-with-text">
<video src="/videos/neural_mappings_black_label.mp4?v=8e3cd118" poster="/images/neural_mappings_poster.jpg?v=e0d652c6" class="clickable-figure light-video" style="border-radius:0; background:#fff;" muted loop playsinline preload="none" aria-label="A 3D ant mesh flattens into a tangled planar placement, optimization untangles it, and a rainbow grid drawn on the flat map is carried back onto the ant"></video>
<div class="figure-text">
We explore applications of differentiable optimization in classic computational geometry tasks.
</div>
</div>
<p class="authors">Magoon, Aigerman, Kovalsky</p>
<div class="links pill-links">
</div>
</div>

</div>
</div>

</div>
<button type="button" class="strip-arrow strip-arrow-prev" aria-label="Previous project" aria-controls="research-groups"><svg viewBox="0 0 16 16" aria-hidden="true"><path d="M10 3L5 8l5 5"/></svg></button>
<button type="button" class="strip-arrow strip-arrow-next" aria-label="Next project" aria-controls="research-groups"><svg viewBox="0 0 16 16" aria-hidden="true"><path d="M6 3l5 5-5 5"/></svg></button>
<p class="research-grid-hint" aria-hidden="true">Grid<svg viewBox="0 0 16 16"><path d="M3.5 6l4.5 4.5L12.5 6"/></svg></p>
</div>

<script>
(function () {
  var research = document.getElementById('research');

  var headers = Array.from(research.querySelectorAll('.project-card h3'));
  var cards = headers.map(function (h) { return h.closest('.project-card'); });
  var context = document.createElement('canvas').getContext('2d');
  var textWidths = null;

  /* Single-line width of each title at 100px, series number excluded. Text width is proportional to font size, so
     this is measured once (again when fonts load) instead of re-laying-out the titles at trial sizes. */
  function measureTitles() {
    textWidths = headers.map(function (h) {
      var style = getComputedStyle(h);
      context.font = style.fontStyle + ' ' + style.fontWeight + ' 100px ' + style.fontFamily;
      return context.measureText((h.querySelector('.project-title') || h).textContent.trim()).width;
    });
  }

  /* One size for every title: the largest at which each fits its card on one line */
  function fitCardHeaders() {
    if (!headers.length) return;
    if (!textWidths) measureTitles();
    var size = Infinity;
    headers.forEach(function (h, i) {
      var available = h.clientWidth;
      if (available && textWidths[i]) size = Math.min(size, 100 * available / textWidths[i]);
    });
    if (!Number.isFinite(size)) return;
    size = Math.max(6, Math.floor(size * 4) / 4);
    /* One card per row: cap the titles below their group's label */
    if (window.matchMedia('(max-width: 1100px)').matches) size = Math.min(size, 17);
    research.style.setProperty('--series-title-size', Math.max(18, size + 4) + 'px');
    headers.forEach(function (h) {
      h.style.fontSize = size + 'px';
      h.style.whiteSpace = h.querySelector('.series-number') ? 'normal' : 'nowrap';
    });
  }

  /* Refit only when a card's width changes; observer callbacks run before paint, so no frame shows a stale size,
     and height-only changes (a phone's address bar showing or hiding) do nothing */
  var lastWidths = [];
  if (window.ResizeObserver) {
    var cardObserver = new ResizeObserver(function () {
      var widths = cards.map(function (card) { return card.clientWidth; });
      if (widths.join() === lastWidths.join()) return;
      lastWidths = widths;
      fitCardHeaders();
    });
    cards.forEach(function (card) { cardObserver.observe(card); });
  } else {
    window.addEventListener('resize', fitCardHeaders);
  }
  research.addEventListener('research-layout-change', fitCardHeaders);
  fitCardHeaders();
  if (document.fonts && document.fonts.ready) {
    document.fonts.ready.then(function () { measureTitles(); fitCardHeaders(); });
  }
})();
</script>

<script>
(function () {
  var research = document.getElementById('research');
  var strip = research.querySelector('.research-groups');
  var groups = Array.from(strip.children);
  var bioTopics = document.querySelectorAll('[data-bio-topic]');
  var singleColumn = window.matchMedia('(max-width: 1100px)');
  var firstCard = strip.querySelector('.projects-grid > .project-card');
  var reducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)');
  var pendingFrame = 0;
  var needsMeasurement = true;
  var scrollFrame = 0;
  var resumeAt = 0;
  var resumeDelay = 4500;
  var hoverPointer = window.matchMedia('(any-hover: hover)');
  var modal = document.getElementById('desc-modal');
  var glideLeft = 0;  /* px still to go of a move the visitor asked for (an arrow, or the end of a flick) */

  var groupStarts = [];
  var cycleWidth = 0;

  function measureCycle() {
    var gap = parseFloat(getComputedStyle(strip).columnGap);
    cycleWidth = 0;
    groupStarts = groups.map(function (group) {
      var start = cycleWidth;
      cycleWidth += group.getBoundingClientRect().width + gap;
      return start;
    });
  }

  function moveGroupToEnd(group) {
    if (strip.moveBefore) strip.moveBefore(group, null);
    else strip.appendChild(group);
  }

  function groupLength(group) {
    var index = groups.indexOf(group);
    return (groupStarts[index + 1] || cycleWidth) - groupStarts[index];
  }

  function scrollStripBy(pixels) {
    if (!cycleWidth) return;
    var position = strip.scrollLeft + pixels % cycleWidth;
    if (position < 0) {
      while (position < 0) {
        var last = strip.lastElementChild;
        position += groupLength(last);
        if (strip.moveBefore) strip.moveBefore(last, strip.firstElementChild);
        else strip.prepend(last);
      }
    } else {
      var first = strip.firstElementChild;
      while (position >= Math.round(groupLength(first))) {
        position -= Math.round(groupLength(first));
        moveGroupToEnd(first);
        first = strip.firstElementChild;
      }
    }
    strip.scrollLeft = position;
  }

  /* Called on every frame of the strip's motion, so it writes only what changed: a write of the same value would
     still make the browser restyle the page */
  var shownBio = {};
  function updateBioHighlight() {
    var topic = '';
    var progress = 0;
    if (research.classList.contains('research-strip')) {
      var offset = strip.scrollLeft, stripWidth = strip.clientWidth;  /* read before any write */
      var position = (groupStarts[groups.indexOf(strip.firstElementChild)] + offset) % cycleWidth;
      var focus = (position + stripWidth * 0.6) % cycleWidth;
      for (var i = groups.length - 1; i >= 0; i--) {
        if (focus >= groupStarts[i]) {
          topic = groups[i].dataset.researchTopic;
          var end = i === groups.length - 1 ? cycleWidth : groupStarts[i + 1];
          progress = Math.min(1, 2 * (focus - groupStarts[i]) / (end - groupStarts[i]));
          break;
        }
      }
    }
    bioTopics.forEach(function (phrase, i) {
      var value = phrase.dataset.bioTopic === topic ? (100 * progress).toFixed(1) + '%' : '';
      if (shownBio[i] === value) return;
      shownBio[i] = value;
      if (value) phrase.style.setProperty('--bio-progress', value);
      else phrase.style.removeProperty('--bio-progress');
    });
  }

  function stopStripScroll() {
    cancelAnimationFrame(scrollFrame);
    scrollFrame = 0;
    glideLeft = 0;
  }

  function startStripScroll(delay) {
    stopStripScroll();
    resumeAt = performance.now() + delay;
    var lastTime = performance.now();
    var remainder = 0;

    function advance(now) {
      if (reducedMotion.matches) {
        scrollFrame = 0;
        return;
      }
      /* Only a press in progress holds it: keyboard focus left on the strip after a click (and Escape) would
         otherwise hold it until the visitor clicked somewhere else */
      var interacting = strip.matches(':active');
      if (interacting) {
        resumeAt = now + resumeDelay;
      }
      /* Hovering a card or an open panel only holds the gallery while it lasts; it moves on the moment it ends */
      var hovering = (hoverPointer.matches && research.querySelector('.project-card:hover, .strip-arrow:hover')) || modal.classList.contains('active');
      if (glideLeft) {
        /* Ease out: each frame covers a fixed share, per unit time, of what is left */
        var share = glideLeft * (1 - Math.exp(-Math.min(50, now - lastTime) / GLIDE_MS));
        var glideStep = Math.abs(glideLeft) <= 1 ? glideLeft : Math.sign(share) * Math.max(1, Math.round(Math.abs(share)));
        scrollStripBy(glideStep);
        glideLeft -= glideStep;
      } else if (now >= resumeAt && !document.hidden && !interacting && !hovering) {
        remainder += Math.min(50, now - lastTime) * 0.0735;
        var pixels = Math.floor(remainder);
        if (pixels) {
          scrollStripBy(pixels);
          remainder -= pixels;
        }
      }
      lastTime = now;
      scrollFrame = requestAnimationFrame(advance);
    }
    scrollFrame = requestAnimationFrame(advance);
  }

  function pauseStripScroll() {
    resumeAt = performance.now() + resumeDelay;
  }

  /* Moves the visitor asks for. They go through scrollStripBy, so the gallery has no end in either direction. */
  var GLIDE_MS = 110;
  function glideStripBy(pixels) {
    pauseStripScroll();
    if (reducedMotion.matches) scrollStripBy(pixels);
    else glideLeft += pixels;
  }

  /* Bring the next (1) or previous (-1) card to where the page text starts, counting from where a move already
     under way will end, so quick presses add up */
  function stepStrip(direction) {
    if (!cycleWidth) return;
    var origin = strip.getBoundingClientRect().left + parseFloat(getComputedStyle(strip).paddingLeft) + glideLeft;
    var slack = 4;  /* px within which a card counts as already there */
    var steps = Array.from(strip.querySelectorAll('.projects-grid > *'), function (card) {
      var ahead = direction * (card.getBoundingClientRect().left - origin) - slack;
      return ((ahead % cycleWidth) + cycleWidth) % cycleWidth + slack;
    });
    glideStripBy(direction * Math.round(Math.min.apply(null, steps)));
  }
  research.querySelector('.strip-arrow-prev').addEventListener('click', function () { stepStrip(-1); });
  research.querySelector('.strip-arrow-next').addEventListener('click', function () { stepStrip(1); });

  /* Drag with the mouse; touch screens already swipe the strip. The paper stack keeps its own drag, which turns it.
     A press that does not move stays a click. */
  var drag = null, swallowClick = false;
  strip.addEventListener('dragstart', function (event) {
    if (research.classList.contains('research-strip')) event.preventDefault();
  });
  strip.addEventListener('pointerdown', function (event) {
    if (event.pointerType !== 'mouse' || event.button !== 0 || !research.classList.contains('research-strip') ||
        event.target.closest('.card-stack, .video-scrubber')) return;
    glideLeft = 0;
    drag = { id: event.pointerId, startX: event.clientX, x: event.clientX, time: event.timeStamp, speed: 0, live: false };
  });
  strip.addEventListener('pointermove', function (event) {
    if (!drag || event.pointerId !== drag.id) return;
    if (!drag.live) {
      if (Math.abs(event.clientX - drag.startX) < 6) return;
      drag.live = true;
      strip.setPointerCapture(event.pointerId);
      strip.classList.add('is-dragging', 'just-dragged');
      window.getSelection().removeAllRanges();
    }
    var moved = event.clientX - drag.x, elapsed = event.timeStamp - drag.time;
    if (elapsed > 0) drag.speed = 0.8 * drag.speed + 0.2 * moved / elapsed;
    drag.x = event.clientX;
    drag.time = event.timeStamp;
    scrollStripBy(-moved);
  });
  function endDrag(event) {
    if (!drag || event.pointerId !== drag.id) return;
    var ended = drag;
    drag = null;
    if (!ended.live) return;
    strip.classList.remove('is-dragging');
    swallowClick = true;
    setTimeout(function () { swallowClick = false; }, 0);
    setTimeout(function () { if (!drag) strip.classList.remove('just-dragged'); }, 800);
    /* A flick carries on a little; a pointer held still before letting go does not */
    var carry = event.timeStamp - ended.time < 80 && !reducedMotion.matches ? -ended.speed * 180 : 0;
    glideStripBy(Math.round(carry));
  }
  strip.addEventListener('pointerup', endDrag);
  strip.addEventListener('pointercancel', endDrag);
  strip.addEventListener('click', function (event) {
    if (swallowClick) { event.preventDefault(); event.stopPropagation(); swallowClick = false; }
  }, true);

  /* Scrolling past GRID_AT turns the gallery into the grid; scrolling back above STRIP_AT turns it back. The gap
     between them keeps it from flickering at one position, and the strip view always leaves the page at least
     STRIP_ROOM px of scroll, so the grid point can always be reached. */
  var GRID_AT = 64, STRIP_AT = 48, STRIP_ROOM = 240;
  function updateResearchLayout() {
    pendingFrame = 0;
    var desktop = !singleColumn.matches;
    var wasStrip = research.classList.contains('research-strip');
    var showStrip = desktop && window.scrollY < (wasStrip ? GRID_AT : STRIP_AT);
    /* An ordinary scroll frame that changes nothing writes nothing, so scrolling costs no style or layout work */
    if (!needsMeasurement && showStrip === wasStrip) return;
    if (needsMeasurement) {
      if (desktop) {
        research.classList.remove('research-strip');
        var top = research.getBoundingClientRect().top + window.scrollY;
        var available = Math.max(0, document.documentElement.clientHeight - top - 10);
        research.style.setProperty('--strip-card-width', 0.94 * firstCard.offsetWidth + 'px');
        /* The gallery spans the window (less the scrollbar): it starts at the window's left edge, and its first card
           starts where the page text does */
        var inset = research.getBoundingClientRect().left + parseFloat(getComputedStyle(research).paddingLeft);
        research.style.setProperty('--strip-inset', Math.max(0, Math.round(inset)) + 'px');
        research.style.setProperty('--strip-full-width', document.documentElement.clientWidth + 'px');
        research.style.minHeight = available + STRIP_ROOM + 'px';
      } else {
        research.style.minHeight = '';
      }
    }
    research.classList.toggle('research-strip', showStrip);
    research.classList.toggle('research-rows', desktop && !showStrip && (wasStrip || research.classList.contains('research-rows')));
    if (showStrip) strip.tabIndex = 0;
    else strip.removeAttribute('tabindex');
    if (showStrip !== wasStrip) {
      if (showStrip) {
        strip.scrollLeft = 0;
        startStripScroll(900);
      } else {
        stopStripScroll();
        groups.forEach(moveGroupToEnd);
      }
    }

    /* Refit the titles first: the heights measured next depend on their size */
    var layoutChanged = needsMeasurement || showStrip !== wasStrip;
    if (layoutChanged) research.dispatchEvent(new Event('research-layout-change'));

    /* The strip's measurements change only with the window, so returning to it reuses them */
    if (showStrip && (needsMeasurement || !cycleWidth)) {
      measureCycle();
      research.style.removeProperty('--strip-group-height');
      var rowHeight = Math.max.apply(null, Array.from(strip.children, function (group) {
        return group.offsetHeight;
      }));
      research.style.setProperty('--strip-group-height', rowHeight + 'px');
    }
    if (layoutChanged) updateBioHighlight();
    needsMeasurement = false;
  }

  function scheduleFit() {
    if (!pendingFrame) pendingFrame = requestAnimationFrame(updateResearchLayout);
  }

  function refreshLayout() {
    needsMeasurement = true;
    scheduleFit();
  }

  window.addEventListener('scroll', scheduleFit, { passive: true });
  window.addEventListener('resize', refreshLayout);
  strip.addEventListener('scroll', updateBioHighlight, { passive: true });
  strip.addEventListener('wheel', function (event) {
    if (!research.classList.contains('research-strip') || event.ctrlKey ||
        Math.abs(event.deltaX) <= Math.abs(event.deltaY)) return;
    event.preventDefault();
    pauseStripScroll();
    var units = event.deltaMode === 1 ? 16 : event.deltaMode === 2 ? strip.clientWidth : 1;
    scrollStripBy(event.deltaX * units);
  });
  strip.addEventListener('keydown', function (event) {
    if (/^(Home|End|Page(Up|Down))$/.test(event.key)) pauseStripScroll();
  });
  /* The left and right arrow keys step the gallery without a click on it first. The paper stack, a video's slider and
     an open panel keep their own use of them, and so do shortcuts such as Alt+Left. */
  document.addEventListener('keydown', function (event) {
    var direction = event.key === 'ArrowRight' ? 1 : event.key === 'ArrowLeft' ? -1 : 0;
    if (!direction || event.defaultPrevented || event.altKey || event.ctrlKey || event.metaKey || event.shiftKey ||
        !research.classList.contains('research-strip') || modal.classList.contains('active') ||
        event.target.closest('input, textarea, select')) return;
    event.preventDefault();
    stepStrip(direction);
  });
  var intro = research.previousElementSibling;
  if (intro) new ResizeObserver(refreshLayout).observe(intro);
  scheduleFit();
})();
</script>

















<script>
/* Cards stacked in one place, in circular order. They take turns every few seconds; a horizontal drag turns the stack
   and eases to the nearest card; clicking a card behind brings it to the front; arrow keys step one card. The turn
   waits while the pointer or keyboard focus is on the stack, while a card is open, or while the page is hidden; with
   reduced motion there are no automatic turns. */
(function () {
  var PERIOD = 6000;    /* ms between automatic turns */
  var TURN = 800;       /* ms one turn takes */
  var P = 1400;         /* perspective, px */
  var LEFT_ANGLE = 40, RIGHT_ANGLE = 72, TUCKED_ANGLE = 80;  /* degrees */
  var reduceMotion = window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  document.querySelectorAll('.card-stack').forEach(function (root) {
    var cards = Array.from(root.querySelectorAll(':scope > .project-card'));
    var n = cards.length;
    if (!n) return;
    var pos = 0;        /* continuous position: the card index at the front */
    var anim = null, timer = null, drag = null, dragged = false;
    var autoTarget = null;

    function mod(a, m) { return ((a % m) + m) % m; }
    /* Resting place of card i when card k is at the front: front, right, tucked behind the front, and left */
    function place(i, k) {
      var d = mod(i - k, n);
      if (d > n / 2) d -= n;
      var a = Math.abs(d), side = a === 1 ? d : 0;
      if (!a) return { d: d, a: a, x: 0, z: 0, ry: 0, layer: 100 };
      var halfCard = cards[0].offsetWidth / 2;
      var halfGap = Math.max(0, root.clientWidth / 2 - halfCard);
      var degrees = side < 0 ? LEFT_ANGLE : RIGHT_ANGLE;
      var angle = degrees * Math.PI / 180;
      var previousAngle = 22 * Math.PI / 180;
      /* Keep the outer edge in place and angle the inner edge farther behind the front card. */
      var x = halfGap * (P + 110) / P + halfCard * (Math.cos(previousAngle) - Math.cos(angle));
      var z = 110 + halfCard * (Math.sin(angle) - Math.sin(previousAngle));
      if (side) return { d: d, a: a, x: side * x, z: z, ry: -side * degrees, layer: 90 };
      /* Give the far card part of the exposed space on the right, with the near card still showing beyond it. */
      var outerDepth = z - halfCard * Math.sin(angle);
      var nearEdge = P * (x + halfCard * Math.cos(angle)) / (P + outerDepth);
      var farEdge = halfCard + 0.45 * (nearEdge - halfCard);
      var farDepth = outerDepth + 70;
      var farDegrees = TUCKED_ANGLE;
      var farAngle = farDegrees * Math.PI / 180;
      var farX = farEdge * (P + farDepth) / P - halfCard * Math.cos(farAngle);
      return { d: d, a: a, x: farX, z: farDepth + halfCard * Math.sin(farAngle), ry: -farDegrees, layer: 94 };
    }
    function render() {
      var k0 = Math.floor(pos), t = pos - k0;
      cards.forEach(function (c, i) {
        var A = place(i, k0), B = place(i, k0 + 1);
        var L = function (u, v) { return u + (v - u) * t; };
        var a = L(A.a, B.a);
        c.style.transform = 'perspective(' + P + 'px) translateX(' + L(A.x, B.x) + 'px) translateZ(' + (-L(A.z, B.z)) + 'px) rotateY(' + L(A.ry, B.ry) + 'deg)';
        c.style.setProperty('--fade', (0.14 * a).toFixed(3));
        c.style.zIndex = Math.round(L(A.layer, B.layer));
        var front = (t < 0.5 ? A : B).d === 0;
        c.classList.toggle('is-side', !front);
        var visible = a <= 2 ? 'true' : 'false';
        if (c.dataset.stackVisible !== visible) c.dataset.stackVisible = visible;
        var hidden = front ? 'false' : 'true';
        if (c.getAttribute('aria-hidden') !== hidden) c.setAttribute('aria-hidden', hidden);
      });
    }
    function animateTo(target, automatic) {
      if (anim) cancelAnimationFrame(anim);
      autoTarget = automatic ? target : null;
      var from = pos, t0 = performance.now(), dur = reduceMotion ? 0 : TURN;
      (function frame(now) {
        if (automatic && root.matches(':has(> .project-card:hover)')) {
          anim = null;
          return;
        }
        var u = dur ? Math.max(0, Math.min(1, (now - t0) / dur)) : 1;
        pos = from + (target - from) * (1 - Math.pow(1 - u, 3));
        render();
        anim = u < 1 ? requestAnimationFrame(frame) : null;
        if (u === 1) autoTarget = null;
      })(t0);
    }
    function go(i) {
      var k = Math.round(pos), d = mod(i - k, n);
      if (d > n / 2) d -= n;
      animateTo(k + d);
    }
    function busy() {
      var modal = document.getElementById('desc-modal');
      return drag || document.hidden || root.matches(':hover') || root.matches(':focus-visible') ||
             (modal && modal.classList.contains('active'));
    }
    function restart() {
      clearInterval(timer);
      if (!reduceMotion) timer = setInterval(function () {
        if (!busy()) animateTo(autoTarget === null ? Math.round(pos) + 1 : autoTarget, true);
      }, PERIOD);
    }

    root.addEventListener('keydown', function (e) {
      if (e.target.classList.contains('video-scrubber')) return;
      if (e.key === 'ArrowLeft') { animateTo(Math.round(pos) - 1); e.preventDefault(); }
      if (e.key === 'ArrowRight') { animateTo(Math.round(pos) + 1); e.preventDefault(); }
    });

    function perCard() { return 0.6 * cards[0].offsetWidth || 200; }
    root.addEventListener('dragstart', function (e) { e.preventDefault(); });
    root.addEventListener('pointerdown', function (e) {
      if (e.button !== 0 || e.target.classList.contains('video-scrubber')) return;
      if (anim) { cancelAnimationFrame(anim); anim = null; }
      drag = { x: e.clientX, y: e.clientY, pos: pos, lx: e.clientX, lt: e.timeStamp, v: 0, live: false };
      dragged = false;
    });
    window.addEventListener('pointermove', function (e) {
      if (!drag) return;
      var dx = e.clientX - drag.x;
      if (!drag.live) {
        if (Math.abs(dx) < 6 || Math.abs(dx) < Math.abs(e.clientY - drag.y)) return;
        drag.live = true; dragged = true;
        root.classList.add('is-dragging');
      }
      pos = drag.pos - dx / perCard();
      var dt = e.timeStamp - drag.lt;
      if (dt > 0) drag.v = 0.8 * drag.v + 0.2 * (e.clientX - drag.lx) / dt;
      drag.lx = e.clientX; drag.lt = e.timeStamp;
      render();
      e.preventDefault();
    });
    function endDrag() {
      if (!drag) return;
      var live = drag.live, v = drag.v;
      drag = null;
      root.classList.remove('is-dragging');
      if (!live) { animateTo(Math.round(pos)); return; }
      /* A flick carries on a little: up to one extra card */
      var carry = Math.max(-1, Math.min(1, -v * 180 / perCard()));
      animateTo(Math.round(pos + carry));
      restart();
    }
    window.addEventListener('pointerup', endDrag);
    window.addEventListener('pointercancel', endDrag);

    /* The browser's hit test is offset on turned cards, so find the card and pill under the pointer from their drawn
       boxes. Capture phase: a drag never counts as a click; a click on a card behind brings it to the front instead of
       opening it, while its pills still follow their links. */
    function inside(el, x, y) {
      var r = el.getBoundingClientRect();
      return x >= r.left && x <= r.right && y >= r.top && y <= r.bottom;
    }
    root.addEventListener('click', function (e) {
      if (e.target.classList.contains('video-scrubber')) return;
      if (dragged) { dragged = false; e.preventDefault(); e.stopPropagation(); return; }
      var x = e.clientX, y = e.clientY;
      var c = cards.filter(function (k) { return inside(k, x, y); })
                   .sort(function (p, q) { return q.style.zIndex - p.style.zIndex; })[0];
      if (!c) return;
      if (!c.classList.contains('is-side')) {
        if (!c.contains(e.target)) { e.preventDefault(); e.stopPropagation(); }
        return;
      }
      e.preventDefault(); e.stopPropagation();
      var pill = Array.from(c.querySelectorAll('a.pill')).find(function (a) { return inside(a, x, y); });
      if (pill) window.open(pill.href, pill.target || '_self', pill.target === '_blank' ? 'noopener' : '');
      else { go(cards.indexOf(c)); restart(); }
    }, true);

    render();
    restart();
    root.closest('#research').addEventListener('research-layout-change', render);
    /* Another part of the page (the mini gallery) asks for a card to come to the front */
    root.addEventListener('stack-show', function (e) {
      var i = cards.indexOf(e.detail);
      if (i >= 0) { go(i); restart(); }
    });
    /* Re-place the cards when the stack's width changes (not on height-only resizes), before the next paint */
    var stackWidth = root.clientWidth;
    if (window.ResizeObserver) new ResizeObserver(function () {
      if (root.clientWidth !== stackWidth) { stackWidth = root.clientWidth; render(); }
    }).observe(root);
    else window.addEventListener('resize', render);
    window.addEventListener('load', render);
  });
})();
</script>

<script>
/* Mini gallery (one column): every project video, twice over, sliding left to right across the top of the page.
   Only the thumbnails on screen play, and none while the strip is scrolled away; a click scrolls to that project. */
(function () {
  var gallery = document.querySelector('.mini-gallery');
  var track = gallery && gallery.querySelector('.mini-track');
  var sources = Array.from(document.querySelectorAll('#research .project-card video.clickable-figure'));
  if (!track || !sources.length) return;
  var SPEED = 30;  /* px per second */
  var reduce = window.matchMedia('(prefers-reduced-motion: reduce)');
  var items = [];

  function show(card) {
    var stack = card.closest('.card-stack');
    if (stack) stack.dispatchEvent(new CustomEvent('stack-show', { detail: card }));
    var target = stack || card.querySelector('.figure-with-text') || card;
    target.scrollIntoView({ behavior: reduce.matches ? 'auto' : 'smooth', block: 'center' });
  }

  [0, 1].forEach(function (copy) {
    sources.forEach(function (source) {
      var card = source.closest('.project-card');
      var title = card.querySelector('h3');
      var button = document.createElement('button');
      button.type = 'button';
      button.className = 'mini-item';
      if (copy) { button.tabIndex = -1; button.setAttribute('aria-hidden', 'true'); }
      else button.setAttribute('aria-label', 'Go to ' + (title ? title.textContent.trim() : 'project'));
      var video = document.createElement('video');
      video.muted = true; video.loop = true; video.playsInline = true; video.preload = 'none';
      video.setAttribute('muted', ''); video.setAttribute('playsinline', '');
      /* A small copy of the card's video; it is attached only while on screen (see updatePlayback) */
      video.dataset.src = source.getAttribute('src').replace('/videos/', '/videos/mini/');
      video.dataset.time = '0';
      var poster = source.getAttribute('poster');
      if (poster) button.style.backgroundImage = 'url("' + poster + '")';
      if (source.classList.contains('light-video')) video.classList.add('light-video');
      button.appendChild(video);
      button.addEventListener('click', function () { show(card); });
      track.appendChild(button);
      items.push(video);
    });
  });

  /* Position: the track sits at offset - setWidth, with offset kept in [0, setWidth); one set's width is the period,
     so wrapping the offset shows the same picture and the loop has no seam. */
  var setWidth = 0, offset = 0, lastTime = 0, frame = 0, hovered = false, drag = null, swallowClick = false;
  function measure() { setWidth = track.scrollWidth / 2; }
  function place() {
    if (setWidth) offset = ((offset % setWidth) + setWidth) % setWidth;
    track.style.transform = 'translate3d(' + (offset - setWidth).toFixed(2) + 'px, 0, 0)';
  }
  function tick(now) {
    var dt = lastTime ? Math.min(50, now - lastTime) : 0;
    lastTime = now;
    if (!drag && !hovered && !reduce.matches) { offset += SPEED * dt / 1000; place(); }
    frame = onScreen && !document.hidden ? requestAnimationFrame(tick) : 0;
  }
  function run() {
    if (!frame && onScreen && !document.hidden) { lastTime = 0; frame = requestAnimationFrame(tick); }
  }
  measure(); place();
  if (window.ResizeObserver) {
    var resize = new ResizeObserver(function () { measure(); place(); });
    resize.observe(gallery); resize.observe(track);
  }

  /* A mouse resting on the strip holds it; it moves on as soon as the mouse leaves */
  gallery.addEventListener('pointerenter', function (e) { if (e.pointerType === 'mouse') hovered = true; });
  gallery.addEventListener('pointerleave', function (e) { if (e.pointerType === 'mouse') hovered = false; });

  /* Click and drag (or swipe) sideways to scroll it; a press that does not move stays a click on that thumbnail */
  gallery.addEventListener('pointerdown', function (e) {
    if (e.button !== 0) return;
    drag = { id: e.pointerId, x: e.clientX, start: offset, moved: false };
  });
  gallery.addEventListener('pointermove', function (e) {
    if (!drag || e.pointerId !== drag.id) return;
    var dx = e.clientX - drag.x;
    if (!drag.moved) {
      if (Math.abs(dx) < 6) return;
      drag.moved = true;
      gallery.setPointerCapture(e.pointerId);
      gallery.classList.add('is-dragging');
    }
    offset = drag.start + dx;
    place();
  });
  function endDrag(e) {
    if (!drag || e.pointerId !== drag.id) return;
    if (drag.moved) { swallowClick = true; setTimeout(function () { swallowClick = false; }, 0); }
    gallery.classList.remove('is-dragging');
    drag = null;
  }
  gallery.addEventListener('pointerup', endDrag);
  gallery.addEventListener('pointercancel', endDrag);
  gallery.addEventListener('click', function (e) {
    if (swallowClick) { e.preventDefault(); e.stopPropagation(); swallowClick = false; }
  }, true);

  /* Play what is on screen, read on a slow timer that runs only while the strip itself is on screen. A thumbnail
     holds its video only while on screen: phones decode just a few videos at once, and twenty attached players
     (with the cards' own) left the strip blank. A thumbnail that leaves gives its player back and resumes later
     from the same moment; its poster, behind it, covers the reload. */
  var onScreen = false, timer = 0;
  function attach(video) {
    if (video.getAttribute('src')) return;
    var t = +video.dataset.time;
    if (t > 0) video.addEventListener('loadedmetadata', function () {
      if (t < video.duration) video.currentTime = t;
    }, { once: true });
    video.src = video.dataset.src;
  }
  function detach(video) {
    if (!video.getAttribute('src')) return;
    video.dataset.time = video.currentTime || 0;
    video.pause();
    video.removeAttribute('src');
    video.load();
  }
  function updatePlayback() {
    var view = gallery.getBoundingClientRect();
    items.forEach(function (video) {
      var r = video.getBoundingClientRect();
      var near = onScreen && view.width > 0 && r.right > view.left - 40 && r.left < view.right + 40;
      if (!near) { detach(video); return; }
      attach(video);
      if (document.hidden) video.pause();
      else if (video.paused) video.play().catch(function () {});
    });
  }
  function setOnScreen(value) {
    onScreen = value;
    clearInterval(timer);
    timer = onScreen ? setInterval(updatePlayback, 300) : 0;
    updatePlayback();
    run();
  }
  new IntersectionObserver(function (entries) {
    setOnScreen(entries[entries.length - 1].isIntersecting);
  }).observe(gallery);
  document.addEventListener('visibilitychange', function () { updatePlayback(); run(); });
})();
</script>

</div>
