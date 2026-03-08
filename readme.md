# CloudStack Pricing Section

## Project Overview

This project is a responsive **pricing section** built using **Tailwind CSS**.
The goal was to design a clean and modern pricing layout that adapts smoothly from **mobile devices to desktop screens** while following Tailwind’s utility-first approach.

The section displays three pricing plans:

* Startup
* Pro (Most Popular)
* Enterprise

Each plan card highlights its price, features, and call-to-action button.

---

## Technologies Used

* **HTML5**
* **Tailwind CSS (CDN)**

All styling was implemented using Tailwind utility classes. No custom CSS was used.

---

## Design Approach

### 1. Utility-First Styling

All styles were applied directly in the HTML using Tailwind classes. This ensures consistent spacing, colors, and typography across the layout.

Examples include:

* `p-8` for card padding
* `space-y-4` for vertical spacing between features
* `text-4xl font-bold` for pricing

---

### 2. Layout Structure

The layout uses **CSS Grid**:

```
grid grid-cols-1 md:grid-cols-3
```

This means:

* On **mobile**, the cards stack vertically.
* On **medium screens and above**, the cards appear in three columns.

I chose Grid because it allows easy column management and evenly distributes the pricing cards.

### 3. Color System

Tailwind’s color scale was used to maintain consistency.

* Standard cards:
  `bg-white text-gray-900 border-gray-200`

* Highlighted card (Pro plan):
  `bg-indigo-600 text-white ring-4 ring-indigo-300`

The highlighted card helps guide users toward the most recommended plan.


### 4. Typography Hierarchy

Different font utilities were used to create a clear visual structure:

* Plan titles:
  `text-sm uppercase tracking-widest`

* Pricing:
  `text-4xl font-bold`

* Feature text:
  `leading-relaxed text-gray-600`

This improves readability and gives the layout a polished look.


### 5. Responsive Design

Tailwind breakpoints were used to adapt the layout.


This keeps the mobile interface simple while showing more details on larger screens.

---

### 6. Interactivity

Hover effects were added to make the cards feel more interactive.

Examples:

* `hover:-translate-y-2`
* `transition-transform`

These create a small lift effect when a user hovers over a card.

---

## Why Grid Instead of Flex?

I used Grid because it provides a simple way to create equal columns and manage responsive layouts.

With Grid:

* Cards automatically align in rows and columns
* The layout switches easily between mobile and desktop
* Adding more pricing plans later becomes easier


## Features

* Fully responsive pricing section
* Utility-first Tailwind styling
* Highlighted “Most Popular” plan
* Smooth hover animations
* Clean typography hierarchy
* Mobile-friendly layout

---

## Conclusion

This project demonstrates how Tailwind CSS can be used to build modern UI components quickly while maintaining consistency and responsiveness. The pricing section is scalable, easy to maintain, and follows a clean design system.
