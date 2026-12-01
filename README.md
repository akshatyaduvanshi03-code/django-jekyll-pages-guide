# Django Template Syntax Conflicts in Jekyll (GitHub Pages)

A Jekyll + GitHub Pages documentation site built from [Handling Django Template Syntax Conflicts in Jekyll (GitHub Pages)](https://gist.github.com/prateekrajgautam/8fa05d04008694a2935d488ade6982bb).

## Live Site

- **GitHub Pages:** https://akshatyaduvanshi03-code.github.io/django-jekyll-pages-guide/

## Project Structure

- `_config.yml` — Jekyll site metadata and `minima` theme configuration
- `index.md` — Complete guide on Liquid vs. Django Template Language (DTL) conflicts and how to escape them
- `examples.md` — Rendered Django template examples (`extends`, `block`, `for`, `if`, `url`, and `{{ "{{" }} variable {{ "}}" }}`) safely escaped for Jekyll alongside Python code

## Why Escaping Is Needed

Jekyll processes Markdown files through Liquid before rendering HTML. Any unescaped `{{ "{{" }} ... {{ "}}" }}` or `{{ "{%" }} ... {{ "%}" }}` blocks in Django template documentation will be evaluated as Liquid, causing build errors or missing output. Wrapping Django template blocks in `{{ "{% raw %}" }} ... {{ "{% endraw %}" }}` preserves them verbatim.
