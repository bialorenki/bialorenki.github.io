# Portfolio articles

Each project is a static page at `projects/<slug>/index.html`. The tiles and English teasers live in the root `index.html`. The case-study pages share `portfolio.css`. The work-history entries and existing audio/3D playground are kept separately on the home page.

For each interview, add the project goal, team context, the author's own decisions and deliverables, results, and what changed after feedback. Keep collaborator credits. Use only confirmed facts and media cleared for sharing; don't add private client work or NDA-covered details.

Put approved screenshots and GIFs in the root `media/` directory, and use a descriptive alt text and a caption. Example inside an article:
```html
<figure class="case-media">
  <img src="../../media/example-process.gif" alt="The change shown in this short prototype" loading="lazy" decoding="async">
  <figcaption>What this prototype demonstrates.</figcaption>
</figure>
```
For longer or looping footage, reuse the native video component so the reader can pause it. The four full articles are Junked, Przeprowadzka, House of Mirrors, and Junker. Student’s Life, Magic Stone, and Campfire VFX are short entries on the homepage; their former article URLs forward to those entries. Junker is a placeholder until the interview.
