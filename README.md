# The Dragon's Hoard – App Specification

This document refines the supplied master prompt for **The Dragon's Hoard**, a premium fantasy art print storefront. Use it as a ready-to-paste prompt or functional spec when instructing a code-generation AI to build the application.

---

## Product Overview
- **Name:** Default to "The Dragon's Hoard" (allow configuration for white-label deployments).
- **Tagline:** "Forge legendary art from your imagination."
- **Theme & Tone:** Luxe fantasy — deep crimsons, obsidian blacks, burnished golds, and emerald accents. Typography should feel arcane yet readable. Copy tone is adventurous, boutique, and treasure-inspired.
- **Goal:** Users upload an inspirational image, describe their desired transformation, generate AI-powered fantasy art variants, and purchase prints or digital downloads fulfilled via print-on-demand.

## Core Pages
1. **Landing / Marketing** – Hero showcasing shimmering fantasy artwork, "Upload → Enchant → Claim" steps, rotating carousel of sample dragon- and treasure-themed pieces, trust badges (secure checkout, museum-grade prints), FAQ, CTA "Begin Your Quest".
2. **Create** – Upload panel, prompt input, themed suggestion chips ("Draconic", "Runic", etc.). Include a "Gemforge Prompt" helper that rewrites prompts into structured commands.
3. **Results Gallery** – Masonry grid of generated art (4–8 variations). Hover actions: View, Remix, Upscale, Add to Vault (cart).
4. **Product Detail** – Size/material selector with fantasy-inspired naming ("Wyrmhide Canvas", "Mythril Frame").
5. **Checkout** – Embedded checkout with Stripe; buyers redirected to POD confirmation when needed.
6. **Account / Vault** – Order history, downloadable assets, remaining generation credits.

## Flow & Features
- **Upload:** Accept JPG/PNG/WebP up to 25 MB. Display parchment-style preview frame. Enforce fantasy-friendly policy (no modern logos/celebrities).
- **Describe:** Prompt textarea with live suggestions. Chips inject descriptors like `ancient runes`, `ember-lit cavern`, `opal shimmer`.
- **Generate:** Call pluggable ImageGen API. Default stack uses **Stability AI Stable Diffusion XL** via hosted API. Submit `{reference_image, prompt, negative_prompt, size, guidance, seed}`. Show progress with "Summoning" status.
- **Refine:** Offer Remix (edit prompt), Upscale (4k target), In-paint/Out-paint if API supports. Label buttons "Rescribe", "Enchant Further".
- **Buy:** On selection, upload full-res image to **AWS S3** (private). Create product via **Printful** (POD) with curated SKUs: `Fine Art Giclée`, `Gallery Canvas`, `Framed Poster`. Offer optional digital download via Stripe Checkout session.
- **Deliver:** Store final asset metadata, email confirmation with order details, unlock download in user vault after purchase.

## Tech Stack Targets
- **Frontend:** Next.js + React, Tailwind CSS with shadcn/ui. Apply custom theme tokens for The Dragon's Hoard palette.
- **Backend:** Next.js API routes (Node 18). Structured adapters for ImageGen and POD providers.
- **Storage:** AWS S3 (or compatible) for uploads & generated assets.
- **Database:** PostgreSQL via Prisma.
- **Auth:** NextAuth with Email magic links plus optional Google OAuth.
- **Payments:** Stripe (credit packs + checkout for physical/digital products).

## UI Requirements
- Responsive, keyboard-first, accessible color contrast.
- Dragon-scale inspired background textures kept subtle to maintain readability.
- Results gallery uses shimmering hover outline (#D4AF37).
- Watermark previews with "Dragon's Hoard" sigil until purchase.

## Smart Suggestion Pools
Reuse and extend supplied lists with fantasy-focused additions:
- **Styles:** Hyper-realistic, Conceptual, Abstract, Surreal, Minimalist, Impressionist, Expressionist, Pop Art, Cubist, Futurist, Brutalist, Cyberpunk, Vaporwave, Editorial Photoreal, Cinematic, Low-Poly, Flat Illustration, Watercolor, Ink/Line Art, Oil Painting, Pastel, Charcoal, Ukiyo-e, Collage, Mixed Media, Baroque Fantasy, Dark Academia, High Fantasy, Sword & Sorcery.
- **Movements:** Renaissance, Baroque, Romanticism, Realism, Post-Impressionism, Symbolism, Art Nouveau, Bauhaus, Constructivism, Dada, Surrealism, Abstract Expressionism, Heroic Fantasy.
- **Mediums:** Oil, Acrylic, Gouache, Watercolor, Ink, Charcoal, Pastel, Spray Paint, Digital Matte Painting, Vector, 3D Render, Woodcut, Enamel, Fresco.
- **Moods:** Serene, Whimsical, Dramatic, Melancholic, Playful, Mystical, Uplifting, Gritty, Dreamlike, Majestic, Foreboding.
- **Lighting:** Golden Hour, Volumetric, Rim-lit, Neon Glow, Film Noir, Overcast Diffused, Backlit Silhouette, Studio Softbox, Dragonfire Glow, Moonlit.
- **Color Palettes:** Monochrome, Duotone, Pastel, High-Contrast, Earth Tones, Neon, Complementary, Analogous, Obsidian & Gold, Ember & Amethyst.
- **Composition:** Rule of Thirds, Centered Portrait, Wide Cinematic, Macro Close-up, Bird’s-Eye, Isometric, Negative Space, Monumental Vista.
- **Artist Inspirations:** Prioritize public domain masters (Van Gogh, Monet, Hokusai, Rembrandt, Degas, Rousseau, Klimt, Mucha, Hilma af Klint, Seurat, Renoir). Conditionally expose modern icons (Picasso, Matisse, Dalí, Frida Kahlo, Georgia O’Keeffe, Magritte, Basquiat, Haring, Kusama, Banksy) based on provider/legal policies. Add "Frank Frazetta-inspired" and "Boris Vallejo-inspired" only if licensing permits.

## Prompt Builder
- Title the helper **"Gemforge Prompt"**.
- Structured output:
  ```
  SUBJECT: <focus of transformation>
  STYLE: <style tokens>
  MEDIUM: <medium>
  MOOD: <mood>
  LIGHTING: <lighting>
  COLOR PALETTE: <palette>
  COMPOSITION: <composition>
  ARTIST INSPIRATION: <artist tokens>
  QUALITY: ultra-detailed, high-resolution, 300 dpi print-ready
  NEGATIVE: low-res, blurry, artifacts, extra fingers, distorted faces, watermarks, text
  ```
- Final prompt template:
  ```
  "Transmute the uploaded image by emphasizing {subject}. Render in {style_tags} as {medium}, with a {mood} aura, {lighting} illumination, and a {palette} palette, composed as {composition}. Inspired by {artist_refs if allowed}. Ultra-detailed, print-ready (300 dpi)."
  Negative: {negative_list}
  Size: {width}x{height}
  Guidance: {guidance_scale}
  Seed: {seed or null}
  ```
- Default negative prompts: `low-res, blurry, noisy, overexposed, watermark, text, logo, distorted anatomy, extra fingers, extra limbs, missing limbs, deformed, cropped faces, artifacts`.

## Pricing & Monetization
- **Starter Cache:** 5 free "summons" (image generations) on signup.
- **Adventurer Tier:** $12/month for 30 summons + 10% discount on prints.
- **Dragonlord Tier:** $29/month for 100 summons, priority generation queue, free shipping vouchers quarterly.
- **Ala carte:** Additional credit packs (10 for $8, 25 for $18). Margin added to POD base cost.

## Legal, Safety, & Compliance
- Users must confirm rights to uploaded art. Automatic rejection for modern trademarks, celebrities, explicit content, or policy violations.
- Filter artist options dynamically based on provider restrictions (particularly for living artists and trademarked styles).
- Watermark previews; only paying customers receive full-res downloads. Provide color variance disclaimer (prints may differ slightly).
- Terms of Service, Privacy Policy, and Refund Policy reflect boutique art positioning and compliance with Stripe and Printful requirements.

## QA & Telemetry
- Track generation latency, prompt selections, conversion funnel (upload → purchase).
- Log suggestion usage to optimize chip ordering (A/B testing).
- Include error tracking (Sentry) and structured logging.

## Deliverables
- Frontend components: suggestion chips, prompt builder, gallery, vault/cart, pricing table, themed hero sections.
- Backend routes with mock adapters for Stable Diffusion XL and Printful (switchable via env vars).
- Seed assets: curated fantasy artwork placeholders (12), example prompts (10) emphasizing dragons/treasure, default suggestion lists above.
- Documentation: `docs/API.md`, `docs/DEPLOYMENT.md`, `.env.example` with all required keys, admin onboarding guide for managing SKUs.

Use this specification as the foundation when prompting a code-generation assistant to build **The Dragon's Hoard** experience.
