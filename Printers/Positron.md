---
title: Positron v3.2
description: How the Positron v3.2 is designed, how it works, and where to start.
phone_toc: false
---

# Positron v3.2

<figure class="shot"><img src="/assets/photos/nero3d.jpg" alt="Teal and black Positron set up outdoors on top of its carry case" loading="lazy"><figcaption>via @Nero3D</figcaption></figure>

The Positron is a full-speed CoreXY printer that folds into a filament box. It prints upside down, and that one choice is what makes the rest of the design possible.

**Print volume:** 180 x 180 x 165 mm

<div class="cards">
<div class="card"><h4>Get started</h4><p>Tools, terms, the LDO guide and your first print.</p><a class="go" href="/Printers/Positron/Getting-Started/">Start building</a></div>
<div class="card"><h4>Set up and calibrate</h4><p>Configs, bed leveling, homing and the touchscreen image.</p><a class="go" href="/Printers/Positron/Setup/">Set it up</a></div>
<div class="card"><h4>Maintenance</h4><p>What to clean and grease, and how often.</p><a class="go" href="/Printers/Positron/Maintenance/">Look after it</a></div>
<div class="card"><h4>Troubleshooting</h4><p>Connection, binding, first layer and cooling problems.</p><a class="go" href="/Printers/Positron/Troubleshooting/">Fix a problem</a></div>
<div class="card"><h4>Mods</h4><p>Community mods and accessories, plus our own guides.</p><a class="go" href="/Printers/Positron/Mods/">Browse mods</a></div>
<div class="card"><h4>Kit changelog</h4><p>What changed in each batch.</p><a class="go" href="/Printers/Positron/Hardware/Changelog/">See the changes</a></div>
</div>

## Is it for you?

- You want to take a printer with you to events, workshops, maker spaces or job sites.
- You're short on space and want a printer that packs away.
- You'd enjoy building a kit. Plan on about 10 hours.

## How it works

<div class="split" markdown="1">
<div markdown="1">

### Everything heavy sits in the base

The X, Y and Z motors, the electronics and the CoreXY motion system all live in the base. The toolhead moves just above it. That keeps the weight low, and leaves the Z column as the only tall part.

</div>
<figure class="shot"><img src="/assets/photos/card-discord.jpg" alt="Close-up of the base with the center rail, belts and metal idlers" loading="lazy"><figcaption>The center rail, belts and idlers in the base</figcaption></figure>
</div>

### It prints upside down

The nozzle points up and prints onto the underside of the bed. The bed hangs from the Z column and rises as the print grows, so the part builds downward. Because nothing has to reach over the bed, there is no tall frame.

<div class="split" markdown="1">
<div markdown="1">

### The hotend turns a corner

Filament enters from the side and makes a 90 degree turn before the nozzle. That keeps the toolhead short enough to fold flat. The hotend takes V6 nozzles.

</div>
<figure class="shot"><img src="/assets/photos/about.jpg" alt="Orange and black toolhead with the nozzle pointing up" loading="lazy"><figcaption>The toolhead, with the nozzle pointing up</figcaption></figure>
</div>

### The extruder stays off the toolhead

A geared extruder built on LDO Orbiter parts pushes filament through a Bowden tube. With no motor to carry, the toolhead stays light and can move fast.

<div class="split" markdown="1">
<div markdown="1">

### You can see through the bed

The bed is clear glass with a thin conductive layer, called ITO, on its back. Power runs through that layer to heat the glass, so you can watch the first layer go down. The coating is only microns thick, so [clean it with care](/Printers/Positron/Maintenance/#glass-bed).

</div>
<figure class="shot"><img src="/assets/photos/amiiglows.jpg" alt="Positron seen through its clear glass bed, with blue lighting" loading="lazy"><figcaption>via @amiiglows</figcaption></figure>
</div>

### Two boards and a touchscreen

A custom LDO main board sits in the base and uses the base plate as its heat sink. A second board on the toolhead runs the hotend and holds the accelerometer for input shaping. One cable joins them. Klipper runs on a Raspberry Pi CM4 inside the touchscreen, which plugs in over USB-C.

<div class="split" markdown="1">
<div markdown="1">

### It folds

Release the Z belt tension, undo the thumbscrews, take off the bed and fold the Z column down. Folding or unfolding takes under 90 seconds. Let it cool first, and see [packing it up](/Printers/Positron/Maintenance/#packing-it-up).

</div>
<figure class="shot"><img src="/assets/photos/banner.jpg" alt="Closed black carry case" loading="lazy"><figcaption>The carry case</figcaption></figure>
</div>

## Specs

<table><tbody>
<tr><th>Print volume</th><td>180 x 180 x 165 mm</td></tr>
<tr><th>Frame</th><td>Machined aluminum</td></tr>
<tr><th>Motion</th><td>CoreXY, upside down</td></tr>
<tr><th>Speed</th><td>Up to 250 mm/s, 8000 mm/s&sup2;</td></tr>
<tr><th>Hotend</th><td>Up to 260&deg;C, 0.4 mm nozzle</td></tr>
<tr><th>Bed</th><td>ITO glass, up to 85&deg;C. A PCB bed can go to 115&deg;C.</td></tr>
<tr><th>Filament</th><td>1.75 mm PLA and PETG</td></tr>
<tr><th>Firmware</th><td>Klipper</td></tr>
<tr><th>Weight</th><td>3 kg, or 5.5 kg in its case</td></tr>
</tbody></table>

## Where it came from

The Positron v3 was designed by Kralyn. The Positron Team and LDO then spent two years turning it into the v3.2 kit, which is easier to build and more reliable. It is open source.

## Files

- [Positron on GitHub](https://github.com/Positron3D/Positron)
- [Positron parts on Printables](https://www.printables.com/model/932474-positron-3d-parts)
- [Klipper config files](https://github.com/Positron3D/PositronConfig)
- [LDO assembly guide](https://ldomotion.com/p/assembly/Positron-V32)
- [LDO bill of materials](https://docs.ldomotors.com/positron/positron-v32/positron-v32-bom)

## Built by the community

<div class="photos">
<figure class="shot"><img src="/assets/photos/techjeeper.jpg" alt="Teal Positron base with honeycomb panels, lit up at night" loading="lazy"><figcaption>via @TechJeeper</figcaption></figure>
<figure class="shot"><img src="/assets/photos/koosh-fleet2.jpg" alt="A pink Positron and a purple Positron side by side on a workbench" loading="lazy"><figcaption>via @Koosh</figcaption></figure>
<figure class="shot"><img src="/assets/photos/nero3d-2.jpg" alt="Teal Positron on a fallen log in a park" loading="lazy"><figcaption>via @Nero3D</figcaption></figure>
<figure class="shot"><img src="/assets/photos/ironknight888.jpg" alt="Purple Positron on a desk beside its touchscreen" loading="lazy"><figcaption>via @IronKnight888</figcaption></figure>
</div>

[See the full gallery](https://positron3d.com/gallery.html)
