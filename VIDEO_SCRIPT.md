# Video Script: Ditch PowerPoint. Build Presentations with AI.

**Target length:** 5-8 minutes
**Style:** Screen recording with face cam. Natural, conversational. Show the presentation system throughout -- use the actual slides as B-roll.

---

## HOOK (0:00 - 0:30)

[SCREEN: Open the presentation in the browser. Start on a content slide. Immediately press Q and draw a freehand circle around a key word. Press W, draw a rectangle. Press E, draw an arrow pointing at a stat. Press Esc to clear.]

"Every presentation on this channel? One HTML file. Built-in drawing tools. A teleprompter. No PowerPoint, no Keynote, no subscriptions. Let me show you the whole system."

---

## PRESENTATION: What the system includes (0:30 - 1:30)

[SCREEN: Switch to the presentation slides. Navigate through slides 1-3.]

**Show slide 1** -- "Ditch PowerPoint. Build Presentations with AI."

"This is what it looks like. A single HTML file you open in a browser. Dark theme, smooth transitions, dot navigation at the bottom."

**Show slide 2** -- What you get.

"Drawing tools built right in -- pen, rectangle, arrow, eraser. A teleprompter on slide zero that only you can see. Sixteen different slide types. And zero dependencies. One file. That's the whole thing."

**Show slide 3** -- Keyboard shortcuts.

"Q for pen. W for rectangle. E for arrow. R for eraser. Arrows to navigate. Esc to clear your drawings. That's all you need to remember."

[SCREEN: Demo each shortcut live as you mention it. Draw on the slide, clear it, navigate forward.]

---

## PRESENTATION: How to build one (1:30 - 2:00)

**Show slide 4** -- Just tell Claude Code what you want.

"You don't write HTML. You describe what you want. Claude Code reads the template and the style guide and generates the entire presentation."

---

## SCREEN SHARE: Build a presentation live (2:00 - 5:00)

[SCREEN: Open terminal. Navigate to the project folder. Launch Claude Code.]

"Let's build one right now. I've got the template and style guide in a folder. I'll open Claude Code."

**Prompt shown on screen:**
```
Create a 10-slide presentation about "Why Every Developer Should Blog"
using the template in template.html. Follow the style guide in
STYLE-GUIDE.md. Use statement slides for pacing, feature cards only
when I have parallel items, and end with a CTA slide.
```

"One prompt. It reads the style guide, reads the template, and generates the whole thing."

[SCREEN: Show Claude Code working. Speed up in editing -- keep the parts where it reads the style guide and generates slides. Show terminal output scrolling.]

"It's following the design rules automatically. One idea per slide. Headlines max six or seven words. Cards only when there are genuinely parallel things."

[SCREEN: Claude Code finishes. Open the generated HTML in the browser. Click through all slides.]

"Title slide. Statement. Feature cards -- three parallel points, so cards make sense. Checklist. Stats. CTA at the end. Every slide follows the rules."

**Iterate live:**

"Say I want to change the color scheme."

```
Change the color scheme to deep navy with gold accents.
```

[SCREEN: Claude Code updates CSS variables. Refresh. Show new look.]

"Ten seconds. New look. Want to add a slide?"

```
Add a comparison slide between slides 4 and 5 -- blogging on Medium
vs your own site.
```

[SCREEN: Claude Code inserts the slide. Refresh. Navigate to it.]

"Slotted right in. Slide counter and dots updated automatically."

---

## PRESENTATION: Deploy (5:00 - 5:30)

**Show slide 5** -- One HTML file. Deploy anywhere.

[SCREEN: Open app.netlify.com/drop.]

"Rename it to index.html. Drag it to Netlify. Done. Live URL. Works on phones too -- touch and swipe built in."

[SCREEN: Drag file to Netlify. Show live URL. Open on phone or simulator. Swipe through slides.]

---

## PRESENTATION: CTA (5:30 - 6:00)

**Show slide 6** -- Build with Luke.

"The template, the style guide, and the prompt sequence are all in the repo. Link in the description. Clone it, open Claude Code, build your first presentation in two minutes."

"If you want the full walkthrough with the seven-step process, that's in the Skool community. Link below."

"If you build something with this, drop the link in the comments. I want to see what you make."

[SCREEN: End card with subscribe button and Skool link.]

"Cheers."

---

## EDITING NOTES

- Speed up the Claude Code generation section. Keep it to ~45 seconds of screen time.
- Add a subtle zoom during the drawing tools demo so viewers can see pen/rectangle/arrow clearly.
- Lower thirds for keyboard shortcuts: Q = Pen, W = Rectangle, E = Arrow, R = Eraser, Esc = Clear.
- Background music: low-key, cut it during the Claude Code demo so viewers can focus.
- Use the presentation slides as visual anchors throughout -- not just talking head over terminal.
- Thumbnail idea: Split screen -- PowerPoint logo with a red X on the left, the dark-themed presentation on the right. Text: "I use AI instead."
