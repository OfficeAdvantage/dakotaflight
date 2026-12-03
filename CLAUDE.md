# Dakota Flight Center website: notes for Claude

This repository is the public website for Dakota Flight Center, served at dakotaflight.com.
The people asking for changes here are usually not developers. Most often it's a member of
Dakota Flight Center's staff working in their own Claude account, with contributor access to
this repository, which Office Advantage hosts. They describe what they want
in plain English, such as "change the phone number" or "add a photo of the new plane".

## How the site works

- Plain static HTML, CSS and JavaScript, based on the BootstrapMade "UpConstruction" template.
  There is no build step, framework, CMS or database.
- Hosted on GitHub Pages from the `main` branch. Anything merged into `main` is live on
  dakotaflight.com within a minute or two.
- `CNAME` holds the custom domain and `.nojekyll` turns off Jekyll. Never edit or delete either.
- Pages are the `.html` files in the repository root. Images live in `assets/img/`.
  Site-specific styles go in `assets/css/mystyle.css`. Leave `assets/css/main.css` and
  everything in `assets/vendor/` alone.

## Shared parts of every page

The header and navigation menu and the footer are copied into **every** `.html` file. There is no
shared include. When someone asks to change the menu, footer, phone number, address, email or
social links, make the same change in every page and say how many files changed.

## How to make a change

1. Work on a new branch and open a pull request against `main`. Don't push straight to `main`;
   the pull request keeps a record of each change and makes it easy to undo. The person asking
   owns the website and publishes their own changes: after opening the pull request, summarize
   the change in plain language and ask whether to publish it. When they say yes, merge the pull
   request yourself. Tell them it will be live on dakotaflight.com within a couple of minutes.
   If they ask to undo a change that's already live, open and merge a pull request that
   reverts it.
2. Keep each change small and limited to what was asked for. Don't restyle or reorganize pages,
   rename files or "tidy up" unrelated code.
3. When adding a new page, copy an existing page that has a similar layout so the header,
   footer and styles match. Then link it from the navigation menu on every page if asked to.
4. Images: put them in `assets/img/`. Use lowercase names with hyphens and no spaces, and keep
   them under about 500 KB. Always give each image a meaningful `alt` description.
5. Check that every link and image path you add points to a file that exists.
6. In the pull request description, explain the change in plain language and list the
   pages it touched, so a non-technical reviewer can understand it.

## Things to watch for

- The contact form on `contact.html` sends through Web3Forms. Its hidden `access_key` field must
  stay exactly as it is. Never paste passwords, account logins or other private details into
  any file in this repository, because the repository is public.
- Some pages still contain template placeholder text, like "Lorem ipsum", or template leftovers.
  If you notice it near what you're editing, mention it. Only replace it when asked to, and
  only with wording the person gives you. Never invent facts about the business, such as
  prices, aircraft, instructors, certifications or hours.
- When something is unclear, such as which page or what the new wording should be, ask before
  editing.
