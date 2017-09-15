# NAIP Customizations of Loris

### Project-level Permissions

This feature is hidden behind a `useProjectPermissions` config setting. 

Users can be associated with multiple projects and access is governed by which projects a user belongs to. We introduced a `user_project_rel` table to facilitate this. If this feature is enabled a user may only view/edit candidates belonging to a project which the user also belongs to.

Users can be added to or removed from projects via the user accounts module.

The following modules have been updated to check project permissions and limit data accordingly:
- Candidate List
- Candidate Parameters
- Create Timepoint
- Dashboard
- Imaging Browser
- Instrument List
- New Profile
- Timepoint List

The bulk of the changes can be found this [commit](https://github.com/naiploris/Loris/commit/56fb468e98d903edbe2b5b9c468c38659cfff4d6).