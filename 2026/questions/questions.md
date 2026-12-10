# State of CMS 2026: the questions

The form as people saw it, in English. 44 questions, numbered Q1 to Q44; one comment field per CMS has no number. Not everyone saw every question: the routes and conditions are under each section and question.

Free-text answers and emails are never published. The form itself, to reuse, is [survey.json](survey.json).

## About you

### Q1: What is your role?

`role` · One answer, required

- Front-end developer
- Full-stack developer
- Back-end developer
- Designer
- Content editor or marketer
- Founder or business owner
- Product or project manager
- Student
- Other (with a text field)

### Q2: How many years of experience do you have with websites?

`years` · One answer, required

_Building or managing websites._

- Less than 1
- 1–2
- 3–5
- 6–10
- 11–20
- More than 20

### Q3: Who do you make websites for?

`workplace` · One answer, required

- Clients, as a freelancer
- Clients, at an agency
- My company or employer (in-house)
- Myself (personal or hobby)
- I'm studying at school or university

### Q4: How many people work at your company?

`orgSize` · One answer, required

_Freelancers: select “Only me”._

Shown unless Q3 is one of "Myself (personal or hobby)", "I'm studying at school or university".

- Only me
- 2–10
- 11–50
- 51–250
- 251–1,000
- More than 1,000

### Q5: How many websites do you work on now?

`sites` · One answer, required

- None now
- 1
- 2–5
- 6–20
- 21–100
- More than 100

### Q6: In which region do you live?

`region` · One answer, from a list, optional

- Europe
- North America
- Latin America
- Asia
- Africa
- Oceania

### Q7: Have you built or managed websites with a CMS in the last 12 months?

`usesCms` · One answer, required

- Yes
- No

**Next:** if Q7 is "No", go to No CMS this year; if Q7 is "Yes", go to Your experience.

## No CMS this year

### Q8: How do you manage website content without a CMS?

`contentInstead` · Several answers, required

- In the code (templates or components)
- Markdown or MDX files in the repository
- A spreadsheet, Notion or Airtable
- I tell an AI tool to change the site (Lovable, v0, Claude Code or similar)
- Someone else manages it
- I don't manage website content (only answer)
- Other (with a text field)

### Q9: Why did you not use a CMS?

`whyNoCms` · Several answers, optional

- My sites do not change much
- It is faster to edit the code
- A CMS is too complex for my needs
- Cost
- An AI tool makes the changes for me
- I did not find a CMS that fits
- Other (with a text field)

## Your experience

### Q10: Which CMSs have you heard about or used in the last 10 years?

`cmsKnown` · Several answers, required

Answers: the CMS list below, plus up to 5 other CMSs people type in (Other CMSs).

## Your experience: Each CMS

### Q11: What is your experience with this CMS?

`experience` · One answer per row, required

One row for each CMS in the answers to Q10.

| Answer | |
| --- | --- |
| `usedYes` | Used it, would use again |
| `usedNo` | Used it, would not use again |
| `wantTry` | Heard of it, would like to learn |
| `notInterested` | Heard of it, not interested |

## Your experience, last 12 months

### Q12: Which of these did you use in the last 12 months?

`usedThisYear` · Several answers, required

_Static site: hand-coded or made with a site generator. AI-built: made with Lovable, v0 or a similar tool._

Answers: the answers to Q11 ("Used it, would use again" or "Used it, would not use again").

Answers: "Custom-built CMS", "Static site, no CMS" and "AI-built site, no CMS".

## Your experience, last 12 months: Each CMS

### Q13: Who chose this CMS?

`chooser` · One answer per row, required

One row for each CMS in the answers to Q12.

| Answer | |
| --- | --- |
| `me` | I did |
| `team` | My team and I |
| `devOrAgency` | A developer or an agency |
| `management` | IT or management |
| `client` | The client |
| `unknown` | I don't know |

### Q14: How happy are you with this CMS?

`happiness` · One answer per row, required

One row for each CMS in the answers to Q12.

| Answer | |
| --- | --- |
| `1` | Very unhappy |
| `2` | Unhappy |
| `3` | Neutral |
| `4` | Happy |
| `5` | Very happy |

### What do you like or not like about this CMS?

`cmsComment` · Free text (not published), optional

One row for each CMS in the answers to Q12.

### Q15: What type of CMS is this CMS?

`architecture` · One answer per row, required

_Select how you use it._

Shown if Q1 is not "Content editor or marketer".

One row for each CMS in the answers to Q12 that have no type in the CMS list: custom-built CMSs and CMSs people typed in.

| Answer | |
| --- | --- |
| `allInOne` | Traditional |
| `headless` | Headless |
| `hybrid` | Hybrid |
| `git` | Git-based |
| `builder` | Site builder |
| `unknown` | I don't know |

## Switching CMS

### Q16: Have you switched to a different CMS in the last 12 months?

`switch` · One answer, required

- Yes, or I am switching now
- No, but I tried other CMSs
- No, and I did not try other CMSs
- I started to use a CMS for the first time

### Q17: In the last 12 months, did a change at a CMS company make you think about leaving it?

`vendorChange` · Several answers, required

_Select all that apply._

- Yes, a price change
- Yes, a new owner
- Yes, decisions by its leaders
- Yes, a license change
- Yes, other (with a text field)
- No (only answer)

**Next:** if Q16 is "Yes, or I am switching now", go to Switching CMS; if Q16 is "No, but I tried other CMSs", go to Trying CMSs; if Q16 is one of "No, and I did not try other CMSs", "I started to use a CMS for the first time", go to Content.

## Switching CMS

### Q18: What type of switch was it?

`switchKind` · One answer, required

- Existing sites: I moved their content to the new CMS
- New sites only: existing sites stay on the old CMS
- Both

### Q19: Which CMS did you switch from?

`movedFrom` · One answer, required

_If you switched more than once, select the most important one._

Answers: the answers to Q12.

### Q20: Which CMS did you switch to?

`movedTo` · One answer, required

Answers: the answers to Q12, without "Static site, no CMS".

- No CMS
- Static files

### Q21: Why did you switch?

`switchReasons` · Several answers, at most 3, required

_Select up to 3._

Answers: the reasons list below.

### Q22: How easy was the migration?

`migrationEase` · A scale, optional

Shown if Q18 is one of "Existing sites: I moved their content to the new CMS", "Both".

1 = Very hard, 5 = Very easy

### Q23: Did you use AI for the migration?

`aiInMove` · Several answers, required

Shown if Q18 is one of "Existing sites: I moved their content to the new CMS", "Both".

- Yes, to convert or clean up content
- Yes, to map content models from the old CMS to the new CMS
- Yes, to write migration scripts or code
- Yes, to rebuild templates or frontend components
- Yes, for redirects, URL mapping or SEO checks
- No, I did not use AI (only answer)

### Q24: Apart from the new CMS, did you try other CMSs?

`triedOthers` · One answer, required

- Yes
- No

**Next:** if Q24 is "Yes", go to Trying CMSs; if Q24 is "No", go to Content.

## Trying CMSs

### Q25: In the last 12 months, which CMS did you try most seriously?

`triedCms` · One answer, required

Answers: the answers to Q10, except the answer to Q20.

- Other (with a text field)

### Q26: How far did you go with it?

`tryDepth` · One answer, required

- I read the docs or watched a demo
- I made a local prototype
- I used it in a side project
- I used it in a client or production project

### Q27: Why did you try it?

`tryReasons` · Several answers, at most 3, required

_Select up to 3._

Answers: the reasons list below.

### Q28: What did you decide?

`tryOutcome` · One answer, required

- I will use it
- I may use it later
- I did not decide yet
- I will not use it

### Q29: What stops you from using it?

`heldBack` · Free text (not published), optional

Shown if Q28 is one of "I may use it later", "I did not decide yet", "I will not use it".

## Content

### Q30: Who edits the content of your sites?

`editors` · One answer, required

- Only developers
- Mostly developers, some non-developers
- Mostly non-developers
- Only non-developers

### Q31: How many people edit content on your sites?

`editorCount` · One answer, required

- Only me
- 2–5
- 6–20
- 21–100
- More than 100

### Q32: Which editor do you use with WordPress?

`wpEditor` · Several answers, required

_Select all that you use._

Shown if Q12 includes "WordPress".

- Block editor (Gutenberg)
- Elementor
- Bricks
- Divi
- Beaver Builder
- Classic editor
- Other (with a text field)
- I don't know (only answer)

### Q33: When you need a new landing page, how long does it take until it is live?

`pageTime` · One answer, required

- Less than 1 hour
- Less than 1 day
- 1–3 days
- 4 days to 2 weeks
- More than 2 weeks
- I don't know

### Q34: How much do you agree?

`opinions` · One answer per row, optional

| Answer | |
| --- | --- |
| `sd` | Strongly disagree |
| `d` | Disagree |
| `n` | Neutral |
| `a` | Agree |
| `sa` | Strongly agree |
| `dk` | Don't know |

| Row | |
| --- | --- |
| `headlessConsider` | I am considering a headless CMS |
| `nonDevsAi` | Non-developers can use AI in the CMSs I work with |
| `gitConsidered` | I have considered Git-based CMSs |
| `lockIn` | Vendor lock-in has an effect on which CMS I choose |
| `visualEditing` | Visual design/editing capabilities is a must-have |

### Q35: Where do your sites run?

`hosting` · Several answers, required

_Select all that apply._

Shown if Q1 is not "Content editor or marketer".

- The CMS company's cloud
- Managed WordPress hosting
- Vercel, Netlify or Cloudflare
- AWS, Azure or Google Cloud
- My own server
- Shared hosting
- Other (with a text field)
- I don't know (only answer)

**Next:** if Q1 is "Content editor or marketer", go to Problems; if Q12 has a Headless or Git-based CMS or Q15 is "Headless" or "Hybrid" or "Git-based" for a CMS or Q12 includes "Static site, no CMS" or "AI-built site, no CMS", go to Frontend stack; else, go to Problems.

## Frontend stack

### Q36: Which frameworks or site generators do your sites use?

`frameworks` · Several answers, required

- Next.js
- Astro
- Nuxt
- SvelteKit
- React Router (formerly Remix)
- React or Vue with no framework (Vite)
- Eleventy
- Hugo
- Jekyll
- Gatsby
- Angular
- Laravel, Rails, Django or a different server framework
- Plain HTML and JavaScript
- Other (with a text field)

### Q37: How are most pages rendered?

`rendering` · One answer, required

- Static, at build time
- On the server, for each request
- A mix of static and server
- In the browser only
- I don't know

## Problems

### Q38: What are your biggest problems with CMSs today?

`painPoints` · Several answers, at most 3, required

_Select up to 3._

- Editing experience for non-developers
- Every change needs a developer
- Hard to learn
- Keeping the site on brand
- Content modeling
- Preview of changes before publishing
- Localization
- Media and images
- Pricing
- Plugin updates
- Security
- Migrations
- Vendor lock-in
- Hosting
- Performance
- Developer experience
- Collaboration
- Approval workflows
- Other (with a text field)
- No problems (only answer)

## AI

### Q39: What did you use AI for with your CMS in the last 12 months?

`aiUses` · Several answers, required

- Writing or editing content
- Translation
- SEO metadata or image alt text
- Making images
- Building pages or layouts
- Designing content models or schemas
- Generating templates or frontend code
- An AI agent that edits the site directly (Claude Code, Cursor or similar)
- Other (with a text field)
- I did not use AI with a CMS (only answer)

### Q40: Would you let an AI agent publish changes to your site without a person checking them?

`agentPublish` · One answer, required

- Yes, all changes
- Yes, small changes (text, images)
- No, only drafts that a person checks
- No, agents must not change the site
- I don't know

### Q41: What stops you from using more AI with your CMS?

`aiBarriers` · Several answers, at most 3, required

_Select up to 3._

- Quality of the output
- It does not match our brand or tone
- Company rules or legal risk
- Data privacy
- Cost
- My CMS has no good AI features
- I do not need more
- Nothing (only answer)

### Q42: In the last 12 months, did you change your content to perform better in AI answers?

`aeo` · One answer, required

_AEO (answer engine optimization): making content that AI tools such as ChatGPT, Perplexity and Google AI Overviews show in their answers._

- Yes, it is a main goal
- Yes, a little
- Not yet, but we plan to
- No
- I don't know

## Last questions

### Q43: What is one thing that you want to change about CMSs?

`wish` · Free text (not published), optional

### Q44: Do you want the results? Type your email address.

`email` · Email (optional, not published)

_We keep your email apart from your answers. We use it only to send you the results._

## Lists

### CMSs

| id | Name | Type |
| --- | --- | --- |
| `wordpress` | WordPress | Traditional |
| `drupal` | Drupal | Traditional |
| `hubspot` | HubSpot CMS | Traditional |
| `webflow` | Webflow | Site builder |
| `bitrix` | 1C-Bitrix | Traditional |
| `aem` | Adobe Experience Manager | Traditional |
| `joomla` | Joomla | Traditional |
| `typo3` | TYPO3 | Traditional |
| `contentful` | Contentful | Headless |
| `framer` | Framer | Site builder |
| `tilda` | Tilda | Site builder |
| `wix` | Wix | Site builder |
| `squarespace` | Squarespace | Site builder |
| `dle` | DataLife Engine | Traditional |
| `sanity` | Sanity | Headless |
| `blogger` | Blogger | Traditional |
| `sitecore` | Sitecore | Traditional |
| `storyblok` | Storyblok | Headless |
| `liferay` | Liferay | Traditional |
| `craft` | Craft CMS | Traditional |
| `godaddy` | GoDaddy Website Builder | Site builder |
| `dnn` | DNN | Traditional |
| `prismic` | Prismic | Headless |
| `kentico` | Kentico Xperience | Traditional |
| `ghost` | Ghost | Traditional |
| `optimizely` | Optimizely CMS (Episerver) | Traditional |
| `sitefinity` | Progress Sitefinity | Traditional |
| `expressionengine` | ExpressionEngine | Traditional |
| `duda` | Duda | Site builder |
| `builderio` | Builder.io | Headless |
| `mobirise` | Mobirise | Site builder |
| `contao` | Contao | Traditional |
| `pimcore` | Pimcore | Traditional |
| `datocms` | DatoCMS | Headless |
| `october` | October CMS | Traditional |
| `concrete` | Concrete CMS | Traditional |
| `spip` | SPIP | Traditional |
| `brightspot` | Brightspot | Traditional |
| `strapi` | Strapi | Headless |
| `magnolia` | Magnolia | Traditional |
| `weebly` | Weebly | Site builder |
| `statamic` | Statamic | Traditional |
| `umbraco` | Umbraco | Traditional |
| `silverstripe` | Silverstripe | Traditional |
| `plone` | Plone | Traditional |
| `readdy` | Readdy | Site builder |
| `processwire` | ProcessWire | Traditional |
| `hygraph` | Hygraph | Headless |
| `microcms` | microCMS | Headless |
| `cmsms` | CMS Made Simple | Traditional |
| `studio` | STUDIO | Site builder |
| `kirby` | Kirby | Traditional |
| `contentstack` | Contentstack | Headless |
| `enonic` | Enonic | Headless |
| `payload` | Payload | Headless |
| `directus` | Directus | Headless |
| `keystone` | Keystone | Headless |
| `decap` | Decap CMS | Git-based |
| `sveltia` | Sveltia CMS | Git-based |
| `tina` | TinaCMS | Git-based |
| `keystatic` | Keystatic | Git-based |
| `cloudcannon` | CloudCannon | Git-based |
| `frontmatter` | Front Matter CMS | Git-based |
| `pagescms` | Pages CMS | Git-based |

### Reasons

Used by Q21 and Q27.

- Cost
- Developer experience
- Editing experience for non-developers
- Performance
- AI features
- Security
- Maintenance (updates, plugins)
- Wanted headless (API-first)
- Wanted visual editing
- Wanted content as files in Git
- Wanted content in a database
- Wanted a static site with no CMS
- Changed hosting
- Vendor lock-in
- Data ownership
- Doubts about the vendor's future
- Localization
- Multi-site
- The client or employer decided
- Other
