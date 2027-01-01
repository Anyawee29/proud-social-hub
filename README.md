# proud-social-hub

Posting queue for Proud's Cambodian Facebook Page and TikTok (@anyaweewara).

- `clips/` approved clips, cover image as the first 0.12 s.
- `queue.json` one entry per post: date, video link, captions. A daily scheduled task at 19:00 Bangkok posts the entry whose date is today.
- New clip, once Proud has passed it: add the mp4 to `clips/` and an entry with the next free date to `queue.json`.
