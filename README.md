# Ason Sewa Samiti website

The live site is published from this repository with GitHub Pages. Every change saved here appears on the site within a couple of minutes.

## Updating events, notices and photos

You can make these changes on github.com without touching the design. Open the file, click the pencil icon, make the edit and click **Commit changes**.

Each file is a list of entries between `[` and `]`. Entries are separated by commas. Text that has both languages looks like this:

```json
{ "en": "English text", "ne": "नेपाली पाठ" }
```

A value of `null` shows a highlighted "to be filled in" box. If you delete a line completely, that part is simply left out.

### Events: `data/events.json`

```json
{
  "iso": "2027-04-02",
  "date_bs": "२०८३ चैत १९",
  "date_ad": "2 April 2027",
  "title": { "en": "Pahan Charhe: Dya Lwakegu in Ason", "ne": "पाहाँ चह्रे: असनमा द्यः ल्वाकेगु" },
  "place": { "en": "Ason square", "ne": "असन चोक" },
  "text": { "en": "A line or two about it.", "ne": "एक-दुई वाक्य।" }
}
```

- `iso` is the date as year-month-day. It puts events in order, and the site hides an event once its date has passed.
- `date_bs` and `date_ad` are shown exactly as you write them. English digits in the AD date turn into Nepali digits on the Nepali page.

(The example date above only shows the format. It is not a real festival date.)

### Notices: `data/notices.json`

```json
{
  "iso": "2027-01-15",
  "date": { "en": "15 January 2027", "ne": "२०८३ माघ १" },
  "title": { "en": "Title", "ne": "शीर्षक" },
  "text": { "en": "The notice.", "ne": "सूचना।" }
}
```

The newest notice is shown first. To remove an old notice, delete its entry.

### Photos: `data/gallery.json`

1. Upload the photo into the `assets/gallery/` folder (**Add file → Upload files**). A JPG or WebP under about 500 KB loads best.
2. Add an entry:

```json
{
  "src": "assets/gallery/your-photo.jpg",
  "alt": { "en": "What the photo shows", "ne": "तस्बिरमा के छ" },
  "caption": { "en": "Short caption", "ne": "छोटो विवरण" },
  "credit": "Photographer's name"
}
```

### Checking your edit

If a section shows "No upcoming events" or goes empty after an edit, the file usually has a missing comma or quote. Paste it into https://jsonlint.com to find the problem.

## Other text

All other wording is in `index.html`. The Nepali version of each piece of text is in the `NE` list near the bottom of that file.
