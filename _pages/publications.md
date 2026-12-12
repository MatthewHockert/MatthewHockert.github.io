---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

{% if author.googlescholar %}
  You can also find my articles on <u><a href="{{author.googlescholar}}">my Google Scholar profile</a>.</u>
{% endif %}

{% include base_path %}

## Works in Progress

My dissertation spans a range of topics around urban land use. You can find my works in progress below:

### Dissertation Papers

- **When Do Local Income Taxes Cause Residential Sorting? Evidence from Pennsylvania's Piecewise Earned Income Tax**
  - Continuous stacked difference-in-differences on LEHD/LODES worker flows (2002–2019) identifying a causal effect from Pennsylvania's piecewise local Earned Income Tax.
  - Major contributions of the paper:
    - Municipal level income tax effects.
    - The binding decomposition that isolates rate changes that move a worker's tax bill above the worker tax.
  - I find residential sorting away from binding municipal increases.
  - Presented at the North American Meeting of the Urban Economics Association, Federal Reserve Bank of Chicago (September 26, 2026).
  - Draft (September 2026) — [PDF]({{ '/files/local-income-tax-sorting.pdf' | relative_url }})

- **Rent Control Capitalization into Land Values: Evidence from New Jersey's New Construction Exemption**
  - Triple-difference design on 2024 assessed values exploiting New Jersey's New Construction Exemption. The law change permitted newly built 4+ unit buildings to be excluded from the city's rent control ordinance.
  - I find a land value premium of approximately 4.7%, significant at all three legislative cutoffs (1987, 1992, 1997), with a positive but largely mechanical effect on building (improvement) values.
  - Draft (June 2026) — [PDF]({{ '/files/rent-control-capitalization.pdf' | relative_url }})

- **Conservation Easements and Neighboring Home Values: Evidence from Hennepin County**
  - Stacked continuous difference-in-differences design on 62,663 single-family home sales (2006–2024). Each parcel's exposure is the sum of easement acres divided by distance for every easement within 3 kilometers.
  - I find that more exposure slows appreciation after a sale. A one log point rise in exposure slows market value growth by about 1.1 percent for parcels that gain their first exposure and by about 2.1 percent for parcels that gain more.
  - The slower growth does not lower what the city collects. It shifts a small share of the levy from parcels near easements to the rest of the city.
  - Draft (December 2026) — [PDF]({{ '/files/conservation-easement-externalities.pdf' | relative_url }})

- **Transportation Changes Land Use: How the St. Croix Bridge Shaped Accessibility, Housing Values, and Travel Behavior**
  - IV–difference-in-differences design to estimate the impact of the St. Croix Bridge opening on access and how that access capitalizes into higher land and improvement values.
  - Wrote with Eric Lind at the [Accessibility Observatory](https://www.cts.umn.edu/programs/ao) using in-house access data.
  - Presented at the Transportation Research Board Annual Meeting (2026) and the CTS Transportation Research Conference (2025).

As I begin the publishing and public sharing phase of my research, you'll be able to find the code for my projects on my [GitHub](https://github.com/MatthewHockert).

---


## Publications

{% for post in site.publications reversed %}
    {% include archive-single.html %}
{% endfor %}

## Featured Publication

<p>
  <a href="https://www.cts.umn.edu/ao/accountabilitythroughaccessibility/executivesummary" target="_blank" rel="noopener">
    <strong>Accountability Through Accessibility – Measuring What Matters for Departments of Transportation</strong>
  </a><br>
  <em>My paper "Transportation Changes Land Use: How the St. Croix Bridge Shaped Accessibility, Housing Values, and Travel Behavior" was summarized into a white paper which includes work done by my coworkers at the
  <a href="https://www.cts.umn.edu/programs/ao" target="_blank" rel="noopener">Accessibility Observatory</a>.</em>
</p>
<hr>
