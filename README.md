# cutoffmyfeet.net

The promotional website for ***CUT OFF MY FEET***, a short film by Bradley Geiger. Based on a true story, coming summer 2027.

The site takes you back to 2001. You boot up an old desktop computer, dial in to the internet and land on Jimmy Miller's homepage. Jimmy is raising money for prosthetic legs, and if he reaches his goal he will cut off his feet, live on webcam.

Jimmy isn't real, and the site collects no money. The Donate page explains this.

## Pages

| Path | What it is |
| --- | --- |
| `/` | The main experience: a fake desktop with Jimmy's website in its browser, plus a guestbook, chat room, live broadcast, Minesweeper and more |
| `/pitch/` | The film's pitch deck, built in the same retro style (password protected) |
| `/live/` | *SAVE THE FEET!*, a small arcade game |
| `/joke/` | The worst pitch ever made |

## Running locally

Each page is a single HTML file with its styles and scripts inline. There is nothing to install or build. Serve the repo root so that sounds and images load:

```
python3 -m http.server 8000
```

Then open http://localhost:8000.

## How it's hosted

The site is static. The `CNAME` file points it at `cutoffmyfeet.net`, and pushing to `main` publishes it. The guestbook stores entries in Supabase, and they appear only after approval. Visits are counted with GoatCounter.

## Credits

See [CREDITS.md](CREDITS.md) for fonts and other third-party material.
