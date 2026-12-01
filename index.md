---
layout: home
---

# Handling Django Template Syntax Conflicts in Jekyll (GitHub Pages)

> Reference implementation based on [prateekrajgautam's guide](https://gist.github.com/prateekrajgautam/8fa05d04008694a2935d488ade6982bb), built as a live Jekyll GitHub Pages site using `theme: minima` and Liquid `{{ "{% raw %}" }}` / `{{ "{% endraw %}" }}` escaping.

## 1. Understanding the Problem

Students documenting their Django projects using Markdown files hosted on GitHub Pages with Jekyll often run into template syntax conflicts.

Django uses the **Django Template Language (DTL)** to generate dynamic HTML pages, while **Jekyll** uses **Liquid** as its template engine to generate static websites.

Both template engines share the same delimiter syntax:

{% raw %}
* `{{ variable }}` – used to display variables.
* `{% ... %}` – used for template tags and control structures.
{% endraw %}

For example, consider the following Django template:

{% raw %}
```html
<h1>{{ title }}</h1>

{% if user.is_authenticated %}
    <p>Welcome, {{ user.username }}</p>
{% endif %}
```
{% endraw %}

When this code is included unescaped in a Markdown file and processed by Jekyll, Liquid tries to interpret Django template expressions as its own instructions. This causes GitHub Pages deployment/build failures (Liquid syntax errors or unknown tags), or silently strips/misrenders the Django template expressions.

## 2. Understanding Liquid Syntax in Jekyll

Jekyll uses Liquid to process variables, conditions, loops, and includes while generating the static website.

### A. Variables: `{% raw %}{{ }}{% endraw %}`

Liquid uses double curly braces to output variable values:

{% raw %}
```liquid
{{ site.title }}
{{ page.title }}
{{ page.url }}
{{ content }}
```
{% endraw %}

Commonly used Jekyll variables:

| Variable     | Purpose                                  |
| ------------ | ---------------------------------------- |
| `site.title` | Website title defined in `_config.yml`   |
| `page.title` | Title of the current page                |
| `page.url`   | URL of the current page                  |
| `content`    | Rendered content of the page             |
| `site.posts` | Collection of blog posts                 |

### B. Tags: `{% raw %}{% %}{% endraw %}`

Liquid uses `{% raw %}{% %}{% endraw %}` for instructions, conditions, and loops:

{% raw %}
```liquid
{% if page.title %}
    <h1>{{ page.title }}</h1>
{% endif %}
```
{% endraw %}

Other common Liquid tags:

**Loop:**

{% raw %}
```liquid
{% for post in site.posts %}
    <h2>{{ post.title }}</h2>
{% endfor %}
```
{% endraw %}

**Variable assignment:**

{% raw %}
```liquid
{% assign name = "Student" %}
```
{% endraw %}

**Condition:**

{% raw %}
```liquid
{% if page.layout == "default" %}
    <p>Default layout</p>
{% endif %}
```
{% endraw %}

## 3. Understanding Jekyll Themes

Jekyll themes provide predefined layouts, styles, and components for documentation websites:

* Header and navigation
* Sidebar and table of contents
* Page layouts
* Syntax highlighting
* Footer and responsive styling

Theme configuration is maintained in `_config.yml`:

```yaml
title: Django Template Syntax in Jekyll
theme: minima
```

When GitHub Pages builds the site, Jekyll processes Markdown files, layouts, includes, and Liquid expressions to generate the final static HTML.

## 4. Escaping Django Template Syntax Using Liquid Raw

Liquid provides two special tags to disable Liquid processing for a section of Markdown:

* `{{ "{% raw %}" }}` – starts a section where Liquid processing is disabled.
* `{{ "{% endraw %}" }}` – ends that section and resumes normal Liquid processing.

### Example: Django Template Inside Markdown

Instead of writing:

````markdown
### Django Template Example

```html
<h1>{{ "{{" }} title {{ "}}" }}</h1>

{{ "{% if user.is_authenticated %}" }}
    <p>Welcome, {{ "{{" }} user.username {{ "}}" }}</p>
{{ "{% endif %}" }}
```
````

Write:

````markdown
### Django Template Example

{{ "{% raw %}" }}
```html
<h1>{{ "{{" }} title {{ "}}" }}</h1>

{{ "{% if user.is_authenticated %}" }}
    <p>Welcome, {{ "{{" }} user.username {{ "}}" }}</p>
{{ "{% endif %}" }}
```
{{ "{% endraw %}" }}
````

Jekyll preserves the Django template syntax intact instead of interpreting it as Liquid instructions.

## 5. Important Rules for Students

| Django syntax     | Action                                                     |
| ----------------- | ---------------------------------------------------------- |
| `{% raw %}{{ variable }}{% endraw %}` | Enclose in Liquid raw tags               |
| `{% raw %}{% if %}{% endraw %}`       | Enclose in Liquid raw tags               |
| `{% raw %}{% for %}{% endraw %}`      | Enclose in Liquid raw tags               |
| `{% raw %}{% url %}{% endraw %}`      | Enclose in Liquid raw tags               |
| `{% raw %}{% block %}{% endraw %}`    | Enclose in Liquid raw tags               |
| `{% raw %}{% extends %}{% endraw %}`  | Enclose in Liquid raw tags               |
| Python code       | No escaping required                                       |
| Normal HTML/CSS   | No escaping required unless it contains Liquid-like syntax |

---

See the **[Django Examples]({{ site.baseurl }}/examples/)** page for live rendered examples of Django templates (`extends`, `block`, `for`, `if`, `url`) alongside Python code.
