# UB Crossy

A Crossy Road inspired game built with vanilla JavaScript and HTML5 Canvas. Navigate through traffic and obstacles to reach the other side!

![UB Crossy preview](./preview.png)

## 🎮 Features

- 🚗 Crossy Road-style gameplay
- 🎯 Traffic and obstacle avoidance
- 🎨 Colorful pixel-art style graphics
- ⌨️ Arrow key controls
- 📱 Responsive design
- 🏆 Score tracking (distance traveled)
- 💪 Progressive difficulty
- 🎵 Sound effects (optional)

## 🛠️ Tech Stack

- HTML5 Canvas
- Vanilla JavaScript
- CSS3

## 🚀 Getting Started

### Installation

1. Clone the repository or download the files
2. Open `index.html` in your web browser

### How to Play

- **Arrow Keys** - Move the character (Up, Down, Left, Right)
- Navigate across busy streets with moving traffic
- Avoid cars and obstacles
- Reach the other side to gain points
- Game ends if you collide with a car or fall off the edge

## 🎮 Game Rules

1. Character starts at the bottom of the screen
2. Use arrow keys to move forward and dodge obstacles
3. Traffic moves in various patterns and speeds
4. Successfully crossing roads increases your score
5. Get hit by a car and it's game over
6. Fall off the edge and the game ends
7. Each level gets progressively harder with faster traffic

## 📁 Project Structure

```
ub-crossy/
├── index.html       # Game HTML
├── script.js        # Game logic
├── style.css        # Styling
├── README.md        # This file
└── LICENSE          # MIT License
```

## 🎨 Customization

### Adjust Game Speed

Edit `script.js` to modify traffic speed:
```javascript
const BASE_SPEED = 2;
const DIFFICULTY_MULTIPLIER = 1.05;
```

### Change Colors

Edit `style.css` to customize the game appearance:
```css
canvas {
  background-color: #90EE90;
}
```

### Modify Character and Traffic

Adjust dimensions and behavior in `script.js`:
```javascript
const CHARACTER_SIZE = 20;
const CAR_WIDTH = 40;
const CAR_HEIGHT = 20;
```

## 🐛 Troubleshooting

### Character not moving
- Make sure the game window is focused
- Check if arrow keys are working in your browser
- Try a different browser

### Collision detection issues
- Check the CHARACTER_SIZE and CAR dimensions
- Ensure collision hitbox values are correct
- Test in a different browser

### Performance lag
- Close other browser tabs
- Update your browser
- Reduce screen resolution if needed

## 🌐 Browser Compatibility

- ✅ Chrome 60+
- ✅ Firefox 55+
- ✅ Safari 12+
- ✅ Edge 79+
- ✅ Mobile browsers (touch controls available)

## 📜 License

MIT License - Copyright (c) 2025 Abhijith Krishna G

See [LICENSE](LICENSE) for details.

## 📧 Contact

- GitHub: [@yourusername](https://github.com/yourusername)
- Live Demo: [ub-crossy.vercel.app](https://ub-crossy.vercel.app)

---

Made with ❤️ by Abhijith Krishna G
