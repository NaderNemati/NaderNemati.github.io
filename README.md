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

The hero avatar is generated client-side from the original profile photograph (`photo_2026-12-10_15-09-30.jpg`). The canvas samples a fixed head-and-shoulders crop and foreground silhouette; digit positions, color and opacity encode the photograph's tonal structure. Only digit identities change, at a 1200 ms interval with approximately 1.8% of cells selected per tick. The original photograph is unchanged and remains the fallback if canvas rendering is unavailable.

The portrait is resolution-aware, pauses offscreen and in hidden browser tabs, respects the user's reduced-motion preference, and supports pause/resume by clicking the portrait itself or activating it with the keyboard. There is no separate visible animation button. The enlarged portrait uses a tighter face-centered crop and a high-key pale ice-blue-to-white tonal ramp with opacity-based facial shading on a softly faded dark backing. A pre-rendered atlas of ten measured monospaced digits at 32 tone levels ensures consistent spacing; each cell is rendered at integer device-pixel coordinates with padding to avoid clipping and neighboring-cell artifacts. To adjust animation speed or density, edit `intervalMs` or `changeFraction` in the numerical portrait script in `index.html`. If replacing the source photograph, recalibrate the crop and foreground mask to its dimensions.

## Visual regression checklist

Check desktop, tablet, and mobile layouts in dark and light mode: header-to-About transition, equal-sized profile buttons, email width, appointment-specific logos, SBU emblem fit, logo stability on hover/focus, and research map/navigation links.
