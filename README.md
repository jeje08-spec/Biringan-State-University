
# 🏛️ Biringan State University (BSU) — Official Website
**The Premier Institution for Applied Folklore and Mythical Engineering**

![BSU Banner](https://via.placeholder.com/1200x300/2a0a4a/ffd700?text=Biringan+State+University+%7C+Est.+1143)

## 📖 Project Overview
This repository contains the source code for the official website of **Biringan State University**. 

BSU is a fictional, immersive web experience designed to blend the mundane realities of a modern Philippine university with the rich, terrifying, and humorous world of Philippine Mythology. The website serves as both a functional school portal and an interactive piece of world-building. 

**The Premise:** The website is run by the university's administration, which is entirely composed of *mortals, Diwatas, and Engkantos* trying to maintain a functional academic institution despite the constant threat of *Aswangs*, *Tiyanaks*, and the occasional dimensional rift.

## ✨ Key Features
*   **20+ Mythical Degree Programs:** From *BS Bakunawa Seismology* to *BS Agimat Engineering*, every course is deeply rooted in regional Philippine folklore but treated with deadpan academic seriousness.
*   **Deep Lore Timeline:** Features a comprehensive history dating back to 1143 (Pre-Colonial Era), detailing the university's golden age, its destruction during the colonial era, and its modern revival under the benefactor, Juan Pedro Penduko.
*   **"Scary News" Tabloid:** A dynamic news feed that treats cryptid sightings, spirit treaties, and missing students as standard campus announcements.
*   **Pixel Art Aesthetic:** A unique retro, 16-bit/32-bit pixel art design that mirrors classic RPGs (like *Stardew Valley* or *Octopath Traveler*), enhancing the mystical vibe.
*   **Interactive Lore:** Image descriptions and animation cues (e.g., glowing amulets, floating Diwatas) are embedded to guide front-end developers.

## 🎨 Design & Aesthetic Guidelines
*   **Color Palette:** Deep purples (mysticism, the night sky, the spirit realm), Gold/Yellow (royalty, *Agimat* magic, the Sarimanok), and Forest Greens (nature, *Diwatas*).
*   **Typography:** A mix of elegant serif fonts (for the historical, official academic feel) and rugged, pixelated fonts (for headers and the "Scary News" section).
*   **Imagery:** All illustrations must be in **Pixel Art**. No photorealistic images.
    *   *Pedro Penduko* must be depicted with his iconic curly hair, *salakot*, and glowing *anting-anting*.
    *   *Campus* must look like a mix of Spanish-colonial ruins and glowing pre-colonial architecture.

## 📚 Content & Tone Guide (For Writers)
When adding new text, maintain the following tone:
1.  **Deadpan Academic:** Treat supernatural phenomena as standard administrative issues. (e.g., "Please do not pay in enchanted gold coins; they vanish by midnight.")
2.  **Dark Humor:** Acknowledge the danger of the folklore. (e.g., "We have lost three freshmen to the Tiyanak this semester.")
3.  **Deep-Cut Mythology:** Use specific regional creatures, not just the generic "Aswang." Mention *Nunos*, *Sigbins*, *Berberokas*, and *Bakunawas*.

## 🛠️ Tech Stack (Recommended for Devs)
*   **Frontend:** React.js / Next.js (for component-based UI and fast routing).
*   **Styling:** Tailwind CSS (for rapid, responsive styling).
*   **Animations:** Framer Motion (for the pixel-art animations, floating fireballs, and glowing amulets).
*   **CMS:** Sanity.io or Contentful (to manage the "News" tab, allowing editors to post new "Scary News" cards easily).

## 📂 Project Structure (Proposed)
```text
/biringan-state-university
│
├── /public
│   ├── /assets
│   │   ├── /pixel-art      # Campus images, Pedro Penduko, creatures
│   │   └── /icons          # UI icons (Pixel-styled)
│   └── /fonts              # Custom pixel and serif fonts
│
├── /src
│   ├── /components
│   │   ├── Navbar.jsx      # Includes the "Apply" button
│   │   ├── NewsCard.jsx    # The recurring card component
│   │   ├── CourseCard.jsx  # The 20 program cards
│   │   └── Timeline.jsx    # The 1143 to Present history
│   │
│   ├── /pages
│   │   ├── index.jsx       # Home (Quick links, Stats, School info)
│   │   ├── about.jsx       # History, Pedro Penduko, Timeline
│   │   ├── academics.jsx   # The 20 courses
│   │   ├── admissions.jsx  # Application steps, FAQs
│   │   ├── news.jsx        # The 3-page news section
│   │   └── contact.jsx     # Map, Address, Haunting Reports
│   │
│   └── /data
│       └── courses.json    # All 20 courses and their descriptions
│       └── news.json       # All 18 news articles
│
└── README.md
```

## 🚀 Getting Started
1.  Clone the repository: `git clone https://github.com/biringan-state-university/website.git`
2.  Install dependencies: `npm install`
3.  Run the development server: `npm run dev`
4.  Open `http://localhost:3000` in your browser.

## ⚠️ Important Disclaimers (Lore-Based)
*   The university is not responsible for any students who are lured into the forest by a *Tikbalang*.
*   Tuition fees are non-refundable, even if you are magically transported to the Biringan dimension for the entire semester.
*   If your Wi-Fi router starts speaking in tongues, please contact the *Engkanto* IT Department immediately.

---
*Built with 🖤 and a sprinkle of Agimat by the BSU Web Development Team. Tabi-tabi po.*
