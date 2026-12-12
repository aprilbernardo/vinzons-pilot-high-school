VINZONS PILOT HIGH SCHOOL WEBSITE - Web Systems Final Output
=============================================================

FILES (5 pages)
  index.html           - Home: banner, stats, about, SHS strands, news, Husay Sining video
  about.html           - About: history, timeline, name, campus and facilities
  activities.html      - Achievements, organizations, events
  administration.html  - Faculty photo, officials table, coaches, core values
  contact.html         - Contact info, message form, Google Map
  style.css            - One stylesheet for all pages (responsive)
  images/              - All pictures in WebP format
  videos/              - Husay Sining 2026 highlights video (mp4)

HOW TO OPEN
  Open the folder in VS Code, then double-click index.html
  (or use the Live Server extension).

TO DO BEFORE SUBMITTING
  1. To change a picture, replace the file in the images folder and keep
     the SAME file name (example: campus.webp) so nothing breaks.
  2. Replace [Your Name] in the footer of every page.

DESIGN FEATURES (all plain CSS, no JavaScript)
  - Colors are saved as CSS variables in :root (--blue, --navy, --gold).
  - Sticky header: position: sticky keeps the menu on top while scrolling.
  - On phones the menu wraps onto 2 centered lines (flex-wrap: wrap).
  - Cards lift up on hover using transform and transition.
  - Every <img> has alt text describing the picture (for accessibility).
  - The contact form uses action="mailto:" so it opens the email app.

HOW THE MOBILE VERSION WORKS
  - <meta name="viewport"> in every page makes phones use the real screen width.
  - style.css has two @media rules at the bottom:
      max-width 900px  -> tablet: logo on top, menu wraps below, cards 2 per row
      max-width 600px  -> phone: text and picture stack, cards 1 per row
  - img { max-width: 100% } stops pictures from overflowing the screen.
