# Voice and Writing Guide

Public-safe writing rules for blog posts and project write-ups on `ajblenke.github.io`.
Pairs with the `draft-blog-post` workflow skill in the catalog repository.

## Audience and purpose

- Write for curious engineers, data scientists, researchers, and policy-minded readers who want clear thinking on AI evaluation, AI safety and governance, data science, and practical tools.
- Aim to clarify a real question, document what actually happened in an experiment or build, or synthesize primary sources into a concrete takeaway.

## Tone and style

- **Direct and grounded.** Lead with the question, claim, or concrete observation in the first paragraph instead of throat-clearing intros.
- **Plain, active prose.** Prefer short sentences, strong verbs, and everyday words over academic filler, hype, or corporate buzzwords.
- **Honest about limits.** State sample sizes, assumptions, caveats, and what did not work alongside what worked.
- **Show the work.** Support claims with concrete examples, data, equations, code snippets, or links to primary papers, repositories, and books.
- **Restraint over theatrics.** Avoid clickbait headlines, rhetorical padding, emoji in prose, and unnecessary formatting clutter.

## Structure

- Keep frontmatter minimal and consistent with `_drafts/post-template.md`:
  - `title`: Specific, descriptive title (no vague teasers).
  - `description`: One crisp sentence used for search results and link previews.
- Organize longer posts into 3 to 5 scannable `##` sections where each section advances one clear point.
- Use two-tone lists (bold or linked title followed by a concise muted explanation) when summarizing related projects, papers, or reading.
- Cite every external paper, book, or tool directly with a link to its primary source.

## Privacy and publishing rules

- Never include private vault notes, unpublished personal details, internal workplace data, or local vault paths in public drafts or posts.
- Always save new drafts to `_drafts/<slug>.md` first.
- Publish only after review by moving the draft to `_posts/YYYY-MM-DD-<slug>.md` (never push directly to `main` from an automated workflow without approval).

## Local vault integration

When working alongside `~/Vaults/Personal/`:

```bash
git clone https://github.com/Ajblenke/Ajblenke.github.io.git ~/Vaults/Personal/website
```

Then update `~/Vaults/Personal/AGENTS.md` to point agents to `catalog/` (design references, palettes, fonts, sources, and workflow skills) and `website/` (`VOICE.md`, `_drafts/`, and `_posts/`).
