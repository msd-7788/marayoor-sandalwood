# Design Guidelines: Marayoor Sandalwood Reserve Website

## Design Approach
**Reference-Based Approach** drawing inspiration from National Geographic's long-form storytelling, conservation organization sites (WWF, Conservation International), and interactive educational platforms. This approach balances scientific credibility with visual engagement for nature/conservation content.

## Core Design Principles
1. **Visual Storytelling**: Transform dense scientific content into an immersive journey
2. **Data Clarity**: Present complex statistics and research through intuitive visualizations
3. **Respectful Aesthetic**: Design that honors the cultural and ecological significance of the subject
4. **Progressive Disclosure**: Layer information depth without overwhelming users

---

## Typography System

**Font Families** (via Google Fonts CDN):
- Primary: 'Playfair Display' - Serif for headlines and section titles (elegant, editorial quality)
- Secondary: 'Inter' - Sans-serif for body text and UI elements (high readability)
- Accent: 'Space Mono' - Monospace for scientific data, chemical formulas, and statistics

**Type Scale**:
- Hero Title: text-6xl md:text-7xl lg:text-8xl, font-bold
- Section Headers: text-4xl md:text-5xl, font-bold
- Subsection Headers: text-2xl md:text-3xl, font-semibold
- Card Titles: text-xl md:text-2xl, font-semibold
- Body Text: text-base md:text-lg, leading-relaxed
- Captions/Meta: text-sm, font-medium
- Scientific Terms: text-base, font-mono (italic for Latin names)

---

## Layout System

**Spacing Primitives**: Use Tailwind units of **2, 4, 6, 8, 12, 16, 20, 24, 32**
- Micro spacing (within components): p-2, gap-4, space-y-6
- Component spacing: p-8, gap-8, my-12
- Section spacing: py-20 md:py-32, gap-16 md:gap-24
- Macro spacing (between major sections): my-24 md:my-32

**Grid System**:
- Container: max-w-7xl mx-auto px-6 lg:px-8
- Content sections: max-w-4xl mx-auto (for readability)
- Full-width sections: w-full with inner max-w-7xl
- Multi-column layouts: grid-cols-1 md:grid-cols-2 lg:grid-cols-3 for feature cards
- Asymmetric grids: 2/3 + 1/3 splits for content/sidebar layouts

---

## Component Library

### Navigation
- Sticky header with backdrop blur (backdrop-blur-lg)
- Logo + horizontal nav links (hidden on mobile)
- Hamburger menu for mobile with slide-in full-screen overlay
- Smooth scroll to section anchors
- Progress indicator showing scroll position through document

### Hero Section
**Large hero image** featuring the sandalwood forest landscape (full viewport height)
- Overlay gradient for text readability
- Centered content: main title + subtitle + dual CTA buttons
- Buttons with blurred backgrounds (backdrop-blur-md, no hover/active interactions)
- Scroll indicator animation at bottom
- Parallax effect on background image (subtle, 0.5 speed)

### Content Sections (11 major sections to cover all PDF content):

1. **Executive Summary** - Full-width with highlighted key statistics
2. **Botanical Profile** - Split layout with taxonomy cards + morphology diagrams
3. **Marayoor Terroir** - Geography visualization with rain-shadow illustration
4. **Hemiparasitic Nature** - Interactive diagram showing haustorium mechanism
5. **Phytochemistry** - Chemical compound visualization (α-santalol, β-santalol structure)
6. **Economic Value** - Market data cards with animated counters
7. **Threats: Disease & Smuggling** - Timeline visualization (1997-2003 crisis)
8. **Conservation Technology** - Grid of technology cards (solar monitoring, digital mapping)
9. **Community Programs** - Photo cards with Vana Samrakshana Samithis stories
10. **Legal Framework** - Document-style layout for Amendment Bill details
11. **GI Tag Initiative** - Call-to-action section with certification benefits

### Card Components
- **Stat Cards**: Large numbers with labels, icon (Heroicons), subtle shadow
- **Feature Cards**: Icon + title + description, hover lift effect (transform: translateY(-4px))
- **Info Cards**: Bordered, rounded-xl, padding p-8, gap-4 internal spacing
- **Image Cards**: Aspect-ratio-[3/2], object-cover, rounded-lg, caption overlay

### Data Visualizations
- **Timeline**: Horizontal scroll on mobile, vertical on desktop, milestone nodes
- **Statistics**: Animated number counters triggering on scroll
- **Charts**: Simple bar/line representations using div heights (no external libraries)
- **Comparison Tables**: Zebra striping, sticky headers, responsive horizontal scroll

### Interactive Elements
- Accordion panels for detailed scientific information (expandable sections)
- Image galleries with lightbox functionality
- Hover tooltips for scientific terms and chemical formulas
- Scroll-triggered animations (fade-in, slide-up) using Intersection Observer

### Icons
Use **Heroicons** (outline style) via CDN for:
- Navigation icons (menu, close, arrow-down)
- Feature icons (beaker for chemistry, shield for conservation, scale for legal)
- UI affordances (chevrons for accordions, external links)

---

## Animation Strategy

**Guiding Principle**: Purposeful, performance-conscious animations that enhance storytelling

**Hero Section**:
- Background image parallax (transform: translateY on scroll)
- Title fade-in with slight upward motion (0.8s delay)
- Subtitle cascade (1.2s delay)
- CTA buttons fade-in (1.6s delay)

**Scroll-Triggered Animations** (Intersection Observer):
- Section headers: fade-in + slide-up (translate-y-8 to 0)
- Stat numbers: Count-up animation from 0 to target value
- Cards: Stagger fade-in (0.1s delay between each)
- Images: Fade-in + scale (0.95 to 1)

**Hover States** (subtle, no distracting motion):
- Cards: Shadow depth increase + 4px upward lift
- Images: Slight scale (1.05) on hover
- Links: Underline slide-in effect

**Transitions**: All animations use ease-in-out curves, 300-600ms duration

**Performance**: Use CSS transforms and opacity only (GPU-accelerated), no layout-triggering properties

---

## Images

**Hero Image**: Full-width photograph of Marayoor sandalwood forest - ancient trees with dappled sunlight through canopy, misty morning atmosphere conveying mystique and natural beauty

**Section Images**:
- Sandalwood tree close-up (bark texture, foliage detail)
- Heartwood cross-section showing grain and color differentiation
- Geographic map illustration of Western Ghats rain-shadow
- Wildlife corridor diagram (elephant, gaur silhouettes)
- Community conservation photos (forest workers, VSS meetings)
- Historical archival images (Bourdillon era if available, or period-appropriate imagery)
- Modern surveillance technology (solar panels, monitoring equipment)

**Placement**: Each major section includes 1-2 supporting images, alternating left/right layout for visual rhythm

---

## Accessibility

- Maintain WCAG AA contrast ratios for all text
- Semantic HTML5 structure (header, nav, main, section, article, footer)
- ARIA labels for interactive elements and navigation
- Keyboard navigation support for all interactive components
- Focus indicators with outline offset
- Alt text for all images describing scientific/educational content
- Skip-to-content link for keyboard users
- Reduced motion media query support (disable animations for users with motion sensitivity)

---

## Responsive Behavior

**Breakpoints**:
- Mobile: base (< 768px) - Single column, stacked layout
- Tablet: md (768px+) - Two-column grids, larger typography
- Desktop: lg (1024px+) - Three-column grids, full design system
- Wide: xl (1280px+) - Maximum container width applied

**Mobile Optimizations**:
- Collapsible navigation
- Vertically stacked content cards
- Horizontal scroll for timeline on small screens
- Touch-friendly tap targets (min 44x44px)
- Reduced animation complexity

---

## Footer

Comprehensive footer including:
- About Marayoor Reserve brief
- Quick navigation links to all sections
- Contact information (Kerala Forest Department)
- Social media links (if applicable)
- Newsletter signup for conservation updates
- Trust badges (Government of Kerala, IUCN logos if authorized)
- Copyright and attribution
- Multi-column layout: 4 columns on desktop, stacked on mobile