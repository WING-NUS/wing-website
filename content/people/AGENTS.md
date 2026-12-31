# WING People page

Read the [Authors guide](../authors/AGENTS.md) before changing profiles. The page uses `content/people/index.md` and `layouts/partials/blocks/people.html`. Assign members through the exact `user_groups` labels below.

## Section order

1. **Current WING members** — Principal Investigator / Research Fellows / Staff, Doctoral Students, Masters Students, Undergraduate Students, Visitors / Interns, Faculty Collaborators.
2. **WING Alumni** — Staff Alumni, Doctoral Alumni, Masters Alumni, Undergraduate Alumni, Graduate Intern Alumni, Undergraduate Intern Alumni, Pre-University Alumni.
3. **Past Collaborators** — Keep this separate banner and group for former faculty visitors and research collaborators.

Sort current members oldest first and the other sections newest first. Hide portraits and social links in archived listings while keeping them on profiles.

## Roles and placement

Use the person's status during the attachment. Keep the displayed role separate from alumni group membership.

| Attachment | Role | Former member group |
|---|---|---|
| FYP or UROP | FYP or UROP alumnus or alumna | Undergraduate Alumni |
| Undergraduate internship | Undergraduate Research Intern | Undergraduate Intern Alumni |
| Master's internship | Postgraduate Intern | Graduate Intern Alumni |
| Doctoral visit, including CSC | Visiting Doctoral Student | Graduate Intern Alumni |
| Summer Research Internship | SRI Intern | Graduate or undergraduate intern group by degree level |
| Staff postdoc | Postdoctoral Research Fellow | Staff Alumni |
| Visiting postdoc | Visiting Postdoctoral Researcher | Past Collaborators |
| Faculty visit | Sabbatical Visiting Professor, Shaw Visiting Professor or Research Visitor | Past Collaborators |

- Retain Research Intern for uncertain degree levels. Keep provisional placements until verified.
- When someone transfers out, preserve publication credits. To withdraw a profile without an alumni listing, set `draft: true` and `user_groups: []`.
- Check relevant `profile_alumni/` records and `profile_creation.py` when classifications change. Test imports in a temporary copy to protect curated profiles.
- Verify each affected listing and profile, including links, dates and awards. For bulk moves, compare membership and counts before and after. Preserve legitimate multiple affiliations.
