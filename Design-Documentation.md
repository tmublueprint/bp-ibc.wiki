# Project Structure
## High-level
<img width="989" height="253" alt="screen1" src="https://github.com/user-attachments/assets/f0be2e9d-3440-4649-9110-144ae09aea4b" />

***

### What components our app includes:

<img width="748" height="807" alt="Screenshot 2025-10-16 at 5 10 23 PM" src="https://github.com/user-attachments/assets/ea8a3e32-c01c-449b-8b20-635240ec7bae" />

**Color indicator**: Green (high priority for current milestone) -> Red (least priority for current milestone)<br>
**Milestone**: every 4 month (in this case, our first MVP on February 2026)

***

### Architecture
<img width="966" height="795" alt="Screenshot 2025-10-16 at 5 15 14 PM" src="https://github.com/user-attachments/assets/b829dcf7-3d95-487b-ae23-5e237d875fa3" />

***

End-to-end flow:<br>
1. UI changes happen, changes are stored locally to avoid constant update to the database. (We periodically perform an autosave every 30s)
2. When save occurs, API request is sent to individual services responsible
3. Service performs check and business logic before updating the database with new changes

## Frontend Details
### Defining editable regions

We plan on building a template for the NPO, then give the option to modify it via our admin-side website builder. In this case, it is important that we define the editable regions of our website. On a high-level, how does this work?<br><br>
**Defining our Content JSON Schema**:<br><br>
Every page consists of content that we define editable through labels in HTML, then when we render edit-mode, we can grab the elements with the editable label on the page. Once we have our element, we can just modify that element's content to whatever we want. Then when we save, update that element's version to indicate the new changes. Since for now we're just editing text, we wouldn't have to worry about nested JSON object.<br><br>

**_Example:_**<br>
`
{
  "head.title": "Together, We Make a Difference",
  "head.subtitle": "Join our mission.",
  "mission.heading": "Our Mission",
  "mission.body": "We support local communities...",
  "donate.ctaLabel": "Donate Today",
  "footer.copy": "© 2025 Your NPO"
}
`

***

## Page Versioning
We need to keep track of the versioning of our pages as we edit them, a simple implementation is to just start with 1 and increment it as we go. Every 30 second, we save the latest version, then when we publish our site, we just use the latest version of the page. Now a good question is, do we keep multiple versions? Keeping older versions may increase the total size of our database, a good strategy is to keep it and cleanup every 90 days or so.<br><br>
**Draft vs Publish**<br><br>
For simplicity sake, for now we just pick the latest page version (draft) and publish without worrying about reverting versions.

***

## Database Schema
Now all things considered, a simple schema for our site builder would be:<br><br>

<img width="683" height="504" alt="Screenshot 2025-10-16 at 9 13 46 PM" src="https://github.com/user-attachments/assets/91013b8c-9eff-4584-94fc-0f481b7a9216" />

***

## API Design
_page_content/update_<br>
* Method: PUT
* Path: /api/sites/{site_id}/pages/{page_id}
* Body: TBD
* Behavior: update page content and append new version<br><br>

_page/get_<br>
* Method: GET
* Path: /api/sites/{site_id}/pages/{page_id}
* Behavior: return latest content<br><br>

_site/get_<br>
* Method: GET
* Path: /api/sites/{site_id}
* Behavior: return site summary<br><br>