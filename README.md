# Family trip finder

Type any destination, or ask for suggestions based on places you've loved. Set your budget, group size, cars, rooms, diet and must-have amenities, and the AI searches the web for the cheapest trip that is still good quality: route safety, a day-by-day plan with stops on the way, costs against your budget, diet-safe food, stays with your amenities, a price comparison and route options.

It also has **researched trips built in** for 4 adults and 4 teens, 2 cars and 2 kitchen rooms. They open instantly, with no AI and no sign-in.

The repository has two files:

- **index.html**: the whole app, in one file.
- **Winter Road Trips for 8.xlsx**: the full Excel planner, which the app links to.

## Put it on GitHub Pages (free, about 5 minutes)

1. Sign in at [github.com](https://github.com) (a free account is fine).
2. Click **+** (top right) → **New repository**. Name it something like `family-trip-finder`, choose **Public**, and click **Create repository**. Free accounts can only publish Pages from public repositories.
3. On the new repository page, click **uploading an existing file**. Drag in `index.html`, `README.md` and the Excel file, then click **Commit changes**.
4. Go to **Settings** → **Pages**. Under *Build and deployment*, set **Source** to *Deploy from a branch*, **Branch** to `main`, and the folder to `/ (root)`. Click **Save**.
5. Wait a minute or two, then refresh. The page shows your link, like `https://YOUR-NAME.github.io/family-trip-finder/`. Send that link to anyone.

Nobody who opens the link gets access to your GitHub or Claude account.

## How the free AI works (nothing to set up, nothing to pay)

The AI runs through [Puter.js](https://docs.puter.com), loaded from `https://js.puter.com/v2/`. There's no API key, no server and no console, and the site owner never pays.

- The first time a visitor plans a trip, a small window asks them to sign in to a free Puter account.
- Each Puter account has its own free monthly AI allowance, and the app uses that.
- **No payments inside the app.** Before every plan, the app checks how much free allowance is left. If it's low, the app stops and tells the visitor to use the researched trips until the allowance resets next month. The app never shows a payment screen and never asks for card details.
- Web search uses Puter's `web_search` tool with an OpenAI model (`openai/gpt-6-luna`, with `openai/gpt-5.5` as a fallback). You can change these at the top of the script in `index.html`.

Puter is a third-party service, so its free allowance and terms are set by Puter and can change. If Puter can't load (for example, blocked by an ad-blocker), the AI button says so and the researched trips still work.

## Privacy

Everything you type stays in your browser, except the planning request sent to the AI through Puter. Saved trips are stored in this browser only (localStorage). There are no cookies, tracking or analytics.

## Change the built-in trips

The researched trips are the `DATA` object inside `index.html`. They come from the same data as the Excel planner, so update both together.
