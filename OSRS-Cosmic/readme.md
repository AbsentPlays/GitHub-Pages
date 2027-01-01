# 🌌 Cosmic Order — OSRS Clan Landing Page

A lightweight, single-page landing website built for **Cosmic Order**, an Old School RuneScape (OSRS) Social and PvM clan. Features a cosmic nebula background, interactive raid tabs, a leadership roster display, and an applicant modal form.

---

## ✨ Features

* **Embedded SVG Favicon:** Built-in Cosmic Rune SVG favicon requiring no extra asset requests.
* **Interactive PvM Showcase:** Tabbed interface detailing recommendations and requirements for CoX, ToA, ToB, and mentorship.
* **Application Modal:** Popup form collecting applicant RSN, Discord username, and account type.
* **Pure HTML/CSS/JS:** Built without dependencies or frameworks for fast loading speed and straightforward hosting on GitHub Pages.
* **Responsive Layout:** Adaptive styling with breakpoint handling for desktop and mobile devices.

---
## 📸 What it looks like
![CO Preview](images/C0Preview.png)

---


## 🚀 Quick Start & Customization

### 1. Clone the Repository

### 2. Update Placeholders in `index.html`

Open `index.html` in your editor and update the following placeholders:

* **Discord Invite Link:** The page uses `https://discord.gg/SD5AsvPrZW`. Update the three links, the footer link, and the `window.open` call in `handleFormSubmit` if you change the invite.
* **Header Banner:** Ensure your banner image is stored at `images/cosmic-banner.png` (or update line 223 to match your image path).
* **Leadership Names:** Under `#ranks`, the owner card shows `Absent`. The other three cards show `Moderators`, `Coordinators`, and `Community Leads` as names, which look like role labels. Replace them with the real staff RSNs.

### 3. Deploy to GitHub Pages

1. Push your repository to GitHub.
2. In your repository, navigate to **Settings** > **Pages**.
3. Under **Build and deployment** > **Branch**, select `main` (or `master`) and folder `/ (root)`.
4. Save your configuration. Your site will be published at `https://<your-username>.github.io/<repo-name>/`.

---

## 📜 License & Disclaimer

* Distributed under the **MIT License**.
* **Disclaimer:** Old School RuneScape is a registered trademark of Jagex Ltd. Cosmic Order is an independent community clan and is not affiliated with or endorsed by Jagex Ltd.
