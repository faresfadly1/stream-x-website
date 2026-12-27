# StreamX - Intelligent Media Streaming Platform

🎬 A Netflix-inspired streaming web application. The pages are built with plain HTML, CSS and JavaScript, and a small Node.js server runs the Watch Together rooms. StreamX offers an immersive entertainment experience with modern design, interactive features, and smart content discovery.

*StreamX is a student demo. It is not connected to Netflix or any other streaming service, and nothing on it is sold.*

## ✨ Features

🎥 **Modern Streaming Interface:** Dark theme UI with responsive design

📱 **Interactive Content Browsing:** Movie/TV show carousels with hover effects

🤖 **AI Recommender Page:** Five questions, then suggestions from a built-in list for the chosen genre (fixed rules, no AI model)

👥 **Watch Together:** Social viewing with synchronized playback, chat, screen sharing and voice

⚖️ **Legal movie search:** public-domain full films play directly in a synchronized room; a larger title catalogue can point viewers to official streaming, rental, and purchase options.

🔍 **Detailed Movie Information:** Modals with cast, crew, trailers, and stats

👤 **User Authentication Flow:** Sign-in/sign-up simulation

✨ **Visual Effects:** Animated particle background, smooth transitions

## 🛠️ Tech Stack

- **Frontend:** HTML5, CSS3, JavaScript (ES6+)
- **Styling:** Custom CSS with animations, Flexbox/Grid
- **Icons:** Font Awesome 6.4.0
- **Watch Together server:** Node.js, Express, Socket.IO
- **Hosting:** GitHub Pages (pages), Render free plan (server)
- **Version Control:** Git/GitHub

## 🚀 Live Demo

🌐 **Live Website:** https://faresfadly1.github.io/stream-x-website/

The Watch Together server sleeps when nobody uses it. The first room can take up to a minute to open.

## 💻 Local Setup

You need Node.js 18 or newer.

```bash
npm install
npm start
```

Then open http://localhost:3000. The server also serves the pages. All settings are optional and stay on the server ([.env.example](.env.example) lists them; set them in your shell or in the hosting dashboard):

| Variable | Meaning |
|---|---|
| `PORT` | Port of the server, `3000` by default |
| `TMDB_READ_ACCESS_TOKEN` | Richer posters and metadata |
| `YOUTUBE_DATA_API_KEY` | YouTube search |
| `VIMEO_ACCESS_TOKEN` | Vimeo search |

See [DEPLOYMENT.md](DEPLOYMENT.md) for the server on Render and [WATCH-TOGETHER-README.md](WATCH-TOGETHER-README.md) for the rooms.

## ⚖️ Legal movie catalogue setup

The built-in Watch Together search includes verified public-domain full films, which can be played and synchronized for every member of a room. A free open catalogue search (Wikidata) is enabled by default for broad title discovery and links each commercial result to legal provider search options. No account, token, payment, or card is required.

Copyrighted titles open their legal provider options; StreamX does not proxy, embed, or redistribute them. Each viewer needs their own subscription, rental, or purchase where required. `TMDB_READ_ACCESS_TOKEN` remains an optional server-only upgrade for richer posters and metadata where its terms fit the project.

## 📁 Project Structure

```
stream-x-website/
├── index.html           # Landing/Authentication page
├── welcome.html         # Welcome page
├── signin.html          # User sign-in page
├── signup.html          # User registration page
├── movies.html          # Main movies browsing interface
├── movie-details.html   # Movie details
├── tvshows.html         # TV shows catalog
├── ai-recommender.html  # Recommendations
├── watchtogether.html   # Social viewing start page
├── room.html            # Watch Together room
├── legal-player.html    # Player for public-domain films
├── style.css, script.js # Shared styles and scripts
├── movies-data.js       # Built-in catalogue
├── room-*.js            # Room sync, audio and voice
├── server.js            # Watch Together server
├── tests/               # Automated tests
├── render.yaml          # Render settings
└── README.md            # This file
```

## 🎯 Key Pages

- **Landing Page** - Welcome screen with trial offer (demo text, there is no subscription)
- **Movies Page** - Browse latest releases and top-rated films
- **TV Shows Page** - Television series catalog
- **Watch Together** - Social viewing experience
- **AI Recommender** - Suggestions by genre
- **Authentication** - Sign-in/sign-up flows (simulated)

## 🎨 Design Highlights

- **Dark Theme Interface:** Reduces eye strain for extended viewing
- **Responsive Layout:** Adapts to mobile, tablet, and desktop screens
- **Interactive Elements:** Hover effects, smooth transitions, animations
- **Visual Hierarchy:** Clear typography and intuitive navigation
- **Color Scheme:** Dark backgrounds with cyan accents (#00a8cc)

## 🧪 Testing

```bash
node --test tests/*.test.cjs
```

On 27 December 2026 all 29 tests passed. They run without real accounts or API keys.

## ⚠️ Limitations and Asset Rights

- Sign-in, sign-up and the free trial are simulations. **Don't enter a real password or payment details.**
- Rooms are kept in the server's memory and end when it restarts.
- Posters and stills come from Amazon, TMDB, JustWatch and Unsplash addresses, and three title images (*Stranger Things*, *It: Welcome to Derry*) are stored in this repository. They belong to their owners and no permission is documented here. Replace them before any use beyond a student demo.
- No license has been chosen for this repository. The `ISC` entry in `package.json` is the npm default, not a decision.
