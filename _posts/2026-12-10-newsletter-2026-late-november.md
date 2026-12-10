---
title: "[Newsletter] Gridz: UXP Migration, Curvilinear Perspective and a Krita Version"
author: guillaumekuc
date: 2026-12-10
categories: 
layout: post
tags:
  - newsletter
  - tools
  - drawing
  - visual-arts
  - ai
permalink: 
published: true
---

Bonjour,

This issue is about Gridz, the perspective plugin I wrote for photoshop : its UXP migration, a Krita version, and an added feature: curvilinear support.

## Gridz history

I wrote the plugin around 2020. It closely followed a phase-change in my understanding of perspective within my drawing practice.

The problem I was hitting: perspective grids are helpful enough to draw objects that are all oriented the same way, but they break down once objects start facing different directions. A single 3-point perspective grid is insufficient to describe any possible orientation for any object in a scene.

I solved it by finding some of the geometric relationships that govern how vanishing points move as an object is rotated that are also light enough to be mentally computable.

A simplified GeoGebra model shows how it works:

<div class="ggb-embed" style="max-width:100%"><div id="ggb-06-fov-circle-by-hand"></div></div>
<script src="https://www.geogebra.org/apps/deployggb.js"></script>
<script>new GGBApplet({appName:"classic",filename:"/blog/assets/newsletter-202611/06-fov-circle-by-hand.ggb",width:1000,height:640,showToolBar:false,showMenuBar:false,showAlgebraInput:false,showResetIcon:true,enableShiftDragZoom:true,scaleContainerClass:"ggb-embed"},true).inject("ggb-06-fov-circle-by-hand");</script>
<p><em>Interactive GeoGebra model (<a href="/blog/assets/newsletter-202611/06-fov-circle-by-hand.ggb">download the .ggb</a>).</em></p>

A circle around a Center of Vision, or Horizon point represents a 90° field of vision. The smaller that circle, the more FoV can be represented on the page. The bigger that circle, the less.

A pair of vanishing points sits on an axis. Their distances to the Center of Vision as a fraction of the circle radius, are always the inverse of each other, in the opposite direction. 

For example, if the left vanishing point is halfway between the circle and the Center of Vision, then its pair, the right vanishing point, will be at double the radius distance in the opposite direction. $lVP$ at 1/3 → 3 radii for $rVP$, the other way. Up to a null and infinity pair, which turns the model into a single-point perspective scenario.

The fuller model adds a third vanishing point for the missing axis, as well as the possibility to tilt the view. When a third vanishing point is added, the Center of Vision and the Horizon Point decouple ; the horizon line is offset. We find the same inverse relationship between $d(tVP,CoV)$ and $d(h,CoV)$ as fractions of the circle radius as we did for $d(lVP,CoV)$ and $d(rVP,CoV)$ over $R$ in the previous scenario. But here, because $CoV$ and $h$ have decoupled, lVP and rVP relate to their own circle, whom radius is the hypotenuse formed by $d(CoV, h)$ and $R$.
Together these controls cover the three axes an object can rotate along.

<div class="ggb-embed" style="max-width:100%"><div id="ggb-07-fov-circle-by-hand-3vp"></div></div>
<script src="https://www.geogebra.org/apps/deployggb.js"></script>
<script>new GGBApplet({appName:"classic",filename:"/blog/assets/newsletter-202611/07-fov-circle-by-hand-3vp.ggb",width:1000,height:640,showToolBar:false,showMenuBar:false,showAlgebraInput:false,showResetIcon:true,enableShiftDragZoom:true,scaleContainerClass:"ggb-embed"},true).inject("ggb-07-fov-circle-by-hand-3vp");</script>
<p><em>Interactive GeoGebra model (<a href="/blog/assets/newsletter-202611/07-fov-circle-by-hand-3vp.ggb">download the .ggb</a>).</em></p>

A plugin version followed: the maths got handled computationally rather than geometrically, in JavaScript, within Photoshop as a host application. The plugin architecture at the time was CEP, for Common Extensibility Platform.

## Adobe UXP

For Adobe Photoshop, UXP launched in October 2020 (version 22.0). In September 2026, Adobe published its official phased CEP-to-UXP transition roadmap: Adobe will stop accepting new CEP submissions for Photoshop on the Marketplace in March 2027, CEP will be disabled by default in December 2028, and fully removed in December 2029.

UXP gets away from embedding a Chromium browser instance to render plugin UIs. It also streamlines the architecture and removes a performance bottleneck: the Chromium UI to the Photoshop engine used to need a serialization step and synchronous execution. This unlocks live updates of the grid ; scrubbing a value can update the grid continuously.

![Gridz in Photoshop (UXP): rotation scrubbed, the grid follows live](/blog/assets/newsletter-202611/gridz-uxp-rotate.gif)

So a migration was needed. LLMs make such a migration cheaper than it would have been: it's essentially a translation, and translations are what they do best.

## Added features

If I was going to revisit the plugin, I might as well take the opportunity to improve it. The plugin underwent some code quality and readability improvements, automated testing and typescript guardrails to lock it in, and added geometric/mathematical documentation so that it remains maintainable moving forward. The UI was streamlined as not to expose controls an user would not need. 

### Raster layer

The CEP version used to represent the live grid as path items. Later versions introduced the possibility to render the grid on a live image layer directly, through the UXP Imaging API: significantly faster and smoother for live updates.


### Curvilinear perspective 

Also was added support for curvilinear perspective: a perspective representation where vanishing lines curve, eventually turning into a fish eye. A curvature control lets the user set how much curvature they want.

![Gridz in Photoshop: curvature from 0 to 60 %, straight grid to curvilinear](/blog/assets/newsletter-202611/gridz-uxp-curvature.gif)

Instead of projecting a scene onto a plane, the way linear perspective works, curvilinear perspective projects it onto a sphere. The maths are more involved.

When you focus your sharp central vision (fovea) on one small cluster of figures or a building corner in a curvilinear drawing, the lines in that tiny zone are nearly straight, so your brain reads the local geometry as completely normal. As you shift your gaze from left to right across the page, the curved grid guides your eye along a sweeping arc, mimicking the exact sensation of turning your head in real life to look from one side of a street to the other.

Bending the lines lets the artist cram an entire surrounding environment into a single frozen image, trying to show everything around the viewer at once. Curvilinear drawing mirrors how a scene _feels_ in your mind's eye.

Kim Jung Gi is a good example of an artist who used curvilinear in its art: through an hard-earned intuitive process rather than through a tool. 

## Krita version

The plugin was also ported to Krita, with feature parity with the UXP version.

![Gridz in Krita: Generate, then rotations scrubbed](/blog/assets/newsletter-202611/gridz-krita-generate.gif)

Krita is open source software that's extensible and runs on Linux and macOS in addition to Windows. Its extension system uses a Python scripting API on top of a C++ core engine, and PyQt on top of Qt, a C++ UI library.

Many users have been moving away from Photoshop because of the subscription model and price hikes, as well as general and ongoing trust issues. Krita is also more centered around drawing and painting as opposed to general image editing, while still supporting the PSD and ABR formats.

So it makes sense to cover it today, and doing so has also become cheaper because of LLMs: another translation.

These projects are currently available on Github. 
