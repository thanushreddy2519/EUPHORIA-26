EUPHORIA '26 — Annual National Cultural Festival Website

A responsive, modern, single-page event website for EUPHORIA '26: Neon Odyssey, the 14th National Annual Cultural Fest of Apex Institute of Technology & Arts. Built entirely with pure HTML5 and CSS3—with zero JavaScript dependencies.

🌟 Key Features

Zero-JavaScript Interactivity:

Mobile Drawer Navigation: Powered by the CSS checkbox hack (#nav-toggle:checked) with animated hamburger-to-close icon transitions.

3-Day Interactive Schedule: Pure CSS radio-button tabs (#tab-day1, #tab-day2, #tab-day3) switching smoothly between daily timelines.

Registration Confirmation Modal: Uses the CSS :target pseudo-class (#reg-success) to display an instant E-Pass & QR code preview upon form submission.

FAQ Accordion: Built with native semantic HTML5

elements with custom animated +/- icons.
Cyber-Neon Glassmorphic Design:

Dark mode aesthetic (#070611) accented with neon purple, cyan, pink, and amber gradients.

Backdrop blur glassmorphism on navigation headers, stat bars, and modal overlays.

Ambient floating glow blobs and subtle micro-animations (@keyframes).

Fully Responsive Layout:

Fluid typography using CSS clamp().

Adaptive CSS Grid and Flexbox layouts tailored for desktop, tablet (< 1024px), mobile (< 768px), and compact screens (< 480px).

📁 Project Structure

euphoria-26/ ├── index.html # Complete semantic HTML5 markup and structure ├── style.css # Master CSS3 stylesheet, variables, animations, and media queries └── README.md # Project documentation

📑 Page Sections

Fixed Navigation Header: Brand logo, smooth-scroll anchor links, mobile slide-out menu, and primary CTA button.

Hero Section: Festival badge, gradient title (Neon Odyssey), event metadata pills (dates, venue, ₹5,50,000+ prize pool), CTAs, and live festival stats bar.

About & Theme: Festival legacy, key highlights (Kohinoor Cup, Celebrity Jury, Food & Flea Carnivàle), and 2026 theme showcase.

Flagship Competitions: 6-card grid covering Music (Crescendo), Dance (Footloose), Fashion (Panache), Dramatics (Awaaz), Fine Arts (Kala Drishti), and Gaming/Literary (CyberClash & Verbal Kombat).

3-Day Schedule: Tabbed timeline itinerary for Day 1 (Ignition), Day 2 (Rhapsody), and Day 3 (Grand Finale).

Star Nights & Jury: Headliner artist cards (DJ Zenora, The Lost Echoes, Rayaan Sen & Ensemble) and distinguished guest judges.

Venue & Campus Guide: Campus highlights, metro/shuttle transit guide, interactive zone breakdown (Zones A–E), and GPS coordinates.

Passes & Online Registration: 3-tier pass comparison (Student Visitor, All-Access Participant, VIP Fan Experience), full registration form, and instant E-Pass modal.

FAQs & Sponsors: Expandable accordion for event rules and sponsor tier showcase.

Footer: Quick links, rulebook shortcuts, control room emergency contacts, and social links.

🚀 Getting Started

Clone or Download the project files (index.html and style.css) into the same directory.

Clean Up Redundant Styles (Optional):

If using style.css externally, remove the inline <style>...</style> block inside index.html so the page loads cleanly from .

You can also remove the unused @import font line at the top of style.css, as index.html already imports Space Grotesk and Outfit via .

Run Locally: Open index.html directly in any modern web browser (Chrome, Firefox, Safari, Edge) or serve it using a local development server like VS Code Live Server.

🎨 Customization

All colors, gradients, fonts, border radii, and shadows are controlled via CSS Custom Properties at the top of style.css:

:root { --bg-dark: #070611; --neon-purple: #9333ea; --neon-cyan: #06b6d4; --neon-pink: #ec4899; --neon-amber: #f59e0b; --font-heading: 'Space Grotesk', system-ui, -apple-system, sans-serif; --font-body: 'Outfit', system-ui, -apple-system, sans-serif; }

Edit these variables to quickly re-theme the entire website for future editions of the festival.

📄 Credits & Attributions

Typography: Google Fonts (Space Grotesk & Outfit)

Photography: Unsplash (Event, co
