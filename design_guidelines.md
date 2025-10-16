# AI Video Generation Platform - Design Guidelines

## Design Approach: Reference-Based (Hybrid AI Creation Tools)

**Primary References:** Linear (interface clarity), RunwayML (AI generation UX), Notion (content organization)

**Rationale:** This creative AI platform requires a sophisticated balance - clean, minimal interfaces that don't distract from the generated content, while maintaining an innovative, cutting-edge aesthetic befitting AI technology. The design should feel premium, trustworthy, and inspire creative confidence.

---

## Core Design Elements

### A. Color Palette

**Dark Mode (Primary):**
- Background Primary: `240 10% 8%` (Deep charcoal)
- Background Secondary: `240 8% 12%` (Elevated surfaces, cards)
- Background Tertiary: `240 6% 16%` (Hover states, subtle elevation)
- Text Primary: `0 0% 95%` (Crisp white for headings)
- Text Secondary: `240 5% 65%` (Muted for body text)
- Border Subtle: `240 10% 18%` (Dividers, card borders)

**Brand Colors:**
- Primary: `265 95% 65%` (Electric violet - AI/innovation)
- Primary Hover: `265 95% 58%`
- Success: `142 76% 45%` (Generation complete)
- Warning: `38 92% 50%` (Processing status)

**Model-Specific Accents:**
- KLING: `200 95% 60%` (Cyan blue)
- SORA: `330 85% 65%` (Vibrant pink)
- VEO: `150 80% 55%` (Emerald green)

**Light Mode:**
- Background: `0 0% 99%`
- Surface: `0 0% 100%`
- Text: `240 10% 10%`
- Border: `240 6% 90%`

### B. Typography

**Font Families:**
- Primary: Inter (clean, modern, excellent readability)
- Headings: Cal Sans or Satoshi (slightly display, creative edge)
- Mono: JetBrains Mono (for technical elements, API keys)

**Scale:**
- Hero/Display: `text-5xl md:text-6xl lg:text-7xl` (font-bold, tracking-tight)
- H1: `text-4xl md:text-5xl` (font-bold)
- H2: `text-3xl md:text-4xl` (font-semibold)
- H3: `text-2xl` (font-semibold)
- Body Large: `text-lg` (leading-relaxed)
- Body: `text-base` (leading-relaxed)
- Small: `text-sm` (leading-normal)
- Caption: `text-xs` (text-secondary, tracking-wide uppercase)

### C. Layout System

**Spacing Primitives:** Use Tailwind units of **2, 4, 6, 8, 12, 16, 20, 24** for consistency
- Component padding: `p-4, p-6, p-8`
- Section spacing: `py-12, py-16, py-20, py-24`
- Grid gaps: `gap-4, gap-6, gap-8`
- Margins: `mb-2, mb-4, mb-6, mb-8`

**Container System:**
- Max width: `max-w-7xl` (main content)
- Dashboard: `max-w-[1400px]` (wider for video grid)
- Form width: `max-w-2xl` (centered forms)
- Padding: `px-4 md:px-6 lg:px-8`

**Grid Structure:**
- Video gallery: `grid-cols-1 md:grid-cols-2 lg:grid-cols-3`
- Generation options: `grid-cols-1 lg:grid-cols-2` (form + preview)
- Model selection: `grid-cols-1 sm:grid-cols-3` (three AI options)

### D. Component Library

**Navigation:**
- Top navbar: Glass-morphism effect (`backdrop-blur-xl bg-background/80 border-b`)
- Logo: Brand icon + wordmark (left aligned)
- Navigation links: Minimal, text-only with subtle underline on hover
- User menu: Avatar with dropdown (right aligned)
- Mobile: Hamburger menu with slide-in panel

**Hero Section (Landing):**
- Full viewport height (`min-h-screen`) with gradient overlay
- Animated background: Subtle particle effect or morphing gradient
- Headline: Bold display typography, split into lines for impact
- Subheadline: Larger body text explaining core value
- Dual CTAs: Primary "Start Creating" + Secondary "View Examples"
- Model badges: Pills showing "KLING • SORA • VEO" with subtle glow

**Video Generation Interface:**
- Input panel: Left/top - Textarea for prompt, image upload area
- Model selector: Three-column grid with cards showing model name, icon, and brief description
- Active model: Highlighted with brand color border and subtle glow
- Parameters: Collapsible panel for advanced settings (duration, aspect ratio)
- Generate button: Large, prominent, full-width with loading animation

**Video Display Cards:**
- Aspect ratio: 16:9 video thumbnail
- Overlay: Gradient overlay on hover revealing actions (download, delete, share)
- Metadata: Model badge, timestamp, generation parameters
- Status indicator: Processing (pulsing), Complete (success color), Failed (error)
- Play button: Centered, glass-morphic circle on thumbnail

**Video Player Modal:**
- Full-screen overlay with dark backdrop (`bg-black/90`)
- Video centered with max-width constraints
- Controls: Play/pause, timeline, volume, fullscreen, download
- Metadata sidebar: Generation details, prompt used, model info
- Close button: Top-right, prominent

**User Dashboard:**
- Sidebar navigation: Collapsed on mobile, persistent on desktop
- Main content: Video grid with filters (All, KLING, SORA, VEO, Favorites)
- Empty state: Illustration + "Generate your first video" CTA
- Stats cards: Total videos, Processing, Storage used (if applicable)

**Forms & Inputs:**
- Text areas: Dark background with subtle border, focus state with primary color
- File upload: Drag-drop zone with dashed border, preview on upload
- Buttons: Primary (filled), Secondary (outline with backdrop blur on images), Ghost (text-only)
- Toggle switches: For settings, smooth animations
- Select dropdowns: Custom styled with smooth reveal

**Authentication:**
- Split layout: Form on left, visual/benefits on right
- Social login: Google, GitHub buttons with icons
- Minimal fields: Email/password with show/hide toggle
- Inline validation: Real-time feedback with icons
- Loading states: Subtle spinner replacing button text

**Status & Feedback:**
- Toast notifications: Top-right, slide-in animation, auto-dismiss
- Progress bars: Smooth gradient fill for generation progress
- Skeleton loaders: For video thumbnails while loading
- Error states: Inline messages with retry options

### E. Animations

**Sparingly Used:**
- Page transitions: Subtle fade (200ms)
- Card hover: Scale (1.02) + shadow increase (300ms ease-out)
- Button click: Scale down (0.98) + ripple effect
- Video generation: Progress bar fill with glow effect
- Modal open/close: Scale + fade (250ms)
- Toast appear/dismiss: Slide + fade (300ms)

**NO excessive scroll animations or parallax effects**

---

## Images

**Hero Background:**
Large, high-quality gradient mesh or abstract AI-generated pattern. Consider a dark cosmic/neural network theme with subtle animation. Overlay with gradient (`from-background/90 via-background/70 to-background`) for text readability.

**Dashboard Empty State:**
Illustration showing video creation concept - abstract shapes, play button, AI elements. Style: Minimal, monochromatic with primary color accent.

**Model Selection Cards:**
Each AI model (KLING, SORA, VEO) needs an icon or abstract visual representing its capabilities. Use geometric shapes in model accent colors.

**Example Gallery (Landing):**
Grid of sample AI-generated video thumbnails showcasing platform capabilities. 6-9 diverse examples (landscapes, portraits, abstract, etc.). Use actual generated content or high-quality placeholders.

**Feature Sections:**
- Text-to-Video: Abstract representation of text transforming to motion
- Image-to-Video: Image becoming animated
- Multi-Model: Three distinct visual styles side-by-side

All images should maintain dark aesthetic, high contrast, and support the futuristic AI brand positioning.