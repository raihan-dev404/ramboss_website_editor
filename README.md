<div align="center">

# ⚡ RamBoss Edit Hub

**Free editing tools that run in your browser. No sign-up, no watermark, no app to install.**

[**🌐 Open the live site**](https://raihan-dev404.github.io/ramboss_website_editor/) · [▶ My YouTube channel](https://www.youtube.com/@ramboss-aep) · [👤 Follow me on GitHub](https://github.com/raihan-dev404)

</div>

---

## Why I built this

I make edits for my YouTube channel, **RamBoss**, and I kept running into the same problems: heavy editing apps that lag on my PC, tools that hide basic features behind a paywall, and no easy way to find where a clip in an edit came from.

So I built my own toolkit. It is designed to stay smooth on older laptops and on phones, and to look good while doing it. I am still a student, and I build and improve it in my free time.

---

## What is inside

| Tool | What it does |
|---|---|
| 🎞️ **Mini Editor** | A CapCut-style editor with a multi-track timeline. It has text with glow, outline and shadow, keyframes with easing curves, stackable effects, transitions, animations, filters, shape masks, speed and volume control, and export in 480p, 720p or 1080p. On a computer it uses the desktop layout. On a phone it switches to a mobile layout. |
| 🔎 **Clip Finder** | I upload an edit and it splits it into separate shots. It then shows where each shot may have come from, using search buttons for Google Lens, TinEye and Yandex. For anime, it also shows the anime name, the episode and the time of the scene. |
| 🎨 **Color Match** | It copies the colors of one photo onto another, with a strength slider. |
| 🔍 **Upscaler** | It makes a photo 2×, 3× or 4× bigger and sharper, and saves it as JPG or PNG. |
| ✂️ **Background Remover** | It removes the background from a photo using AI and gives me a clean transparent PNG. |

---

## My privacy promise

- **Almost everything runs on your own device.** The Mini Editor, Color Match, Upscaler and Background Remover never upload your files anywhere.
- **Clip Finder is the only tool that uses a server.** That server is a small computer I run at home. It deletes your video right after processing. For anime matching, one picture per shot is sent to [trace.moe](https://trace.moe).
- **Mini Editor auto-save** stays inside your own browser. I cannot see your projects, and they do not sync between devices.
- I do not use ads or trackers, and I do not collect any accounts or data.

---

## Install it like an app

This site is a Progressive Web App (PWA), so it can live on your home screen.

- **Chrome on Android or desktop:** tap the **Install app** button in the header.
- **iPhone or iPad (Safari):** tap Share, then **Add to Home Screen**.

After the first visit, the main page also opens without internet. The Background Remover downloads its AI model the first time you use it, and Clip Finder always needs my server.

---

## Good to know

- Chrome or Edge on a computer gives the best experience. Recent Chrome on Android works well too.
- Mini Editor export records your video in real time, so a 10 second video takes about 10 seconds. Keep the tab open while it exports.
- Some special fonts and the AI model for the Background Remover need an internet connection.
- Clip Finder does not download videos from other websites. It helps me **find** where a clip came from, so I can then get the footage in a legal way.
- This project is still growing, so you may find small bugs. If you do, please tell me by opening an issue.

---

## Built with

Plain HTML, CSS and JavaScript, with no framework. The editor draws everything on an HTML canvas and exports with the browser's own MediaRecorder. The Clip Finder server uses FastAPI, PySceneDetect, ffmpeg and OpenCV, in Docker on my Umbrel home server, shared through Tailscale Funnel.

## Credits and licenses

- Background removal uses [@imgly/background-removal](https://github.com/imgly/background-removal-js), which is licensed under **AGPL-3.0**. That is why this project's source code is public here.
- Anime scene lookup is powered by [trace.moe](https://trace.moe).
- Fonts come from Google Fonts: Orbitron, Inter, Bebas Neue, Anton, Bangers, Pacifico, Permanent Marker and Creepster.
- The design, logo and code are my own work. I did not copy any code, logo or asset from CapCut or other editing apps.

---

## Support me

If you like it and use it in your daily life, please:

- ⭐ **Star** this repository
- 👤 **[Follow me on GitHub](https://github.com/raihan-dev404)**
- ▶ **[Subscribe to RamBoss on YouTube](https://www.youtube.com/@ramboss-aep)**

It costs nothing and it truly helps a student builder keep going. Thank you! 💙

<div align="center">

Made with ❤️ by **[raihan_dev404](https://github.com/raihan-dev404)**

</div>
