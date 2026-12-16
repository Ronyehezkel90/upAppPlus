# UpApp activity tools

Filters a Maccabi activities JSON file by day and time, and converts that JSON to CSV.

## Filter

`main.py` reads an activities JSON file and prints schedule items whose day and time fall in a window.

The file path, day, and time window are set in `main()`.

## CSV

`json_to_csv.py` reads `maccabi_activities_20250623_010818.json` in the working directory and writes a CSV beside it.

```bash
python3 json_to_csv.py
```

This script needs Python 3 and pandas.
