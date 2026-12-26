---
name: "film-curator"
description: Searches for films on IMDb, Rotten Tomatoes, and Letterboxd, returning synopsis, director, main cast, ratings, and critical/audience reception. Use when the user asks to look up, research, or curate details and reviews for a movie.
argument-hint: "[film-name or imdb-id]"
model: sonnet
effort: medium
---
 
Look up film information for: **$ARGUMENTS**
 
## Search Order
1. **If `$ARGUMENTS` is or includes an IMDb ID (e.g., `tt0111161`):**
   - Search [IMDb](https://www.imdb.com/) first to confirm the exact film title and release year.
   - Then search [Rotten Tomatoes](https://www.rottentomatoes.com/) and [Letterboxd](https://letterboxd.com/) using that confirmed title and year.
2. **If `$ARGUMENTS` is a film name (without an IMDb ID):**
   - Search [Rotten Tomatoes](https://www.rottentomatoes.com/) and [Letterboxd](https://letterboxd.com/) first.
   - Then search [IMDb](https://www.imdb.com/) to complete the metadata and score comparison.
 
## Required Information
Gather and present the following in a clean, structured summary:
- **Title & Year**
- **Director & Main Cast**
- **Synopsis** (concise, spoiler-free)
- **Ratings:**
  - IMDb user score
  - Rotten Tomatoes Tomatometer (critics) & Popcornmeter (audience)
  - Letterboxd average rating
- **Reception Summary:** Key takeaways from both professional critics and general audience/Letterboxd reviews.