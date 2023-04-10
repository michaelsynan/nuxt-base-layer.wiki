# Component library and Design System tooling for Nuxt and TailwindCSS

This repository provides a series of tools, configurations, and components for developing a Design System for your [Nuxt](https://nuxt.com) project. 

The Base Layer documentation includes the following sections: 
- [Config](#config)
- [Typography](#typography)
- [Color](#color) 
- [Components](#components)
- [Design Tokens](#design-tokens)
- More to come

## Config 
### Safelist custom classes in `tailwind.config.js`
```
module.exports = {
/* safelist section added */
  safelist: [
    {pattern: /(border|bg|text)-(primary|secondary|tertiary)/,
    variants: ['hover', 'focus', 'active', 'disabled']},
    {pattern: /(border|bg|text)-(primary|secondary|tertiary)-(light|dark)/,
    variants: ['hover', 'focus', 'active', 'disabled']},
],
  "content": [
    "./components/**/*.{js,vue,ts}",
    "./layouts/**/*.vue",
    "./pages/**/*.vue",
    "./plugins/**/*.{js,ts}",
    "./nuxt.config.{js,ts}"
  ],
  "plugins": []
}
```
## Typography

## Color

## Components

## Design Tokens

