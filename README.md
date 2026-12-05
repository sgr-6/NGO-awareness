# InAmigos Foundation: Awareness Website

A responsive single-page website that raises awareness of the [InAmigos Foundation](https://inamigosfoundation.org.in/), an Indian NGO, and its work. It presents the foundation's mission, flagship projects and impact, and sends visitors to volunteer, donate or partner with it. Built with plain HTML, CSS and JavaScript, with no build step.

## Sections

| Section | Content |
| --- | --- |
| **Hero** | Tagline ("One Mission. Many Hands. One Cause.") and calls to action |
| **About** | The foundation's story and a "recognized & certified for transparency" trust strip |
| **Flagship Projects** | Six cards: Seva (food and clothing), Bachpanshala (children's education), Udaan (women's empowerment), Prakriti (tree plantation), Jeev (animal welfare), Vikas (skill development) |
| **Impact** | Animated counters (28 states, 200+ volunteers, 50,000+ lives impacted, 6 causes) that count up when scrolled into view |
| **From the Field** | Photo cards from recent drives |
| **Get Involved** | Volunteer (Google Form), donate (Razorpay link) and corporate partnership cards |
| **Footer** | Quick links, contact email and phone, social links |

## Features

- Responsive layout with breakpoints at 900 px and 480 px and a hamburger menu on small screens
- Count-up animation triggered with `IntersectionObserver`
- Accessibility pass: visible focus states, alt text on every image, checked colour contrast, and `prefers-reduced-motion` support
- Google Fonts: Playfair Display (headings) and Work Sans (body)

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
git clone https://github.com/sgr-6/NGO-awareness.git
cd NGO-awareness
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Deploy

`render.yaml` describes a Render **static site** (`inamigos-foundation-awareness`) that publishes the repository root with no build command. Connect the repo to Render as a Blueprint to deploy it. Any other static host works as well.

## Project structure

```
index.html          # all page sections
css/style.css       # layout, theme, responsive rules
js/script.js        # mobile nav toggle and impact count-up
assets/images/      # photos used in the hero, About and From the Field sections
render.yaml         # Render static-site config
```
