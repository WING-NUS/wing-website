# WING author profiles

Read the [People guide](../people/AGENTS.md) for group placement. Paths below are repository-relative.

## Identity and sources

- Keep one `content/authors/<id>/_index.md` per person. Check spelling, hyphens and reversed names. Preserve the existing ID and public URL. Set `first_name` to the full given name and `last_name` to the surname.
- For duplicates, consolidate details and update `assets/author_index.json`, author references, citations and affected rosters. Use the canonical ID in author lists. Avoid duplicate profiles and alias files.
- Use supplied facts and official or personal academic sources. Include relevant affiliations, research, education and links. Omit private correspondence and unrelated personal details.
- Store a centred square crop of the original portrait as `avatar.jpg` or `avatar.png` beside the profile. Preserve headroom and check the circular rendering.

## Dates and projects

- Use ISO dates for sorting. For FYP and UROP alumni use graduation, and for visits and internships use arrival. Use the first of the month when only the month is known. Leave unknown dates unspecified.
- Display short years, such as `Dec '26`, `Apr–Sep '25` or `Jul '23–Jul '24`. Keep precise dates in the biography when available.
- Record both attachments on one profile. Label the FYP thesis and UROP project separately with their exact titles. If a title is unknown, describe the research focus. A paper title alone does not establish a thesis title.

## Awards

Check [graduate awards](https://www.comp.nus.edu.sg/programmes/pg/awards/deans-research/), [OURP](https://www.comp.nus.edu.sg/cug/honour/uni-award/), [Innovation Prize](https://www.comp.nus.edu.sg/entrepreneurship/awards/iawinners/) and [VIP](https://www.comp.nus.edu.sg/entrepreneurship/awards/iepsocwinners/). Verify identity, category, year and grant amount. Flag uncertain matches and omit unverified years.

Use bold red text in `role`. Group repeated years and separate distinct awards with semicolons.

```yaml
role: >-
  Doctoral Alumnus (May '22)<BR/>
  <font color=red><strong>Research Achievement Award (RAA, '20); Dean's Graduate Research Excellence Award (DGA, '21)</strong></font>
```

Keep the historical Dean's Graduate Award distinct from the research excellence award. Use Outstanding Undergraduate Researcher Prize (OURP), SoC Innovation Prize or VIP Awardee as applicable. Preserve group distinctions and existing honours.
