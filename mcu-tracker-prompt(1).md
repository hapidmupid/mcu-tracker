# MCU Tracker — Website Specification

## 1. Overview

Build a complete **MCU Tracker** website for tracking movies and series from the Marvel Cinematic Universe.

The website is a **frontend-only static web application**. It must work immediately after opening/running the project and **must NOT require a backend, database server, Laragon, XAMPP, PHP, MySQL, Node.js server, or any other local server runtime** for its core functionality.

The user's watch status must be stored in the browser using **localStorage**.

### Product name

**MCU Tracker**

### Tagline

> Track your journey through the Marvel Cinematic Universe.

---

# 2. Technology

Use the following technology:

- **HTML5**
- **CSS3**
- **Vanilla JavaScript (ES6+)**
- **localStorage**
- **SVG icons** or inline SVG
- No backend
- No database
- No PHP
- No Laravel
- No MySQL
- No API required for the core application
- No Laragon
- No XAMPP
- No Node.js runtime required to use the finished website

## Important: Single-file requirement

The entire application must be delivered as **ONE file**:

```text
index.html
```

Put:

- HTML structure
- CSS
- JavaScript
- MCU dataset

inside the same `index.html`.

Use:

```html
<style>
  /* all CSS */
</style>

<script>
  /* all JavaScript */
</script>
```

Do not create separate:

```text
style.css
script.js
data.js
```

files.

The final `index.html` should be directly usable.

The user should be able to:

1. Save the file as `index.html`
2. Double-click it
3. Open it in a browser
4. Use the application immediately

No installation or server setup should be necessary.

---

# 3. Core Concept

MCU Tracker is a personal watchlist and progress tracker.

Users can:

- Browse MCU titles
- Search titles
- Filter titles
- Sort titles
- Mark titles as watched
- Unmark titles
- View overall progress
- View progress by phase
- View progress by saga
- View watched titles
- View unwatched titles
- Continue from the next unwatched title
- Open detailed information about a title
- Reset watch history

All watch progress must persist using `localStorage`.

---

# 4. Design Direction

The design should be:

- Minimalist
- Modern
- Clean
- Professional
- Premium
- Responsive
- Easy to understand
- Dark by default
- Similar in usability philosophy to a modern movie tracker/dashboard
- Not overly decorative
- Not overloaded with Marvel graphics

Use subtle Marvel-inspired visual language without relying heavily on copyrighted artwork.

## Color direction

Use a dark interface:

- Background: near black / charcoal
- Cards: slightly lighter dark surface
- Primary text: white
- Secondary text: muted gray
- Accent: restrained Marvel-inspired red
- Success/watched: subtle green or accent treatment
- Borders: low-contrast gray

Do not use excessive gradients.

Do not use excessive glow effects.

Do not make the website look like a gaming dashboard.

The goal is:

> Premium personal movie tracker.

---

# 5. Typography

Use a modern sans-serif font.

Preferred:

```text
Inter
```

If using a web font, load it from Google Fonts.

However, the application must still remain functional if the external font cannot load.

Fallback:

```text
system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif
```

---

# 6. Main Navigation

Create a responsive navigation bar.

Desktop:

```text
MCU Tracker

Home
Movies
Timeline
Progress
Watched
Watchlist
```

Right side:

- Theme toggle
- Optional compact progress indicator

Mobile:

- MCU Tracker logo/name
- Hamburger button
- Mobile navigation menu

Navigation should remain simple.

---

# 7. Home Page

Homepage structure:

```text
Navbar

Hero
  MCU Tracker
  Track your journey through the Marvel Cinematic Universe.

Overall Progress

Statistics

Continue Your Journey

Quick Filters

MCU Timeline Preview

Recently Watched

Footer
```

---

# 8. Hero Section

Display:

## MCU Tracker

### Track your journey through the Marvel Cinematic Universe.

Add a short description:

> Keep track of every MCU movie, series, special, and selected related title. Mark what you've watched and follow your journey from the beginning to the latest release.

Primary CTA:

```text
Start Watching
```

Secondary CTA:

```text
View Timeline
```

The CTA buttons should navigate to the appropriate sections.

---

# 9. Statistics

Show four primary statistics:

```text
Total Titles
Watched
Remaining
Completion
```

Example:

```text
87
Titles

32
Watched

55
Remaining

36.8%
Complete
```

All numbers must be calculated dynamically from the dataset and localStorage.

Never hard-code progress numbers.

---

# 10. Progress Bar

Create:

## Your MCU Journey

Display:

```text
32 of 87 titles watched
```

and a horizontal progress bar.

The progress bar must update immediately whenever the user marks or unmarks a title.

Add subtle milestone labels:

```text
25%
50%
75%
100%
```

Do not make the system excessively gamified.

---

# 11. Continue Your Journey

Create a section:

## Continue Your Journey

Find the first unwatched title according to `mcuOrder`.

Example:

```text
NEXT UP

Captain America: The Winter Soldier

2014 · Phase 2 · Infinity Saga

[ View Details ]
[ Mark as Watched ]
```

If all released titles are watched:

```text
MCU Complete

You've completed your MCU journey.
```

Upcoming titles must not become the next watchable title until their release date.

---

# 12. Movies Page

Create a dedicated browsing section:

## MCU Movies & Series

Top area:

```text
MCU Movies & Series

87 titles · 32 watched
```

Then search and filters.

---

# 13. Search

Create a search input:

```text
Search MCU titles...
```

Search must work in real time.

Search across:

- Title
- Franchise
- Phase
- Saga
- Type
- Year

Example:

Searching:

```text
Spider
```

should find Spider-Man related titles.

Searching:

```text
Phase 3
```

should find Phase 3 entries.

---

# 14. Filters

Create a clean filter toolbar.

Required filters:

## Release Year

Options:

```text
All Years
2008
2009
2010
...
2026
Upcoming
```

Generate year options dynamically from the dataset.

## Phase

```text
All Phases
Phase 1
Phase 2
Phase 3
Phase 4
Phase 5
Phase 6
```

## Saga / Story Arc

```text
All Sagas
Infinity Saga
Multiverse Saga
Other / Upcoming
```

## Franchise

Examples:

```text
All Franchises
Iron Man
Captain America
Thor
Avengers
Guardians of the Galaxy
Ant-Man
Spider-Man
Doctor Strange
Black Panther
Captain Marvel
Deadpool
Daredevil
Loki
Wanda
X-Men
Fantastic Four
Other
```

## Type

```text
All Types
Movie
Series
Special Presentation
One-Shot
Animation
```

## Status

```text
All
Watched
Unwatched
Upcoming
```

All filters must work together.

Example:

```text
Phase: Phase 3
Franchise: Spider-Man
Status: Unwatched
```

must only show matching titles.

---

# 15. Active Filters

Display active filters clearly.

Example:

```text
Active filters:

[ Phase 3 × ]
[ Spider-Man × ]
[ Unwatched × ]

Clear all
```

The `Clear all` button should reset:

- Search
- Year
- Phase
- Saga
- Franchise
- Type
- Status
- Sorting

---

# 16. Sorting

Add a sorting dropdown:

```text
MCU Order
Release Date — Oldest
Release Date — Newest
A–Z
Z–A
```

Default:

```text
MCU Order
```

---

# 17. Movie Cards

Each title should be displayed as a clean card.

Card content:

```text
Poster

#01

Iron Man

2008

Phase 1 · Infinity Saga

Movie · Iron Man

○ Mark as Watched
```

For watched:

```text
✓ Watched
```

For upcoming:

```text
UPCOMING
```

Card should include:

- Poster
- MCU order
- Title
- Year
- Phase
- Saga
- Type
- Franchise
- Watch status

Clicking the card should open the detail modal.

The checkbox/button must not accidentally trigger the detail modal.

---

# 18. Watched Visual State

When watched:

- Show check icon
- Show watched badge
- Slightly alter card border
- Subtle opacity difference if appropriate
- Keep text readable
- Do not make the card extremely faded

Use a polished visual distinction.

---

# 19. Checklist

Every released watchable title must have a clear control:

```text
Mark as Watched
```

When clicked:

```text
✓ Watched
```

Clicking again:

```text
Mark as Watched
```

Update immediately:

- Watched count
- Remaining count
- Completion percentage
- Progress bar
- Continue Watching
- Watched page
- Watchlist page

No page refresh should be required.

---

# 20. localStorage

Use browser localStorage.

Recommended key:

```text
mcuTrackerWatched
```

Store watched IDs.

Example:

```javascript
{
  "1": true,
  "2": true,
  "5": true
}
```

or an array:

```javascript
["iron-man", "thor", "avengers"]
```

The implementation may choose the cleaner approach.

On page load:

1. Read localStorage
2. Restore watched states
3. Calculate progress
4. Render the application

Whenever a status changes:

1. Update application state
2. Save to localStorage
3. Re-render affected UI

---

# 21. Reset Progress

Create a reset option on the Progress page.

Button:

```text
Reset Watch History
```

Never reset immediately.

Open a confirmation modal:

```text
Reset Watch History?

This will remove all of your watched titles from this browser.

[ Cancel ] [ Reset Progress ]
```

Only reset after confirmation.

---

# 22. Movie Detail Modal

Clicking a card opens a modal.

Display:

```text
Poster

Iron Man

2008

Phase 1
Infinity Saga

Movie
Iron Man

MCU Order #01

Description

Tony Stark, an ingenious billionaire industrialist,
builds a powered suit of armor and becomes Iron Man.

✓ Watched

[ Mark as Watched ]
```

The modal must have:

- Close button
- Escape key support
- Click outside to close
- Responsive mobile layout

---

# 23. Timeline Page

Create:

# MCU Timeline

Group titles by Phase.

Example:

## Phase 1

### 2008–2012

```text
01  Iron Man
    2008

02  The Incredible Hulk
    2008

03  Iron Man 2
    2010

04  Thor
    2011

05  Captain America: The First Avenger
    2011

06  The Avengers
    2012
```

Use a vertical timeline.

Each item should display:

- MCU order
- Poster thumbnail
- Title
- Year
- Phase
- Watched state

Watched titles should show a check icon.

---

# 24. Progress Page

Create:

# My Progress

Sections:

## Overall Progress

Large percentage.

```text
36.8%
32 of 87 watched
```

## Statistics

```text
Total
Watched
Remaining
Completion
```

## Progress by Phase

Display:

```text
Phase 1    ████████████████████ 100%
Phase 2    ███████████████░░░░░ 75%
Phase 3    ██████████░░░░░░░░░░ 50%
Phase 4    ███░░░░░░░░░░░░░░░░░ 15%
...
```

Calculate dynamically.

## Progress by Saga

```text
Infinity Saga
X / X watched

Multiverse Saga
X / X watched
```

---

# 25. Watched Page

Create:

# Watched

Display only watched titles.

Header:

```text
32 titles watched
```

Use the same card component.

Allow users to unmark titles directly.

---

# 26. Watchlist Page

Create:

# Watchlist

Display only unwatched released titles.

Header:

```text
55 titles remaining
```

Sort by MCU order by default.

This page should function as the user's personal remaining watchlist.

---

# 27. Empty States

If no search/filter results:

```text
No titles found

Try adjusting your filters or search query.

[ Clear Filters ]
```

If no watched titles:

```text
Nothing watched yet

Start your MCU journey by watching your first title.

[ Browse MCU ]
```

If no unwatched titles:

```text
You're all caught up

You've completed all currently released titles.
```

---

# 28. Upcoming Titles

Upcoming content must be visually distinguishable.

Show:

```text
UPCOMING
```

Do not allow an upcoming title to be marked as watched.

Show its expected release date if known.

Example:

```text
Avengers: Doomsday

2026

UPCOMING

Expected release:
December 18, 2026
```

If an exact release date is not officially known, use:

```text
Release date TBA
```

Do not invent dates.

---

# 29. MCU Dataset

Include a comprehensive dataset.

Each object should contain:

```javascript
{
  id: "iron-man",
  mcuOrder: 1,
  title: "Iron Man",
  year: 2008,
  releaseDate: "2008-05-02",
  phase: "Phase 1",
  saga: "Infinity Saga",
  franchise: "Iron Man",
  type: "Movie",
  status: "released",
  poster: "...",
  description: "..."
}
```

Required fields:

- id
- mcuOrder
- title
- year
- releaseDate
- phase
- saga
- franchise
- type
- status
- poster
- description

---

# 30. Dataset Scope

The dataset should be designed to support a comprehensive MCU tracker.

Include:

### MCU Films

- Iron Man
- The Incredible Hulk
- Iron Man 2
- Thor
- Captain America: The First Avenger
- The Avengers
- Iron Man 3
- Thor: The Dark World
- Captain America: The Winter Soldier
- Guardians of the Galaxy
- Avengers: Age of Ultron
- Ant-Man
- Captain America: Civil War
- Doctor Strange
- Guardians of the Galaxy Vol. 2
- Spider-Man: Homecoming
- Thor: Ragnarok
- Black Panther
- Avengers: Infinity War
- Ant-Man and the Wasp
- Captain Marvel
- Avengers: Endgame
- Spider-Man: Far From Home
- Black Widow
- Shang-Chi and the Legend of the Ten Rings
- Eternals
- Spider-Man: No Way Home
- Doctor Strange in the Multiverse of Madness
- Thor: Love and Thunder
- Black Panther: Wakanda Forever
- Ant-Man and the Wasp: Quantumania
- Guardians of the Galaxy Vol. 3
- The Marvels
- Deadpool & Wolverine
- Captain America: Brave New World
- Thunderbolts*
- The Fantastic Four: First Steps
- Spider-Man: Brand New Day
- Upcoming officially announced MCU films

### Series

Support MCU and Marvel Studios series such as:

- WandaVision
- The Falcon and the Winter Soldier
- Loki
- What If...?
- Hawkeye
- Moon Knight
- Ms. Marvel
- She-Hulk: Attorney at Law
- Secret Invasion
- Echo
- Agatha All Along
- Ironheart
- Daredevil: Born Again
- Wonder Man
- VisionQuest
- Other officially relevant Marvel Studios series

### Special Presentations

Include:

- Werewolf by Night
- The Guardians of the Galaxy Holiday Special
- The Punisher: One Last Kill
- Other officially relevant Marvel Studios specials

### One-Shots

Support entries such as:

- The Consultant
- A Funny Thing Happened on the Way to Thor's Hammer
- Item 47
- Agent Carter
- All Hail the King

### Animation / Multiverse

Support relevant titles such as:

- What If...?
- I Am Groot
- X-Men '97
- Your Friendly Neighborhood Spider-Man
- Eyes of Wakanda
- Marvel Zombies
- Other officially relevant animated MCU/multiverse content

### Defenders / Marvel Television

If included in the dataset, categorize them clearly rather than pretending they are all MCU films.

Examples:

- Daredevil
- Jessica Jones
- Luke Cage
- Iron Fist
- The Defenders
- The Punisher
- Agents of S.H.I.E.L.D.
- Agent Carter
- Inhumans
- Runaways
- Cloak & Dagger

Use the `type` field to distinguish:

```text
Series
One-Shot
Special Presentation
Animation
Movie
```

---

# 31. Important Dataset Rule

Do not blindly claim that every historical Marvel Television production has exactly the same canon status.

The UI should be flexible enough to categorize content.

If necessary, add:

```javascript
continuity: "MCU"
```

or:

```javascript
continuity: "MCU / Related"
```

This allows the application to distinguish core MCU content from related Marvel productions.

---

# 32. Poster Images

The website should support poster images.

However, do not make the application dependent on a backend image server.

If remote poster URLs are used, the site must still function if a poster fails to load.

Implement an image fallback:

```text
Poster unavailable
```

with a clean placeholder.

Do not break the layout when an image fails.

---

# 33. Performance

The website should be lightweight.

Requirements:

- No unnecessary libraries
- No heavy framework
- No backend
- No build step
- Fast initial load
- Efficient filtering
- Efficient rendering
- Use event delegation where appropriate
- Avoid unnecessary DOM re-rendering

The dataset can be embedded directly in JavaScript.

---

# 34. Responsive Design

Desktop:

```text
5–6 cards per row
```

Tablet:

```text
3–4 cards per row
```

Mobile:

```text
1–2 cards per row
```

Filter controls should become a mobile-friendly filter modal/bottom sheet.

No horizontal scrolling.

Touch targets should be at least approximately 44px.

---

# 35. Accessibility

Ensure:

- Semantic HTML
- Accessible buttons
- Keyboard navigation
- Visible focus states
- Proper labels
- Alt text
- Sufficient color contrast
- Modal keyboard accessibility
- Escape closes modal
- Checkbox/button accessible via keyboard

---

# 36. Theme

Dark mode is the default.

Optionally support:

```text
Dark
Light
System
```

If theme switching is implemented, save the selected theme to localStorage.

Recommended key:

```text
mcuTrackerTheme
```

---

# 37. Footer

Simple footer:

```text
MCU Tracker

Track your Marvel Cinematic Universe journey.

Built as a personal watchlist.

Data and release information should be verified against official sources.
```

Do not over-design the footer.

---

# 38. JavaScript Architecture

Even though everything is in one file, keep the JavaScript organized.

Recommended structure:

```javascript
const MCU_DATA = [];

const state = {
  search: "",
  year: "all",
  phase: "all",
  saga: "all",
  franchise: "all",
  type: "all",
  status: "all",
  sort: "mcuOrder",
  watched: {}
};

function loadState() {}
function saveState() {}
function calculateProgress() {}
function getFilteredTitles() {}
function sortTitles() {}
function renderStats() {}
function renderMovies() {}
function renderTimeline() {}
function renderProgress() {}
function renderWatched() {}
function renderWatchlist() {}
function renderContinueWatching() {}
function openMovieDetail(id) {}
function toggleWatched(id) {}
function resetWatchHistory() {}
function initializeApp() {}
```

Keep the code readable and modular.

---

# 39. Routing

Because this is a single static HTML file, do not require a server-side router.

Use one of these approaches:

- Section-based navigation
- Hash navigation

Preferred:

```text
#index
#movies
#timeline
#progress
#watched
#watchlist
```

The application must continue to work when opened directly from the filesystem.

---

# 40. No Backend Requirement

This is extremely important.

DO NOT create:

```text
API server
Database
PHP backend
Node server
Express
Laravel
MySQL
MongoDB
Firebase
Supabase
```

unless explicitly requested later.

The application is intentionally a **client-side personal tracker**.

All user data is local to the browser.

---

# 41. User Data Model

Only store the minimum necessary information.

Example:

```javascript
localStorage.setItem(
  "mcuTrackerWatched",
  JSON.stringify(watchedTitles)
);
```

Do not store unnecessary personal information.

No login is required.

No account is required.

---

# 42. Import / Export

Optional but highly recommended.

Add:

```text
Export Progress
Import Progress
```

Export the user's watched IDs as a JSON file.

Example:

```json
{
  "app": "MCU Tracker",
  "version": 1,
  "watched": [
    "iron-man",
    "thor",
    "the-avengers"
  ]
}
```

Allow the user to import the JSON file later.

This makes the local-only application more useful because users can back up their progress.

---

# 43. Visual Quality

The final result must look like a polished production interface.

Avoid:

- Generic bootstrap appearance
- Excessive rounded cards
- Excessive shadows
- Excessive gradients
- Giant Marvel logos
- Cluttered dashboards
- Tiny text
- Too many colors
- Poor mobile layouts
- Fake loading screens
- Unnecessary animations

Prioritize:

- Excellent spacing
- Clear typography
- Consistent cards
- Strong hierarchy
- Smooth interactions
- Simple navigation
- Fast filtering
- Obvious watch status

---

# 44. Final Acceptance Criteria

The finished `index.html` must satisfy all of the following:

- [ ] Opens directly in a modern browser
- [ ] No Laragon required
- [ ] No XAMPP required
- [ ] No PHP required
- [ ] No MySQL required
- [ ] No backend required
- [ ] No build process required
- [ ] All HTML/CSS/JS are inside one file
- [ ] MCU dataset is included
- [ ] Search works
- [ ] Year filter works
- [ ] Phase filter works
- [ ] Saga filter works
- [ ] Franchise filter works
- [ ] Type filter works
- [ ] Status filter works
- [ ] Multiple filters work simultaneously
- [ ] Sorting works
- [ ] Watch checklist works
- [ ] Watch status persists after refresh
- [ ] Progress is calculated dynamically
- [ ] Timeline works
- [ ] Watched page works
- [ ] Watchlist page works
- [ ] Detail modal works
- [ ] Upcoming titles are handled correctly
- [ ] Reset progress has confirmation
- [ ] Responsive on desktop
- [ ] Responsive on tablet
- [ ] Responsive on mobile
- [ ] No horizontal overflow
- [ ] Good accessibility
- [ ] Poster failure has fallback
- [ ] Empty states are implemented
- [ ] UI feels minimalist and professional

---

# 45. Final Instruction to the Coding AI

Do not merely create a visual mockup.

Build the **fully functional application**.

Return the complete contents of:

```text
index.html
```

The file must be self-contained.

The user should be able to save it as:

```text
index.html
```

and immediately open it in Chrome, Edge, Firefox, or Safari without installing anything.

Do not tell the user to run:

```bash
npm install
npm run dev
```

Do not tell the user to configure:

```text
Laragon
XAMPP
PHP
MySQL
```

The finished result must be a **single-file, client-side MCU Tracker web application**.
