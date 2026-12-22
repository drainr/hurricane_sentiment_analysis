# Facebook Data Audit & Standardization Report

**Author:** Jose Araya Sancho
**Date:** June 3, 2026

*Prepared with the help of Claude.*

---

## Summary

The Facebook data from the students' ISP project, covering Hurricanes Debby, Helene, and Milton, arrived as six Excel workbooks with inconsistent layouts, column names, and date formats. This report documents every inconsistency found during the audit and the decisions made to resolve each one, then describes the single standardized output file, `facebook_master.csv` (60,688 rows, 9 columns).

---

## 1. What was received

The data covers two Florida meteorologists per hurricane: Denis Phillips and Greg Dee. It came as six Excel files, not three CSVs:

| Hurricane | Phillips file | Greg Dee file |
|---|---|---|
| Debby  | `DebbySpreadsheetPhillips.xlsx` | `GregDeeDebbie.xlsx` |
| Helene | `HDPD_Data.xlsx`                | `GregDeeHelene.xlsx` |
| Milton | `MiltonSentiment.xlsx`          | `GregDeeMilton.xlsx` |

Both meteorologists were merged into the final file and distinguished by a `source` column (`phillips` / `dee`).

## 2. File structure

The Phillips workbooks follow a two-part pattern:

- **One index sheet** (`PostInfo`, or `Fixed Post Details` for Helene) lists every post the meteorologist published — one row per post, with the post ID, date, time, and post text.
- **One sheet per post** holds that post's comments. Inside each of these sheets, the post's text is the column header and every row below it is a single comment.

Comments were collected by the students at up to 200 comments per post and 10 replies per thread, sorted by Facebook's "Most Relevant" filter. The Greg Dee workbooks contain posts only, organized one sheet per day, with no comment threads.

| File | Sheets | Contents |
|---|---|---|
| `DebbySpreadsheetPhillips.xlsx` | 175 | `PostInfo` + 174 per-post comment sheets (`July31_1`, `Aug1_3`, …) |
| `HDPD_Data.xlsx` (Helene) | 81 | `Instructions` + `Fixed Post Details` + 79 per-post comment sheets named with bare integers (`6`, `8`, …) |
| `MiltonSentiment.xlsx` | 194 | `PostInfo` + 193 per-post comment sheets (`Milton_2`, …); includes a `Shares` column |
| `GregDeeDebbie.xlsx` | 6 | One sheet per day (`GregDeeJuly31st`, `GregDeeAug1`–`Aug5`); posts only |
| `GregDeeHelene.xlsx` | 5 | `GregDee23`–`GregDee27`; posts only |
| `GregDeeMilton.xlsx` | 5 | `GregDeeOct5`–`GregDeeOct9`; posts only |

## 3. Inconsistencies found

**3.1 Post-index columns differ across students.**

| Student | Columns | Post ID style |
|---|---|---|
| Ivy (Debby) | `Post_ID, Date, Time, Text_Post` | string (`"July31_1"`) |
| Nicholas (Helene) | `Post Text, Unnamed:1, Post ID, Date, Time, Negative, Neutral, Positive, Scores, Overall` | integer |
| Paige (Milton) | `Post_ID, Date, Time, Text_Post, Shares` | integer |

Column order, casing (`Post_ID` vs `Post ID`), and the set of columns all vary. Helene has a blank `Unnamed:1` column from a stray cell and includes VADER scores; Milton adds a `Shares` column the others lack.

**3.2 Date formats differ.** Debby and Milton store real Excel datetimes. Helene stores dates as strings with ordinal suffixes (`"Sep 23rd, 2024"`) and times as strings (`"00:29:00"`). A custom parser was written for the Helene format.

**3.3 VADER scores stored inconsistently.** All three students computed VADER sentiment, but stored it in different places and at different granularities. Helene's scores are embedded in the Excel file at the post level, while Debby's and Milton's are kept in separate output files at the comment level, with differing column names and label order. **Decision:** none of these precomputed scores were carried into `facebook_master.csv`. All text is re-scored uniformly in Week 2 (one VADER configuration, plus RoBERTa validation) so scores are comparable across hurricanes.

**3.4 Post text is stored as a column header.** In every per-post comment sheet, the post body is the column header rather than a normal cell, and the rows beneath are the comments. The standardizer recognizes this convention so it captures the post body once (from the index sheet) and the comments from the rows, without duplication.

**3.5 Greg Dee has no comments.** The Greg Dee files contain posts only — no comment threads exist. Comment-level sentiment analysis is therefore based on the Phillips data only.

**3.6 No commenter timestamps.** Comments carry no individual timestamps. **Decision:** each comment inherits its parent post's date. This is day-level accurate, which is sufficient for `days_from_landfall`.

**3.7 No commenter usernames.** No file preserves commenter handles. **Decision:** `author` is set to `"Denis Phillips"` for Phillips rows and `"Greg Dee"` for Dee rows. For the Facebook data this means `author` and `source` hold the same information.

**3.8 Placeholder strings.** Two cells contain literal placeholders instead of being empty: a `"N/A"` header in `GregDeeHelene` (a day with no posts) and a `"none"` comment cell in `HDPD_Data`. These are normalized to empty and skipped, removing 2 ghost rows.

## 4. Output: `facebook_master.csv`

All six files were standardized into one CSV with the following schema:

| Column | Type | Description |
|---|---|---|
| `id` | string | Unique row ID. Posts: `{source}_{hurricane}_{postID}`; comments add `_cNNN`. |
| `type` | enum | `post` or `comment` |
| `platform` | string | always `facebook` |
| `hurricane` | enum | `Debby` / `Helene` / `Milton` |
| `days_from_landfall` | integer | `created_date − landfall_date`, in days |
| `source` | enum | `phillips` / `dee` |
| `author` | string | `"Denis Phillips"` or `"Greg Dee"` |
| `created_date` | ISO date | post date; comments inherit their parent post's date |
| `text` | string | post body or comment body |

Landfall anchors (`days_from_landfall = 0`): Debby = Aug 5, 2024; Helene = Sep 26, 2024; Milton = Oct 9, 2024.

## 5. Validation

**Row counts match the raw files exactly:**

| Dataset | Posts | Comments |
|---|---:|---:|
| Debby — Phillips  | 174 | 16,199 |
| Helene — Phillips | 178 | 14,229 |
| Milton — Phillips | 193 | 29,308 |
| Debby — Dee       | 80  | 0 |
| Helene — Dee      | 144 | 0 |
| Milton — Dee      | 183 | 0 |
| **Total**         | **952** | **59,736** |

Master total: **60,688 rows** (952 posts + 59,736 comments).

**Other checks, all passing:**
- All 9 columns are non-null across every row.
- No duplicate IDs.
- Every comment links to a real parent post (0 orphan comments).
- All dates fall within 2024.
- `days_from_landfall` ranges are consistent: Debby −5 to 0, Helene −3 to +1, Milton −4 to 0. Every post dated on a landfall day reads 0.

**Note:** many posts are text-only with no comments (8 for Debby, 99 for Helene, 2 for Milton), because comment threads were not collected for every post. These are stored correctly as posts with no children.
