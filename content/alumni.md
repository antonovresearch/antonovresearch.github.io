---
title: Alumni
description: "Former members of the Antonov Lab: postdocs, PhD students and graduates from Saint Petersburg University and Southern Federal University."
type: landing

design:
  spacing:
    padding: ["3rem", "0", "3rem", "0"]
    
sections:
  - block: team-showcase
    content:
      title: Alumni
      user_groups:
        - name: Alumni
          sort_by: graduation_year
          sort_ascending: false
      sort_by: graduation_year      # global fallback
      sort_ascending: false
    design:
      show_role: true               # show role if present; falls back to affiliation
      show_organizations: true      # keeps first affiliation visible
      show_interests: false         # typically skip on alumni grids; set true if concise
      max_interests: 0              # hide interests even if provided
      align: left                   # more editorial feel; use center if preferred
      max_columns: 4                # 3-wide tends to read best for bios/photos
      show_social: true             # keep if you capture LinkedIn/Google Scholar
      show_empty_groups: false      # hide the section if empty
      css_class: " "
      spacing:
        padding: ["5rem", 0, "5rem", 0]
---
