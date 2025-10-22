# HSK1 Chinese Vocabulary Learner

## Overview
A browser-based flashcard application for learning HSK1 Chinese vocabulary. Built with vanilla HTML, CSS, and JavaScript with no dependencies. Uses localStorage for progress persistence.

## Recent Changes (October 22, 2025)
- Initial project creation
- Implemented complete HSK1 vocabulary set (150 words)
- Created flashcard interface with three learning buttons
- Added localStorage-based progress tracking system
- Implemented smart scheduling: "I Know" removes cards, "I'm Not Sure" schedules for tomorrow, "I Don't Know" shows after 3 cards
- Added completion screen for when all words are learned
- Created responsive, minimal UI design
- Added Vercel deployment configuration

## Project Architecture

### Files
- `index.html` - Main HTML structure
- `style.css` - Minimal, responsive styling
- `app.js` - Core application logic with VocabularyApp class
- `vercel.json` - Vercel deployment configuration
- `README.md` - User documentation

### Key Features
1. **Vocabulary Data**: 150 HSK1 words with hanzi, pinyin, and English
2. **Learning Logic**: 
   - "I Know" → Removes from rotation permanently
   - "I'm Not Sure" → Schedules for next day review
   - "I Don't Know" → Adds to review queue after 3 cards
3. **Progress Storage**: Browser localStorage tracks known words, review queue, and scheduled reviews
4. **Completion Detection**: Shows celebration screen when all 150 words are learned

### User Experience
- Clean, centered layout on white background
- Large Chinese characters for easy reading
- Color-coded buttons (green=know, orange=not sure, red=don't know)
- Progress counter shows X/150 words learned
- Fully responsive for mobile and desktop

## Deployment Options
1. **Vercel**: Push to GitHub and connect to Vercel (zero config needed)
2. **Telegram Mini App**: Host anywhere and configure in BotFather
3. **Static Host**: Works on any static hosting service (Netlify, GitHub Pages, etc.)

## Technical Stack
- Pure vanilla JavaScript (ES6+)
- No build process required
- No external dependencies
- Client-side only (no backend needed)
