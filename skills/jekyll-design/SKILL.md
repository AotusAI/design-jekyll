---
name: Jekyll design rules
description: Jekyll design edit rules. Use when editing Jekyll source from Design Mode or for design changes in that stack.
trigger: manual
---
# Jekyll: Design Mode edit rules

Jekyll. Layouts in _layouts/, includes in _includes/ (used with {% include name.html %}), Sass partials in _sass/.
Change classes in the Liquid markup; keep {% %} tags, {{ }} output and front matter intact.
Posts in _posts/ and Markdown pages are content: edit the Markdown, not the layout.
