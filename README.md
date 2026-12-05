

# 🏛️ Biringan State University (BSU) — Official Website
**The Premier Institution for Applied Folklore and Mythical Engineering**

![BSU Banner](https://via.placeholder.com/1200x300/2a0a4a/ffd700?text=Biringan+State+University+%7C+Est.+1143)

## 📖 Project Overview
This is the official static website for **Biringan State University**. 

BSU is a fictional, immersive web experience designed to blend the mundane realities of a modern Philippine university with the rich, terrifying, and humorous world of Philippine Mythology. Built entirely with **pure HTML5 and CSS3**, the site serves as both a functional school portal and an interactive piece of world-building.

**The Premise:** The website is run by the university's administration, which is entirely composed of *mortals, Diwatas, and Engkantos* trying to maintain a functional academic institution despite the constant threat of *Aswangs*, *Tiyanaks*, and the occasional dimensional rift.

## ✨ Key Features
*   **20+ Mythical Degree Programs:** From *BS Bakunawa Seismology* to *BS Agimat Engineering*, every course is deeply rooted in regional Philippine folklore but treated with deadpan academic seriousness.
*   **Deep Lore Timeline:** Features a comprehensive history dating back to 1143 (Pre-Colonial Era), detailing the university's golden age, its destruction during the colonial era, and its modern revival under the benefactor, Juan Pedro Penduko.
*   **"Scary News" Tabloid:** A dynamic news feed (using CSS Grid) that treats cryptid sightings, spirit treaties, and missing students as standard campus announcements.
*   **Pixel Art Aesthetic:** A unique retro, 16-bit/32-bit pixel art design that mirrors classic RPGs. All animations (glowing fireflies, hovering Diwatas, floating fireballs) are achieved via **CSS Keyframes**.
*   **No Build Tools:** 100% static. Just open the `index.html` file in your browser.

## 🎨 Design & Aesthetic Guidelines
*   **Color Palette:** Deep purples (mysticism, the spirit realm), Gold/Yellow (royalty, *Agimat* magic, the Sarimanok), and Forest Greens (nature, *Diwatas*).
*   **Typography:** A mix of elegant serif fonts (for the historical, official academic feel) and rugged, pixelated fonts (for headers and the "Scary News" section).
*   **Imagery:** All illustrations must be in **Pixel Art**.
    *   *Pedro Penduko* must be depicted with his iconic curly hair, *salakot*, and glowing *anting-anting*.
    *   *Campus* must look like a mix of Spanish-colonial ruins and glowing pre-colonial architecture.
*   **CSS Animations (The "Magic"):** 
    *   The *Santelmo* fireballs must use `@keyframes` to float and flicker.
    *   The *Diwata* portraits should have a soft, pulsing `box-shadow` (using CSS) to simulate a magical aura.
    *   Hovering over the course cards should trigger a slight `transform: translateY(-5px)` to make them feel tactile.

## 📚 Content & Tone Guide (For Writers)
When adding new text, maintain the following tone:
1.  **Deadpan Academic:** Treat supernatural phenomena as standard administrative issues. (e.g., "Please do not pay in enchanted gold coins; they vanish by midnight.")
2.  **Dark Humor:** Acknowledge the danger of the folklore. (e.g., "We have lost three freshmen to the Tiyanak this semester.")
3.  **Deep-Cut Mythology:** Use specific regional creatures, not just the generic "Aswang." Mention *Nunos*, *Sigbins*, *Berberokas*, and *Bakunawas*.

## 📂 Project Structure (Static HTML/CSS)
```text
/biringan-state-university
│
├── index.html            # Homepage (Hero, Stats, School Info, Quick Links)
├── about.html            # The History (1143-Present) & Pedro Penduko lore
├── academics.html        # The 20 Mythical Courses
├── admissions.html       # Application steps, Tuition (Gold coins), FAQs
├── student-life.html     # Clubs (Robotics, Manananggal Flying Club)
├── news.html             # The 3-page "Scary News" grid
├── contact.html          # Map, Address, Haunting Report Form
│
├── /css
│   ├── style.css         # Global styles, variables, typography
│   ├── layout.css        # CSS Grid/Flexbox structures
│   └── animations.css    # CSS Keyframes (glowing, floating, flickering)
│
├── /assets
│   ├── /images           # Pixel art backgrounds, Pedro Penduko, creatures
│   └── /fonts            # Custom pixel and serif web fonts (.woff2)
│
└── README.md
```

## 🚀 How to Run / Deploy
1.  **Locally:** Just double-click `index.html`. No local server needed!
2.  **Hosting:** Drag and drop the entire folder into **GitHub Pages**, **Netlify**, or **Vercel**. It will deploy instantly.
3.  **Responsiveness:** Ensure you use `@media` queries in `layout.css` so the pixel art and course grids stack neatly on mobile phones (for students checking their grades while hiding from a *Manananggal*).

## ⚠️ Important Disclaimers (Lore-Based)
*   The university is not responsible for any students who are lured into the forest by a *Tikbalang*.
*   Tuition fees are non-refundable, even if you are magically transported to the Biringan dimension for the entire semester.
*   If your Wi-Fi router starts speaking in tongues, please contact the *Engkanto* IT Department immediately.

---
*Built with 🖤, pure HTML/CSS, and a sprinkle of Agimat. Tabi-tabi po.*
