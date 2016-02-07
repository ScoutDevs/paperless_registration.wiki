### Entities
- Council
  - Professional
  - District
    - Subdistrict
      - Chartering Organization
        - Unit
          - Scout
- Volunteer
- Guardian (including parents)
- Digital approval
- Role
- Users

### Other data
- Data from BSA National

### Relationships
- Roles exist within the various levels of the organization
- Volunteers can fit in anywhere, in a 1:n relationship, and include a Role reference
- Scouts can have one or two Guardians
  - Digital approval exists between Guardian and Scout
- Users can be Professionals, Volunteers, or Guardians
- Professionals exist only within the Council
- Scouts exist only within the Unit