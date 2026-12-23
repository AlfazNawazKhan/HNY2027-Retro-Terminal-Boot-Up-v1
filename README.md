# 🖥️ Happy New Year 2027: Retro Terminal Boot-Up

A developer-themed New Year greeting that simulates a vintage CRT monitor boot sequence. Watch as the system initializes, runs diagnostics, loads kernel modules, and renders an ASCII art celebration for 2027.

## ✨ Features

- **Authentic CRT Effects**: CSS-only scanlines, screen flicker, and phosphor glow
- **Typewriter Engine**: Variable-speed character rendering for realistic terminal output
- **Animated Progress Bars**: Real-time filling progress indicators during "initialization"
- **Dual ASCII Art**: Large block-letter renders for both "2027" and "HAPPY NEW YEAR"
- **Auto-Scrolling**: Terminal viewport follows output automatically
- **Zero Dependencies**: Pure HTML, CSS, and Vanilla JavaScript — no build tools required

## 🚀 Quick Start

1. Save the provided code as `index.html`
2. Open in any modern web browser
3. Enjoy the boot sequence!

> **Note:** The animation plays once on load. Refresh the page to replay the sequence.

## 🎨 Design Details

| Element | Implementation |
|---------|---------------|
| Phosphor Glow | CSS `text-shadow` with layered green tones |
| Scanlines | Repeating CSS gradient overlay at 4px intervals |
| Screen Flicker | Subtle opacity animation at 0.15s intervals |
| Typing Effect | Async/await loop with randomized timing variance |
| Progress Bar | `setInterval` updating Unicode block characters (█░) |
| Font Stack | `Courier New → Courier → monospace` fallback chain |

## 🔧 Customization

### Change the Message
Edit the final `typeText()` calls in the `bootSequence()` function:
```javascript
await typeText('  YOUR CUSTOM MESSAGE HERE', 40);
