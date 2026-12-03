---
layout: page
title: "Off the Books"
subtitle: "Modelling the full lifecycle emissions of Canada's proposed LNG expansion"
permalink: /reports/off-the-books/
description: "A Toronto Climate Observatory report modelling the full lifecycle greenhouse gas emissions of Canada's nine operating, under-construction and proposed LNG export terminals."
report_pdf: /assets/reports/off-the-books.pdf
report_cover: /assets/reports/off-the-books-cover.jpg
# Open model, asset register and results
data_url: https://github.com/torontoclimateobservatory/canada_lng_expansion
---

{% if page.report_pdf %}
<div class="report-hero">
  {% if page.report_cover %}<a class="report-cover" href="{{ page.report_pdf | relative_url }}"><img src="{{ page.report_cover | relative_url }}" alt="Cover of the report Off the Books: Modelling the full lifecycle emissions of Canada's proposed LNG expansion" width="800" height="1036"></a>{% endif %}
  <p class="report-actions">
    <a class="cta-button" href="{{ page.report_pdf | relative_url }}">Download the report (PDF)</a>
    {% if page.data_url %}<a class="report-secondary-link" href="{{ page.data_url }}">Model, data and code</a>{% endif %}
  </p>
</div>
{% endif %}

Canada is planning a significant expansion of its liquefied natural gas (LNG) export industry. One terminal is already shipping to Asia, three more are under construction, and five others await a final decision. Together, these nine terminals could produce 86 million tonnes of LNG a year. That is 16% of the world's LNG production capacity in 2025, and close to what Qatar or Australia already export.

None of these terminals has been approved with the emissions released after the gas leaves Canada taken into account, even though those emissions are 82% of the lifecycle total, almost all of it from burning the gas abroad. Those emissions remain off the books. Decisions on Canada's LNG expansion are being made without reliable, transparent information on its full economic costs, benefits and climate impact.

This report models the lifecycle greenhouse gas emissions of Canada's planned LNG expansion. It follows the gas from the wellhead to the power stations and boilers that burn it abroad, and values the resulting emissions at the Government of Canada's own social cost of greenhouse gases.

## Key findings

- **Scale of emissions.** Building all nine terminals would result in 7,556 MtCO₂e of lifecycle emissions over their working lives. That is 11 times Canada's current annual national total and 4.3% of the world's remaining carbon budget for limiting warming to 1.5°C.
- **253 MtCO₂e a year.** At its peak, Canada's LNG sector would rank as the world's 33rd-largest annual emitter if it were a country. Under current permitting rules, environmental assessments consider only 18% of these lifecycle emissions.
- **Electrification does not make LNG clean.** Electrifying the five terminals that plan to run on grid power would cut lifecycle emissions by only 2.9%. Even if every terminal ran on grid power, which most have not committed to, the cut would be just 7.6%.
- **Canada's own targets.** The 46 MtCO₂e a year that the full build-out would emit on Canadian territory would take up 33% of the national emissions allowance in 2045 (28% even with current electrification plans) and exceed it by 2049. That is incompatible with Canada's legislated net zero target.
- **Out of step with peers.** Canada's LNG approvals ignore the 82% of emissions released after the gas leaves Canada, including the 78% from burning it, which courts in the UK, Norway and Australia have ruled decision makers must consider.
- **Economic damages.** Lifetime emissions from gas exported through all nine terminals would cause C$3.2 trillion of climate damage worldwide, valued at the federal government's own social cost of carbon.
- **Still to be decided.** About 60% of these emissions (4,589 MtCO₂e) would come from five terminals that are not yet committed. The government has yet to make a final decision on them.

## Three scenarios

The model groups Canada's LNG export terminals by how far each has progressed, using the final investment decision as the dividing line. Each scenario adds to the one before it.

| Scenario | Terminals included | Capacity (Mt LNG/yr) | Lifetime emissions (MtCO₂e) | Peak annual emissions (MtCO₂e/yr) |
|---|---|---:|---:|---:|
| Committed | Operating or under construction: LNG Canada Phases 1 and 2, Cedar, Woodfibre | 33.9 | 2,967 | 101 |
| Committed + Approved | Adds Ksi Lisims (approved, awaiting investment decision) | 45.9 | 4,081 | 136 |
| Full Build-Out | Adds four proposals: Kino Aski, Kanata, Fermeuse and Summit Lake | 85.6 | 7,556 | 253 |

## Recommendations

- **Assess downstream emissions** of every new fossil fuel export project before approval, in line with recent court rulings in the UK, Norway and Australia, starting with the five LNG terminals still awaiting a decision.
- **Report global climate damages** at the federal government's own social cost of carbon in every project review.
- **Stop describing LNG projects as "low carbon."** The terminals account for only 8% of lifecycle emissions, so electrifying the terminals that plan to run on grid power would cut the total by only 2.9%. Methane that leaks along the supply chain traps about 80 times as much heat as CO₂ over 20 years.

## Open data

The model, asset register and full results are openly available{% if page.data_url %} on [GitHub]({{ page.data_url }}){% endif %}.

## Suggested citation

Stretch, F., Soden, R. 2026. *Off the Books: Modelling the Full Lifecycle Emissions of Canada's Proposed LNG Expansion*. Toronto Climate Observatory. Toronto, ON. December 2026.

## Media inquiries

For interviews and media inquiries, contact Robert Soden, Co-Director, Toronto Climate Observatory, at [soden@cs.toronto.edu](mailto:soden@cs.toronto.edu).
