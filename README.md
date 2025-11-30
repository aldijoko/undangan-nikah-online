# Wedding Invitation Website

A beautiful, modern wedding invitation website built with SvelteKit, inspired by elegant wedding invitation designs.

## Features

- 🎨 Beautiful, elegant design with custom fonts
- 📱 Fully responsive layout
- ⏰ Countdown timer to wedding date
- 📝 RSVP form
- 💝 Wedding gift information
- 📺 Live streaming integration
- 📸 Photo gallery
- 💌 Best wishes/guestbook
- 📱 QR code check-in
- 🎯 Two-column layout to optimize space

## Getting Started

### Prerequisites

- Node.js (v18 or higher)
- npm or yarn

### Installation

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm run dev
```

3. Open your browser and navigate to `http://localhost:5173`

### Building for Production

```bash
npm run build
```

### Preview Production Build

```bash
npm run preview
```

## Project Structure

```
src/
├── lib/
│   └── components/
│       ├── Hero.svelte          # Hero section with couple names
│       ├── SaveTheDate.svelte   # Countdown timer
│       ├── WeddingEvent.svelte  # Ceremony & reception details
│       ├── RSVP.svelte          # RSVP form
│       ├── WeddingGift.svelte   # Gift information
│       ├── LiveStreaming.svelte # Live streaming link
│       ├── OurMoments.svelte    # Photo gallery
│       ├── LoveStory.svelte     # Couple's love story
│       ├── QRCheckIn.svelte     # QR code for check-in
│       ├── BestWishes.svelte    # Guestbook
│       └── Footer.svelte        # Footer section
├── routes/
│   ├── +layout.svelte           # Main layout
│   └── +page.svelte             # Home page
└── app.css                      # Global styles
```

## Customization

### Update Wedding Details

Edit the following files to customize the wedding information:

- **Hero.svelte**: Update couple names and invitation card
- **SaveTheDate.svelte**: Update wedding date in the countdown timer
- **WeddingEvent.svelte**: Update ceremony and reception details
- **LoveStory.svelte**: Update the couple's love story

### Update Colors

Edit `src/app.css` to customize the color scheme:

```css
:root {
  --primary-color: #d4af8c;
  --secondary-color: #8b7355;
  --accent-color: #f5e6d3;
  /* ... */
}
```

### Add Images

Replace the placeholder images in `OurMoments.svelte` with your actual photos.

## Technologies Used

- [SvelteKit](https://kit.svelte.dev/) - Framework
- [Vite](https://vitejs.dev/) - Build tool
- Google Fonts (Playfair Display, Cormorant Garamond, Great Vibes)

## License

This project is created for personal use.

