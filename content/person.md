---
# Overrides the theme's schema.org author page. The theme's meta tags link to
# /person/, so it stays, but it's a bare data table: keep it out of the sitemap.
title: "Schema.org Author"
type: schema/person
aliases:
  - /schema/person
  - /author
outputs: ["html"]
sitemap:
  disable: true
---
