# NaderNemati.github.io

Personal academic website of Nader Nemati, hosted with GitHub Pages at <https://nadernemati.github.io/>.

## Research identity and editorial guidelines

The website presents Biomedical AI & Algorithms at Turku PET Centre and doctoral research in Applied Mathematics at the University of Turku.

The five principal research interests are:

- Biomedical AI & Multimodal Learning
- Physiological Signal Analysis & Foundation Models
- Computational Medical Imaging & Motion Correction
- Predictive Modeling for Neurological & Cardiovascular Health
- Mathematical Modeling & Scientific Computing

Keep the homepage introduction, About section, research landscape previews, featured research, project descriptions, career notes and technical expertise consistent with these themes. Distinguish current biomedical applications from earlier methodological work in financial forecasting, maritime computer vision and privacy-preserving learning. Describe ongoing research and research interests as such; retain original publication titles, venues, dates, links and historical appointments without rewriting their factual record.

## Maintenance

- `index.html` contains the live page structure, styles, and interactive behavior, including the responsive research map and career timeline.
- Original institutional logos are stored in `assets/logos/`. Keep their proportions and colors intact; do not apply grayscale or silhouette filters.
- The header uses the University of Turku emblem cropped from its existing wordmark, with a square button matching the other profile buttons. The email link is intentionally wider.
- The research internship (June 2024–March 2025) uses the Turku PET Centre logo. The research assistantship (February–August 2026) and project researcher appointment (August 2026–present) use the University of Turku logo. Display one original logo per card.
- Career logo tiles use fixed dimensions. Hover and keyboard focus may highlight the card, but must not resize or zoom its logo.
- The full-width hero background fades into the About section's theme background. Keep the final gradient stop synchronized with the `--alt` color in both themes.

## Animated numerical portrait

The hero portrait is rendered from the original profile photograph (`photo_2026-12-10_15-09-30.jpg`) using a traced foreground mask, local luminance contrast enhancement and a high-key ice-blue-to-white palette. The design uses fine, closely spaced digits across the face and progressively larger digits and row spacing toward the shoulders. Sparse lower-edge digits dissolve into the background. Every digit occupies an independent, non-overlapping cell. The original photograph remains unchanged and is displayed if canvas rendering is unavailable.

The animation changes approximately 1.4% of digits every 1400 ms without moving their positions or altering their tones. It pauses when offscreen or in hidden tabs, respects reduced-motion preferences, and can be paused or resumed by clicking or keyboard-activating the portrait itself. No separate animation button is displayed. The renderer uses high-density canvas sampling and a soft, borderless dark background to isolate the portrait from the header photograph.

For maintenance, adjust the size progression, `intervalMs`, or `changeFraction` in the typographic portrait script in `index.html`. If replacing the source photograph, recalibrate its crop and foreground mask. Inspect the complete portrait at desktop and mobile widths, paying particular attention to facial recognition, digit spacing, size progression, and background separation.

## Visual regression checklist

Check desktop, tablet, and mobile layouts in dark and light mode: header-to-About transition, equal-sized profile buttons, email width, appointment-specific logos, SBU emblem fit, logo stability on hover/focus, and research map/navigation links.
