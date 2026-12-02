# Karthik's Portfolio

A responsive, single-page developer portfolio showcasing AI/ML and Generative AI projects.

**Live site:** [https://karthik-0211.github.io/portfolio-/](https://karthik-0211.github.io/portfolio-/)

**Built with:** HTML5 · CSS3 · JavaScript

---

## Overview

This repository contains the source for my personal portfolio website. It introduces who I am, lists my technical skills, and highlights selected projects in AI, machine learning, and LLM-powered automation, with direct links to each repository and my resume.

The site is built with plain HTML, CSS, and vanilla JavaScript. There is no framework, no build step, and no dependencies, so it loads fast and can be hosted anywhere static files are served.

## Features

- **Dark, gradient-accented UI** with a cyan-to-violet theme defined through CSS custom properties
- **Typed intro animation** cycling through role titles in the hero section
- **Animated background** combining a floating particle canvas and soft glow effects
- **Data-driven project cards** rendered from a single JavaScript array, so adding a project is a one-object change
- **Responsive layout** using CSS Grid and Flexbox, with a breakpoint for tablets and mobile
- **Sticky navigation** with smooth-scroll anchors to each section
- **Downloadable resume** served directly from the repository
- **Auto-updating footer year**

## Sections

| Section | Description |
| --- | --- |
| **Hero** | Introduction, animated role titles, and resume / projects call-to-action |
| **About** | Short summary of my focus on LLM-based automation and scalable AI solutions |
| **Technical Skills** | Python, Machine Learning, Generative AI, Prompt Engineering, Google Gemini, OpenRouter API, n8n, JavaScript, REST APIs, SQL, Git & GitHub |
| **Projects** | Featured work, listed below |
| **Contact** | Email and LinkedIn |

## Featured Projects

| Project | Summary | Stack |
| --- | --- | --- |
| [AI-Powered Email Summarizer](https://github.com/karthik-0211/email-summarizer-workflow) | Monitors Gmail and uses an LLM to produce structured summaries with urgency detection and real-time notifications | Google Gemini, n8n, JavaScript, APIs |
| [AI Daily Morning Briefing](https://github.com/karthik-0211/AI-Morning-Briefer-) | Aggregates weather and tech news, summarizes it with LLMs, and sends a formatted HTML email on a schedule | OpenRouter, n8n, NewsAPI, Gmail API |
| [Spam Email Detection](https://github.com/karthik-0211/spam-email-detection-ML-) | Naïve Bayes classifier with text preprocessing for spam detection | Python, scikit-learn, NLP |
| [Movie Recommendation System](https://github.com/karthik-0211/Movie-Recommendation-System) | Recommendation engine based on user similarity and preference patterns | Python, Recommender Systems |

More projects are on my [GitHub profile](https://github.com/karthik-0211).

## Tech Stack

- **Markup:** HTML5
- **Styling:** CSS3 (custom properties, Grid, Flexbox, backdrop-filter, keyframe animations)
- **Scripting:** Vanilla JavaScript (DOM manipulation, Canvas API, `requestAnimationFrame`)

## Project Structure

```
portfolio-/
├── index.html    # Page markup, project data, and all JavaScript
├── style.css     # Theme variables, layout, and animations
├── photo.jpg     # Profile image
├── resume.pdf    # Downloadable resume
└── README.md
```

## Getting Started

No installation is required.

```bash
# Clone the repository
git clone https://github.com/karthik-0211/portfolio-.git
cd portfolio-

# Option 1: open the file directly
open index.html          # macOS
xdg-open index.html      # Linux
start index.html         # Windows

# Option 2: serve it locally
python -m http.server 8000
# then visit http://localhost:8000
```

## Customization

**Add or edit a project.** Open `index.html` and add an object to the `projects` array:

```js
{
  title: "Project Name",
  desc: "One or two sentences on what it does.",
  tags: ["Python", "LLM"],
  link: "https://github.com/karthik-0211/your-repo"
}
```

**Change the theme.** Edit the variables at the top of `style.css`:

```css
:root {
  --accent1: #00bcd4;
  --accent2: #8b5cf6;
  --bg: #0a0a0f;
}
```

**Update the typed titles.** Edit the `phrases` array in the script block of `index.html`.

## Deployment

The site is static and deploys to any static host.

**GitHub Pages:** go to *Settings → Pages*, select the `main` branch and the `/ (root)` folder, and save. The site will be available at `https://karthik-0211.github.io/portfolio-/`.

Netlify and Vercel also work with no configuration. Point them at the repository root and leave the build command empty.

## Contact

- **Email:** [gudakarthikreddy2005@gmail.com](mailto:gudakarthikreddy2005@gmail.com)
- **LinkedIn:** [Guda Karthik Reddy](https://in.linkedin.com/in/guda-karthik-reddy-a8558b302)
- **GitHub:** [@karthik-0211](https://github.com/karthik-0211)

---

© Guda Karthik Reddy
