# YouTuber Content Creator Landing Page

A sleek, responsive dark-mode portfolio landing page built for tech content creators, developers, and streamers. Features dynamic YouTube channel statistics using the YouTube Data API v3, animated counters, smooth scroll animations, and responsive card layouts.

---

## Features

* **Dark Theme UI**: Clean, dark aesthetic with YouTube-inspired red accent highlights.
* **YouTube API Integration**: Automatically fetches channel subscriber count, video count, and total view count.
* **Animated Stat Counters**: Smooth counting animations for channel statistics on initial page load.
* **Intersection Observer Animations**: Scroll-triggered fade-in animations for section cards and featured content.
* **Responsive Video Embed**: Fully responsive 16:9 aspect ratio container for featured YouTube videos.
* **Zero Dependencies**: Pure HTML, CSS, and vanilla JavaScript—no external frameworks required.

---

## What it looks like
![YT Preview](images/YTPreview.png)

---


## Quick Start

1. **Clone or Download** the project repository.
2. Ensure your avatar image is located at `images/Meter.png` (or update the `src` attribute on the avatar `<img>` in `index.html`).
3. Open `index.html` in any web browser to preview locally.

---

## Configuration & Customization

### 1. Connecting Your YouTube Channel API

To enable live statistics, edit the JavaScript block near the bottom of `index.html`:

```javascript
// Replace with your YouTube API Key (the channel ID is already set to Meter)
const YOUTUBE_CHANNEL_ID = 'UCnDrYk-r5VTTBpsZ66l3W4w';
const YOUTUBE_API_KEY = 'YOUR_API_KEY_HERE';

```

> **Note**: If the API key is left as default or if the API call fails, the page gracefully falls back to default fallback numbers (53.5k subs, 438 videos, 10.6M views).

### 2. Updating Profile Details & Links

* **Channel Name & Tagline**: Update the `<h1>` and `.tagline` text inside the `<header>` block.
* **Subscribe Button**: Change the `href` attribute in the primary CTA button:
```html
<a href="https://www.youtube.com/@ParkingMeterRS" class="btn" target="_blank" rel="noopener noreferrer">Subscribe on YouTube</a>
```

* **Featured Video**: The `<iframe>` currently embeds the latest upload, "From 0 to Soulreaper Axe on a Pure" (`q3Bs_XMLnCk`). To feature another video, change the video ID in the `src` URL:
```html
<iframe src="https://www.youtube.com/embed/q3Bs_XMLnCk" allowfullscreen title="From 0 to Soulreaper Axe on a Pure"></iframe>
```

* **Contact Email**: The Contact section shows `parkingmeterrs@gmail.com`.

* **Playlists & Social Links**: The three "Watch Series" cards link to the channel playlists (Hardcore Bronzeman to 1B GP, 1 Billion Gold With a Voidwake, and End Game Zerker Reborn). The footer links to YouTube (`@ParkingMeterRS`), Twitch (`parkingmeterrs`), Kick (`parkingmeterrs`), and X (`MeterRs`).

---

## Customization & Styling

All key branding colors and font settings are defined using CSS custom properties at the top of the `<style>` block in `index.html`:

```css
:root {
  --bg: #0f0f0f;           /* Background color */
  --card-bg: #1f1f1f;      /* Card background color */
  --text: #ffffff;         /* Primary text color */
  --text-muted: #aaaaaa;   /* Secondary text color */
  --accent: #ff0000;       /* Primary accent color (YouTube Red) */
  --accent-hover: #cc0000; /* Accent hover color */
  --border: #333333;       /* Border stroke color */
}

```

---

## License

This project is open source and available under the MIT License.
