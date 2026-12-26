---
title: "Octoglow Bass"
github: "https://github.com/Adium1000/Octoglow-Bass"
description: "Octoglow Bass is a desktop speaker designed for home use, combining a minimalist appearance with a pleasant listening experience over extended periods. It features a crossover system and an amplifier powerful enough to deliver high volume levels."
created_at: "2026-12-16"
total_time: "17h 30m"
---

# December 22, 2026: Researching Components + BOM 

I started looking at what components I should use to build a budget desktop speaker that would be very close to a professional speaker, my idea was quite simple, something that could sit on the desk, not be extraordinarily gigantic and still be able to offer an excellent audio experience, so I started doing research, I started looking at a few real speaker models and trying to figure out what design choices exist there, I ended up with the design of a JBL 305P MKI speaker

I started looking at a few sources to figure out what JBL used in the creation of their speaker, using the following sources

https://www.signalessence.com/blog/whats-inside-the-jbl-305p-mkii-lame-teardown-quick-repair
http://audiosciencereview.com/forum/index.php?threads/inside-the-jbl305p-mkii.17346/
https://www.youtube.com/watch?v=-wimor6_7tM

And from here, with a little more research on the electronics side, I figured out what I needed.

![](https://fabricate.hackclub-assets.com/1452594adfe0be9f8e5edc0ee241a639049c73d256337485d194de001327d5e5/image-jpeg/WhatsApp%20Image%202026-12-22%20at%202.24.39%20AM.jpeg)

On the enclosure side, this speaker uses some foam to get rid of the "Plastic" sound of the enclosure caused by low frequencies, this can bring a significant improvement in sound quality

Also, this is where the woofer and tweeter are located, the tweeter appears to be a dynamic one

![](https://fabricate.hackclub-assets.com/b460c393df40f33589fcaa79799ac3149b2181c7ccc4dbbf8e918c894b7219cb/image-jpeg/WhatsApp%20Image%202026-12-22%20at%202.25.44%20AM.jpeg)

On the cover side, the speaker has adaptations for the tweeter and woofer, these go through a crossover and the sound is filtered to sound more professional,

we can also follow the same design when creating our enclosure but make it a little different

---

# Choosing the speakers

Here I decided to choose some speakers that would be pretty okayish, after analyzing several speakers, my first instinct was to use the cheapest speakers possible and I came across a few Dibeisi models, now reading through several forums, people state that the audio quality is embarrassing and that for a little more money you can get something better, so I did some more research on a few budget brands and found Dayton, a brand that is considered decent and produces budget speakers that compete with JBL

# Choosing the Amp, Crossover, and the small components
For the audio amplifier, I decided to use a model that is fairly well-known and has its audio channels separated from each other to allow the use of an additional speaker.

For the crossover, I chose a fairly simple one with protection features, in principle, everything should work like a charm.

For connectivity, I decided not to have cables permanently attached to the enclosure but instead use modular connectors for power and AUX, and also use a switch to turn on the power supply.

These are pretty much the explanations behind my decisions regarding the components of this speaker, below is the BOM table in MD format:


| Item | Vendor | Quantity | Price (RON) | Price (USD) |
| --- | --- | ---: | ---: | ---: |
| [Dayton Audio TCP115-8 woofer (8 ohm)](https://avmall.ro/produs/difuzor-dayton-audio-tcp115-8/) | AVmall | 1 | 105.00 | 21.01 |
| [Dayton Audio ND25FA-4 tweeter (4 ohm)](https://avmall.ro/produs/tweeter-dayton-audio-nd25fa-4/) | AVmall | 1 | 92.00 | 18.41 |
| [XH-M543 TPA3116D2 amplifier](https://sigmanortec.ro/modul-amplificator-2-canale-xh-m543-tpa3116d2-120wx2-12-24v) | Sigma Nortec | 1 | 41.93 | 8.39 |
| [DC-022B panel jack (5.5 x 2.1 mm)](https://sigmanortec.ro/mufa-mama-panou-55x21mm-dc-022b) | Sigma Nortec | 1 | 1.48 | 0.30 |
| [PJ392 3.5 mm AUX jack](https://sigmanortec.ro/Mufa-audio-mama-cu-filet-PJ392-3-5mm-p161114108) | Sigma Nortec | 1 | 2.53 | 0.51 |
| [KCD11 power switch](https://sigmanortec.ro/Intrerupator-KCD11-250V-3A-2-pini-p166528374) | Sigma Nortec | 1 | 1.19 | 0.24 |
| [Professional LAB black PLA (1 kg spool)](https://www.depozitfilament.ro/cumpara/filament-profesional-lab-pla-negru-1-75-mm-1-kg-1192) | Depozit Filament | 1 | 49.99 | 10.00 |
| [Polyester batting (1 m; 200 g/m2; 160 cm wide)](https://trufi.ro/produs/vatelina-rola-latime-160-cm-200-gr-mp.html) | Trufi | 1 | 14.00 | 2.80 |
| [QR15 two-way crossover (8 ohm nominal)](https://www.noiz.ro/magazin/sisteme-de-sonorizare/boxe-audio/componente-boxe/filtre-boxe/filtru-boxe-cu-protectie-2-cai-qr15/) | Noiz | 1 | 35.00 | 7.00 |
| Shipping costs | All vendors | 1 | 107.00 | 21.41 |
| **TOTAL** | | | **450.12** | **90.07** |


This list does not include already owned items

**Total time spent: 10h**

# December 22, 2026: Finnished the Schematics

I tried to make the schematics in Fritzing but ran into the problem (uhg), not being able to find the components I needed, and I didn't want to make the schematics in paint and then manually draw the connections either (we are not in 2010) , so I turned to KiCad's schematic editor to create the schematics for this project, I made two symbols for the two PCBs (the amplifier and the crossover) to be able to draw the connections, and this is the final result, it looks a bit simplistic in KiCad, 

I also noticed a small problem: the chosen crossover is designed for an impedance of 8 Ohms, while our tweeter is 4 Ohms, and we might eventually need a 4.6 Ohm 20W resistor, but that remains to be seen after the sound tests.


![](https://fabricate.hackclub-assets.com/64a8c46b3dc4596ddb2fe01ca5cf2753634d9a8939c536c121af2ce11bd6433d/image-png/Schematics.png)

**Total time spent: 1h**

# December 26, 2026: Maked the enclosure

I designed the enclosure for my speaker, trying to keep it minimalistic while making sure it looks good on any desk

![](https://fabricate.hackclub-assets.com/4d7709d700cdccfab2c8763e67e113c8f84f6ebea30c51910d77a23f3641a8dd/image-png/Screenshot%202026-12-26%20011311.png)

For the rear panel of the enclosure, I made the following design decisions: I tried to securely mount the amplifier and crossover inside the enclosure to prevent unwanted vibrations and rattling noises. The bass reflex port is located in the upper-left corner, and I designed the remaining ports to make their installation as easy as possible.

I also added a potentiometer to the design so that the volume can be adjusted directly from the speaker; This does not require any major changes to the schematic, as the amplifier already has a volume potentiometer ; the idea is to relocate this control to the rear panel using an external potentiometer

![](https://fabricate.hackclub-assets.com/34c593464a50a38efb58e160a6aca814a8792b4ab93c0ade6b59a462fea3f8c0/image-jpeg/WhatsApp%20Image%202026-12-26%20at%203.30.45%20AM.jpeg)


The rear panel also features the Octoglow logo alongside the word “BASS” as a subtle branding element.

![](https://fabricate.hackclub-assets.com/f4fa6777bf2b2004f1a0b0095d9c32effe29c008fa25006a0d971ab7bbf26347/image-png/image.png)

for the main body of the enclosure, I decided to use a mounting design that requires 12 M3 screws to securely attach the rear panel; This is intended to prevent air pressure generated by the woofer from causing the rear panel to vibrate and produce unwanted rattling noises during audio playback;

![](https://fabricate.hackclub-assets.com/57ae9324100786d0f1a6b0b5b18f2af0a5ad0c28e8ff4120389f20f334a5fe8c/image-png/image.png)


for the assembly; I managed to find the original 3D models of most of the components used in the project. However, I couldn't find models for the amplifier and crossover, so I asked on Slack whether it would be acceptable to use simplified 3D models of their PCBs instead

![](https://fabricate.hackclub-assets.com/8c0c47bee5cefb978ab52356444271323ed8899c17d3fc68d32b8437c6b309fe/image-png/image.png)

I made a few minor changes to the BOM; I decided to add a resistor to the tweeter circuit to help balance the sound levels between the woofer and tweeter; I also added a set of M3 screws, since I don't currently have any available; and added a potentiometer 



After that, I placed all the components inside the enclosure, trying to make the assembly look as close as possible to the real product. The result is quite close to what the final speaker should look like, since I used accurate 3D models of the major components, including the woofer and tweeter, which I found on the Dayton Audio website.

The complete list of the remaining 3D models used in the assembly can be found below:
KCD11 Switch
https://www.3dcontentcentral.com/download-model.aspx?catalogid=171&id=208370
M3 Screws and Nut
https://grabcad.com/library/m3-screw-6
3.5mm Jack
https://grabcad.com/library/3-5mm-female-micro-jack-connector-audio-1
DC-022B Jack
https://grabcad.com/library/dc-022b-dc-jack-female-panel-mount-1
Potentiometer
https://www.printables.com/model/873282-potentiometer-model/files
Tweeter
https://www.daytonaudio.com/product/1196/nd25fa-4-1-soft-dome-neodymium-tweeter-4-ohm
Woofer
https://www.daytonaudio.com/product/1563/tcp115-8-4-treated-paper-cone-midbass-woofer-8-ohm


![](https://fabricate.hackclub-assets.com/00736c0c44acf0d884ae9aba1f8adf7f3cf798a395487aac3bc1003b4f3ef4f2/image-png/Screenshot%202026-12-26%20010301.png)

**Total time spent: 5h 30m**

# December 26, 2026: Created Readme

I created the project's README, including screenshots of the schematics and 3D renders, trying to make the project as easy as possible to understand and recreate

![](https://fabricate.hackclub-assets.com/2ff1f97c342cb48ce4b52ffbcb50897f614e4f887734d98373e4fcd6feefc7f2/image-png/image.png)

**Total time spent: 1h**
