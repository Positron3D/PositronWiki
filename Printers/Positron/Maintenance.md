---
title: Maintenance
description: What to clean and grease, how often, and how to pack the printer.
---

# Maintenance

Take care of your Positron and it will take care of you.

> Never plug in or unplug the toolhead cable, at either end, while the printer is on. It can short the toolhead board or the main board.
{: .is-warning .is-stop}

## Maintenance schedule

<table><thead><tr><th>When</th><th>What to do</th></tr></thead><tbody>
<tr><td>Before every print</td><td>Clear the <a href="#center-rail-channels">channels beside the center rail</a>. Check the nozzle for stuck filament.</td></tr>
<tr><td>Every 3 to 4 prints</td><td>Clean the <a href="#glass-bed">glass bed</a>.</td></tr>
<tr><td>Every 50 hours</td><td>Brush the <a href="#nozzle">nozzle</a>. Wipe the <a href="#rails">rails</a>. Check the <a href="#idlers">idlers</a> for wrapped filament.</td></tr>
<tr><td>Every 500 hours</td><td><a href="#lubricating-the-rails">Clean and grease the rails</a>. Check belts, bolts and fans.</td></tr>
</tbody></table>

Grease sooner if the rails feel rough, sound dry or squeak. Klipper shows your total print hours in Fluidd under History.

## Cleaning

### Center rail channels

Filament scraps fall into the channels to the left and right of the center rail, where the LED diffuser strips are, and get stuck there. Clear both sides before every print.

<figure class="shot"><img src="/assets/photos/erikbuild2.jpg" alt="Positron base showing the channels to the left and right of the center rail" loading="lazy"><figcaption>The channels to the left and right of the center rail. Photo: @erikbuild</figcaption></figure>

1. Let the printer cool, then power it off.
2. Lift out loose scraps with tweezers.
3. Brush or vacuum out the rest. Go gently around the diffuser strips, and don't push debris further in.
4. Move the toolhead by hand through its full travel. It should slide freely.

### Nozzle

The Nozzle is likely to be the messiest part of the printer, for obvious reasons.

If you ever get a lot of filament drool on the nozzle/silicone sock, try this;

1. Heat the nozzle to about 200°C
	- This should soften most plastics, but increase as needed, you want the filament to be pliable, not necessarily molten.
2. Use a wire brush to scrape off any filament that's attached itself to the nozzle.
3. A paper towel could help remove additional residue.

Remember to clean your nozzle regularly, this is a pretty quick thing to do.

### Glass bed

Clean it every 3 to 4 prints.

Cleaning your Glass Bed is easy, but there are some important disclosures.

- Do Not **Spray** Solvent Cleaners onto the bed
	- This Includes Isopropyl Alcohol
  - You may use IPA to clean the print side, but don't spray it. If it gets onto the ITO Coating, it can damage it.
- Use non abrasive Soap and Water
	- A soft sponge or towel will be good

The following steps will outline how to clean the back of the glass (The heating side with the PCB) and the front of the glass (The printing side).

#### Back Side / ITO Coating

- The ITO Coating is prone to solvents, if you've used IPA to clean it already once or twice, that's okay, but you should stop doing that.
- The ITO Coating is fairly durable, but it's only a few microns thin, so any abrasive cleaning solution or abrasive cleaning tool like a brillo pad could scratch off the coating.
- The cleaning process is similar to cleaning a pair of glasses with special coatings.

1. Wash off the bed with luke warm water to remove any and all dust.
2. With a damp microfiber cloth, apply a bit of soap (we're talking like, a tear drop), and gently rub in circles covering the back of the glass.
3. Wash off with luke warm water, and dry with a Microfiber cloth.
4. Wait for the PCB to dry before plugging it back in.

#### Front Side / Printing Side

1. Spray a paper towel or soft absorbent sponge with Isopropyl alcohol
	- You can use IPA on this side, but don't spray it onto the glass. Spraying onto the glass could risk it dripping onto the other side.
2. Rub in circles until bed is clean.

Yeah this one is much easier to do. There's no special coating on this side, it's just glass.

Keep metal objects away from the ITO coating. Scratches can cause serious bed heating problems.

### PCB bed

#### PEI Sheet
Clean it like you would any PEI bed;

1. Remove your PEI Sheet
2. Run it under warm water
3. Use your preferred solution of IPA or Soap
4. Scrub with a Paper Towel or Absorbent Sponge

#### PCB Bed

1. Wipe with a damp paper towel.
2. Let it dry before using.

### Rails

There is a chance for filament to fall onto the Y rail, for the most part this will get knocked out of the way, but if it happens, just wipe it down, and remove filament scraps.

You shouldn't have to dismantle much of anything to do this.

### Idlers

Since the Positron Kinematic System is at the bottom of the printer, it is only inevitable that filament will get caught between the belt and the idler.

1. Check your Idlers
	- If you notice a strange bulge where the belt wraps around an idler, you may have filament stuck on the idler.
2. Undo the belt from the Idler
	- You will lose tension in your belt, there are some tools you can use to clamp the belts to prevent total loss of tension.
3. Check to see if any filament has bound to the idler, remove it with something metal to scrape it off.

## Lubricating the rails

Use the same linear rail grease you used for the build.

1. Power off the printer and let it cool.
2. Wipe the old grease and dust off each rail with a lint-free cloth.
3. Put a thin film of grease along the rail. A little is enough.
4. Slide the carriage through its full travel a few times to spread it. Never slide it off the end of the rail, because the balls can fall out.
5. Wipe off the extra. Keep grease off the belts and the glass bed.

## Changing the nozzle

### Required tools

1. [Torque Wrench](https://www.sliceengineering.com/products/nozzle-torque-wrench-1-5-nm)
2. Or befitting wrench

### Guide

1. Unload Filament using included Macros.
2. Heat the nozzle to 180°C.
3. Use appropriate wrench to remove the nozzle.
4. Be careful and find a safe place for nozzle to cooldown.
5. Use the same tool (preferably a torque wrench) to install the new Nozzle
	- Be careful, don't cross thread the nozzle.
6. If new nozzle does not thread in easy, rotate counterclockwise until nozzle slips
	 into the threads then screw it into the hotend.
7. Tighten with torque wrench if possible.

## Printing PETG

PLEASE USE AN ADHESIVE!

To avoid damaging your glass bed, please use a weak adhesive like glue stick to act as a barrier between the Glass and PETG.

PETG Loves to stick to glass, and has been known to rip chunks out of the glass in older printers that use Glass beds.

## Packing it up


Power off the machine first, then disconnect the Bowden tubes and cables so they aren't damaged in the case.

The tube can warp if it stays connected while folded. Unplugging it from the extruder, not the hot end, helps prevent this.

The Positron can run warm as it uses the Base Plate as a heat sink, we recommend waiting a few minutes after the last print before storing it in the provided case to allow for the baseplate to cool down.

The [Rollout macro](/Printers/Positron/Mods/positron-rollout/) moves the toolhead and bed to the fold position for you.
