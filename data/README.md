# Data

The dataset is too large for GitHub, so it is **not** included in this repository.

## Download
1. Go to the Kaggle dataset: https://www.kaggle.com/datasets/andrewmvd/steam-reviews
2. Download the CSV (about 6.4 million Steam reviews).
3. Rename the file to `steamReviews.csv` and place it in this folder, so the path is:

```
data/steamReviews.csv
```

## Columns used
| Column | Description |
|---|---|
| `app_name` | Name of the game |
| `review_text` | The review written by the player |
| `review_score` | `1` = recommended, `-1` = not recommended |

(The file also includes `app_id` and `review_votes`, which this project does not use.)
