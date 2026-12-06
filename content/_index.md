---
title: ''
date: 2022-10-24
type: landing

# Hide the social-media share row and "N min read" badge on every page site-wide.
cascade:
  - params:
      share: false
      reading_time: false

sections:
  - block: resume-biography-3
    id: about
    content:
      username: me
      text: ''
      headings:
        about: ''
        interests: Research Interests
    design:
      background:
        gradient_mesh:
          enable: true
      name:
        size: md
      avatar:
        size: medium
        shape: circle

  - block: markdown
    id: featured
    content:
      title: Featured
      text: |-
        <div class="grid grid-cols-1 md:grid-cols-2 gap-8 items-start" style="width:min(64rem, calc(100vw - 3rem)); position:relative; left:50%; transform:translateX(-50%);">
        <div>

        {{< youtube 7S_VqFJep_0 >}}

        Our group's outreach video on the magnetic fields of the planets in our solar system, animated by scientific illustrator [Yi Zheng](https://www.yizhengillustration.com/). Feel free to use it for your own outreach!

        </div>
        <div>

        <a href="https://ankitbarik.github.io/planetMagFields/app/" target="_blank" rel="noopener"><img src="/img/planetmagfields-app.jpg" alt="planetMagFields 3D explorer showing Earth's magnetic field lines, a radial field map and the Lowes spectrum" loading="lazy" style="display:block;width:100%;aspect-ratio:16/9;object-fit:cover;border-radius:0.75rem;margin:1.5rem 0;"></a>

        The **[planetMagFields 3D explorer](https://ankitbarik.github.io/planetMagFields/app/)**: spin any planet, trace its field lines, step through time and compare field models, all in your browser. Built on the open-source [planetMagFields](/research/software/#planetmagfields) Python package.

        {{< button url="https://ankitbarik.github.io/planetMagFields/app/" text="Launch the 3D explorer" icon="rocket-launch" style="primary" size="md" new_tab="true" />}}

        </div>
        </div>
    design:
      columns: '1'

  - block: markdown
    id: codes
    content:
      title: Codes I Build
      text: |-
        {{< cards cols="3" >}}
        {{< card url="/research/software/#magic" title="MagIC" subtitle="3D MHD code — used in 170+ papers" icon="bolt" >}}
        {{< card url="/research/software/#kore" title="Kore" subtitle="Spectral MHD eigenvalue solver" icon="code-bracket" >}}
        {{< card url="/research/software/#planetmagfields" title="planetMagFields" subtitle="Visualize planetary magnetic field data" icon="globe-alt" >}}
        {{< /cards >}}
    design:
      columns: '1'

  - block: portfolio
    id: research
    content:
      title: Research
      count: 6
      sort_by: Weight
      sort_ascending: true
      filters:
        folders:
          - research
      archive:
        link: /research/
        text: See all projects
    design:
      columns: 3
      fallback_icon: beaker

  - block: collection
    id: publications
    content:
      title: Publications
      count: 4
      filters:
        folders:
          - publication
    design:
      view: citation

  - block: collection
    id: teaching
    content:
      title: Teaching
      filters:
        folders:
          - teaching
    design:
      view: article-grid
      columns: 3
      show_date: false
      show_read_time: false

  - block: collection
    id: outreach
    content:
      title: Outreach
      count: 4
      filters:
        folders:
          - outreach
      archive:
        link: /outreach/
        text: See all outreach
    design:
      view: article-grid
      columns: 4
      show_date: false
      show_read_time: false

  - block: contact-info
    id: contact
    content:
      title: Contact
      visit_title: Visit
      connect_title: Connect
      address:
        lines:
          - Olin Hall, 224
          - 3400 N Charles Street
          - Baltimore, MD 21218
          - United States
      email: abarik@jhu.edu
      social:
        - icon: brands/bluesky
          url: https://bsky.app/profile/astrodoc.bsky.social
      map_url: 'https://www.google.com/maps/search/?api=1&query=39.328154,-76.623674'
---
