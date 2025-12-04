# Tarot Reading 塔罗牌占卜

A simple, interactive tarot card reading web application with a beautiful gradient UI.

## Features

- **Customizable Readings**: Draw 1-12 cards per reading
- **Full 78-Card Deck**: Includes all Major and Minor Arcana cards
  - 22 Major Arcana cards
  - 56 Minor Arcana cards (Wands, Cups, Swords, Pentacles)
- **Card Selection Options**:
  - Select by number (1-78)
  - Random selection
- **Orientation Control**: Choose upright (↑), reversed (↓), or random orientation for each card
- **Bilingual Interface**: English and Chinese (中文) labels

## How to Use

1. Open `index.html` in a web browser
2. Enter the number of cards you want to draw (1-12)
3. Click "Start Reading 开始占卜"
4. For each card:
   - Enter a number or click "Random Select 随机选牌"
   - Choose the card orientation (Up/Down/Random)
5. View your reading results with card images and orientations
6. Click "New Reading 重新占卜" to start over

## Project Structure

```
tarot/
├── index.html          # Main application file
├── README.md           # This file
└── pictures/           # Card images
    ├── major/          # Major Arcana cards
    ├── cups/           # Cups suit
    ├── pentacles/      # Pentacles suit
    ├── swords/         # Swords suit
    └── wands/          # Wands suit
```

## Card Orientation Logic

The final card orientation is determined by combining:
1. The card's intrinsic orientation (randomly assigned during shuffle)
2. The user's chosen orientation

If both match (both up or both down), the card appears upright. If they differ, the card appears reversed.

## Browser Compatibility

Works in all modern browsers (Chrome, Firefox, Safari, Edge).
