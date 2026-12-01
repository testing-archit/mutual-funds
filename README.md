# Mutual fund NAV lookup

Type the name of an Indian mutual fund scheme to get its latest NAV. The Flask app downloads AMFI's daily `NAVAll.txt` feed and parses it on each lookup.

```bash
pip install -r requirements.txt
python api.py          # http://localhost:5001
```

There's a fuller version, with search, favourites and history, in [mutual-funds-nav](https://github.com/testing-archit/mutual-funds-nav).
