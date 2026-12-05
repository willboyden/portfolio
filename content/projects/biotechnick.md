---
# Facts from the public repository github.com/willboyden/biotechnick (commit b1296cb) and the live
# site, measured 2026-12-05.
title: BIOTECHNICK — a listening room for a friend who makes bass music
slug: biotechnick
summary: >-
  A fan-made page for a friend who makes riddim and dubstep: his SoundCloud
  tracks, his photos, fourteen themes, a button that hands out encouragement,
  and a canvas light show that keeps time with whatever is playing. One static page with no
  dependencies and no trackers, which scores 100 in every Lighthouse category.
tags: [web, performance, accessibility, design, open-source]
date: 2026-12-05
role: Design and implementation
status: shipped
period: "Dec 2026"
featured: false
relatedPost: a-light-show-that-cannot-hear-the-music
links:
  demo: "https://willboyden.github.io/biotechnick/"
  source: "https://github.com/willboyden/biotechnick"
stack: [HTML and CSS (no framework), "JavaScript (one 39 kB file, no dependencies)", Canvas 2D, SoundCloud Widget API, "Node 22 (build script and node:test)", GitHub Pages, GitHub Actions]
highlights:
  - "His music stays his — tracks stream from SoundCloud's own player, and download links go only to the places he chose to offer a download; the repository holds no audio, and a test fails the build if a link points anywhere else"
  - "Nothing from SoundCloud loads until a visitor presses play, so the first visit is the page's own files only: about 32 kB of HTML, CSS and JavaScript after compression, one 22 kB font and the artwork"
  - "Fourteen themes (ten dark, four light), each written as three colours — a background, a text colour and one accent — with every other colour derived and checked for contrast; the choice is applied before the first paint and kept on the visitor's device"
  - "Visuals that follow the music without hearing it — SoundCloud's player is a frame from another site, so the page cannot read the audio; the hero visualizer and the light show run on each track's tempo and the player's reported position instead"
  - "A light show with eleven patterns that takes its colours from the current theme: light adds up on dark themes and layers like ink on light ones; it never flashes, and it holds a still frame when the device asks for reduced motion"
  - "Four of the patterns are 3D (a wire landscape, tumbling cubes, a globe, a star field), drawn with a perspective divide on the same 2D canvas, so there is no WebGL and nothing more to download"
  - "Auto mode — the show fades to a new pattern every eight bars, in a different order for each track, and steps its symmetry up through each one; a second auto mode keeps to the 3D patterns"
  - "A pattern made of his photos, the default — each sits in a frame with as many sides as the symmetry setting, the next opens out of its middle every four bars, and a blurred wash of each photo's colours cross-fades behind; the blur is a 16-pixel copy stretched over the stage, so it works in every browser"
  - "Show mode — the light show fills the screen with the track title and previous, play and next along the bottom, which fade until the next touch; real full screen where the browser has it and a full-window layer where it does not, as on an iPhone"
  - "A gallery of sixteen photos and illustrations; a tap opens the larger copy in a viewer built on the dialog element, with arrow keys, swipe and Esc, and each tile is still a plain link when scripts are off"
  - "Phone first — two columns of artwork on a phone, four on a desktop, a player bar docked at the bottom, and touch targets sized for thumbs"
  - "A strict Content-Security-Policy with no inline script or style; one configuration file holds the tracks, the messages and the section switches, so changing the page needs no code"
metrics:
  - Lighthouse (performance, accessibility, best practices, SEO) = 100 / 100 / 100 / 100 on a phone profile and a desktop profile
  - themes = 14 (10 dark, 4 light)
  - text contrast = 4,690 measurements across all 14 themes at two widths, all pass WCAG AA
  - light show patterns = 11 (4 in 3D, 1 made of his photos), plus 2 auto modes
  - page code on a first visit = about 32 kB compressed
  - runtime dependencies = 0
---

A friend who makes bass music was having a rough week, so I built him a page:
his tracks, loud colours, and a button that tells him something true and kind
each time he presses it. It is unofficial and says so; the music and artwork
are his and play from his SoundCloud.

The part worth writing about was making the page move with music it is not
allowed to listen to. That is in the write-up linked below.
