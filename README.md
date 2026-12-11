# VEYA

A modern period-care brand experience built as a front-end portfolio concept. VEYA explores how a personal-care product can be introduced through thoughtful visual direction, clear product storytelling, and a digital experience designed around young women.

## Tech Stack

- **HTML5** for semantic page structure and accessible content.
- **CSS3** for the visual system, responsive layouts, typography, and detailed component styling.
- **Vanilla JavaScript** for navigation behaviour, FAQ interactions, scroll handling, and responsive animation measurements.
- **GSAP 3** for controlled interface motion and animation timelines.
- **GSAP ScrollTrigger** for scroll-linked transitions and section-based reveals.
- **Google Fonts** using DM Sans and Inter for the typography system.

The project uses a lightweight, framework-free setup. There is no React layer or build pipeline. The experience is implemented directly with HTML, CSS, and JavaScript, with GSAP handling the more advanced motion work.

## Project Overview

VEYA is a product-focused landing page concept for a contemporary period-care brand. The page guides visitors through the product, its construction and features, the product range, and how it fits into everyday life.

The experience is built around a defined audience. The tone, typography, colour choices, imagery, and content hierarchy aim to feel clear, confident, and approachable for young women. The product remains the focus throughout the page, while the interface gives visitors enough context to understand what the brand offers.

## What the Experience Demonstrates

### Product Storytelling and Audience Awareness

- Translate a brand idea into a complete landing-page experience.
- Present product information in a clear sequence, from introduction to details and everyday use.
- Shape the tone and visual language around a specific audience rather than relying on a generic storefront layout.
- Use typography, spacing, imagery, and colour to establish a recognisable brand identity.

### Scroll-Driven Product Animation

- Animate the product visual as visitors move from the hero section into the product explanation.
- Move the same visual through the page and align it with the product presentation in the collection section.
- Use GSAP timelines, ScrollTrigger, easing functions, and measured element positions to coordinate the transition.
- Recalculate layout measurements on resize and adapt the motion behaviour for smaller screens.

### Interface Interactions

- Responsive navigation with open and close states.
- Keyboard support for closing the mobile menu with Escape.
- Smooth scrolling from the hero section to the product content.
- FAQ accordion behaviour with `aria-expanded` state updates.
- Scroll-triggered content reveals for product details and collection items.
- Reduced-motion styling for visitors who prefer less animation.

### Responsive Design

The layout adapts across desktop and mobile screen sizes. Product imagery, section spacing, navigation, and scroll animation positions use responsive sizing and dedicated mobile adjustments. The mobile experience is treated as its own layout, not simply a smaller desktop page.

## Visual Direction

The visual identity combines ivory, plum, coral, and soft sand tones. DM Sans provides expressive headings and brand character, while Inter supports readable body content. The design uses product imagery, deliberate type scale, restrained interface details, and generous spacing to keep the page focused.

Every section has a clear role in the product story. The hero establishes the brand, the product sections explain what is being presented, and the everyday-life content connects the product to its intended audience. Motion supports this sequence instead of competing with the information.

## Running Locally

No package installation or build step is required. Serve the repository with a local static server and open `index.html` in your browser. The Google Fonts, GSAP, and ScrollTrigger resources load from external CDNs, so an internet connection is needed for those resources.

## Project Scope

VEYA is a portfolio concept, not a live ecommerce or healthcare service. It does not include user accounts, checkout, payment processing, or forms that collect personal information. Product content and brand presentation are included to demonstrate front-end design and implementation skills.

## What This Project Says About My Work

VEYA demonstrates my ability to take a product idea and turn it into a distinct digital experience for a clearly defined audience. It brings together visual design, brand tone, responsive front-end development, product presentation, and advanced scroll-based animation.

The main challenge is making the experience feel intentional from beginning to end. The layout, content order, typography, colour system, and motion all work toward the same goal: helping the right audience understand the product and connect with the brand.
