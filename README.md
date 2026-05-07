# ToolsRadar 🔍

> Find the best AI tools — free and paid, all in one place.

## Quick Start

```bash
# Install dependencies
npm install

# Run locally
npm run dev
# Open http://localhost:3000
```

## Deploy to Vercel (Free)

1. Push this folder to GitHub
2. Go to vercel.com → New Project → Import your repo
3. Click Deploy — done! 🚀

## Project Structure

```
toolsradar/
├── pages/
│   ├── index.js       ← Homepage (search + tools grid)
│   ├── submit.js      ← Submit a new tool
│   └── _app.js        ← App wrapper
├── components/
│   ├── Navbar.js      ← Top navigation
│   ├── HeroSection.js ← Search hero
│   ├── ToolsGrid.js   ← Tool cards
│   └── Footer.js      ← Footer
├── styles/
│   └── globals.css    ← Global styles
└── package.json
```

## Adding Tools

Open `pages/index.js` and add to the `TOOLS` array:

```js
{
  id: 13,
  name: 'Your Tool',
  desc: 'Short description here.',
  category: 'Writing', // Writing, Image, Video, Code, Audio, Search
  free: true,
  trending: false,
  rating: 4.5,
  icon: '🤖',
  link: 'https://yourtool.com'
}
```

## Monetization Ideas

- Sell "Featured" listings to tool developers ($50-200/month)
- Add Google AdSense
- Affiliate links on tool pages
- Newsletter sponsorships

## Tech Stack

- **Framework**: Next.js 14
- **Hosting**: Vercel (free)
- **Styling**: CSS-in-JS (styled-jsx, built into Next.js)
- **Database** (future): Supabase (free tier)
