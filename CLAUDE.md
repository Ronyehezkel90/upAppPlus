# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Two Python scripts work on a Maccabi activities JSON file:

- **main.py**: filters activities by day-of-month and a start/end time window, then prints the matching schedule items as JSON. The input path, day, and window are hardcoded in `main()`.
- **json_to_csv.py**: converts that JSON into a UTF-8 CSV with one row per schedule item. The input filename is hardcoded.

## Development Commands

**Filter activities:**

```bash
python3 main.py
```

**Convert JSON to CSV:**

```bash
python3 json_to_csv.py
```

## Dependencies

- Python 3
- pandas (for `json_to_csv.py`)

## Testing Approach

No test framework is used. Check the printed JSON from `main.py` and the CSV written by `json_to_csv.py`.
