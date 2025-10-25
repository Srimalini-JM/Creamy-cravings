# Creamy Cravings Bakery - Design Guidelines

## Design Approach
**Reference-Based**: Drawing inspiration from luxury food brands like Ladurée, Magnolia Bakery, and high-end hospitality websites. The design emphasizes elegance, appetite appeal, and premium craftsmanship with generous whitespace and sophisticated animations.

## Core Design Elements

### A. Color Palette

**Light Mode (Primary):**
- Background: 38 25% 96% (warm cream)
- Surface: 38 20% 98% (lighter cream for cards)
- Primary: 25 60% 35% (rich chocolate brown)
- Secondary: 25 40% 25% (deeper chocolate for text)
- Accent: 38 65% 55% (muted gold - use sparingly for CTAs and highlights)
- Text Primary: 25 40% 20% (warm dark brown)
- Text Secondary: 25 20% 45% (medium brown)

**Dark Mode:**
- Background: 25 30% 12% (deep chocolate)
- Surface: 25 25% 18% (lighter chocolate for cards)
- Primary: 38 35% 75% (warm cream)
- Accent: 45 75% 60% (brighter gold for visibility)
- Text Primary: 38 25% 92% (cream white)
- Text Secondary: 38 15% 70% (muted cream)

### B. Typography

**Font Families:**
- Headings: 'Playfair Display' (serif, elegant, luxurious)
- Body: 'Montserrat' (sans-serif, clean, readable)
- Accents: 'Great Vibes' or 'Allura' (script font for special highlights like "Handcrafted" or section accents)

**Type Scale:**
- Hero Heading: text-6xl md:text-7xl lg:text-8xl, font-bold
- Section Headings: text-4xl md:text-5xl lg:text-6xl, font-bold
- Subsection: text-2xl md:text-3xl, font-semibold
- Body Large: text-lg md:text-xl, font-normal
- Body: text-base, font-normal
- Small: text-sm, font-light

### C. Layout System

**Spacing Primitives:** Use Tailwind units of 4, 6, 8, 12, 16, 20, 24, 32
- Component padding: p-6 to p-8
- Section padding: py-16 md:py-24 lg:py-32
- Container max-width: max-w-7xl
- Grid gaps: gap-6 md:gap-8 lg:gap-12

**Grid Systems:**
- Product cards: grid-cols-1 md:grid-cols-2 lg:grid-cols-3
- Feature sections: grid-cols-1 lg:grid-cols-2
- Testimonials: grid-cols-1 md:grid-cols-2 lg:grid-cols-3

### D. Component Library

**Navigation:**
- Transparent header with blur backdrop (backdrop-blur-md bg-cream/90)
- Logo: Playfair Display with script tagline
- Desktop: Horizontal menu with hover underline animations (gold line slides in from left)
- Mobile: Slide-in hamburger menu from right with stagger animation on menu items
- Sticky on scroll with subtle shadow appearance

**Hero Section:**
- Full-viewport height (min-h-screen) with parallax background image
- Overlay: gradient from transparent to dark brown at bottom (for text readability)
- Centered content with large hero text, subtitle, and dual CTAs
- Primary CTA: Gold button with hover lift effect
- Secondary CTA: Outline button with blurred background (backdrop-blur-sm bg-white/10)
- Scroll indicator at bottom with animated bounce

**Product Cards:**
- Rounded corners (rounded-2xl)
- Image with subtle zoom on hover (scale-105 transition)
- Overlay gradient on hover revealing "View Details" button
- Product name: Playfair Display, text-xl
- Price: Montserrat, gold color
- Description: truncated with "..." on card, full on detail page
- Shadow: shadow-lg hover:shadow-2xl transition

**Buttons:**
- Primary: Gold background, chocolate text, rounded-full, px-8 py-4
- Secondary: Chocolate background, cream text
- Outline: Border-2 with backdrop blur when on images
- Hover: Slight lift (translateY(-2px)) and shadow enhancement

**Forms (Contact Page):**
- Elegant input fields with bottom border only (minimalist)
- Focus state: Gold bottom border with smooth transition
- Labels: Float above on focus/filled
- Submit button: Full-width gold with loading animation
- Validation: Smooth error messages with slide-down animation

**Sections:**
- About Us: Two-column with image on left, story on right
- Menu: Tabbed categories (Cakes, Pastries, Custom Orders) with smooth transitions
- Testimonials: Carousel with fade transitions, customer photos in circular frames
- Footer: Three columns (About, Quick Links, Contact) with social icons

### E. GSAP Animations

**Page Load:**
- Hero elements: Staggered fade-in from bottom (0.3s delay between elements)
- Navigation: Slide down from top with fade-in

**Scroll Triggers:**
- Section headings: Fade in + slide up when 20% in viewport
- Product cards: Stagger animation (0.1s between each card)
- Images: Parallax scroll at 0.5 speed
- Stats/numbers: Count-up animation when visible
- Testimonials: Fade + scale in from 0.95 to 1

**Hover Interactions:**
- Product images: Zoom (1.05) + overlay fade-in
- Buttons: Lift + shadow enhancement
- Navigation links: Gold underline slides in from left (0.3s)

**Page Transitions:**
- Fade out current content (0.3s)
- Fade in new content with slight slide-up (0.5s)

## Images

**Hero Section:**
- Large, high-quality image of signature cake or bakery interior
- Professional food photography with warm lighting
- Image should showcase texture and craftsmanship
- Apply parallax effect (slower scroll than content)

**About Us:**
- Baker/owner portrait or bakery interior
- Natural, authentic photography

**Menu/Product Grid:**
- Square product shots (1:1 ratio) with consistent lighting
- Clean white or subtle cream background
- Show texture and detail (frosting, layers, toppings)

**Product Detail Page:**
- Main image: Large (2:1 ratio) hero shot
- Gallery: 3-4 additional angles in thumbnail strip below
- Zoom on hover or click for detail view

**Background Elements:**
- Subtle texture overlays (flour dust, marble patterns)
- Abstract shapes in gold as decorative accents

## Mobile Optimization

- Touch-friendly targets (min 44px)
- Simplified navigation with hamburger menu
- Single-column layouts on mobile
- Reduced animation complexity
- Optimized image sizes with lazy loading
- Swipe gestures for product galleries

## Special Touches

- Cursor trail effect with small gold particles on desktop (subtle)
- Smooth scroll behavior throughout
- Loading animation: Animated cake icon or "CC" monogram
- Micro-interactions: Button ripples, card lift on press
- Seasonal banner option (holidays, special offers)