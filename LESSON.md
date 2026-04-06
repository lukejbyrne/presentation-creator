# Presentation Creator

<!-- VIDEO EMBED -->
[Embed YouTube video here]
<!-- /VIDEO EMBED -->

---

## What You'll Build

A presentation system powered by Claude Code. One HTML file that includes:

- **Drawing tools** -- pen, rectangle, arrow, eraser. Draw live on any slide during a talk.
- **Teleprompter** -- slide 0 holds your presenter script, never seen by the audience.
- **16 slide types** -- title, statement, feature cards, comparison, checklist, code block, pipeline, stats, timeline, quote, CTA, and more.
- **Step reveals** -- cards and list items fade in one at a time on arrow press.
- **Zero dependencies** -- one HTML file, Google Fonts via CDN, works on any browser.

No PowerPoint. No Keynote. No subscriptions. Just one file you fully control.

---

## Source Code

https://github.com/lukejbyrne/presentation-creator

Clone it and you're ready to go:

```
git clone https://github.com/lukejbyrne/presentation-creator.git
cd presentation-creator
```

---

## Step 1: Get It Running

Open `template.html` in your browser. That's it. No build step, no npm install, no server.

You'll see example slides with a title, bullet list, and comparison. Use arrow keys to navigate. Press Q and draw on a slide to see the pen tool. Press Esc to clear.

Open it in a code editor too. Each slide is a `<div class="slide">` block. The HTML is readable enough to edit by hand, but you won't need to.

---

## Step 2: Make It Yours

### Replace slide content

Edit the HTML inside each `<div class="slide">`. Copy the slide type you need, paste it, change the text. The slide counter and dot navigation update automatically.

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

Swap these values to match your brand. Change fonts by replacing the Google Fonts link and updating `--font-display`, `--font-body`, and `--font-mono`.

### Follow the design rules

Read `STYLE-GUIDE.md` for the full set:

- One idea per slide. Two ideas means two slides.
- Headlines max 6-7 words.
- Bold coral on key differentiating words (not every slide).
- Cards only when you have 2-3 genuinely parallel items.
- No gradients, no drop shadows, no hover effects.

---

## Step 3: Modify With Claude Code

The fastest way to build a presentation is to talk to Claude Code. Open it in the project folder and use a prompt like:

```
Create a 10-slide presentation about [YOUR TOPIC] using the template
in template.html. Follow the style guide in STYLE-GUIDE.md. Use
statement slides for pacing, feature cards only when I have parallel
items, and end with a CTA slide.
```

### The 7-step prompt sequence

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
- "Switch the color scheme to deep navy with gold accents"

---

## Step 4: Deploy

The fastest option is Netlify drag-and-drop:

1. Rename your file to `index.html`
2. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
3. Drag the file (or folder) onto the page
4. Done -- you get a shareable URL like `your-presentation.netlify.app`

Other options: GitHub Pages (push to a repo, enable Pages in settings) or Vercel (`npm i -g vercel && vercel`).

The presentation is a single file with no server-side dependencies, so it works on any static host.

---

## Challenge

Create a presentation about something you're an expert in. Deploy it and share the URL in the community.

Pick a topic you could talk about for 10 minutes without notes. Use the template and style guide. Build it with Claude Code. Deploy it to Netlify or GitHub Pages.

Post the live URL in the comments below. Bonus points if you customize the color scheme or add a slide type that isn't in the template.
