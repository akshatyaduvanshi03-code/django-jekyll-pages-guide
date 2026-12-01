---
layout: page
title: Django Examples
permalink: /examples/
---

This page demonstrates Django templates documented inside Jekyll Markdown using `{% raw %}{% raw %}{% endraw %} ... {% raw %}{% endraw {% endraw %}%}` so that GitHub Pages builds cleanly without Liquid syntax errors.

## 1. Base Layout (`base.html`)

Uses `{% raw %}{% block %}{% endraw %}` and `{% raw %}{% url %}{% endraw %}`:

{% raw %}
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>{% block title %}My Django Site{% endblock %}</title>
</head>
<body>
    <nav>
        <a href="{% url 'home' %}">Home</a>
        <a href="{% url 'todo_list' %}">Tasks</a>
    </nav>
    <main>
        {% block content %}{% endblock %}
    </main>
</body>
</html>
```
{% endraw %}

## 2. Child Template (`todo_list.html`)

Uses `{% raw %}{% extends %}{% endraw %}`, `{% raw %}{% for %}{% endraw %}`, `{% raw %}{% if %}{% endraw %}`, and `{% raw %}{{ variable }}{% endraw %}`:

{% raw %}
```html
{% extends "base.html" %}

{% block title %}To-Do List{% endblock %}

{% block content %}
<h1>{{ page_heading }}</h1>

{% if tasks %}
    <ul>
    {% for task in tasks %}
        <li>
            {{ task.title }}
            {% if task.completed %}(Done){% endif %}
        </li>
    {% endfor %}
    </ul>
{% else %}
    <p>No tasks yet.</p>
{% endif %}
{% endblock %}
```
{% endraw %}

## 3. Python View (`views.py`)

Normal Python code does **not** require `{% raw %}{% raw %}{% endraw %}` escaping because it does not contain Liquid-like `{% raw %}{{ }}{% endraw %}` or `{% raw %}{% %}{% endraw %}` delimiters:

```python
from django.shortcuts import render
from .models import Task


def todo_list(request):
    tasks = Task.objects.all().order_by("-created_at")
    return render(
        request,
        "todo_list.html",
        {"page_heading": "My Tasks", "tasks": tasks},
    )
```
