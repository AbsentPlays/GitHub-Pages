# 🎮 nishftw Streamer & Content Creator GitHub Pages Hub

Landing page for **nishftw**, an Old School RuneScape PKing streamer, built for deployment via **GitHub Pages**.

This landing page is a central showcase for live streams, social handles, stream info, PK videos, and an interactive Web Audio soundboard.

---

## ✨ Features & Highlights

- **Live Stream Banner Indicator**: Highlight active stream status right at the top of the page.
- **Interactive Audio Engine**: Web Audio API soundboard generating retro sound effects (*GG Fanfare*, *Rare Loot*, *Level Up*) without external audio files.
- **Social Media Hub**: Quick links to Twitch, YouTube, Kick, and Discord.
- **Stream Schedule Section**: Clean display for stream days and times.
- **Featured Video Showcase**: Grid displaying video thumbnails, titles, and view counts.
- **Separated Clean Stylesheet**: All styles reside inside `css/style.css` for simple maintenance.

---

## What it looks like
![Streamer Preview](images/streamerpreview.png)

---

## 🚀 Deployment Instructions (GitHub Pages)
1. Fork or Clone this repository to your GitHub account.
2. Update the profile details, links, and text inside index.html.
3. Add your profile picture as images/nishftw.png.
4. Go to your repository settings on GitHub:
* Navigate to Settings > Pages.
* Under Build and deployment, set Source to Deploy from a branch.
* Select the main branch and / (root) directory, then click Save.
5. Your site will be live at: https://<your-username>.github.io/<repository-name>/

---

## 🛠️ Customization Guide

1. Profile Information
Edit the <header> block in index.html to change the streamer name, bio, and category tags:

```
<h1 class="streamer-name">nishftw</h1> <p class="streamer-tagline">Old School RuneScape • Deep Wilderness PKing • Daily Streams</p>
```

2. Social Media Links
Update the href values inside .socials-grid. The page currently uses:
```html
<a href="https://www.twitch.tv/nishftw" target="_blank" rel="noopener noreferrer" class="social-card twitch">
<a href="https://www.youtube.com/@nishftw" target="_blank" rel="noopener noreferrer" class="social-card youtube">
<a href="https://kick.com/nishftw" target="_blank" rel="noopener noreferrer" class="social-card kick">
<a href="https://discord.gg/MDTgNE3aU9" target="_blank" rel="noopener noreferrer" class="social-card discord">
```

3. Stream Schedule
Update stream times and days inside the .schedule-item elements in index.html.

---

## 📜 License
This project is open-source under the MIT License. Feel free to modify and adapt it for your own stream landing page!
