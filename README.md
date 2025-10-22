# HSK1 Chinese Vocabulary Learner

A simple, browser-based flashcard app to help you learn 150 essential Chinese words from the HSK1 level.

## Features

- **150 HSK1 Words**: Complete vocabulary set with Chinese characters (hanzi), pinyin, and English translations
- **Smart Learning**: Three learning options for each card:
  - "I Know" - Marks word as learned and removes it from rotation
  - "I'm Not Sure" - Shows the word again tomorrow
  - "I Don't Know" - Shows the word again after 3 more cards
- **Progress Tracking**: Uses browser localStorage to save your progress
- **Minimal Design**: Clean, responsive interface that works on all devices
- **Completion Tracking**: Celebrates when you've learned all 150 words

## How to Use

1. A random word from your available cards will be displayed
2. Click one of the three buttons based on your familiarity
3. Your progress is automatically saved in your browser
4. Come back daily to review words marked as "I'm Not Sure"

## Local Development

Simply open `index.html` in a web browser, or use a local server:

```bash
python -m http.server 5000
```

Then visit `http://localhost:5000`

## Deploy to Vercel

1. Push this code to a GitHub repository
2. Connect the repository to Vercel
3. Deploy - it works out of the box!

Or use Vercel CLI:

```bash
vercel
```

## Telegram Mini App Integration

This app can be used as a Telegram Mini App. Simply host it on any web server and configure it in the BotFather settings.

## Technologies

- Pure HTML5
- Vanilla CSS3
- Vanilla JavaScript (ES6+)
- localStorage API

No frameworks, no dependencies, just simple web technologies!
