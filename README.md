<p align="center"><img src="medya/simge.svg" width="88" alt=""></p>
<h1 align="center">FELEK</h1>
<p align="center">A film you scroll through, from orbit down to the road.<br>Design, sound and development: <a href="https://www.linkedin.com/in/bedirhanelcik/">Bedirhan Elçik</a></p>
<p align="center"><a href="README.tr.md">For Turkish</a></p>

[![Moments from the film: satellite, clouds, New York, chip, car](medya/kapak.webp)](https://github.com/Bedirhanelcik/FELEK/raw/main/medya/film.mp4)

<p align="center"><b><a href="https://github.com/Bedirhanelcik/FELEK/raw/main/medya/film.mp4">Download the whole film with sound</a></b> (83 seconds, 9 MB) · <a href="https://github.com/Bedirhanelcik/FELEK/raw/main/medya/felek.mp4">high quality</a> (33 MB)</p>

As a piece of design, this is the best work I have made so far.

FELEK follows an artificial intelligence from a satellite, through the clouds, New York, a server room and the inside of a chip, to a car on the road. There are no cuts and no page changes. You scroll, the camera falls from 408 kilometers up to 18 meters below ground, and then it puts you behind the wheel.

The Earth in the opening is a short video loop. Every scene after it is drawn live in the browser.

## The journey

| | |
|---|---|
| ![Satellite above the clouds](medya/03-bulutlar.webp) | ![Golden chip case falling toward snowy mountains](medya/04-dugum.webp) |
| **243 km.** Clouds that catch the sun, cast shadows and let you fall through them | **2.7 km.** The case that gathers every stream drops into a sea of clouds |
| ![Lit server rack](medya/06-sunucu.webp) | ![Chip separating into layers](medya/07-cip.webp) |
| **18 meters below ground.** The server room and a single rack | **Inside the chip.** It opens layer by layer |
| ![Cards of the intelligence layer](medya/08-kartlar.webp) | ![Car on a bridge with the New York skyline](medya/09-kopru.webp) |
| **The intelligence layer.** Each card has its own 3D object and its own melody | **The road.** The same intelligence is now at the wheel |

## New York is real

![Manhattan from above at sunset](medya/05-new-york.webp)

I did not invent the city. I took New York's official 3D building model, laid 2024 aerial photographs over the ground and roofs, and chose facades by each building's age and height. The result is a city of 22,740 buildings with 5,200 cars moving through its streets. Then I made it small enough to run in a browser: all the buildings together are 6 MB.

The New Jersey shoreline across the river is real too; the buildings on that side are stand-ins.

## Sound, built like a film

I composed the music for this project. It is not one track playing: ten layers run together, and scrolling changes the balance between them. It is calm in space, the rhythm enters with your first scroll, it peaks on the way down to the city and pulls back in the server room. The music never stops between scenes, so you feel the transitions instead of hearing them.

The typing of the text, the click of the button, the weight behind each transition: I generated all of it from scratch in code and tuned it to the music. As the cards of the intelligence layer open one by one, their small notes complete a single melody.

Use headphones.

## Models and light

I modeled the satellite, the rack and the servers in Blender with Python scripts, so I can change one measurement and rebuild the model. The chip and its circuits are drawn directly in code. The clouds, the fog, the reflections on the wet road and the film's light run on GLSL shaders I wrote on top of three.js. GSAP and Lenis carry the smoothness of the motion, and an SGP4 calculation gives the satellite line its real position.

![Car in a white studio in front of a giant screen](medya/10-studyo.webp)

The car scene is the turning point of the film for me. While you are driving across the bridge the camera pulls back, the road ends, and the whole city turns out to be a studio backdrop. The base car model is by Hari Prasath R; I reworked its paint, glass, wheels and interior, dressed it as FELEK and built the scene around it.

## The product that came out of the film

![FELEK Drive: road state and one line of advice](medya/drive.webp)

The film ends by saying "Felek never existed." I made a small part of it work anyway. **FELEK Drive** looks at the weather and the ground where you are and tells you one thing: what the road is like and how many seconds to leave to the car ahead. It can read it aloud. The satellite pass and the New York road state inside the film come from live data as well.

It is an estimate from weather models, not from a sensor on the road.

## On every screen

![Four scenes on a phone](medya/telefon.webp)

Laid out separately for phones (upright and sideways), tablets, laptops and ultrawide monitors. On a 200 Hz display I measured an average of 5 milliseconds per frame on the way from the clouds to the city. It runs in English and Turkish, can be started from the keyboard, and calms down when your device asks for reduced motion.

## Where is the code?

This repository is a showcase: the film, the images and the story behind them. The source is in a private repository. If you are curious how it works, or want to see it for hiring, write to me and we can look at it together.

## Contact

If you want an experience like this for your brand:

- **Email:** [bedrhanelck@outlook.com](mailto:bedrhanelck@outlook.com)
- **LinkedIn:** [linkedin.com/in/bedirhanelcik](https://www.linkedin.com/in/bedirhanelcik/)

## License

© 2026 Bedirhan Elçik. All rights reserved. The design, video, music and images here may not be used, copied or distributed without my written permission. Details: [LICENSE](LICENSE).

The car model, New York data, NASA imagery, some acoustic instrument recordings, typefaces and libraries belong to their owners and are used under their own licenses. Full list: [CREDITS.md](CREDITS.md).
