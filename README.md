# PetPooja – Food Delivery Website

**Web Development Lab 5 (Capstone)**

## Description
PetPooja is a responsive food delivery website built with **HTML and CSS only**.
Users can browse a food menu, filter dishes by category, view offers, read customer
reviews and fill in a contact form. The layout uses **Flexbox, CSS Grid and media queries**
so the site works on desktop, tablet and mobile.

## Sections
| Section | What it contains |
|---|---|
| Navigation & Home Banner | Logo, menu links and the "Order your favourite food" banner |
| Featured Restaurants & Menu | Food cards: Margherita Pizza, Classic Veggie Burger, Paneer Tikka Bowl, Chilli Garlic Noodles, Chocolate Brownie, Masala Dosa |
| Category Filters | Filter by Pizza, Burgers, Indian, Chinese, Desserts or All |
| Offers | First Bite, Free Delivery and Friday Special deals |
| Reviews | What customers say |
| Contact Us | Form with name, email and message |
| Footer | Copyright information |

## Features
- **Flexbox** for the navigation bar and alignment of items.
- **CSS Grid** for the food, offer and review cards.
- **Category filter made with pure CSS** (radio buttons and labels, no JavaScript).
- **Hover effects and transitions** on cards and buttons.
- **Fade-in animation** using `@keyframes`, turned off for users who prefer reduced motion.
- **Local SVG images** stored in the `images` folder.

## Responsive Breakpoints
| Breakpoint | What changes |
|---|---|
| ≥ 1024px | Full desktop layout |
| ≤ 900px | Cards rearrange into fewer columns |
| ≤ 768px | Tablet layout: sections stack and spacing reduces |
| ≤ 480px | Mobile layout: cards in a single column |

**To test:** open `index.html` in Chrome, press **F12**, click the **Toggle Device Toolbar**
(`Ctrl + Shift + M`) and change the screen width.

## Project Structure
```
Capstone-Pet_Pooja/
├── index.html
├── style.css
├── images/
│   ├── 0.svg … 5.svg
└── README.md
```

## How to Run
1. Clone the repository:
   ```
   git clone https://github.com/teenguyy/Capstone-Pet_Pooja.git
   ```
2. Open `index.html` in any browser. No installation is needed.

> Note: The contact form is for practice only and does not send any data.

## Technologies Used
- HTML5
- CSS3 (Flexbox, Grid, Media Queries, Animations)

## Author
**Tanishk Choudhary**
Email: choudharyshrey13@gmail.com
