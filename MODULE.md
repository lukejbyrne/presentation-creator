# Module 7: Presentation Creator

## What You'll Build

A presentation system you control entirely by talking to Claude Code. It outputs a single HTML file with slide navigation, built-in drawing tools, and a teleprompter -- no PowerPoint, no Keynote, no dependencies.

## What It Does

- **Slide navigation** with arrow keys, spacebar, dot indicators, and touch/swipe support
- **Drawing tools** built into the toolbar: pen (Q), rectangle (W), arrow (E), eraser (R), clear all (Esc) -- all drawn in coral, auto-cleared on slide change
- **Slide counter** top-right showing current position (e.g. "3 / 12")
- **Dot navigation** at bottom center -- click any dot to jump to that slide
- **Teleprompter mode** on slide 0 -- a denser script view for the presenter that never gets screen-shared
- **Dark theme** with coral/orange accents, Instrument Serif headlines, Manrope body text, DM Mono labels
- **Step reveals** -- cards, checklist items, stats, and timeline items fade in one at a time on arrow press
- **16 slide types** -- title, statement, feature cards, comparison, checklist, code block, pipeline, stat grid, stat row, layer list, timeline, split layout, quote block, transition, hook opener, CTA
- **Grain texture overlay** and subtle fade + slide-up transitions between slides
- **Zero dependencies** -- just Google Fonts loaded via CDN

## Get It Running (2 minutes)

1. Clone the repo:
   ```
   git clone https://github.com/your-username/claude-slideshow.git
   cd claude-slideshow
   ```
2. Open `template.html` in your browser. That's it. No build step, no npm install, no server.
3. Use arrow keys to navigate, press Q/W/E/R to draw on slides, Esc to clear.

The template includes three example slides (title, bullet list, comparison) so you can see the system working immediately.

## Make It Yours (15 minutes)

### Replace slide content

Open `template.html` and edit the HTML inside each `<div class="slide">`. Each slide is self-contained -- copy the type you need, paste it, change the text.

### Change the theme

All colors live in CSS variables at the top of the file:

```css
:root {
  --bg: #0c0c0b;        /* background */
  --cream: #fef8ea;      /* text */
  --coral: #e85d4a;      /* primary accent */
  --orange: #f4a261;     /* secondary accent */
  --card-bg: #161615;    /* card background */
}
```

Swap these values to match your brand.

### Change fonts

Replace the Google Fonts link and update the `--font-display`, `--font-body`, and `--font-mono` variables.

### Add slides

Copy any slide block from the template, change `data-slide` to the next number, and add your content. The slide counter and dot navigation update automatically.

### Follow the design rules

Read `STYLE-GUIDE.md` for the full set of rules:
- One idea per slide. If you need two ideas, make two slides.
- Headlines max 6-7 words. Longer means split it.
- Subtitles: one line, one idea. Never two sentences.
- Bold coral on key differentiating words (not every slide).
- Underline sparingly -- max 1-2 words per slide.
- Never combine underline + italic + bold on the same word.
- Cards are earned -- only use when you have 2-3 genuinely parallel things.
- No gradients, no drop shadows, no hover effects.

## Change It With Claude Code

The fastest way to build a presentation is to talk to Claude Code. Here are prompts that work:

### Quick generation

```
Create a 10-slide presentation about [topic] using the template in template.html.
Follow the style guide in STYLE-GUIDE.md. Use statement slides for pacing,
feature cards only when I have parallel items, and end with a CTA slide.
```

### The 7-step prompt sequence (from PROMPTS.md)

For polished results, work through these steps in order:

1. **Set the foundation** -- "I'm making a presentation about [topic]. Here's my script. Let's agree on style and content."
2. **Define the style** -- "Read my brand kit and these example screenshots. I like this style."
3. **Agree on the slide plan** -- List every slide with its type and exact content. Default to statement slides. Cards are the exception.
4. **Iterate on emphasis** -- "Use underline/bold/italic only where it makes sense. Bold coral on key differentiators, underline sparingly."
5. **Add drawing tools** -- "Add drawing tools: pen (Q), rectangle (W), arrow (E). All drawn in coral. Include a clear button (Esc)."
6. **Add eraser** -- "Add eraser functionality -- hotkey R. Hold click and drag to erase."
7. **Save as template** -- "Save this as my slideshow style with a template, style guide, and prompt list."

### Other useful prompts

- "Add a slide between slides 3 and 4 that shows a comparison between X and Y"
- "The cards on slide 5 feel cramped -- switch to a bullet list instead"
- "Add speaker notes as HTML comments above each slide"
- "Change to a light theme -- white background, dark text, keep the coral accent"
- "Add a print stylesheet so I can export to PDF from the browser"
- "Add slide transitions with a crossfade effect"
- "Make the dot navigation bigger for touch screens"

### The workflow (from WORKFLOW.md)

For a complete production process, follow these 7 stages:

1. **Angle & Hook** -- nail the one fact or reveal that anchors the presentation
2. **Slide List** -- write the sequence as a bullet list with slide types (no HTML yet)
3. **First Build** -- copy from template, fill with real content, don't perfect yet
4. **Viewer Pass** -- read every slide as someone who might click off
5. **Simplification Pass** -- cut first, then fix, don't add anything
6. **Visuals Pass** -- replace placeholders, check every slide has a visual anchor
7. **Final Check** -- run the style guide checklist, test drawing tools, ship it

## Put It Online (5 minutes)

### Option 1: Netlify (drag and drop)

1. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag your HTML file (or a folder containing it) onto the page
3. Done. You get a shareable URL like `your-presentation.netlify.app`

Rename the file to `index.html` first so Netlify serves it at the root URL.

### Option 2: GitHub Pages

1. Push your HTML file to a GitHub repo
2. Go to Settings > Pages > Source: main branch
3. Your presentation is live at `username.github.io/repo-name`

### Option 3: Vercel

1. Install Vercel CLI: `npm i -g vercel`
2. Run `vercel` in the folder with your HTML file
3. Follow the prompts. Live URL in seconds.

The presentation is a single file with no dependencies (besides Google Fonts), so it works on any static host.

## Video

**YouTube title ideas:**
- "How to Make Presentations Using Claude Code"
- "I Ditched PowerPoint for AI Presentations"
- "Build a Presentation in 2 Minutes With Claude Code"

**Video structure (5-8 min):**

1. **Hook -- show the finished product** (30 sec)
   Open a polished presentation in the browser. Click through a few slides. Draw a circle around something with the pen tool. Draw an arrow. Clear it. The viewer sees this is a real, usable presentation tool -- not a mockup.

2. **Open the template** (30 sec)
   Show the file structure: one HTML file, a style guide, a prompts file. Open `template.html` in the browser to show the starter slides. Open it in VS Code to show how simple the HTML is.

3. **Ask Claude Code to build a presentation** (2-3 min)
   This is the core demo. Open Claude Code in the project folder. Paste a prompt like: "Create a 10-slide presentation about [topic] following the style guide." Show Claude reading the style guide, generating slides, and outputting the HTML. Open the result in the browser. Click through the slides live.

4. **Show the drawing tools and teleprompter** (1 min)
   Demo each tool: pen (Q), rectangle (W), arrow (E), eraser (R). Show the teleprompter on slide 0 -- explain this is your presenter script that the audience never sees. Show the dot navigation and slide counter.

5. **Deploy it live** (1 min)
   Drag the file to Netlify. Show the live URL. Open it on a phone to show it works on mobile too (touch/swipe).

6. **CTA** (30 sec)
   Link to the repo. Mention the style guide and prompt sequence. Point to the Skool community for questions.
