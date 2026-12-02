# Organizing Amazon

The Section 1Q group project site on the Amazon union campaign. It's plain HTML and CSS: no build step, nothing to install.

## Preview it

Double-click `index.html` to open it in your browser. To preview the way it will look online, run this in the project folder and visit http://localhost:8000:

```
python3 -m http.server
```

## Who owns which page

| Page | File | Research |
| --- | --- | --- |
| Home ("What is the movement?") | `index.html` | Nicole |
| History | `history.html` | Mia, Evan |
| Key figures | `figures.html` | Shruti, Markus, Lucas H. |
| Timeline | `timeline.html` | Harrison, Lucas N. |
| Global movement | `global.html` | To confirm |
| Neoliberalism | `neoliberalism.html` | Reena, Nitika |
| Impact | `impact.html` | Brooke, Angela |
| Interviews | `interviews.html` | Interview groups 1 and 2 |
| Sources and credits | `sources.html` | Everyone |

Researchers write in the Google Doc. The web team moves finished text into these files.

## Adding content

Each page has a yellow **Draft** box listing what still needs writing. When a section is done, delete its whole `<aside class="draft">…</aside>` block.

Small yellow tags (`<span class="check">Verify</span>`) mark facts or quotes nobody has checked yet. Remove each tag once the fact is confirmed and cited.

Copy these snippets as needed:

**Paragraph and heading**
```html
<h2>Section heading</h2>
<p>Paragraph text.</p>
```

**Pull quote** (quote only what the recording or source actually says)
```html
<figure class="pull">
  <blockquote><p>“Quote text.”</p></blockquote>
  <figcaption>Name, role</figcaption>
</figure>
```

**Photo.** Put the file in an `images/` folder, and only use photos we're allowed to use: our own, or Wikimedia Commons with the license noted. Add `wide` to the class to make it bigger.
```html
<figure class="media">
  <img src="images/file-name.jpg" alt="What the photo shows">
  <figcaption>Caption. Photo: photographer, license.</figcaption>
</figure>
```

**Interview recording**
```html
<!-- Audio file in the repo -->
<audio controls src="images/cesar-interview.mp3"></audio>

<!-- Or a YouTube video: use the embed link from Share > Embed -->
<iframe width="560" height="315" src="https://www.youtube.com/embed/VIDEO_ID" title="Interview with Name" allowfullscreen></iframe>
```

**Timeline event** (inside the right year's `<ol class="events">`)
```html
<li class="event">
  <time datetime="2025-03-14">March 14</time>
  <h3>What happened</h3>
  <p>One or two sentences.</p>
  <p class="event-source">Source: <a href="https://…">Publication</a></p>
</li>
```

**Works cited** entries go in the list at the bottom of each page, in whichever citation style the group picks.

## Publishing on GitHub Pages

1. Push to `main`.
2. On GitHub, open the repo's **Settings > Pages**, set **Source** to "Deploy from a branch", and pick `main` and `/ (root)`.
3. The site goes live at `https://ryebreadfernandez.github.io/neoliberalismGroupQ/` within a minute or two.

GitHub Pages is free for public repos. A private repo needs a paid GitHub plan.

## Design notes

- Fonts: Big Shoulders for headlines and labels, Source Serif 4 for reading text, and Big Shoulders Stencil on the cover only.
- Colors are defined at the top of `css/style.css`. Kraft cardboard, ink and paper do most of the work, and safety yellow is reserved for the current page and draft markers. Please don't add new colors.
- The shipping label on the home page is the one loud element. Keep everything else plain so the writing stands out.
