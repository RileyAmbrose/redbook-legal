# Redbook — Privacy Policy

_Last updated: May 3, 2026_

Redbook ("the app") is a personal recipe-book app built by Riley Ambrose. This policy explains what data the app collects, how it is used, and how you can delete it. The app is designed to collect as little data as possible while still letting you save and organize your recipes.

If you have questions, email **jrambr0s3@gmail.com**.

---

## What we collect

When you create an account, we store:

- **Email address** — used to sign in and recover your account.
- **Profile information you enter** — username, display name, bio, profile visibility, and the title you give your collection.
- **Recipes you save** — including the source URL (when you clip from the web), the parsed title, ingredients, instructions, your personal notes, ratings, and any photos you choose to upload.
- **Collections and tags** — how you organize your recipes.
- **Social activity** — who you follow, comments you leave, recipes you fork.

All of this is data you actively provide. The app does not run analytics SDKs, advertising trackers, location services, or third-party fingerprinting. There is no Apple App Tracking Transparency (ATT) prompt because nothing in the app tracks you across other apps or websites.

## What we do not collect

- We do not collect your contacts, calendar, location, or device identifiers.
- We do not store the original HTML or full text of websites you clip from. Only the source URL and the parsed recipe fields are saved.
- We do not store the photos you import for parsing. They are sent once to our parsing service, used to extract recipe text, and discarded.
- We do not sell, rent, or share your data with advertisers.

## Where your data lives

- Account data, recipes, and uploaded photos are stored in **Supabase** (Postgres database and object storage hosted in the United States). Supabase acts as our data processor.
- Recipes you clip from URLs or import from photos are sent to **OpenAI** (GPT-4o) for one-time parsing into structured data. OpenAI receives the URL contents or image only at the moment of parsing and is not used for training per OpenAI's API terms.
- All network traffic to and from the app uses HTTPS / TLS.

## What is public vs. private

By default, profiles and collections are public, in the spirit of a shared cookbook. You can change this at any time in your profile settings:

- **Profile visibility** — public or private.
- **Collection visibility** — public or private (inherits from your profile by default).
- **Recipe-level visibility** — individual recipes can override their collection's setting.

Comments are visible to anyone who can see the recipe entry they are attached to. Blocked users cannot see your content.

## Recipe content and copyright

You are responsible for the recipes you clip and import. You agree only to save content for personal use and not to redistribute copyrighted material in violation of the source's terms. The app is intended for personal recipe collection, not as a republishing platform.

## Children

Redbook is not directed at children under 13. We do not knowingly collect data from children under 13. If you believe a child has created an account, contact us and we will delete it.

## Account deletion

You can permanently delete your account at any time from inside the app:

**Profile → Delete Account.**

Deletion is immediate and irreversible. It removes your profile, recipes, collections, photos, comments, follows, and any other data tied to your account. Backup snapshots of the database may persist for up to 30 days for disaster recovery before being overwritten on rolling schedule.

If you cannot access the in-app option for any reason, email **jrambr0s3@gmail.com** with your account email and we will delete the account on your behalf within 7 days.

## Changes to this policy

If we materially change how data is handled, we will update this page and the "Last updated" date above. Continued use of the app after a change means you accept the updated terms.

## Contact

**Riley Ambrose**
Email: jrambr0s3@gmail.com
