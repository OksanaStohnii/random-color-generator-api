# Random Color Generator API

A simple API built with Express.js and TypeScript that generates a random color on each request and returns it in multiple formats: Hex, RGB, and HSL.

## Features

- Generates a new random color on every request
- JSON API response
- Supports multiple formats:
  - Hex (e.g. `#A1B2C3`)
  - RGB (e.g. `rgb(123, 45, 67)`)
  - HSL (e.g. `hsl(210 50% 40%)`)

## Getting Started

### Installation

```bash
npm install
```

### Development mode

```bash
npm run dev
```

### Server will run at:

```bash
http://localhost:3000/api/color
```

## Example Response

```json
{
  "hex": "#A1B2C3",
  "rgb": "rgb(123, 45, 67)",
  "hsl": "hsl(210 50% 40%)"
}
```
