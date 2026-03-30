This `design.md` file outlines the core visual and interactive elements for the "TradeJournal" SaaS project, ensuring a consistent and modern dark-themed experience.

---

# Design System: TradeJournal

## 1. Color Palette

A dark, modern color scheme with vibrant accents for key interactions.

*   **Background**: `#1A1A1A` (Deep Charcoal)
*   **Primary**: `#00C896` (Vibrant Teal - for main actions, highlights, primary branding)
*   **Secondary**: `#2C3E50` (Dark Blue-Grey - for secondary elements, card backgrounds, subtle contrasts)
*   **Accent**: `#FF8C00` (Vibrant Orange - for Call-to-Actions, important alerts, warnings)
*   **Text Primary**: `#FFFFFF` (Pure White - for headings, crucial information)
*   **Text Secondary**: `#E0E0E0` (Light Grey - for body text, descriptions, less emphasized content)
*   **Border/Divider**: `#333333` (Medium Dark Grey - for borders, separators, input outlines)
*   **Success**: `#28A745` (Standard Green - for success messages)
*   **Error**: `#DC3545` (Standard Red - for error messages)

## 2. Typography

Clean, modern sans-serif fonts for optimal readability on screens.

*   **Headings Font**: `Inter` (Google Font)
    *   `font-weight`: 700 (H1, H2), 600 (H3, H4)
*   **Body Font**: `Roboto` (Google Font)
    *   `font-weight`: 400 (Regular), 500 (Medium), 600 (Semi-bold)

**Font Sizes (Desktop / Tablet / Mobile)**

*   **H1**: `48px` / `36px` / `28px` (`font-weight: 700`)
*   **H2**: `36px` / `30px` / `24px` (`font-weight: 700`)
*   **H3**: `28px` / `24px` / `20px` (`font-weight: 600`)
*   **H4**: `22px` / `20px` / `18px` (`font-weight: 600`)
*   **Body Large**: `18px` / `16px` / `16px` (`font-weight: 400`)
*   **Body Medium**: `16px` / `14px` / `14px` (`font-weight: 400` - default body text)
*   **Body Small**: `14px` / `12px` / `12px` (`font-weight: 400`)
*   **Caption**: `12px` / `11px` / `11px` (`font-weight: 400`)

## 3. Spacing Scale

A consistent vertical and horizontal spacing system.

*   `--spacing-xs`: `4px`
*   `--spacing-sm`: `8px`
*   `--spacing-md`: `16px`
*   `--spacing-lg`: `32px`
*   `--spacing-xl`: `64px`
*   `--spacing-xxl`: `128px`

## 4. Border Radius

Subtle rounded corners for a modern, soft aesthetic.

*   `--border-radius-sm`: `4px` (for buttons, input fields)
*   `--border-radius-md`: `8px` (for cards, larger containers)
*   `--border-radius-lg`: `12px` (for prominent sections, modals)
*   `--border-radius-full`: `50%` (for avatars, circular elements)

## 5. Shadow Styles

Subtle, diffused shadows to provide depth without muddying the dark background.

*   `--shadow-sm`: `0px 1px 3px rgba(0, 0, 0, 0.3)`
*   `--shadow-md`: `0px 4px 10px rgba(0, 0, 0, 0.4)`
*   `--shadow-lg`: `0px 8px 20px rgba(0, 0, 0, 0.5)`
*   `--shadow-card-hover`: `0px 6px 15px rgba(0, 0, 0, 0.5)` (slightly more pronounced on hover)
*   `--shadow-input-focus`: `0 0 0 2px rgba(0, 200, 150, 0.3)` (teal glow for focus)

## 6. Component Specifications

### General Section Guidelines

*   **Max Width**: All main content sections should be contained within a `max-width` of `1200px` and horizontally centered.
*   **Vertical Padding**:
    *   **Desktop**: `padding-top: var(--spacing-xl); padding-bottom: var(--spacing-xl);`
    *   **Tablet**: `padding-top: var(--spacing-lg); padding-bottom: var(--spacing-lg);`
    *   **Mobile**: `padding-top: var(--spacing-md); padding-bottom: var(--spacing-md);`

### Hero Section

*   **Layout**: Full-width background, content centered. Large heading, sub-heading, primary CTA, secondary CTA. Optional illustrative image/animation on the right for desktop.
*   **Background**: `background-color: var(--color-background);`
*   **Heading (H1)**:
    *   Text: "Master Your Trades, Track Your Progress."
    *   `font-family: var(--font-heading); font-size: var(--font-size-h1); color: var(--color-text-primary); font-weight: 700; text-align: center;`
*   **Sub-heading (Body Large)**:
    *   Text: "A modern trading journal designed to give you clarity and an edge in the markets."
    *   `font-family: var(--font-body); font-size: var(--font-size-body-lg); color: var(--color-text-secondary); text-align: center; max-width: 800px; margin: var(--spacing-md) auto var(--spacing-lg) auto;`
*   **Primary CTA Button**:
    *   Text: "Start Free Trial"
    *   `background-color: var(--color-accent); color: var(--color-text-primary); padding: var(--spacing-md) var(--spacing-lg); border-radius: var(--border-radius-sm); font-weight: 600; text-decoration: none; box-shadow: var(--shadow-md); transition: all 0.3s ease-in-out;`
    *   **Hover**: `background-color: #E67E00; transform: translateY(-2px); box-shadow: var(--shadow-lg);`
*   **Secondary CTA Button**:
    *   Text: "Learn More"
    *   `background-color: transparent; color: var(--color-primary); border: 1px solid var(--color-primary); padding: var(--spacing-md) var(--spacing-lg); border-radius: var(--border-radius-sm); font-weight: 600; text-decoration: none; transition: all 0.3s ease-in-out;`
    *   **Hover**: `background-color: rgba(0, 200, 150, 0.1);`
*   **Image/Illustration**: Placeholder for a sleek, abstract trading chart or device mockup. `max-width: 500px; height: auto; display: block; margin: var(--spacing-xl) auto 0 auto;` (hidden on mobile/tablet, shown on desktop).

### Features Section

*   **Layout**: Section heading (H2) and sub-heading (Body Large) at the top, centered. Grid of feature cards (3 columns desktop, 2 columns tablet, 1 column mobile).
*   **Section Heading (H2)**:
    *   Text: "Powerful Features to Elevate Your Trading"
    *   `font-family: var(--font-heading); font-size: var(--font-size-h2); color: var(--color-text-primary); font-weight: 700; text-align: center;`
*   **Section Sub-heading (Body Large)**:
    *   Text: "Gain deep insights into your performance with our intuitive tools."
    *   `font-family: var(--font-body); font-size: var(--font-size-body-lg); color: var(--color-text-secondary); text-align: center; max-width: 800px; margin: var(--spacing-md) auto var(--spacing-xl) auto;`
*   **Feature Card (Component)**:
    *   `background-color: var(--color-secondary); padding: var(--spacing-lg); border-radius: var(--border-radius-md); box-shadow: var(--shadow-md); text-align: center; transition: transform 0.3s ease, box-shadow 0.3s ease;`
    *   **Hover**: `transform: translateY(-5px); box-shadow: var(--shadow-card-hover);`
    *   **Icon**: Placeholder (e.g., SVG icon). `color: var(--color-primary); font-size: 48px; margin-bottom: var(--spacing-md);`
    *   **Title (H3)**: `font-family: var(--font-heading); font-size: var(--font-size-h3); color: var(--color-text-primary); font-weight: 600; margin-bottom: var(--spacing-sm);`
    *   **Description (Body Medium)**: `font-family: var(--font-body); font-size: var(--font-size-body-medium); color: var(--color-text-secondary);`

### Pricing Section

*   **Layout**: Section heading (H2) and sub-heading (Body Large) at the top, centered. Toggle for monthly/annual billing. Grid of pricing cards (3 columns desktop, 1 column tablet/mobile).
*   **Section Heading (H2)**:
    *   Text: "Simple Pricing, Powerful Results"
    *   `font-family: var(--font-heading); font-size: var(--font-size-h2); color: var(--color-text-primary); font-weight: 700; text-align: center;`
*   **Section Sub-heading (Body Large)**:
    *   Text: "Choose a plan that fits your trading journey."
    *   `font-family: var(--font-body); font-size: var(--font-size-body-lg); color: var(--color-text-secondary); text-align: center; max-width: 800px; margin: var(--spacing-md) auto var(--spacing-lg) auto;`
*   **Billing Toggle**:
    *   `display: flex; align-items: center; justify-content: center; margin-bottom: var(--spacing-xl); gap: var(--spacing-md);`
    *   Text: `font-family: var(--font-body); font-size: var(--font-size-body-medium); color: var(--color-text-secondary);`
    *   Toggle Switch: Custom component. `background-color: var(--color-border); border-radius: var(--border-radius-full); width: 60px; height: 30px; position: relative; cursor: pointer; transition: background-color 0.3s ease-in-out;`
        *   **Thumb**: `position: absolute; top: 3px; left: 3px; width: 24px; height: 24px; background-color: var(--color-text-primary); border-radius: var(--border-radius-full); transition: transform 0.3s ease-in-out;`
        *   **Active State**: `background-color: var(--color-primary);` (for switch background)
        *   **Thumb Active**: `transform: translateX(30px);`
*   **Pricing Card (Component)**:
    *   `background-color: var(--color-secondary); padding: var(--spacing-lg); border-radius: var(--border-radius-md); box-shadow: var(--shadow-md); text-align: center; transition: transform 0.3s ease, box-shadow 0.3s ease;`
    *   **Hover**: `transform: translateY(-5px); box-shadow: var(--shadow-card-hover);`
    *   **Plan Name (H3)**: `font-family: var(--font-heading); font-size: var(--font-size-h3); color: var(--color-primary); font-weight: 600; margin-bottom: var(--spacing-sm);`
    *   **Price (H1)**: `font-family: var(--font-heading); font-size: var(--font-size-h1); color: var(--color-text-primary); font-weight: 700; margin-bottom: var(--spacing-xs);`
        *   Example: "$19" (with smaller "/month" text: `font-size: var(--font-size-body-medium); color: var(--color-text-secondary);`)
    *   **Description (Body Small)**: `font-family: var(--font-body); font-size: var(--font-size-body-small); color: var(--color-text-secondary); margin-bottom: var(--spacing-lg);`
    *   **Feature List (Unordered List)**:
        *   `list-style: none; padding: 0; margin-bottom: var(--spacing-lg);`
        *   List Item: `font-family: var(--font-body); font-size: var(--font-size-body-medium); color: var(--color-text-secondary); margin-bottom: var(--spacing-sm); display: flex; align-items: center; justify-content: center;`
        *   Icon (checkmark): `color: var(--color-primary); margin-right: var(--spacing-xs);`
    *   **CTA Button**:
        *   Text: "Choose Plan"
        *   `background-color: var(--color-primary); color: var(--color-text-primary); padding: var(--spacing-md) var(--spacing-lg); border-radius: var(--border-radius-sm); font-weight: 600; text-decoration: none; width: 100%; display: block; transition: background-color 0.3s ease-in-out;`
        *   **Hover**: `background-color: #00A67A;`
    *   **Highlighted Card (e.g., "Pro" plan)**: `border: 2px solid var(--color-accent);`

### Contact Section

*   **Layout**: Section heading (H2) and sub-heading (Body Large) at the top, centered. Two-column layout for desktop (Contact Form left, Contact Info/FAQ right), stacked on mobile/tablet.
*   **Section Heading (H2)**:
    *   Text: "Get in Touch"
    *   `font-family: var(--font-heading); font-size: var(--font-size-h2); color: var(--color-text-primary); font-weight: 700; text-align: center;`
*   **Section Sub-heading (Body Large)**:
    *   Text: "Have questions? We're here to help."
    *   `font-family: var(--font-body); font-size: var(--font-size-body-lg); color: var(--color-text-secondary); text-align: center; max-width: 800px; margin: var(--spacing-md) auto var(--spacing-xl) auto;`
*   **Contact Form (Component)**:
    *   `background-color: var(--color-secondary); padding: var(--spacing-lg); border-radius: var(--border-radius-md); box-shadow: var(--shadow-md);`
    *   **Input Fields (Text, Email, Textarea)**:
        *   `background-color: var(--color-background); border: 1px solid var(--color-border); border-radius: var(--border-radius-sm); padding: var(--spacing-sm) var(--spacing-md); color: var(--color-text-primary); font-family: var(--font-body); font-size: var(--font-size-body-medium); width: 100%; margin-bottom: var(--spacing-md); transition: border-color 0.3s ease, box-shadow 0.3s ease;`
        *   Placeholder: `color: rgba(var(--color-text-secondary), 0.6);`
        *   **Focus**: `border-color: var(--color-primary); box-shadow: var(--shadow-input-focus); outline: none;`
    *   **Submit Button**:
        *   Text: "Send Message"
        *   `background-color: var(--color-accent); color: var(--color-text-primary); padding: var(--spacing-md) var(--spacing-lg); border-radius: var(--border-radius-sm); font-weight: 600; text-decoration: none; width: 100%; display: block; transition: background-color 0.3s ease-in-out;`
        *   **Hover**: `background-color: #E67E00;`
*   **Contact Info / FAQ (Component)**:
    *   `padding: var(--spacing-lg);` (can be same background as section or transparent)
    *   **Heading (H3)**: `font-family: var(--font-heading); font-size: var(--font-size-h3); color: var(--color-text-primary); font-weight: 600; margin-bottom: var(--spacing-md);`
    *   **Text (Body Medium)**: `font-family: var(--font-body); font-size: var(--font-size-body-medium); color: var(--color-text-secondary); margin-bottom: var(--spacing-md);`
    *   **Links**: `color: var(--color-primary); text-decoration: none; transition: color 0.3s ease;`
        *   **Hover**: `text-decoration: underline; color: #00A67A;`

### Footer Section

*   **Layout**: Full-width, dark background. Logo, navigation links, social media links, copyright text. Grid layout for desktop, stacked for mobile.
*   **Background**: `background-color: var(--color-secondary); padding: var(--spacing-xl) 0;`
*   **Logo**: Placeholder (e.g., text "TradeJournal"). `font-family: var(--font-heading); font-size: var(--font-size-h2); color: var(--color-text-primary); font-weight: 700; text-decoration: none;`
*   **Navigation Links (Body Medium)**:
    *   `font-family: var(--font-body); font-size: var(--font-size-body-medium); color: var(--color-text-secondary); text-decoration: none; margin-bottom: var(--spacing-sm); display: block; transition: color 0.3s ease;`
    *   **Hover**: `color: var(--color-primary);`
    *   Links: Home, Features, Pricing, Blog, Support, Privacy Policy, Terms of Service.
*   **Social Media Icons**:
    *   Placeholder (e.g., SVG icons for Twitter, LinkedIn, Facebook). `color: var(--color-text-secondary); font-size: 24px; margin-right: var(--spacing-md); transition: color 0.3s ease, transform 0.3s ease;`
    *   **Hover**: `color: var(--color-primary); transform: translateY(-2px);`
*   **Copyright Text (Body Small)**: `font-family: var(--font-body); font-size: var(--font-size-body-small); color: var(--color-text-secondary); margin-top: var(--spacing-lg);`
    *   Text: "© 2023 TradeJournal. All rights reserved."

## 7. Responsive Breakpoints

Standard breakpoints for mobile-first development.

*   **Mobile**: `max-width: 767px`
*   **Tablet**: `min-width: 768px` and `max-width: 1023px`
*   **Desktop**: `min-width: 1024px`

## 8. Animation Guidelines

Animations should be subtle, smooth, and professional, enhancing the user experience without being distracting.

*   **General Principle**: `ease-in-out` for most transitions.
*   **Duration**:
    *   Quick interactions (buttons, links): `0.2s`
    *   Card hovers, element shifts: `0.3s`
    *   Page transitions, complex animations: `0.4s`
*   **Hover Effects**:
    *   **Buttons**: `transform: translateY(-2px); box-shadow: var(--shadow-lg); background-color` change.
    *   **Cards**: `transform: translateY(-5px); box-shadow: var(--shadow-card-hover);`
    *   **Links/Icons**: `color` change, subtle `scale(1.05)` or `translateY(-1px)`.
*   **Focus States**:
    *   **Input Fields**: `border-color` and `box-shadow` changes using `var(--shadow-input-focus)`.
*   **Load Animations (Optional but Recommended)**:
    *   **Page Load**: Main content sections can `fade-in` (`opacity: 0` to `1`) with a `0.5s` delay.
    *   **Scroll Reveal**: Sections or major components can subtly `slide-up` and `fade-in` as they enter the viewport.
*   **Interactive Elements**:
    *   **Toggle Switches**: Smooth `transform` for the thumb movement.

---