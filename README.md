# Game Review Sentiment Analyzer
 
A command-line Python script that collects video game metadata and user reviews from IMDb pages, stores them in MySQL, scores each game using review sentiment and ratings, and writes a text report grouped by director.
 
> **Terms of use warning.** IMDb states that [data mining, robots and screen scraping may not be used on its website](https://help.imdb.com/article/imdb/general-information/can-i-use-imdb-data-in-my-software/G5JTRESSHJBBHTGX). This script does so, using `undetected-chromedriver`, which is designed to avoid bot detection. Do not run it against IMDb without IMDb's permission. For non-commercial work, IMDb offers official datasets, although this script does not use them.
 
## Features
 
- Creates the database and tables on first run
- Extracts title, director, IMDb rating, release year, genre and age rating
- Collects rated reviews present on the loaded reviews page (no pagination)
- Scores review text with TextBlob (English)
- Writes `Game_Sentiment_Report-<timestamp>.txt`
 
## Requirements
 
- Python 3
- Google Chrome
- A running MySQL server
 
```bash
pip install mysql-connector-python undetected-chromedriver selenium beautifulsoup4 textblob
```
 
On Python 3.12 or later, `undetected-chromedriver` may also require `pip install setuptools`.
 
## Configuration
 
Connection settings are in `DB_CONFIG` near the top of the script:
 
```python
DB_CONFIG = {
    'host': 'localhost',
    'user': 'your_app_user',
    'password': 'your_password',
    'database': 'imdb_reviews'   # ignored, see below
}
```
 
The script always uses the database named by `DATABASE_NAME` (`GameReviewIMDB`). **Do not commit a real password.**
 
Use a dedicated MySQL account instead of `root`:
 
```sql
CREATE USER 'imdb_app'@'localhost' IDENTIFIED BY 'choose-a-strong-password';
GRANT CREATE, SELECT, INSERT, UPDATE, REFERENCES
  ON GameReviewIMDB.* TO 'imdb_app'@'localhost';
```
 
## Usage
 
```bash
python IMDB_2893367.py
```
 
Enter one IMDb title URL per prompt. Enter `done` to recalculate scores and write the report.
 
## Database schema
 
| Table | Contents | Key |
|---|---|---|
| `director` | Name, game count, aggregate score | `director_name` |
| `games` | Title, director, rating, year, genre, age rating | `game_title` |
| `reviews` | Reviewer, date, rating, text | one per reviewer per game |
| `sentimentScore` | Score per game | `game_title` |
 
## Scoring
 
**Sentiment score** (0 to 3):
 
```
mean((polarity + 1) / 2) + mean(reviewer_rating) / 10 + imdb_rating / 10
```
 
A missing rating counts as 0.
 
**Director aggregate score:** the mean of that director's game scores.
 
**Similarity score:** cosine similarity between `[sentiment_score / 3, imdb_rating / 10]` and `[1, 1]`. It measures how *balanced* the two values are, not how high they are: a game at `[0.2, 0.2]` scores 1.0. It should not be read as a quality ranking. The explanatory line in the generated report overstates what it shows.
 
## Known limitations
 
- Page selectors depend on IMDb's markup and can break without notice.
- Re-scraping a game increments the director's `game_count` again.
- Games are identified by title only, so same-named games overwrite each other.
- The video game check is skipped if the expected page element is not found.
- Genres are limited to the list in `TARGET_GAME_GENRES`.
- An unknown release year is stored as 1900.
- Reviews by unnamed users are stored as `Anonymous` and overwrite one another per game.
 
## Security and privacy notes
 
- Chrome is started with `--no-sandbox`, which removes a major protection against malicious web content. Remove this flag before use.
- URL validation only checks that the input contains `imdb.com`. Enter trusted URLs only.
- Stored reviews are untrusted input. Escape them before displaying them in a web page.
- The database holds reviewer usernames and review text. Do not commit database dumps.
- Dependencies are not version-pinned.
 
