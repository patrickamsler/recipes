# AGENTS.md

Personal recipe collection in [Cooklang](https://cooklang.org/). One recipe per `.cook` file, sorted into folders by cuisine or category. An optional photo sits next to a recipe and has the same name (`.jpeg` or `.png`).

Write recipes to the official [Cooklang specification](https://cooklang.org/docs/spec/).

## Metadata

Each recipe starts with YAML frontmatter:

```yaml
---
title: Cherry Tomato Pasta
description: Oven-roasted cherry tomatoes and garlic blended with ricotta, Parmesan and basil into a creamy sauce for pasta.
servings: 2
source: https://www.youtube.com/shorts/_i1F5gAJS2k
tags:
  - italian
  - pasta
  - vegetarian
time: 25 minutes
prep time: 10m
cook time: 15m
---
```

- **Required:** `title`, `description`, `servings`. If any of them is missing, ask the user. Don't guess.
- **Tags:** add 2–3 lowercase tags (e.g. cuisine, main ingredient, diet).
- **Source:** optional. Only add it if the user gives you one. Never make one up.
- **Times:** add `time`, or `prep time` and `cook time`, when the recipe gives enough information to work them out.
