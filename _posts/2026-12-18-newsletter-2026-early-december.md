---
title: "[Newsletter] A Graphic Tablet as a MIDI Instrument"
author: guillaumekuc
date: 2026-12-18
categories: 
layout: post
tags:
  - newsletter
  - tools
  - music-theory
  - isomorphic-instruments
  - instrument-design
permalink: 
published: true
---

Bonjour,

in this issue I present a software MIDI controller, a tablet-to-MIDI bridge: a GUI that provides an isomorphic musical grid to be played with a graphic tablet. It tracks x/y, pressure, and pen tilt, turning a graphic tablet into an expressive MIDI instrument.

![](/blog/assets/newsletter-202612/capture03-mixolydian-3oct-run.gif)

## Why?

Graphic tablets are underrated as MIDI controllers. They offer 5 degrees of control, all continuous: precise x and y positions, pressure, and pen tilt (x and y angles).

Most MIDI keyboards don't track pressure continuously, only velocity at note onset (how fast the key moves when struck). This sets a limit to how expressive a MIDI controller can be, and usually requires fine curve tweaking post recording (modulation, expression, velocity, pitch bend) for a naturalistic result.

A graphic tablet is cheaper than specialized hardware. The ROLI Seaboard is an expressive keyboard with aftertouch, on a standard piano layout. The LinnStrument provides an isomorphic grid + expression. Both are around a $1k price tag, and the Lumatone reaches $5k. 

There are cheaper alternatives: a MIDI breath controller in addition to a MIDI keyboard, an expression pedal, or the mod wheel but a graphic tablet is also lightweight and compact. I always have one in my backpack, it sits on a table. I don't move around with a MIDI keyboard, foot pedals or breath controllers.

The GUI can also present different layouts. Guitar and bass players are likely more comfortable with a fourths grid than they are with an usual MIDI keyboard. Although, it appears that hex grids, and an accordion C-system or B-system layout are the best fit for a stylus first use case.

## Polyphony

A stylus as a MIDI controller is inherently monophonic (single point of contact). That suits contrapuntal writing more so than complex chordal work.

There is a workaround: keyboard keys can be mapped to trigger additional notes, picked relative (intervals) to the pointer note.

![](/blog/assets/newsletter-202612/capture05-chords-2.gif)

## Hexagonal grids

Hexagonal grids appear to be the better option against square grids for this use case. The keys that can be reached without lifting the stylus are of particular concern. Pen lifting is the expensive move and caps how fast and fluidly you can play, therefore you would want a layout that offers maximal reach without having to lift the pen.

A square key has 4 directly adjacent keys + 4 others reachable through the diagonals (greater travel distance), so the immediate neighborhood is comprised of 8 keys. A hex grid provides 6 edge-adjacent, equally distant keys, + 6 others in the second ring, in the vertex directions. Those 12 total keys are reachable directly provided there is a gutter (some spacing in between keys to let the stylus move without triggering notes in passing). 

The software is set up so the current note is held while navigating the gutters, until a next note is crossed. This allows for legato playing.

![](/blog/assets/newsletter-202612/Pasted%20image%2020261218141331.png)

## B and C systems

B and C systems appear to be the winning layouts.

I find a fourths layout easier to onboard, because of the preexisting mental map built in my guitar practice. However, there are some limitations. For example, a major second can't be reached directly without a pen lift, and this one interval is omnipresent in melodic lines. A minor second grace note is not always musically appropriate.

On an hex grid, a Jankó (6/6) layout appeared to be wasting opportunities. The keys repeat every 2 rows, which made some reachable keys redundant.

By contrast, a C or B system layout on a hex grid has nearly all interval pitch classes reachable directly without a pen lift. The only exception is the tritone (♭5), which in practice is a rare enough interval in melodic writing.

![](/blog/assets/newsletter-202612/Pasted%20image%2020261218140840.png)

## An 11 degree tilt

The Lumatone tilts its hex grid 9 degrees to ensure that its octaves remain horizontally aligned, on a layout meant for 31 EDO[^edo].

![](/blog/assets/newsletter-202612/lumatone.jpg)

Seeing this prompts the question: is the default orientation appropriate for the pen tablet use case? 

On a C-system layout, the octave is already horizontally aligned, 4 keys to the right. However, there are two arguments in favor of a tilt.

The first is ergonomics. The natural movement of the hand when drawing a straight line is not a straight horizontal. The motion forms an arc coming from the elbow through the wrist, and only at the end point is it straightened into a line through the fingers clenching. That line is typically tilted 10 to 15 degrees.

The second is that there is a near-vertical unison: 3 keys up-right and 1 key left. We can make it a true vertical with a 10.89° tilt (3 steps up-right and 1 step left is a (½, 3√3/2) vector, which translates to a 79.11° angle).

So a tilt it is:

![](/blog/assets/newsletter-202612/capture-tilt.gif)

## Nimble melodic lines

The instrument can be extremely nimble for fast melodic lines with relatively little training. The physical cost of drawing a line across keys without lifting the pen is very small. Compared to a keyboard, no finger coordination is required: a single gesture carries the whole line.

A run is essentially a memorizable gesture, like a signature. And because of the isomorphic nature of the grid, the same run can be reused anywhere on the layout.

## C-system scales visualizer

Here is a quick visualizer to learn scales on a C-system layout.

<iframe class="html-embed" src="/blog/assets/newsletter-202612/csystem-scales.html" title="csystem-scales" loading="lazy"></iframe>
<p><em>Interactive page (<a href="/blog/assets/newsletter-202612/csystem-scales.html">open it on its own</a>).</em></p>

It's inspired by [Oz Noy](https://en.wikipedia.org/wiki/Oz_Noy)'s methodology for learning scales on guitar, in which he tries to cover every direction available on the fretboard, to ensure that one can move completely freely within it: horizontally (e.g. single string), vertically (e.g. traditional scale boxes), dexter diagonal (e.g. 4 notes per string scale patterns), sinister diagonal (e.g. 2 notes per string scale patterns).

This utility adapts this logic to a hex grid. Here there are 5 directions, based on which instance of the octave the gesture is targeting: horizontal, dexter diagonal, sinister diagonal, and the steep versions of the two diagonals.

The utility covers the main heptatonic and symmetrical parent scales and their common modes, but also additional "theoretical" modes, built on notes of the chromatic scale rather than only notes of the parent scale itself. This results in uncommon modes that do not contain their root. They can be used either for outside colors, or as a transition tool when modulating from one harmony to the next, where the previous root note happens to get lost. They are grayed out for easy sorting.

## Pitch bend and expression

Pitch bend is on demand (via a modifier key) rather than continuously on. This keeps regular play precise, and avoids turning the controller into a metaphorical fretless instrument (which are notoriously hard to play in tune). When active, dragging up or down holds the current note and pitches it up or down. A gesture that should feel very natural for a guitar player used to bending, or even a keyboard player with a pitch wheel (it snaps back to center). It can also be set to the X axis rather than Y.

The other axis can be used in a way that's similar to a mod wheel. It doesn't snap back to center, but you can use it to set a mod filter from the stylus.

The project is available on [GitHub](https://github.com/guillaumekuc/stylus-MIDI-controller).

[^edo]: 31 EDO: 31 equal divisions of the octave, instead of the standard 12.
