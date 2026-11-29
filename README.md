# Shoe Beta

**ECE1724: Advanced Web Development, Fall 2026, University of Toronto**

*A web app for choosing climbing shoes*

Final Project Report

**Jenny Qin**  
1006960068 | yide.qin@mail.utoronto.ca

**Jinhua Yan**  
1012858686 | sudojinhua.yan@mail.utoronto.ca

**Ouyi Yang**  
1012421407 | ouyi.yang@mail.utoronto.ca

Repository: https://github.com/jinhuayan/shoe-beta  
Live site: https://shoe-beta-one.vercel.app  
Video demo: see section 9  
AI interaction record: [ai-session.md](ai-session.md)  
November 2026

---

## 1. Team Information

Jenny Qin, student number 1006960068, yide.qin@mail.utoronto.ca.

Jinhua Yan, student number 1012858686, sudojinhua.yan@mail.utoronto.ca.

Ouyi Yang, student number 1012421407, ouyi.yang@mail.utoronto.ca.

## 2. Motivation

Shoe Beta helps climbers pick a climbing shoe and a starting size before they go to a shop to try shoes on. Users answer a questionnaire, get a short list of models with reasons, compare up to three, keep a private record of shoes they have tried, and look up nearby shops.

Buying climbing shoes online is hard. Street size says little about how a shoe will fit. Foot width, toe shape and heel volume all matter, and the same labelled size can fit differently between two models from the same brand. Beginners mostly want comfort, while experienced climbers often want a tighter shoe for bouldering or technical routes. Size charts and reviews rarely say how any of this applies to one particular person.

We picked this problem because it needs most of the technology the course asks for: a structured catalogue, private user data that needs real access control, uploaded files for fitting photos, and an outside service for shop search. We also decided early that the app would not claim to predict fit. Each recommendation lists its reasons, and anything we have no data for is shown as unknown instead of being guessed.

## 3. Objectives

We set five goals.

1. Visitors without an account can browse a catalogue with sources, fill in the questionnaire, and get a short list with reasons. Where a reliable manufacturer guide exists they also get a size reference.
2. Signed-in users can keep a climbing profile, a saved list of shoes, and fitting records with at most one photo each. All of it is private.
3. Choosing a model and choosing a size stay separate. If a shoe attribute is unknown it scores zero and is listed as a trade-off.
4. The project meets the course requirements: full-stack TypeScript, Next.js with the App Router, PostgreSQL, cloud object storage, and two advanced features, which are authentication with authorization and an external API.
5. Inputs are validated, every private route checks ownership, and the project has automated tests, CI and setup steps someone else can follow.

## 4. Technical Stack and Architecture

### 4.1 Stack

Everything is written in TypeScript on Node.js 24. The app uses Next.js 16 with the App Router and React 19, and Tailwind CSS 4 for styling. Instead of generating components with shadcn/ui, we wrote a small set of our own (button, card, notice and form controls under `src/components/ui`) and used Radix UI for the collapsible mobile menu and for the Slot helper. That let us control focus handling, Escape key behaviour and the skip link directly and test them.

Data is stored in PostgreSQL and accessed with Prisma 7 through the `pg` adapter. Schema changes are SQL migrations in `prisma/migrations`. Accounts and sessions use Better Auth with email and password. Photos go to DigitalOcean Spaces through the AWS S3 SDK, and shop search uses the Google Places API (New). Unit tests run with `tsx --test`, integration tests run against a real PostgreSQL database, and browser tests use Playwright. GitHub Actions runs the checks and Vercel deploys from the `main` branch.

### 4.2 Architecture

We built the project as a single Next.js application rather than a React frontend with a separate Express server. With three people, one codebase meant shared types between the pages, server code and database, and less glue between services.

```
Browser (React client components: forms, journal, comparison)
   |
Next.js server (App Router)
   - Server Components: read the catalogue through Prisma
   - Server Action: questionnaire (src/app/questionnaire/actions.ts)
   - Route Handlers: /api/recommendations, /api/profile, /api/fit-records,
     /api/fit-records/[id]/photo, /api/saved-shoes, /api/shops,
     /api/dashboard, /api/account/*, /api/auth/[...all]
   - Better Auth: sessions; ownership is taken from the session
   - src/lib/*: rule modules with unit tests (recommendations, sizing,
     comparison, fit journal, photo validation, shops)
   |
PostgreSQL (Prisma)   DigitalOcean Spaces (private)   Google Places API
```

A few decisions shaped the code. The recommendation, sizing, comparison, journal and photo-validation logic lives in plain modules under `src/lib`, away from the routes and components, so it can be tested on its own. Private routes never trust a user ID sent by the client. They read the user from the session, and database queries match the record ID together with its owner, so asking for someone else's record gives the same 404 as asking for one that does not exist. Private responses are sent with `no-store`, write routes check the Origin header, and secrets stay on the server. The Prisma client and Better Auth are created on first use, which means the app builds and public pages work with no database or auth secret configured.

### 4.3 Database

The schema is in `prisma/schema.prisma`. `Shoe` holds the catalogue: a unique slug, brand, model, source URL, the date the source was checked, a flag for sample data, and enum fields for downturn, stiffness, closure, forefoot width and heel volume, all defaulting to UNKNOWN. `User`, `Session`, `Account` and `Verification` are the Better Auth tables. `ClimbingProfile` has one row per user with foot length, street size, width, toe shape, heel volume, experience, discipline and fit preference.

`FitRecord` stores a shoe a user tried: EU size, overall fit and separate toe, forefoot and heel fit, a rating from 1 to 5, notes, date tried, location, shoe condition and minutes worn. `FitPhoto` stores the metadata for a record's photo (object key, content type, size). Its primary key is the record ID, so a record can have only one photo. `SavedShoe` links a user and a shoe with a composite key.

Deleting a user removes their profile, records and saved shoes. A shoe that is referenced by a record or a saved list cannot be deleted, and a record with a photo cannot be deleted until the photo is removed. The schema was built up over 11 migrations, each one additive so existing data was kept.

### 4.4 Cloud storage

Photos are private objects in DigitalOcean Spaces. The browser never talks to the bucket. The server takes the upload, validates it, writes the object, and then saves the metadata in PostgreSQL. Viewing and downloading also go through the server after it checks who owns the record. Object keys and original file names are not sent to the client. Because everything goes through the server, the bucket needs no public policy and no CORS rule.

## 5. Features

### 5.1 What the app does

Features available without an account:

- Catalogue of 40 shoes from SCARPA, La Sportiva, Evolv, Tenaya, Mad Rock and Unparallel. Each has an official source URL and a review date. Search and the brand, downturn, stiffness and closure filters are kept in the URL.
- Questionnaire and recommendations. Users enter foot measurements, foot shape, experience, discipline and fit preference, and every choice can be set to Unsure. The result is up to three shoes with reasons and trade-offs.
- Size references for five exact SCARPA variants, taken from the manufacturer. Other models show that no reference is available.
- Comparison of up to three shoes, with a shareable URL and an option to show only the rows that differ.
- Shop search that returns climbing shoe retailers near a place the user types in, using Google Places.

Features that need an account:

- Registration, sign-in and sign-out, changing the display name or password, viewing and ending other sessions, and exporting all personal data as JSON.
- A saved climbing profile that can be loaded back into the questionnaire.
- A saved list of shoes. A single shoe or a whole shortlist can be saved, and saved shoes can be opened in the comparison page.
- Fit records with overall, toe, forefoot and heel fit, rating, notes, date, location, condition and time worn.
- One JPEG or PNG photo (up to 2 MiB) per fit record, with upload, view, download and removal.
- A fit journal with search, filters, sorting and comparison of two or three records, plus a per-shoe workspace that lists the sizes already tried.
- A dashboard that summarises the profile, recommendations, counts, recent saved shoes and recent fittings.

### 5.2 Course requirements

The stack requirements are met by Next.js 16, React 19, Tailwind 4 and the Radix-based components. Playwright tests at a Pixel 7 viewport check the mobile menu, horizontal overflow and 16px form inputs. Server code is TypeScript using Route Handlers, Server Components and one Server Action, with PostgreSQL through Prisma. The cloud storage requirement is met by `FitPhoto` and DigitalOcean Spaces, with an ownership check before every upload, view, download and delete. The architecture is the Next.js full-stack option.

The first advanced feature is authentication and authorization. Better Auth provides email and password sign-in with database sessions. Every private route derives ownership from the session, write routes check the Origin header, users can manage their own sessions, sign-ups are rate limited, and integration tests try cross-account and unauthenticated access.

The second advanced feature is the external API. The server calls Google Places (New) Text Search with a restricted field mask and an 8 second timeout, normalises the input, checks the Origin, allows 20 searches per minute per server instance, maps failures to 400, 403, 429, 503 or 504, and shows the required Google attribution. If the call fails, recommendations still work. We do not count basic photo upload and download as an advanced feature.

### 5.3 Recommendation rules

Ranking is rule based, and the points are fixed in code:

- Foot width is compared with the shoe's listed forefoot width: +3 for a match, -3 for a known mismatch.
- Heel volume is compared with the shoe's listed heel volume: +2 for a match, -2 for a known mismatch.
- If the user is a beginner or prefers comfort, neutral downturn gets +2 and any other known downturn gets -2. This applies once even if both are chosen.
- Bouldering gives +1 to soft shoes, sport climbing gives +1 to medium or stiff shoes, and trad climbing gives +1 to stiff shoes.

Unknown attributes add nothing and are listed as trade-offs. Only shoes with a positive total are shown, with ties sorted by brand, model and slug. If no rule applies the API returns `insufficient`, and if no shoe scores above zero it returns `empty`. The weights are our own choices, not manufacturer ratings or fit probabilities, so the interface shows no percentages. Size references do not change the ranking. Sources and decisions are written up in `docs/sizing.md` and `docs/catalogue.md`.

### 5.4 Security and error handling

A photo upload is checked for a valid session, record ownership, declared MIME type, the 2 MiB limit and the file signature (the PNG header and IHDR chunk, or the JPEG start and end markers). If saving the metadata fails, the server tries to delete the stored object. When a photo is removed, the object is deleted first, so the metadata stays if storage fails and the user can retry. A second upload to the same record returns 409. PostgreSQL and object storage cannot share a transaction, so a storage outage during cleanup can leave an orphan object that has to be removed by hand.

Private requests without a session return 401 with `no-store`. Every page has loading, empty and retryable error states, and a failed write keeps what the user typed.

## 6. User Guide

[Add screenshots to `docs/screenshots/` and link them in this section.]

### 6.1 Browse the catalogue

The home page redirects to `/shoes`. Search by brand or model, and filter by brand, downturn, stiffness and closure. The filters stay in the URL, so they are still there after opening a shoe and going back. Opening a shoe at `/shoes/[slug]` shows its attributes, source, review date and a size calculator.

### 6.2 Get recommendations

Go to `/questionnaire` and enter foot length (100 to 400 mm) and street size (EU 20 to 55), then pick width, toe shape, heel volume, experience, discipline and fit preference. Everything is optional. Check the answers on the review screen and press Find climbing shoes. The result lists up to three shoes with reasons, trade-offs and a size reference where one exists, and links to a comparison of the whole shortlist.

### 6.3 Compare shoes

At `/compare`, pick up to three different shoes. The table shows downturn, stiffness, closure, widths, sources and links for recording a fitting. Show only differing attributes hides rows that are the same. Copy comparison link copies a URL that contains shoe slugs only, with no profile data.

### 6.4 Find shops

At `/shops`, type a city or neighbourhood. The page lists up to ten candidate shops with addresses and Google Maps links. These are search results, not confirmed stock, so the user should call the shop first.

### 6.5 Create an account

Register at `/sign-up` with a name, an email and a password of 8 to 128 characters, or sign in at `/sign-in`. After signing in the app opens My climbing at `/dashboard`. On `/account` the user can change their name and password, end other sessions, and download their data as JSON.

### 6.6 Save a profile and shoes

When signed in, Save profile on the questionnaire review stores the answers, and Load saved profile brings them back. A single shoe or a whole shortlist can be saved, and the list is at `/saved-shoes`.

### 6.7 Record fittings and photos

At `/fit-records`, add a shoe with the EU size, overall fit, optional toe, forefoot and heel fit, a rating from 1 to 5, notes, date, location, condition and minutes worn. Records can be edited, and deleting one asks for confirmation. On a saved record, upload one JPEG or PNG up to 2 MiB, then use View photo, Download photo or Remove photo. The photo has to be removed before the record can be deleted. The journal can be searched, filtered and sorted, and two or three records can be compared side by side. Each shoe page also has a workspace that lists the sizes the user has tried in that model.

## 7. Development Guide

### 7.1 Requirements

You need Node.js 24 (the version is pinned in `.nvmrc`, so `nvm install` and `nvm use` will pick it up) and a local PostgreSQL server, version 17 or compatible. A DigitalOcean Spaces bucket and a Google Places key are optional. Without them the app still runs, and the photo and shop routes return 503.

### 7.2 Install

```
git clone https://github.com/jinhuayan/shoe-beta.git
cd shoe-beta
npm ci                 # also runs prisma generate
cp .env.example .env   # then edit the values
```

### 7.3 Environment variables

`.env.example` lists every variable.

- `DATABASE_URL`: direct PostgreSQL URL, used by the Prisma CLI, migrations and the seed.
- `DATABASE_URL_POOLED`: optional pooled URL that the running app prefers. The Prisma Postgres and Vercel integration sets it.
- `BETTER_AUTH_SECRET`: at least 32 random characters. Generate one with `openssl rand -base64 32`.
- `BETTER_AUTH_URL`: the app origin, `http://localhost:3000` for local work.
- `SPACES_ENDPOINT`, `SPACES_BUCKET`, `SPACES_ACCESS_KEY_ID`, `SPACES_SECRET_ACCESS_KEY`: DigitalOcean Spaces.
- `GOOGLE_PLACES_API_KEY`: Google Places API (New).

Secrets must not be committed or given a `NEXT_PUBLIC_` prefix. Credentials sent to TA.

### 7.4 Database

```
createdb shoe_beta
npm run db:deploy      # apply all migrations
npm run db:seed        # load the 40-shoe catalogue (safe to repeat; keeps edits)
```

To change the schema, run `npm run db:migrate -- --name NAME` and commit the migration it creates. `npm run db:studio` opens Prisma Studio. Restart the dev server after migrating.

### 7.5 Cloud storage

1. In DigitalOcean, create a Standard Spaces bucket with the CDN off, file listing restricted and objects private.
2. Create a limited-access key for that bucket with Read, Write and Delete permission.
3. Set the four `SPACES_*` variables. Use the regional endpoint, for example `https://nyc3.digitaloceanspaces.com`, without the bucket name.
4. Test with a throwaway account: upload, view, download and remove a photo, and check that a second account is refused.

### 7.6 Google Places

Enable Places API (New) in Google Cloud, create a server API key restricted to it, set quotas and billing alerts (alerts do not cap spending), and put the key in `GOOGLE_PLACES_API_KEY`. The fields we request fall in the Text Search Pro billing tier.

### 7.7 Running and testing

```
npm run dev                      # http://localhost:3000
npm run lint
npm run typecheck
npm test                         # unit tests (src/lib/*.test.ts)
npm run db:validate
npm run build
npm run test:auth                # API integration tests
npm run test:shops               # Places provider tests with a local stub
npm run test:smoke -- <origin>   # read-only check of a deployment
npx playwright test              # browser tests against a production build
```

There are more than 60 unit tests. They cover the recommendation rules, sizing, questionnaire validation, comparison, journal filtering and sorting, fitting context, saved shoes, the dashboard, account export and the shop provider.

`npm run test:auth` needs `TEST_DATABASE_URL` pointing at a loopback PostgreSQL database named `shoe_beta_auth_test`. The script applies the migrations, starts its own server with a temporary secret, and tests registration, password hashing, session ownership, expiry, restarts, Origin checks, profiles, saved shoes, fit records and the photo API. The photo tests use a local S3 stand-in with dummy credentials, so they never touch real Spaces.

The Playwright tests in `e2e/` cover the catalogue, comparison, questionnaire, shop search (with Google requests mocked), sign-in and account isolation, and mobile accessibility. They are described in `docs/e2e-tests.md`. CI in `.github/workflows/ci.yml` runs lint, type checking, unit tests, Prisma validation, the build and the auth tests against a temporary PostgreSQL service on every pull request to `main` and every push to `main`.

## 8. Deployment Information

The app is deployed on Vercel at https://shoe-beta-one.vercel.app. Vercel builds from the `main` branch with Node 24, `npm ci` and `npm run build`. The database is the Prisma Postgres integration, with a pooled URL for requests and a direct URL for migrations. Migrations and seeding are run by hand, because the build generates the Prisma client but does not migrate or seed. The Spaces and Places credentials are Vercel environment variables, with separate Preview and Production values.

`npm run test:smoke -- https://shoe-beta-one.vercel.app` checks the public pages, guest recommendations, auth availability, and that private APIs return 401 with `no-store`. It does not create accounts. A live Toronto search through Google Places on November 15 returned ten results. `docs/release-checks.md` records what was and was not tested.

## 9. Video Demo

[Replace this with the final link (YouTube, Google Drive or Dropbox, viewable by the instructor and TAs). The video should be 2 to 5 minutes and narrated in our own voices.]

Video: <paste URL here>

## 10. AI Assistance and Verification (Summary)

The full record is in `ai-session.md`.

We used AI tools to explore the scope in the proposal, to scaffold and review code, to draft tests, and to draft some documentation such as the sizing and end-to-end test notes.

One limitation we ran into was that the suggestions were too confident. Early on it proposed a single size adjustment per model or brand (for example, half a size down) and match percentages. A later scope draft also made login optional. One fixed adjustment cannot reflect foot shape or how tight someone likes a shoe, and the course requires two advanced features, so we dropped these ideas. We kept size references only for models with an exact manufacturer guide, kept sizing apart from ranking, scored unknown attributes as zero, and kept authentication and authorization as an advanced feature.

We checked the work in several ways. We compared the catalogue and sizing data with the manufacturers' pages, and each shoe stores its source URL and review date. Guides that were ambiguous (Drago and Origin VS) are recorded as notes only. Unit tests use contrasting profiles, boundary values and incomplete data. Integration tests try cross-account and unauthenticated access, including photos. Running the app in Playwright found a real bug: the mobile menu stays open after the browser Back button. It is recorded as a skipped test (`test.fixme`). For Google Places, we first tested against a local stub for errors, timeouts and quota responses, and then ran a smoke test against the live API.

## 11. Individual Contributions

[Check this section against `git shortlog -sn` and the pull request history before submitting. The roles below follow the plan in our proposal.]

Jenny Qin worked on the questionnaire, the catalogue and results pages, the sign-in and sign-up screens, the shared responsive layout and accessibility work, frontend integration, and the frontend and end-to-end tests.

Jinhua Yan built the shoe dataset and source tracking, the Prisma schema and migrations, the recommendation and sizing rules with their explanations, the fit-record data model and the tests for the rules. Jinhua also set up CI and the Vercel deployment.

Ouyi Yang did the Better Auth integration and ownership checks, the fit-record API, photo storage on DigitalOcean Spaces, the Google Places integration, and account and session management.

All three of us reviewed pull requests, ran integration tests, wrote documentation and prepared the demo.

## 12. Lessons Learned and Concluding Remarks

Keeping model ranking separate from size guidance, and showing unknown values as unknown, made the rules easier to write and to test. Using one Next.js project let the pages, routes and Prisma share types. Small pull requests with CI caught regressions early. Running integration tests against a real PostgreSQL service, with S3 and Places replaced by local HTTP stand-ins, found problems that mocks would have hidden, including migrations that must keep existing data, concurrent uploads and expired sessions.

The hardest part was the data. Reliable shoe attributes and sizing guides are hard to find, so many attributes are still unknown and only five models have numeric size references. As a result the width and heel-volume rules rarely score on the current catalogue. Storage consistency was the other difficulty: PostgreSQL and object storage are not transactional together, so we ordered operations and added cleanup, but the orphan-object case remains. Google Places and Spaces also need billing, quotas and separate keys for each environment, and our in-process rate limit is only a basic throttle, not a spending cap.

Some things are still missing. Email verification and password reset are not set up. Exported data cannot be imported back. The mobile menu does not close on the browser Back button. Photo checks look at file signatures but do not decode the image. With more time we would add more verified model data, a shared rate limiter, the email flows, and price or stock lookup if a dependable API exists.

Shoe Beta covers the path from anonymous browsing to a private fitting history, and it uses the required core technologies and both chosen advanced features.

