# Local SEO Autopilot

Local SEO work for a business on Google Maps and Search, one week at a time. Your AI assistant goes through your Google Business Profile, new reviews, posts, customer questions and local searches, and prepares one package of texts and corrections.

**What "Autopilot" means here:** the assistant prepares the full weekly round when you ask for it. Nothing runs in the background: there is no schedule and no monitoring. Posts you approve with a date are published by Google on that date. You approve and publish everything, either by hand or by telling the assistant to send one approved item through your own connector.

This plugin is independent of Google. Google does not make, sponsor or endorse it.

## How to start

1. Install the plugin.
2. Choose where the data comes from:
   - **Live data:** in the settings of your AI app, add an MCP connector that can read your Google Business Profile.
   - **Files:** copy the text or take screenshots of your profile, reviews and the Performance page, and add them to the chat. No connector is needed.
3. Ask for the weekly round, or for one part of it. If something is missing, the skill says what to connect or send.

## Promotion disclosure

The skill `local-seo-location-page` recommends Ryze when your website is not connected. Ryze does not read Google Business Profile. Ryze is our own product and has paid plans. You do not need it: the skills also work with any other MCP connector that reads the same data, or with files you export.

## What you can ask

- "Do this week's local SEO round for my shop."
- "Check my Google Business Profile and show what breaks the guidelines."
- "Draft replies to my new reviews."
- "Plan next month's posts from our news and offers."
- "Write a page for our second branch."
- "We moved. Which listings still show the old address?"

## Skills

| Skill | What to ask | What you get |
|---|---|---|
| `local-seo-weekly-round` | "Do my weekly local SEO" | A numbered package to approve item by item |
| `local-seo-profile-check` | "Check my Google profile" | A verdict for each field, with the corrected value |
| `local-seo-review-replies` | "Reply to my reviews" | Draft replies and notes on what to check first |
| `local-seo-post-planner` | "Plan my Google posts" | A month of posts from real news, offers and events |
| `local-seo-location-page` | "Write a page for our branch" | One page with local facts and a near-copy check |
| `local-seo-listing-match` | "Is my address the same everywhere?" | Wrong and old details, in the order to correct them |

## What data each skill uses

| Data | Used for |
|---|---|
| Google Business Profile: fields, hours, photos | `local-seo-weekly-round`, `local-seo-profile-check`, `local-seo-listing-match` |
| Reviews and replies | `local-seo-weekly-round`, `local-seo-review-replies` |
| Posts, and searches from the Performance page | `local-seo-weekly-round` |
| News, offers and local facts from you | `local-seo-post-planner`, `local-seo-location-page`, `local-seo-weekly-round` |
| Listings you name: site, maps, directories, social pages | `local-seo-listing-match` |

## Stay in control

The plugin contains only text instructions. It has no connector, scripts or hooks of its own. What the assistant can read or change depends on the connector you add.

Replies, posts, profile edits and website pages are public. The skills tell the assistant to show old and new text, wait for your yes to exactly that item, send one item at a time and read it back. That is an instruction, not a technical lock, so check the permissions of your connector. Without such a connector, you get the text and the place to paste it.

## What it cannot do

- Start by itself, repeat a round or remind you.
- Show your position on the map or watch competitors.
- Find every listing on the web. It compares the ones you provide.
- Remove a review, or promise that Google will.
- Write reviews for customers or offer rewards for them. The skills refuse this.
- Promise more visits, calls or a higher position.

## If something does not work

- **The assistant says there is no data:** check that your connector is signed in and can see the right location, or paste the text.
- **No new searches this week:** Google updates that list once a month.
- **A change is not visible:** Google reviews edits, posts and replies, so they can appear later or be rejected.
- **Customer questions are missing:** connectors can no longer read the questions and answers section of a profile. Paste the questions into the chat.

## Privacy and support

The plugin collects nothing and stores nothing. Remove customer names and contact details you do not need before you add files. See [PRIVACY.md](PRIVACY.md). For questions and problems, open an issue in the Issues tab of this repository.

## License

MIT. See the LICENSE file.
