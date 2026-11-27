### Hi there, I'm Arda! 👋

I'm a Computer Engineering student and a junior software developer. I build web applications with **PHP / Laravel** and **TypeScript**, mobile apps with **Flutter**, and open-source tools that other developers can use.

- 🚀 Building **[Clipglow](https://github.com/Arda-dd/clipglow)**, **[Praisewall](https://github.com/Arda-dd/praisewall)** and **[Stepcast](https://github.com/Arda-dd/stepcast)**, open-source alternatives to paid tools
- 🤝 Contributor to **[FreeScout](https://github.com/freescout-help-desk/freescout)**, the open-source help desk
- 🌱 Learning **advanced backend architecture** (microservices, Docker)
- 📫 **ardatnmzoglu@gmail.com** · [LinkedIn](https://www.linkedin.com/in/arda-tnmzoglu)

---

### 🚀 Open-source projects

**[Clipglow](https://github.com/Arda-dd/clipglow)**: screen recordings that look amazing, right in your browser

<a href="https://github.com/Arda-dd/clipglow"><img src="https://raw.githubusercontent.com/Arda-dd/clipglow/main/docs/demo.gif" alt="A screen recording that zooms in smoothly on each click, on a colorful background"></a>

Record your screen or drop in any video, and Clipglow zooms in on the action, adds a background, a window frame and your webcam, and exports an MP4 or GIF. Auto zoom works even on videos recorded elsewhere: it analyzes the picture with a temporal median filter that ignores the mouse pointer. Everything runs locally with WebCodecs. A free alternative to Screen Studio.

`TypeScript` `React` `WebCodecs` `Canvas` `Vite` `Vitest`

[▶ Open Clipglow](https://arda-dd.github.io/clipglow/) · [Repository](https://github.com/Arda-dd/clipglow)

**[Praisewall](https://github.com/Arda-dd/praisewall)**: a self-hosted wall of love for your testimonials

<a href="https://github.com/Arda-dd/praisewall"><img src="https://raw.githubusercontent.com/Arda-dd/praisewall/main/docs/styles.png" alt="Praisewall widget in six styles"></a>

Collect testimonials with a link, approve them in an inbox, and show them on any website with one line of code. Seven layouts (wall, grid, carousel, slider, popup, rating badge), six styles, a live widget designer, testimonials as social images, and five languages. A free alternative to Senja and Testimonial.to.

`Laravel 13` `PHP 8.4` `TypeScript` `Tailwind CSS` `Docker` `PHPUnit` `Vitest`

[▶ Live demo](https://arda-dd.github.io/praisewall/) · [Repository](https://github.com/Arda-dd/praisewall)

<table>
<tr>
<td width="50%" valign="top">

**[Stepcast](https://github.com/Arda-dd/stepcast)**: interactive product demos, without the subscription

<a href="https://github.com/Arda-dd/stepcast"><img src="https://raw.githubusercontent.com/Arda-dd/stepcast/main/docs/demo.gif" alt="Stepcast demo"></a>

Record clicks in any web app with a Chrome extension, edit them in the browser (hotspots, zoom, blur), and export a single HTML file people can click through. A free alternative to Arcade, Supademo and Storylane.

`TypeScript` `React` `Chrome Extension (MV3)` `Vite` `Puppeteer`

[▶ Live demo](https://arda-dd.github.io/stepcast/) · [Repository](https://github.com/Arda-dd/stepcast)

</td>
<td width="50%" valign="top">

**[prelaunch](https://github.com/Arda-dd/prelaunch)**: catch launch-day mistakes in one command

<a href="https://github.com/Arda-dd/prelaunch"><img src="prelaunch.png" alt="prelaunch HTML report"></a>

`npx prelaunch example.com` checks 39 rules before a site goes live: leftover `noindex`, exposed `.env` files, PHP errors shown to visitors, broken links, missing share images, security headers. Also a GitHub Action.

`TypeScript` `Node.js` `CLI` `GitHub Actions`

[npm](https://www.npmjs.com/package/prelaunch) · [Repository](https://github.com/Arda-dd/prelaunch)

</td>
</tr>
</table>

### 🤝 Open-source contributions

- **[FreeScout](https://github.com/freescout-help-desk/freescout)** (PHP / Laravel help desk)
  - Merged: [#5763](https://github.com/freescout-help-desk/freescout/pull/5763). Email headers are now parsed correctly on servers without the PHP IMAP extension, which PHP 8.4 no longer bundles.
  - Adopted upstream: [#5766](https://github.com/freescout-help-desk/freescout/pull/5766). The test suite now runs on PHP 8.4 and 8.5. Getting it there also made a security regression test run for the first time; it had never run in CI before (committed as [86d4ad5](https://github.com/freescout-help-desk/freescout/commit/86d4ad5)).
  - Reported with fixes: [#5764](https://github.com/freescout-help-desk/freescout/pull/5764) (debug output leaking into responses) and [#5762](https://github.com/freescout-help-desk/freescout/pull/5762) (`composer install` failing on Windows). Both are fixed in FreeScout.
- **[LibreNMS](https://github.com/librenms/librenms)** (PHP / Laravel network monitoring)
  - Merged: [#21344](https://github.com/librenms/librenms/pull/21344). Cisco QFP polling no longer floods the eventlog with counter changes on every poll; on the reporter's install they made up 51% of all entries.

---

### 🛠 Tech stack

<div align="left">
  <img src="https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white" />
  <img src="https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" />
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" />
</div>

### 📂 More projects

- **[ascii-art-generator](https://github.com/Arda-dd/ascii-art-generator)**: a Python CLI that renders images as 24-bit TrueColor ASCII art
