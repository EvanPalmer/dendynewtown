# Trailers

A phone web app that plays shuffled film trailers full screen. Swipe left for the next one, right for the previous one, and tap "Open in …" to jump to the film in your streaming app.

Live at https://evanpalmer.github.io/dendynewtown/

- The film list comes from a public Google Sheet (see `SHEET_ID` in `index.html`). Columns are found by heading: Title, Service, Trailer, and one "<Service> link" column per service.
- The first time you open it, you pick your services. The choice is saved on the phone; the gear button (top right) changes it.
- Films whose only Service is "Not streaming yet" or "Buy only" are never shown.
- Each time you start, a "What's the vibe?" screen lets you narrow things down: Surprise me (everything), or any mix of vibes (Easy watch, Something real, Award buzz, Top rated, Edge of your seat, Hidden gems) and actors or directors from the drifting name river. Vibes come from the sheet's Vibes and Awards columns, plus IMDb and Rotten Tomatoes scores.
