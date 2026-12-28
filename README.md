# CareCove

A small mental wellbeing web app: sign in, then track your mood, sleep, goals, exercise, nutrition and menstrual cycle from one dashboard.

![The CareCove dashboard with a side menu and cards for sleep, exercise and calories](docs/images/dashboard.png)

![The sleep tracker page with a live clock and alarm](docs/images/sleep-tracker.png)

## What it does

| Page | What you can do |
| --- | --- |
| `login.html` | Sign in or create an account (Firebase Authentication, email and password). |
| `dashboard.html` | Home page with a side menu to the features. |
| `mood.html` | Pick how you feel today and log family time and exercise minutes. |
| `index.html` | Weekly goals: a to-do list saved in your browser (localStorage), with filters and drag to reorder. |
| `sleep.html` | A live clock with an alarm, sleep charts (Chart.js) and sleep tips. |
| `exercise.html` | Short videos for cardio, strength and mind-body exercise. |
| `nutri.html` | Foods that help your mood (leafy greens, berries, nuts, dark chocolate). |
| `menstru.html` | A calendar that marks your cycle from a start date and cycle length. |
| `therapist.html` | A page about booking a private consultation. |
| `profile.html` | A simple profile card. |

## Stack

- Plain HTML, CSS and JavaScript (no build step)
- Firebase Authentication (loaded from the Firebase CDN in `script.js`)
- Chart.js 2.9 and Font Awesome from CDNs

## Run it

There is nothing to install. Serve the folder with any static server and open the login page:

```bash
python3 -m http.server 5501
# then open http://localhost:5501/login.html
```

The VS Code Live Server extension also works (`.vscode/settings.json` sets port 5501).

Sign in needs a Firebase project. The config is in `script.js`; put in your own project's config if you fork this.

## Project structure

```
login.html, script.js, main.css          sign in / sign up
dashboard.html, style.css                dashboard and side menu
mood.html                                mood tracker (inline CSS and JS)
index.html, script6.js, styles.css       weekly goals to-do list
toggleTheme.js, light.css                theme switch code for the goals page
sleep.html, clock.js, sleep.css          sleep clock, alarm and charts
exercise.html                            exercise videos (*.mp4)
nutri.html                               nutrition cards
menstru.html, script2.js                 cycle calendar
therapist.html, app.js, app.css, style5.css   consultation page
profile.html, profile.css                profile card
image/, images/, resources1/             images used by the pages
```

## Why

Looking after your mental health means keeping an eye on many small things: sleep, food, exercise, mood and goals. These usually live in separate apps. CareCove puts them in one place, so it is easier to build a routine and notice patterns.

## What I learned

- Adding email and password sign in to a static site with Firebase Authentication, using ES modules loaded straight from a CDN.
- Saving app state in the browser with `localStorage`, so the to-do list survives a page reload with no backend.
- Drag and drop reordering with the HTML5 drag events.
- Drawing line and bar charts with Chart.js from plain arrays of data.
- Building a month calendar by hand with `Date` math (first weekday, days in a month) and DOM rows.

## License

MIT License with Claude Restriction. See [LICENSE](LICENSE).
