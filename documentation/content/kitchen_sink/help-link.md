---
title:     help-link
date:      2026-12-15
build:
  list:   never
  render: always
summary:   Inline help icon linking to a page group's help page.
---

## help-link · [parameters →](/tool/help-link)

In a page group `{{</* help-link */>}}` links to the group's `help` page. This kitchen
sink has none (and a missing target is a build error), so the live examples below name
a `target` instead.

A caption needs a header and text {{< help-link target="caption" description="caption examples" >}},
and a gallery can sit on its own line {{< help-link anchor="gallery" target="gallery" >}}.
