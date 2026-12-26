# IMDb Game Review Sentiment Analyzer
 
A command-line Python script that collects video game metadata and user reviews from IMDb pages, stores them in MySQL, scores each game using review sentiment and ratings, and writes a text report grouped by director.
 
> **Terms of use warning.** IMDb states that [data mining, robots and screen scraping may not be used on its website](https://help.imdb.com/article/imdb/general-information/can-i-use-imdb-data-in-my-software/G5JTRESSHJBBHTGX). This script does so, using `undetected-chromedriver`, which is designed to avoid bot detection. Do not run it against IMDb without IMDb's permission. For non-commercial work, IMDb offers official datasets, although this script does not use them.
 
## Features
 
- Creates the database and tables on first run
- Extracts title, director, IMDb rating, release year, genre and age rating
- Collects rated reviews present on the loaded reviews page (no pagination)
- Scores review text with TextBlob (English)
- Writes `Game_Sentiment_Report-<timestamp>.txt`
 
## Setup
 
### 1. Prerequisites
 
- Python 3 (dependency versions were installed and checked on 3.13)
- Google Chrome
- A running MySQL server
 
### 2. Install dependencies
 
macOS or Linux:
 
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```
 
Windows (PowerShell):
 
```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```
 
### 3. Add your database login
 
In `IMDB_2893367.py`, replace the two placeholders in `DB_CONFIG` with the username and password for your local MySQL server:
 
```python
DB_CONFIG = {
    'host': 'localhost',
    'user': 'your_mysql_username',
    'password': 'your_mysql_password',
    'database': 'imdb_reviews'
}
```
 
Keep these values on your machine: **do not commit the file with your real login in it.**
 
The script creates the `GameReviewIMDB` database and its tables on first run. A dedicated account is safer than `root`. To create one, run the following as a MySQL administrator, then enter that login in `DB_CONFIG`:
 
```sql
CREATE USER 'imdb_app'@'localhost' IDENTIFIED BY 'choose-a-strong-password';
GRANT CREATE, SELECT, INSERT, UPDATE, REFERENCES
  ON GameReviewIMDB.* TO 'imdb_app'@'localhost';
```
 
## Usage
 
```bash
python IMDB_2893367.py
```
 
Enter one title URL per prompt, in the form `https://www.imdb.com/title/tt.../`. Other addresses are rejected. Enter `done` to recalculate scores and write the report.
 
Run the script as a normal user. Chrome's sandbox is enabled, so Chrome may fail to start under `root` on Linux.
 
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
 
- Your database login is stored in plain text in the script. Restore the placeholders before committing.
- Chrome runs with its sandbox enabled.
- Only HTTPS IMDb title URLs are accepted for input and for the review link. Redirects followed by the browser are not checked.
- `undetected-chromedriver` downloads and patches a browser driver at run time.
- Direct dependencies are pinned; their own dependencies are not.
- Stored reviews are untrusted input. Escape them before displaying them in a web page.
- The database holds reviewer usernames and review text. Do not commit database dumps or reports you do not intend to publish.
 
