# lublu.bakery — Parisian Pastry Atelier & Visual Lookbook

A modern, ultra-luxurious, French-inspired visual showcase landing page designed for **lublu.bakery**.

## Design Philosophy & Atmosphere
- **Aesthetic**: Parisian pastry atelier lookbook, quiet luxury, minimalist, warm haute-couture.
- **Visual Focus**: Centered exclusively on editorial photography of golden crusts, flour dusting, open-crumb sourdough, and delicate laminated viennoiserie.
- **No Service Tiers**: Strictly editorial visual storytelling with poetic tasting notes and ingredients—no booking forms, consultation packages, or business tiers.

## Exact Color Palette & Styling System
- **Background / Canvas**: Clean porcelain white (`#FFFFFF`) & soft linen white (`#F8FAFC`)
- **Typography**: Deep midnight ink (`#0F172A`) for high-contrast titles; muted slate grey (`#64748B`) for micro-captions
- **Primary Accents & Buttons**: Dusty Parisian mauve/rose (`#cfb7c7`)
- **Soft Accents & Badges**: Subtle antique rose (`#b7a3ac`) for pill tags and metadata
- **Borders & Dividers**: Sheer translucent rose line work (`#cfb7c720` / `rgba(207, 183, 199, 0.125)`)

## Typography & Micro-Interactions
- **Headings**: High-fashion, high-contrast serif (*Cormorant Garamond*) with wide tracking and italic flourishes
- **Captions & Metadata**: Clean geometric sans-serif (*Inter*)
- **Micro-Interactions**: Smooth hover zoom (`scale-105`), subtle frosted glass nav (`backdrop-blur-md`), tactile button press, and an interactive Parisian Atelier Lightbox modal for high-res photo inspection.

## Page Architecture
1. **Sticky Header**: Translucent frosted navbar (`#F8FAFCdd`), circular brand avatar, wordmark `lublu.bakery`, and minimal `#cfb7c7` button: `"Follow @lublu.bakery"`.
2. **Editorial Hero Section**: Asymmetrical split screen.
   - **Left**: Minimal pill badge (`The Atelier • @lublu.bakery`), large heading (*lublu.bakery — Crafted for the Senses*), single-sentence intro to the daily bake, and 72-hr cold autolyse metadata.
   - **Right**: Tall portrait frame (`aspect-[4/5]`) featuring a macro shot of freshly baked golden laminated croissant with floating batch badge.
3. **The Daily Bake (Visual Featurette)**: Curated 2-column panoramic feature highlighting artisanal loaves (*Le Pain de Campagne Sauvage*, *Boule Rustique au Levain*, *Pain au Chocolat Grand Cru*, *L'Alvéolage Ouvert*) with brief poetic tasting notes and fine ingredients ribbons.
4. **Atelier Manifesto Interlude**: Quiet luxury quote celebrating patience, wild levain, and stone decks.
5. **Boutique Gallery & Lookbook**: Clean 3x3 square grid (`aspect-square`) with soft rounded corners (`rounded-2xl`), hover scaling, and full-screen Atelier Lightbox with keyboard navigation.
6. **Flagship Studio Details**: Marais atelier location, morning pull hours, and global inquiries.
7. **Minimalist Atelier Footer**: Fine 1px divider (`#cfb7c720`), circular monogram (`LB`), copyright, and `"Flagship Studio • Worldwide Shipping"`.

## Quick Start / How to View
Double-click `index.html` or serve it with any static web server:
```bash
# Using Python
python -m http.server 3000

# Or using Node
npx serve .
```
