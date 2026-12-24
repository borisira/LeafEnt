# LEAF Entertainment

An editorial entertainment site for news, music charts and conversations. The motto is **Let 'Em All Fly.** Built with React, TypeScript and Vite, with responsive layouts and Poppins typography.

## Run locally

Requires Node.js 20.19+ or 22.12+.

```sh
npm install
npm run dev
```

Vite prints the local URL when the development server is ready.

## Checks and production preview

```sh
npm run lint
npm run build
npm run preview
```

## Sections

- Home: rotating featured story and previews for News categories, all chart types, LEAF HOT PICKS and Podcast episodes, with advertisement templates between sections and a main sponsor banner before the footer.
- Charts: Top 10 local songs, East African songs, local albums, international songs and international albums, plus LEAF HOT PICKS with a genre on every song. Chart rows can show the previous week's position and whether a song moved up or down. Journalists can submit chart entries with cover art and release dates for editor review; chart entries do not link to music platforms.
- News: local entertainment, international stories, sports, fashion and culture. Search published stories by keyword, publication date and category; the header also provides a keyword search. Cards show the title and lead and open a dedicated full-story page. Ad templates include two horizontal banners and two stacked vertical placements on the right.
- Podcast: The LEAF XTRA Podcast, with distinct LEAF Exclusive local-upload and YouTube sections, plus category filtering for Local entertainment, International, Sports, Music and Other. Each episode has an editor-selected category. A main sponsor banner separates the Exclusive and YouTube sections. Empty source sections show clearly labeled layout-preview rows, not playable episodes. Local uploads play only in the on-site player; YouTube videos are embedded and labeled separately. Exclusive episodes include public opinions and feedback saved in this browser.
- Contact: FAQs, viewer-opinion form, story-tip form with supporting images, social links and footer note form.
- Dashboard: use the Dashboard link to open sign-in. Admins manage accounts, website settings, viewer opinions and story submissions; Chief Editors can review viewer opinions and story submissions; Journalists manage their own drafts and see feedback on their stories.

Navigation uses hash routes, so the site works on a static host without server-side route configuration. The public header language selector switches between English and Kinyarwanda and remembers the selection in this browser. Public page text is translated through the Vercel API proxy; the motto and navigation menus remain in English.

## Kinyarwanda translation

The Kinyarwanda selector uses a bundled, approved text dictionary in `src/App.tsx`. It does not call Google Translate or another translation API, and it does not require server-side API keys. Dynamic editorial articles remain in their authored language until bilingual article fields are added.

Admins can edit the masthead, Home, Charts, Podcast and Contact copy, plus social media destinations and the main sponsor's website or social link, in Website settings. Each non-sponsor ad space has its own image/GIF upload and preview; the header creative is limited to 2 MB and the other creatives to 1 MB. Uploads are stored in this browser. The main sponsor placement remains separate. Admins and Chief Editors can download supporting images and locally uploaded videos attached to story tips from the Story submissions inbox; downloads are only available when the browser holding the local upload is accessible.

## Prototype content

On first use, create the initial Admin account at the dashboard login page. Admin passwords must be at least 10 characters. Admins add employees with a name, username, email, role and initial password from Team Access. Admins can edit employee details and manually set or reset their passwords. Admins can also delete employee accounts; their stories and feedback remain assigned to the Admin who deletes the account.

Journalists can add and edit their own story and podcast drafts but cannot publish or delete them. Chart entries can include a chart category, title, artist, release date and uploaded cover image; journalists submit them for review, and only an Admin or Chief Editor can publish or delete entries. Story editing includes a title, lead, full body, uploaded image or image URL, image description, and optional YouTube link. Podcast episodes include a category, thumbnail, title, summary and exactly one video source: a YouTube link or a local upload. Local uploads are labeled **LEAF Exclusive** and play in the on-site player; YouTube episodes are labeled separately and embedded. Exclusive episode feedback is associated with its episode and shown with a name and message; it is local-browser prototype persistence. Local video files are stored in the current browser's IndexedDB in this prototype, so a server-backed upload service is required to deliver them to visitors on other devices. The Podcast thumbnail's play control switches to the video output. Published Podcast episodes are grouped by video source and ordered newest first within each group. Uploaded images are resized and stored in this browser's local storage. Drafts stay out of public pages until an Admin or Chief Editor publishes them; published News articles show the author, publication date/time, full story, public reader feedback and feedback form. Feedback submitters must consent to display their name and message; their email remains in the dashboard inbox. Admins and Chief Editors can delete sensitive feedback, which removes it from the story and local inbox. Story views are counted when a reader opens the full story page. Chief Editors and Admins can edit, publish and delete stories and podcast episodes. All account roles have a My password page and can change only their own password after entering the current password. Admins also manage employee accounts and website settings. Reader opinions and story tips are stored separately; story tips can include up to four supporting images and locally uploaded videos. Journalist story feedback remains linked to the story author and is shown only to that journalist, while Chief Editors and Admins see all such feedback.

Accounts, story edits, website settings, submissions, feedback and review state persist in this browser's local storage. Passwords are salted and hashed locally, but this dashboard is still an unauthenticated client-side prototype: local storage and UI role checks are not secure access control and do not sync to a server. Use server-backed authentication and storage before deployment. Submission forms show local confirmation only; they do not deliver email or verify claims/images.

Stories, feedback messages, illustrative News stories, Podcast episodes, Hot Picks and default chart rows in `src/App.tsx` are layout samples, not verified reporting or real recommendations. Three illustrative stories are included in each News category; three sample Podcast episodes and three sample Hot Picks are also provided. The Hot Picks page remains limited to 20 items. Uploaded chart entries appear ahead of sample rows and each chart remains limited to ten entries; chart information is managed locally and is not fetched from or linked to music platforms. Contact forms currently provide local confirmation only and need an email/API integration to deliver submissions. Replace the sample contact address before publishing. Photos and Poppins are loaded from external services, so those assets require an internet connection.