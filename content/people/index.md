---
title: People

type: landing

sections:
  - block: hero
    content:
      title: Current WING members
      caption: "WING with alumni @ ACL '24 (Bangkok, Thailand)"
    design:
      background:
        image: 
          filename: 'acl24-banner.jpg'
          position: center
          size: cover             # Covers entire background
          filters:
            brightness: 0.2
        text_color_light: true
      parallax: true         # Optional parallax effect

  # Current WING Block
  - block: people
    content:
      # title: Meet the Team
      # Choose which groups/teams of users to display.
      #   Edit `user_groups` in each user's profile to add them to one or more of these groups.
      user_groups:
          - Principal Investigator / Research Fellows / Staff
          - Doctoral Students
          - Masters Students
          - Undergraduate Students
          - Visitors / Interns
          - Faculty Collaborators
      sort_by: Params.date
      sort_ascending: true
    design:
      show_interests: true
      show_role: true
      show_social: true

  - block: hero
    content:
      title: WING Alumni
      caption: "WING with alumni @ ACL '24 (Bangkok, Thailand)"
    design: &archive_banner
      background:
        image: 
          filename: 'acl24-banner.jpg'
          position: center
          size: cover             # Covers entire background
          filters:
            brightness: 0.2
        text_color_light: true
      parallax: true         # Optional parallax effect

  # Alumni Block
  - block: people
    content:
      user_groups:
          - Staff Alumni
          - Doctoral Alumni
          - Masters Alumni
          - Undergraduate Alumni
          - Graduate Intern Alumni
          - Undergraduate Intern Alumni
          - Pre-University Alumni
      sort_by: Params.date
      sort_ascending: false
    design: &archive_listing
      show_interests: false
      show_role: true
      show_social: false
      show_avatar: false # hides photos in this listing only; profile pages still show them (see layouts/partials/blocks/people.html)

  - block: hero
    id: past-collaborators
    content:
      title: Past Collaborators
      caption: "WING with alumni @ ACL '24 (Bangkok, Thailand)"
    design: *archive_banner

  - block: people
    content:
      user_groups:
          - Past Collaborators
      sort_by: Params.date
      sort_ascending: false
    design: *archive_listing

---
