# PR Response Doc — CineLog Watchlist Feature

## AI Usage
During this project, we utilized AI tools to assist in codebase orientation and to stress-test our design reasoning for Comments 4 and 5:
- **Stress-testing design arguments:** We draft-reviewed the default visibility tradeoffs and sort-order arguments to anticipate how a code reviewer would react. The AI pointed out that a private-by-default stance would prevent accidental data leakage, which prompted us to explicitly implement the `public` toggle on the add endpoint as a mitigation.
- **Commit validation:** Checked the rewritten commit list to ensure it complies strictly with Conventional Commits specifications.

---

## Comment 1 — Rename
**What I did:**
- Renamed the service function `save_to_watchlist(user_id, film_id)` to `add_to_watchlist(user_id, film_id, public=True)` in [watchlist_service.py](file:///Users/dangtruongan/study/codepath/AI201/ai201-project6-cinelog-starter/services/watchlist_service.py) to follow the repository's established `verb_to_noun` naming convention (matching `add_to_collection`).
- Updated the call site in the route definition inside [watchlist.py](file:///Users/dangtruongan/study/codepath/AI201/ai201-project6-cinelog-starter/routes/watchlist/watchlist.py).

**How I verified:**
- Verified that all imports and function signatures were updated correctly and that `pytest tests/` successfully collected and executed the tests without any `NameError` or `ImportError`.

---

## Comment 2 — Deduplication
**What I did:**
- Added custom exception classes `AlreadyInWatchlistError` and `NotInWatchlistError` in `watchlist_service.py`.
- Added deduplication logic to `add_to_watchlist()` that queries the database for an existing entry:
  ```python
  existing = WatchlistEntry.query.filter_by(user_id=user_id, film_id=film_id).first()
  if existing:
      raise AlreadyInWatchlistError(f"Film '{film_id}' is already in this user's watchlist")
  ```
- Handled the exception in [watchlist.py](file:///Users/dangtruongan/study/codepath/AI201/ai201-project6-cinelog-starter/routes/watchlist/watchlist.py) to return a structured JSON error with HTTP status `409 Conflict`.

**How I verified:**
- Wrote and executed `test_add_to_watchlist_duplicate_raises` in [test_watchlist.py](file:///Users/dangtruongan/study/codepath/AI201/ai201-project6-cinelog-starter/tests/test_watchlist.py) which confirms that trying to add the same film to the watchlist twice raises `AlreadyInWatchlistError` and does not insert duplicate rows.

---

## Comment 3 — Missing test
**What I did:**
- Created [test_watchlist.py](file:///Users/dangtruongan/study/codepath/AI201/ai201-project6-cinelog-starter/tests/test_watchlist.py) in the `tests/` folder.
- Implemented `test_add_to_watchlist_nonexistent_film_raises` mimicking the structure of `test_add_to_collection_nonexistent_film_raises` using the `FilmNotFoundError` exception.

**How I verified:**
- Ran `pytest tests/test_watchlist.py -k test_add_to_watchlist_nonexistent_film_raises` and confirmed it successfully passes.

---

## Comment 4 — Default visibility
**My position:**
- We keep the default watchlist entry visibility as **public** (`public=True`).

**Reasoning:**
- CineLog is designed as a *community-driven social movie tracking application* (similar to Letterboxd). The platform's primary value lies in sharing movie lists, discovering what friends plan to watch, and interacting on shared activities. Having watchlists public by default ensures immediate out-of-the-box social engagement.

**Tradeoff acknowledged:**
- Users who value strict privacy may not want their watchlists public. To mitigate this tradeoff, we implemented a stretch feature: we added a `public` boolean toggle to the POST endpoint body (`POST /watchlist/<user_id>/add`) and passed it down to `add_to_watchlist()`. Users can explicitly request `{"public": false}` to create private entries.

---

## Comment 5 — Sort order
**My position:**
- The watchlist should be sorted by **date added descending** (`WatchlistEntry.date_added.desc()`, newest first) rather than alphabetical.

**Reasoning:**
- A watchlist is a dynamic queue of films a user intends to watch soon, not a static reference library. Users expect newly added films to appear at the top ("newest first") so they can find them quickly. Alphabetical sorting forces users to scroll through long lists to locate recently saved entries.
- Furthermore, sorting by date added descending is consistent with the user-experience pattern established in the existing `get_collection()` service endpoint.

**Engagement with reviewer's point:**
- The reviewer pointed out that alphabetical sorting is poor user experience for watchlists. We fully agree with this critique and refactored the SQL query sorting from `Film.title.asc()` to `WatchlistEntry.date_added.desc()`.

---

## Comment 6 — Rebase
**What conflicted:**
- Conflicted in `.gitignore` because the main branch had introduced `.gitignore` since we branched off. We skipped our local redundant `.gitignore` commit during the rebase since main already had it.
- Conflicted in `models.py` because the upstream main branch refactored `Film.id` and all matching foreign keys from `Integer` to UUID `String(36)`. Since `WatchlistEntry` was missing from `models.py` on main, we restored the class and updated `film_id` from `db.Integer` to `db.String(36)` to reference `film.id` UUID.

**How I resolved it:**
- Restored the `WatchlistEntry` model inside [models.py](file:///Users/dangtruongan/study/codepath/AI201/ai201-project6-cinelog-starter/models.py) with `film_id = db.Column(db.String(36), db.ForeignKey("film.id"), nullable=False)`.
- Updated relationships `watchlist_entries` on both the `User` and `Film` models with proper `backref` settings so that `entry.film` and `entry.user` work dynamically.
- Refactored tests to use UUID string representations for nonexistent film assertions instead of integers.

**How I verified no conflict remains:**
- Ran `git status` which showed clean working directory.
- Ran `pytest tests/ -v` and confirmed all 11 tests passed successfully.

---

## Stretch Features Implemented
1. **`remove_from_watchlist()`**:
   - Added `remove_from_watchlist(user_id, film_id)` service function and matching `DELETE /watchlist/<user_id>/remove` route.
   - Handled `NotInWatchlistError` (returns 404).
   - Added test coverage in [test_watchlist.py](file:///Users/dangtruongan/study/codepath/AI201/ai201-project6-cinelog-starter/tests/test_watchlist.py).
2. **Additional Watchlist Test**:
   - Added `test_get_watchlist_returns_newest_first` to verify sorting order.
   - Added `test_add_to_watchlist_visibility_toggle` to verify the public toggle works.
3. **Visibility Toggle**:
   - Added `public` parameter to `add_to_watchlist` and the add film route.

---

## Git Commit History
Here is the clean, linear commit history following Conventional Commits, with no merge commits:

![Git Log Screenshot](git_log_screenshot.png)

```
b949901 test: add unit tests for watchlist feature and edge cases
e4723b0 feat: implement watchlist add, get, and remove service logic and routes
046d8ba feat: add WatchlistEntry model and relationships to User and Film
374ff26 feat: register watchlist blueprint and update collection service helpers
```

---

## PR Description
### Overview
This PR implements the **Watchlist** feature for CineLog, enabling users to save films they intend to watch later. It introduces the `WatchlistEntry` data model, service layer functions (`add_to_watchlist`, `remove_from_watchlist`, `get_watchlist`), and REST API endpoints for managing the watchlist. It also includes comprehensive tests.

### Design Decisions
- **Default Visibility:** Watchlists are public by default to align with CineLog's social tracking features. A `public` toggle parameter was added to the add endpoint to support private entries.
- **Sort Order:** The watchlist is sorted newest-first (`date_added.desc()`) to match the user collection pattern and provide a better queue scanning experience.

### Manual Testing Instructions
1. Run the Flask application: `python app.py`.
2. Retrieve the watchlist for a user: `GET /watchlist/<user_id>` (returns empty list initially).
3. Add a film to the watchlist: `POST /watchlist/<user_id>/add` with body `{"film_id": "<film_uuid>", "public": true}` (returns 201).
4. Verify duplicate addition is rejected: perform step 3 again (returns 409).
5. Remove film from watchlist: `DELETE /watchlist/<user_id>/remove` with body `{"film_id": "<film_uuid>"}` (returns 200).
