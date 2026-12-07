---
layout: post
title: "Don't bother with Dell docks, story of a coil whine issue"
date: 2026-12-07 23:19:04 +0100
categories: dell hardware linux
---

# TL;DR

Dell dock and Dell laptop whining together? Plug the Dell charger into the laptop first, then the dock, and leave the charger there. Noise gone. Why that makes the dock pretty pointless is below.

# Intro

My XPS 15 9520 (Arch) sits on a Dell WD22TB4. Screens, keyboard, network, charging, all good... plus a high pitched whine with some buzzing, from the dock AND the laptop. My MacBook Pro on the same dock: silent. So it's the dock with the XPS.

# What I tried

Firmware first. `sudo fwupdmgr update` updated the package, the RTS5413, the RTS5487, the VMM5331 and the WD22TB4 itself (you have to unplug the dock's cable to activate it, and it stays off for about a minute). Still whining.

Battery charging? I lowered the charge threshold until the battery showed "Not charging". Same noise. CPU too idle? 30 seconds of 100% on all 20 cores: same noise. Deep C-states, at runtime:

```bash
sudo cpupower idle-set -D 10  # restore with: sudo cpupower idle-set -E
```

Same noise.

What worked: the Dell 130W charger in the laptop first, then the dock, charger left plugged. Silence, at least to my ears.

# Turns out Dell knows

There's a [Dell support article](https://www.dell.com/support/kbdoc/en-us/000219595/loud-static-or-buzzing-noise-from-dell-docks-when-latitudes-and-precisions-connected) for it, "Buzzing Noise from Dell Docks When Connected to Dell Laptops". Affected docks: WD19, WD19S, WD19TB, WD19TBS and WD22TB4, "all versions of the WD19 and WD22". The laptop list is long: some Latitudes, a LOT of Precisions, and pretty much every XPS 15 and 17 from the 9500 to the 9730 (plus the 9440 and 9640). Mine included, of course.

Per Dell, these laptops have "unique power demands" and draw "more current from the dock charging circuit". My favorite part: "The docking station is working as designed within its limitations." Okay!

Their workarounds:

* Turn off C-states in the BIOS, which "might impact the computers performance". Didn't try it.
* Connect the laptop's AC adapter before docking, which "may reduce the sound output". The one that worked for me.

Their real fix: buy "all WD25 docks". Which don't even do 130W lol. Great.

# So what's the point?

The reason to buy a Dell dock for a Dell laptop is the power. Standard USB PD stops at 5A, so 100W at 20V. Dell has its own mode on top: the dock offers 19.5V × 6.66A, about 130W. The Dell 130W USB-C charger does the same, and as far as I know no third-party charger can (a 67W third-party one at 15V throttled my CPU to 400MHz to 1.2GHz under load). The MacBook on the same dock only gets standard USB PD, around 90W.

So 130W is THE feature of the dock. BUT to stop the whine you keep the Dell charger plugged anyway, which gives the same 130W. The dock's power delivery is useless, and I'm back to two cables on the laptop.

**Note:** on the dock alone with a light load, `sudo turbostat --quiet --show PkgWatt,SysWatt -i 2` shows 40 to 46W for the whole system and 21 to 26W for the CPU package, far from 130W.

# Conclusion

I have the dock, so I'm keeping it: with the charger next to it, it's a fine Thunderbolt hub. If you're shopping for one, don't bother with the Dell one, buy something cheaper and keep your charger ;)
