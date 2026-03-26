================================================================
  NEURALFLOW — SaaS Landing Page Template
  Version 1.0 | Single File HTML Template
================================================================

Thank you for purchasing NeuralFlow SaaS Landing Page Template.
This is a premium, single-file HTML template built with pure
HTML5, CSS3, and Vanilla JavaScript. No frameworks. No dependencies.
No build tools required.

----------------------------------------------------------------
  WHAT'S INCLUDED
----------------------------------------------------------------

  neuralflow-landing.html   — Complete landing page (all-in-one)
  README.txt                — This documentation file

----------------------------------------------------------------
  HOW TO USE
----------------------------------------------------------------

  1. Open "neuralflow-landing.html" in any modern browser.
     (Chrome, Firefox, Safari, Edge — all supported)

  2. To edit content, open the file in any text editor:
     - VS Code (recommended)
     - Sublime Text
     - Notepad++
     - Even Windows Notepad works

  3. No installation required. No terminal. No npm.
     Just edit and open in browser — that's it.

----------------------------------------------------------------
  HOW TO CUSTOMIZE — COLORS
----------------------------------------------------------------

  All colors are defined as CSS Variables at the very top
  of the <style> block. Look for this section (around line 12):

      :root {
        --bg-primary:    #050810;   /* Main background */
        --bg-secondary:  #080d1a;   /* Secondary background */
        --teal:          #00FFD1;   /* Primary accent color */
        --orange:        #FF6B35;   /* Secondary accent color */
        --text-primary:  #F0F4FF;   /* Main text color */
        --text-secondary:#8892A4;   /* Subtitle text color */
      }

  To change the entire color scheme, simply update these
  6 variables. The whole page updates automatically.

  EXAMPLE — Blue accent theme:
      --teal:   #4F8EF7;
      --orange: #F7A24F;

  EXAMPLE — Purple accent theme:
      --teal:   #9B6DFF;
      --orange: #FF6DB0;

----------------------------------------------------------------
  HOW TO CUSTOMIZE — BRAND NAME & LOGO
----------------------------------------------------------------

  Step 1: Press Ctrl+H (Find & Replace) in your text editor
  Step 2: Find:    NeuralFlow
          Replace: YourBrandName
  Step 3: Save the file

  This will replace the brand name across the entire page
  including Navbar, Footer, Page Title, and Meta description.

----------------------------------------------------------------
  HOW TO CUSTOMIZE — TEXT CONTENT
----------------------------------------------------------------

  All copy (headlines, descriptions, feature text) is written
  in plain HTML. Use Ctrl+F to find specific text you want
  to change, then edit directly.

  Key sections to update for your client:

  HERO HEADLINE:
    Search for: "Your team deserves"
    Located inside: <span class="static">

  HERO SUBTEXT:
    Search for: "Stop managing work"
    Located inside: <p class="hero-sub">

  FEATURES (6 cards):
    Search for: "Adaptive AI Engine"
    Each feature card has: title, description, and tag

  PRICING:
    Search for: id="price-starter"
    Update the dollar amounts and plan names

  FOOTER TAGLINE:
    Search for: "AI-powered workflow intelligence"
    Located inside: <p class="footer-tagline">

----------------------------------------------------------------
  HOW TO CUSTOMIZE — TYPEWRITER PHRASES
----------------------------------------------------------------

  The hero section cycles through 3 animated phrases.
  To change them, find this line in the <script> section:

      const phrases = [
        'smarter workflows.',
        'faster delivery.',
        'less tool chaos.'
      ];

  Replace with your own phrases. You can add more items
  or reduce to 2. Keep each phrase short (3-5 words).

----------------------------------------------------------------
  HOW TO CUSTOMIZE — METRICS / NUMBERS
----------------------------------------------------------------

  The stats section shows animated count-up numbers.
  To change the target values, find elements like:

      <span class="count" data-target="99">0</span>
      <span class="count" data-target="340">0</span>
      <span class="count" data-target="12">0</span>

  Update the data-target attribute to your desired number.

  To change ring fill percentage, find:
      <circle ... data-value="99" .../>
  Update data-value (0 to 100) to control how full the ring appears.

----------------------------------------------------------------
  HOW TO DEPLOY — GITHUB PAGES (FREE HOSTING)
----------------------------------------------------------------

  Option A — GitHub Pages (Recommended, 100% Free):

    1. Go to github.com and create a free account
    2. Click "New Repository"
    3. Name it anything (e.g. "my-saas-template")
    4. Upload "neuralflow-landing.html" and rename it "index.html"
    5. Go to Settings → Pages → Branch: main → Save
    6. Your live URL: https://yourusername.github.io/my-saas-template

  Option B — Netlify (Drag & Drop, Free):

    1. Go to netlify.com → Sign up free
    2. Drag and drop your HTML file onto the dashboard
    3. Get instant live URL in under 60 seconds

  Option C — Vercel (Free):

    1. Go to vercel.com → Sign up free
    2. Import project → Upload file
    3. Deploy → Live URL ready

----------------------------------------------------------------
  FEATURES & INTERACTIONS (What's Built In)
----------------------------------------------------------------

  ✓  Custom animated cursor (dot + trailing ring)
  ✓  Page preloader with animated progress bar
  ✓  Sticky navbar with glassmorphism blur on scroll
  ✓  Mobile hamburger menu with slide animation
  ✓  Hero neural particle network (mouse-reactive)
  ✓  Typewriter headline effect (3 phrases)
  ✓  Magnetic CTA button (follows cursor)
  ✓  Floating dashboard card with live-style animations
  ✓  Infinite logo marquee (pauses on hover)
  ✓  Problem vs Solution split section
  ✓  6-card features grid with 3D mouse tilt effect
  ✓  How It Works animated timeline
  ✓  SVG progress ring animations (scroll triggered)
  ✓  Count-up number animations (scroll triggered)
  ✓  Security section with badge grid + shield animation
  ✓  Auto-rotating testimonials carousel with dot navigation
  ✓  Monthly/Yearly pricing toggle
  ✓  Animated gradient border on popular plan
  ✓  FAQ accordion with smooth height transition
  ✓  Particle burst effect on CTA section
  ✓  Email form with loading and success states
  ✓  Smooth scroll navigation
  ✓  Fully responsive (mobile, tablet, desktop)
  ✓  Noise texture overlay for depth
  ✓  Scroll-triggered reveal animations throughout

----------------------------------------------------------------
  BROWSER SUPPORT
----------------------------------------------------------------

  Chrome  90+   ✓ Fully supported
  Firefox 88+   ✓ Fully supported
  Safari  14+   ✓ Fully supported
  Edge    90+   ✓ Fully supported

  Note: Custom cursor is disabled on touch devices automatically.
  All animations degrade gracefully on older browsers.

----------------------------------------------------------------
  PERFORMANCE
----------------------------------------------------------------

  - Zero external JavaScript libraries
  - Zero npm dependencies
  - Zero build process required
  - Google Fonts loaded via CDN (2 font families)
  - Single HTTP request for fonts
  - Target Lighthouse score: 90+ Performance

----------------------------------------------------------------
  LICENSE
----------------------------------------------------------------

  This template is licensed for SINGLE END USE only.

  YOU MAY:
    ✓ Use this template for one client project
    ✓ Modify colors, text, images, and structure
    ✓ Deploy to any hosting platform
    ✓ Use for commercial client work

  YOU MAY NOT:
    ✗ Resell this template as-is to other buyers
    ✗ Include in a template bundle or marketplace listing
    ✗ Claim original authorship of the base template
    ✗ Give or share the source files with others

  For Extended License (resell rights), please contact us.

----------------------------------------------------------------
  SUPPORT
----------------------------------------------------------------

  Response time: Within 24–48 hours on business days.

  Before contacting support, please:
    1. Re-read this README carefully
    2. Test in Google Chrome first
    3. Make sure you are editing the correct file

  Common issues:

  Q: Fonts not loading?
  A: You need an internet connection. Fonts load from
     Google Fonts CDN. For offline use, download fonts
     from fonts.google.com and host them locally.

  Q: Animations not working?
  A: Open the file in Google Chrome. Some older browsers
     do not support CSS scroll-driven animations.

  Q: Cursor not showing?
  A: The custom cursor only appears on desktop devices.
     On mobile and tablet, the default cursor is used.

  Q: How do I add a real logo image?
  A: Replace the text logo in the navbar with:
     <img src="your-logo.png" alt="Logo" style="height:36px">

----------------------------------------------------------------
  QUICK CUSTOMIZATION CHECKLIST
----------------------------------------------------------------

  Before delivering to a client, make sure you have:

  [ ] Replaced "NeuralFlow" with client brand name
  [ ] Updated hero headline and subheadline
  [ ] Updated typewriter phrases to match the product
  [ ] Changed --teal and --orange CSS variables to brand colors
  [ ] Updated all 6 feature card titles and descriptions
  [ ] Updated pricing plan names and prices
  [ ] Updated testimonials with real or placeholder quotes
  [ ] Updated footer tagline and social media links
  [ ] Updated meta title and description (line 4–5)
  [ ] Tested on mobile device or browser DevTools
  [ ] Deployed to live URL for client preview

================================================================
  Built with care. Designed to convert. Good luck shipping.
================================================================
