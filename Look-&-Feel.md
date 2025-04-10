# Look & Feel Guide

This document outlines the visual design system used in our application, serving as a reference for developers and designers to maintain consistency throughout the project.

## Table of Contents
- [[Color Palette]](#color-palette)
- [[Typography](https://claude.ai/chat/46c9f100-8811-4e7d-b3d7-795502f4315e#typography)](#typography)
- [[Layout & Spacing](https://claude.ai/chat/46c9f100-8811-4e7d-b3d7-795502f4315e#layout--spacing)](#layout--spacing)
- [[Components](https://claude.ai/chat/46c9f100-8811-4e7d-b3d7-795502f4315e#components)](#components)
  - [[Navigation](https://claude.ai/chat/46c9f100-8811-4e7d-b3d7-795502f4315e#navigation)](#navigation)
  - [[Search](https://claude.ai/chat/46c9f100-8811-4e7d-b3d7-795502f4315e#search)](#search)
  - [[Cards](https://claude.ai/chat/46c9f100-8811-4e7d-b3d7-795502f4315e#cards)](#cards)
  - [[Buttons](https://claude.ai/chat/46c9f100-8811-4e7d-b3d7-795502f4315e#buttons)](#buttons)
  - [[Forms](https://claude.ai/chat/46c9f100-8811-4e7d-b3d7-795502f4315e#forms)](#forms)
- [[Responsive Design](https://claude.ai/chat/46c9f100-8811-4e7d-b3d7-795502f4315e#responsive-design)](#responsive-design)

## Color Palette

### Primary Colors
- **Primary Blue**: `#214093` - Used for main header backgrounds, buttons, and primary actions
- **Light Blue**: `#90A2C7` - Used for borders, headers, and secondary elements
- **Lightest Blue**: `#DDE1F1` - Used for card backgrounds and subtle UI elements

### Neutral Colors
- **Background**: `#f5f5f5` - Main page background
- **Text**: `#333` - Primary text color
- **Secondary Text**: `#666` - For less prominent text
- **White**: `#fff` - Used for text on dark backgrounds and content areas

## Typography

- **Font Family**: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif
- **Base Font Size**: 16px

### Headings
- **H1**: 2.5rem (40px), Primary Blue, with subtle text shadow
- **H2**: 1.8rem (28.8px), Primary Blue, with bottom border in Light Blue
- **H3**: Standard size, dark gray (`#333`)

### Text Hierarchy
- **Card Titles**: 18px, bold, white text on Light Blue background
- **Button Text**: 16px, medium weight (500)
- **Form Labels**: 16px, bold (600)

## Layout & Spacing

### Containers
- **Main Container Width**: Max 1200px, centered
- **Container Padding**: 20px (15px on mobile)

### Spacing
- **Section Margins**: 20-30px between major sections
- **Card Padding**: 20px (internal padding for content cards)
- **Button Padding**: 10-12px vertical, 15-20px horizontal

## Components

### Navigation

#### Navbar
- Fixed position at top of viewport
- Height: 70px
- Background: Primary Blue
- Box shadow for subtle depth
- White text with hover effect (changes to Lightest Blue)

```html
<nav class="navbar">
  <div class="navbar-container">
    <a href="/" class="navbar-logo">App Name</a>
    <ul class="nav-menu">
      <li class="nav-item"><a href="/" class="nav-link">Home</a></li>
      <li class="nav-item"><a href="/books" class="nav-link">Books</a></li>
      <li class="nav-item"><a href="/login" class="nav-link login-link">Login</a></li>
    </ul>
  </div>
</nav>
```

### Search

- Rounded search input with right-aligned button
- Subtle shadow and focus state
- Dropdown results with hover states

```html
<div class="search-container">
  <form>
    <input type="text" class="search-input" placeholder="Search..." />
    <button type="submit" class="search-button">Search</button>
  </form>
</div>
```

### Cards

#### Book Card
- Background: Lightest Blue
- Rounded corners (10px radius)
- Subtle shadow with hover animation (rises up)
- Title bar with Light Blue background and white text

```html
<div class="book-card">
  <h3 class="book-title">Book Title</h3>
  <div class="book-info">
    <p class="book-author">Author: <span>Author Name</span></p>
    <p class="book-editorial">Publisher: <span>Publisher Name</span></p>
    <p class="book-year">Year: <span>2023</span></p>
  </div>
  <button class="view-details-btn">View Details</button>
</div>
```

#### Detail Card
- Similar styling to book cards but with more padding
- White inner sections with slight shadow
- Organized metadata display

### Buttons

#### Primary Button
- Background: Primary Blue
- White text
- 8px border radius
- Hover: Slightly darker blue (`#1a3176`)

```html
<button class="view-details-btn">View Details</button>
```

#### Secondary Button
- Background: Light Blue
- White text
- Hover: Darker shade (`#7B8DAC`)

```html
<button class="clear-search-btn">Clear Search</button>
```

#### Outline Button (for Logout)
- Transparent background
- White border and text
- Hover: Inverted colors (white background, blue text)

```html
<button class="logout-btn">Logout</button>
```

### Forms

- Clean, spaced layout
- Labeled fields with clear hierarchy
- Focus states with blue outline
- Full-width inputs and buttons

```html
<form class="login-form">
  <div class="form-group">
    <label for="username">Username</label>
    <input type="text" id="username" class="form-input" />
  </div>
  <div class="form-group">
    <label for="password">Password</label>
    <input type="password" id="password" class="form-input" />
  </div>
  <button type="submit" class="login-button">Login</button>
</form>
```

## Responsive Design

### Breakpoints
- **Mobile**: Up to 768px
- **Tablet**: 769px to 1024px
- **Desktop**: 1025px and above

### Grid System
- Desktop: 3 cards per row
- Tablet: 2 cards per row
- Mobile: 1 card per row

### Mobile Adaptations
- Hamburger menu for navigation
- Single column layout
- Reduced padding and margins
- Vertically stacked UI elements
- Adjusted font sizes for better readability

### Hamburger Menu
- Displays on screens below 768px
- Animated open/close effect
- Full-width dropdown with centered items

```html
<div class="menu-icon">
  <div class="hamburger">
    <span></span>
    <span></span>
    <span></span>
  </div>
</div>
```