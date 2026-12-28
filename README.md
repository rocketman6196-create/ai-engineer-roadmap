# Build-first AI engineer path

A free, project-led path into AI engineering: 12 stops, 81 short lessons with a video each, and one thing to build at every stop.

**Live site:** https://rocketman6196-create.github.io/ai-engineer-roadmap/

- Mark lessons as learning or done, and see what to do next
- Filter to the 39 core lessons, or search
- Set a weekly pace and see your finish date
- Works on phones, in light and dark mode

Progress is stored in your own browser. There are no accounts and no tracking.

## How it is made

One `index.html` file with plain HTML, CSS and JavaScript, and no build step. The lesson list is the plain-text block with `id="data"` near the bottom of the file, one lesson per line:

    *Lesson name | What it teaches | YouTube video ID | Channel | Minutes

A `*` marks a core lesson. A line starting with `#` begins a new stop.

To run it, open `index.html` in a browser.

## Credits

Written with Claude. All linked videos belong to their creators.
