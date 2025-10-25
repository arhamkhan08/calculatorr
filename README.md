# Modern Calculator

A sleek, responsive calculator web application optimized for Vercel deployment.

## Features

- Clean, modern UI with glassmorphism design
- Responsive layout that works on all devices
- Full keyboard support
- Basic operations: +, -, ×, ÷
- Clear (AC), Delete (DEL), and decimal point support
- Error handling for division by zero

## Deployment Instructions for Vercel

1. Install Vercel CLI (if not already installed):
```bash
npm install -g vercel
```

2. Deploy to Vercel:
```bash
cd calculator-vercel
vercel
```

Or deploy directly through Vercel's GitHub integration:
1. Push this code to a GitHub repository
2. Go to vercel.com
3. Import your repository
4. Deploy automatically

## Development

To run locally:
1. Clone the repository
2. Open index.html in your browser
   Or serve with a local server:
```bash
npx serve
# or
python -m http.server
```

## File Structure

```
calculator-vercel/
├── index.html      # Main HTML file
├── style.css       # Styles with modern design
├── script.js       # Calculator logic
├── vercel.json     # Vercel configuration
└── README.md       # Documentation
```

## Keyboard Shortcuts

- Numbers (0-9): Input numbers
- Operators (+, -, *, /): Perform operations
- Enter/=: Calculate result
- Escape: Clear all (AC)
- Backspace: Delete last digit (DEL)
- Decimal (.): Add decimal point