# crPMT
Front end for the Clinical Research Project Management Tool

Versioning convention:  [major releases].[new features/major fixes/].[minor fixes]

## Requirements
- Node.js, installation with nvm is recommended (tested with v24.11.0)
- Yarn (tested with 1.22.22)

## Installation
- Run `yarn install` to install all required packages

For local deployment:
- Run `ng serve --open` to serve the Angular app locally

For deployment on server:
- Run `./build.sh` (see script usage with `-h`)

## Changelog

## [1.0.2] - 2026-12-09
- Fix CTU evaluations not displaying the most recent evaluation
- Fix unresponsive page when clearing CTU selection on Study CTU page
- Fix project and study lists not displaying flag emojis
- Fix race condition when loading CTUs on Study and Study CTU pages, that resulted in not display country flag emojis properly

## [1.0.1] - 2026-11-06
- Improve saving speed
- Fix dropdowns appearing behind modals

## [1.0.0] - 2026-11-06
### Global
- Added a confirmation modal on exiting add/edit page with unsaved changes
- Improved project and study lists display
- Fixed EuCos appearing in EU Project Coordinator, Coordinating Investigator, and Site PI dropdown lists
- Fixed studies not being deleted when deleting a project
- Fixed CTU list
- Fixed data loss caused by infinite loading error on save
- Locked services (Study and CTU) dropdown and removed duplicated central pharmacovigilance value
- Removed position field from Person items and hid country and EuCo field depending on field location
- Fixed jumps when scrolling in dropdown lists
- Fixed dropdown lists height shrinking too much with few items
- Fixed reporting periods tooltip extending out of page with long text
- Improved app speed by reducing queries to the back-end
- Other various improvements
### Project
- Added free text field to specify private funding name when selecting private funding as funding source
- Added KO meeting date field
- Removed character limit on Full Name of EU project field
### Study
- Added ECRIN acknowledgement checkbox field
- Added internal KO meeting date, stakeholder KO meeting, internal closing meeting and archive date fields
- Added User satisfaction survey section
- Removed summary field character limit
### Study Country
- Modified N/A checkboxes to apply to safety notifications sub-sections instead of per item
- Fixed/re-enabled Safety Notifications - CTIS checkbox field
### Study CTU
- Modified CTU contact name to be manually filled instead of automatically filled by SharePoint data
- Fixed SAS verification and CTU evaluations not displaying the most recent item
### Centre
- Added background color to Centres
- Added competitive checkbox field next to expected number of patients
- Modified pharmacy field to checkbox instead of free text

## [0.15.0] - 2026-09-29
- Added Initial Agreement and Amendments section both at Study and CTU level (Sponsor-ECRIN for Studies and ECRIN-CTU for CTUs)

## [0.14.1] - 2026-05-29
- Fixed missing CTU contact person name and email

## [0.14.0] - 2026-05-19
- Added publications at Project level

## [0.13.0] - 2026-05-05
- Added NC and RAF info fetched from SharePoint at Study level

## [0.12.0] - 2026-04-28
- N/A checkboxes are now linked between initial regulatory submissions and end of trial notifications who have the same authority name

## [0.11.1] - 2026-04-27
- Fixed modal windows appearing behind global header

## [0.11.0] - 2026-04-24
- Added fetching of CTUs directly live from SharePoint
- Added fetching of CTU SAS verification from SharePoint at Study CTU level

## [0.10.2] - 2026-03-18
- Added MSAL events logging to debug infinite loading issue
- Attempt to fix infinite loading

## [0.10.1] - 2026-03-13
- Fixed CTU not displaying in CTU list if CTU has no country assigned to it

## [0.10.0] - 2026-03-05
- Revamped aside menu
- Revamped global header, now not sticky
- Added sticky headers to non-global headers

## [0.9.0] - 2026-02-27
### Global
- Improved links UI to lower levels (now visually better and more visible)
- Small improvements for navigation separators in breadcrumbs

## [0.8.0] - 2026-02-27
### Global
- Replaced "smiley logo" with the ECRIN logo
- Renamed "Studies" to "Clinical Studies" where applicable
- Added navigation buttons in breadcrumbs for quick navigation to any lower level
### Project
- Hid timelines chart if no reporting periods
### Study
- Removed new study button on studies list component
- Fixed study short name not being mandatory
- Fixed infinite loading when saving a study with no study countries
- Inverted "Agreement (Sponsor - ECRIN)" and "Coordinating Investigator" fields order
- Clicking an option in the first dropdown of the "Regulatory framework" field now clears all values in the second dropdown
### Study country
- "Ethics Committee" and "National Competent Authority" names in the "Initial regulatory submission" and the "End of trial notifications" sections now cannot be edited, and the items cannot be deleted either
- Added N/A checkbox that hides the other fields in the "Initial regulatory submission" and the "End of trial notifications" sections, however for now the checkboxes are not linked between sections. "Not applicable" is displayed instead of the view page
- Other bugfixes related to "reusing" an existing study country

## [0.7.2dev] - 2026-02-23
- Fixed "New" button text consistency ("New" everywhere instead of "Add" sometimes)
- Removed underline on "study countries" label in Study page
- Added more spacing around page sections
- Removed empty comment rows in Notification and Submission if there are no comments

## [0.7.1dev] - 2026-02-10
- Fixed some imports
- Fixed person modal already having blank country selected
- Fixed saving on Study Country Page (redirection + CTIS Study Country sub-components)

## [0.7.0dev] - 2026-02-06
### Global
- Modified delete buttons to not ask for confirmation (for now, only if the item to be deleted has only been locally added for components where deleting an item like this is permanent)
- Improved UI in various places
### Project
- Added timelines according to consortium (reporting periods)
### Study
- Added lead CTU and agreement (signed + date) fields
- Fixed characters remaining number for summary field (when editing a Project with multiple studies)
### Study country
- Improved submissions and notifications display
- Renamed "New submission" button to "Other authority submission"
- Added Safety Notifications (Annual Progress Report + DSUR), with an unfinished feature to enable countries that are part of CTIS to share the same safety notifications
### Study CTU
- Added CTU Evaluation field (display-only) with data fetched from SharePoint list
- Added ECRIN-CTU agreement (with agreement amendments)
### Centre
- Added "Greenlight to start recruitment" field
- Added Visits (SIV, MOV, COV)
### Other
- Added Apache ECharts library for data viz
- Code cleaning
- Various bug fixes

## [0.6.0dev] - 2026-01-06
- Replaced LS AAI login system with Microsoft Entra
- Code cleaning (removal of files unused from the crDSR)

## [0.5.1dev] - 2025-11-06
- Fixed a visual bug where when adding a study, certain dropdown fields looked like they already had a blank value selected

## [0.5.0dev] - 2025-11-06
### Global
- Changed many field/section names
- Improved links to previous level in view pages titles (added breadcrumbs)
- Visual improvements in all view pages
- Panels (e.g. studies in projects) are now expanded by default when adding a new item
### Project
- Added Name of the EU Project Coordinator field
### Study
- Added second dropdown field for Regulatory Framework if CTR or COMBINED is selected in the first dropdown
- Added total number of patients expected field (was displayed but not functional)
- Added Study Summary character limit (with remaining characters displayed)
- Replaced recruitment start and end fields with recruitment period, with number and unit fields
- Added total number of sites per country display view page
- Removed site count per CTU in study countries display, added count at study country level instead, added centres display and study CTUs are now links
### Study country
- Added initial regulatory submissions, amendments, other types of notification, and end of trial notifications
- Added display of CTUs and their services and sites
### Study CTU
- Added Lead CTU, contact name and SAS verification (moved from removed "togglable" CTU info display), list of services fields, as well as proper sections
### Centre
- Changed hospital field to a dropdown with addable items
- Changed site number field to a checkbox + text field if checkbox is checked
- Added expected number of patients field
- Removed recruitment greenlight field
### Other (technical) changes
- Fixed item type display when deleting an item from a list page
- Upgrade from Bootstrap 4 to 5
- Code cleaning

## [0.4.1dev] - 2025-08-26
- Modified some field names in project and study pages to match the specifications

## [0.4.0dev] - 2025-08-26
- Added all EuCos to the list of selectable persons of various fields, they are also associated to a country and have "EuCo" status
- Added person list page to modify persons info
- Project and study views display less info, with links to go to the next "level" of info (project -> study, study -> study country)
- Organised fields in project and study pages by section, following the specifications (and other interface improvements)
- Project: added public summary field, modified coordinator field to be a dropdown with organisation objects, removed services field
- Study: added sponsor organisation, sponsor country, medical fields, rare diseases, complex trial design, complex trial type, coordinating euco, coordinating country, services fields
- It is now possible to add and properly edit a single study
- Fixed some dropdown values in various fields

## [0.3.0dev] - 2025-07-10

- Added funding sources, total patients expected, coordinator, PI, cEuCo, and ECRIN services fields to projects
- Added trial registration, PI, sponsor, population, recruitment start, recruitment end, first patient in, last patient out, treatment and follow duration per patient, and treatment period per patient fields to studies
- Added centres in study CTUs (multiple centers per CTU) with site number, town, hospital, PI, patients expected, recruitment greenlight, MOV expected number, and first patient visit fields
- For funding sources, ECRIN services, and PI fields, it is possible to add and delete items from the list of options
- Remove submission and approval date fields from study countries
- Fixed issue where adding a project with multiple studies in a certain order would have them added in a different order than displayed
- Changed country order to sort by country name rather than country code
- Cleaned study status values list (e.g. `2_Running phase_Follow up` -> `Running phase: Follow up`)

## [0.2.2dev] - 2025-06-12

- Fixed not being able to edit/save individual study properly

## [0.2.1dev] - 2025-06-12

- Fixed country flag emojis not being displayed in Chromium-based browsers
- Fixed CTU fixed info display button opening the wrong panel when the same country appeared in 2 different studies

## [0.2.0dev] - 2025-06-11

- Added study CTUs
- Fixed project and study deletion from project and study list pages
- Removed extra notifications when saving to keep only one (when saving successfully)
- Improved app speed by only querying the DB for "static" data (countries, CTUs) once
 
## [0.1.0dev] - 2025-05-23

- Adding multiple studies in one project is now possible
- Improvements to form validation when saving, including scrolling to form error
- Added confirmation window on study deletion
- Improvements to project/study/study countries UI
- Deleting a study country is now possible
- Fixed/improved lead country field (was a checkbox not shared between countries before)
- Added full list of countries selectable in study countries
- Changed study status field to a dropdown list of the values currently mentioned in the specs sheet
- Added a changelog!
- Other minor QoL improvements
 
## [0.0.1(dev)] - 2025-03-18
 
- First prototype of the PMT
