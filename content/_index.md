---
# Leave the homepage title empty to use the site title
title: ''
description: "The Antonov Lab at the University of Regensburg uses non-covalent interactions to control the reactivity and selectivity of organolithium reagents and other main-group compounds."
date: 2022-10-24
type: landing

design:
  # The gap between two sections is the top padding of the lower one (4rem); only the last section has a bottom padding
  # Default section spacing
  spacing: '6rem'

sections:
  - block: hero
    id: about
    content:
      title: |
        Physical Organometallic Chemistry
      text: |
        We are an international research group focused on the investigation of the role of non-covalent interactions in the structural features, synthetic methodology and reactivity of main group organometallics.<br><br>
        We are currently a subgroup within the group of Prof. Ruth Gschwind at the University of Regensburg.
      primary_action:
        text: View Publications
        url: '#publications'
        icon: hero/academic-cap
      # announcement:
        # text: "We are hiring PhD students!"
        # link:
          # text: "Apply now"
          # url: "/opportunities"
    design:
      # For full-screen, add `min-h-screen` below
      css_class: ""
      # The space above and below the text is set in assets/css/custom.css
      spacing:
        padding: [0, 0, 0, 0]
      background:
        image:
          filename: hero-bg.jpg
          size: cover
          position: center
          filters:
            brightness: 0.5
          #filters:
        #     brightness: 0.6
        #     contrast: 1.1
        
        # Option B: Team/lab image (uncomment to use instead of gradient mesh)
        # image:
        #   filename: "team-lab-hero.jpg"
        #   filters:
        #     brightness: 0.6
        #     contrast: 1.1  

  - block: research-areas
    id: research-areas
    content:
      title: Research Focus Areas
      subtitle: Expanding the Frontiers of Organometallic Chemistry with Non-covalent Interactions
      items:
        - name: Organolithium Chemistry
          url: /organolithium/
          description: "Steric repulsion, London dispersion and aggregation in the control of lithiation and halogen–lithium exchange; dearomatization with organolithium reagents"
          icon: custom/icon_Li
          gradient: from-[#00A63E] to-[#0E3921]
            
        - name: Heterocyclic Chemistry
          url: /heterocycles/
          description: "Transition-metal-free routes to fused nitrogen heterocycles by sterically and hydrogen-bond-assisted cyclization"
          icon: custom/icon_N
          gradient: from-[#0039A6] to-[#0E1A39]

        - name: Pnictogen and Boron Chemistry
          url: /pnictogen-boron/
          description: "Pnictine chalcogenides in hydrogen and halogen bonding; ion sponges"
          icon: custom/icon_P
          gradient: from-[#A42900] to-[#311204]

    design:
      layout: cards
      css_class: " "
      spacing:
        padding: ["4rem", 0, 0, 0]
    
  - block: collection
    id: news
    content:
      title: Lab News & Updates
      page_type: blog
      count: 3
      order: desc
      archive:
        text: See All News
    design:
      view: article-grid
      columns: 3
      spacing:
        padding: ["4rem", 0, 0, 0]
    
  - block: research-areas
    id: team
    content:
      title: Meet Our Team
    design:
      spacing:
        padding: ["4rem", "0", "0", "0"]
        margin: [0, 0, 0, 0]
   
  - block: resume-biography-3
    content:
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: antonov
      text: ''
      # Show a call-to-action button under your biography? (optional)
      headings:
        about: ''
        education: ''
        interests: 'Research Interests'
      button:
        text: Detailed CV
        url: /antonov
        icon: 'arrow-left'
    design:
      # Use the new Gradient Mesh which automatically adapts to the selected theme colors
      background:
        gradient_mesh:
          enable: true
      spacing:
        padding: ["0", "0", "0", "0"]
        margin: [0, 0, 0, 0]
    
      # Name heading sizing to accommodate long or short names
      name:
        size: md # Options: xs, sm, md, lg (default), xl

      # Avatar customization
      avatar:
        size: medium # Options: small (150px), medium (200px, default), large (320px), xl (400px), xxl (500px)
        shape: square
      
  - block: team-showcase
    content:
      user_groups:
        # Sorted by family name; `weight: 1` in a postdoc's profile (data/authors) puts postdocs before PhD students
        - name: "Postdocs and PhD Students"
          sort_by: weight
        - "Bachelor and Master Students"

      author_page_urls:
        antonov: "/antonov/"

      cta:
        text: "Alumni"
        url: "/alumni/"
        icon: "user-group"

    design:
      show_role: true
      show_organizations: true
      show_interests: true
      show_social: true
      spacing:
        padding: ["0", "0", "0", "0"]
    
  - block: collection
    id: publications
    content:
      title: "Recent Publications"
      filters:
        folders:
          - publications
      # don't need featured_only, we pick latest automatically
      count: 3                 # number of items to display
      sort_by: date            # sort by publication date
      sort_ascending: false    # newest first
      archive:
        text: See All Publications
    design:
      view: article-grid
      css_class: " "
      columns: 3
      spacing:
        padding: ["4rem", 0, 0, 0]
        
        
  - block: research-areas
    id: funding
    content:
      title: Research Funding
      items:
    
        - name: "Advancing Reactivity and Selectivity of Organolithium Reagents with Non-Covalent Interactions"
          description: Deutsche Forschungsgemeinschaft, № 577098559, 2026-2029
          status: active
          gradient: from-[#00A63E] to-[#0E3921]
          icon: custom/dfg_logo
    
        - name: Organolithium reagents in the synthesis and functionalization of nitrogen heterocycles
          description: Russian Science Foundation, № 21-73-10040, 2021-2024
          status: finished
          gradient: from-[#00A63E] to-[#0E3921]
          icon: custom/rsf

        - name: "Sterically assisted activation of dialkylamino group in the synthesis of fused nitrogen heterocycles"
          description: Russian Foundation for Basic Research, № 20-33-70205, 2019-2021
          status: finished
          gradient: from-[#00A63E] to-[#0E3921]
          icon: custom/rfbr

      cta:
        text: See All Funding
        url: /funding
        icon: hero/arrow-right
    
    design:
      layout: cards
      show_logo: true        
      css_class: " "
      spacing:
        padding: ["4rem", 0, 0, 0]

    
  - block: research-areas
    id: teaching
    content:
      title: Recent Teaching Activities
      subtitle: Courses Offered by Our Lab
      items:
        - name: "Organic Chemistry: Seminar" 
          description: Bachelor (in German), University of Regensburg, since 2025
          status: active
          icon: hero/book-open
          gradient: from-[#00A63E] to-[#0E3921]
    
        - name: "Modern Organometallic Synthesis: Lecture" 
          description: Master (in English), University of Regensburg, since 2025
          status: inactive
          icon: hero/book-open
          gradient: from-[#00A63E] to-[#0E3921]

        - name: "New Synthetic Methods in Organic Chemistry: Lecture" 
          description: Master (in English), Ludwig-Maximilians-Universität München, 2024 - 2025
          status: inactive
          icon: hero/book-open
          gradient: from-[#00A63E] to-[#0E3921]
      cta:
        text: See All Teaching Activities
        url: /teaching
        icon: hero/arrow-right    
    
    design:
      layout: cards
      show_logo: true        
      css_class: " "
      spacing:
        padding: ["4rem", 0, 0, 0]
      
  - block: contact-info
    id: contact
    content:
      title: Contact Us
      subtitle: Get in Touch With Our Research Team
      visit_title: Visit Our Lab
      connect_title: Connect With Us
      address:
        lines:
          - Antonov Laboratory
          - AK Gschwind
          - Institute of Organic Chemistry
          - University of Regensburg
          - Universitätsstr. 31
          - 93053 Regensburg
          - Germany
       #office_hours:
         #- "Monday - Friday: 8:00 AM - 4:00 PM"
        #- "Lab Meetings: Fridays 2:00 PM"
      email: alexander.antonov@ur.de
      #phone: "+1 (555) 123-4567"
      social:
        - icon: brands/x
          url: https://x.com/Alex_S_Antonov
        - icon: brands/linkedin
          url: https://www.linkedin.com/in/alexander-antonov-98836a27b/
        - icon: brands/bluesky
          url: https://bsky.app/profile/alexanderantonov.bsky.social

      #map_url: https://maps.google.com/?q=University+of+Excellence
      show_form: false
    design:
      css_class: " "
      spacing:
        padding: ["4rem", 0, 0, 0]

  - block: cta-card
    content:
      title: Join Our Research Team
      text: We are always looking for talented and motivated researchers to join our lab.
      button:
        text: View Open Positions
        url: /opportunities
    design:
      spacing:
        padding: ["4rem", 0, "4rem", 0]
      card:
        # Card background color (CSS class)
        css_class: "bg-primary-300 dark:bg-primary-700"
        css_style: ''
---
