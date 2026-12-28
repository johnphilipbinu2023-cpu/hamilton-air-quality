"""Collects the latest air quality readings for every Ontario station.

It reads two public Air Quality Ontario pages:
  1. the PM2.5 page (fine particle pollution, in ug/m3)
  2. the AQHI page (the official Air Quality Health Index, 1 to 10+, with forecasts)

It then saves:
  data/latest.json            the newest reading for every station (the website reads this)
  data/stations/<name>.csv    one history file per station (one new row per hour)
"""
import csv
import json
import os
import re
import sys
from datetime import datetime, timezone

import requests
from bs4 import BeautifulSoup

PM25_URL = "https://www.airqualityontario.com/history/summary.php"
AQHI_URL = "https://www.airqualityontario.com/aqhi/index.php"
HEADERS = {"User-Agent": "ontario-air-quality student project (hourly, personal use)"}
DATA_DIR = "data"
CATEGORIES = {"very high": "Very high", "high": "High", "moderate": "Moderate", "low": "Low"}


def get(url):
    """Download a web page."""
    r = requests.get(url, headers=HEADERS, timeout=30)
    r.raise_for_status()
    return r.text


def slug(name):
    """'Hamilton Mountain' becomes 'hamilton-mountain' (used for file names)."""
    return re.sub(r"[^a-z0-9]+", "-", name.lower()).strip("-")


def clean_time(date_text, time_text, zone):
    """Turn 'December 26, 2026' + '9:00 pm' + 'EST' into '2026-12-26 21:00 EST'."""
    dt = datetime.strptime(f"{date_text} {time_text}", "%B %d, %Y %I:%M %p")
    return dt.strftime("%Y-%m-%d %H:%M") + " " + zone


def station_rows(soup, header_test):
    """Find the table whose header passes header_test, return (header cells, data rows)."""
    for table in soup.find_all("table"):
        rows = table.find_all("tr")
        for i, row in enumerate(rows):
            cells = [c.get_text(" ", strip=True) for c in row.find_all(["th", "td"])]
            if header_test(cells):
                return rows[: i + 1], rows[i + 1:]
    return [], []


def parse_pm25(html):
    """Return (time text, {station name: PM2.5 value or None})."""
    soup = BeautifulSoup(html, "html.parser")
    text = soup.get_text(" ", strip=True)
    m = re.search(r"Pollutant concentrations for (\w+ \d{1,2}, \d{4}), (\d{1,2}:\d{2} [ap]m) (E[SD]T)", text)
    when = clean_time(m.group(1), m.group(2), m.group(3)) if m else None
    head, rows = station_rows(soup, lambda cells: any(re.search(r"PM\s*2\.?5", c) for c in cells))
    if not head:
        return when, {}
    header = [c.get_text(" ", strip=True) for c in head[-1].find_all(["th", "td"])]
    idx = next(i for i, c in enumerate(header) if re.search(r"PM\s*2\.?5", c))
    out = {}
    for row in rows:
        cells = row.find_all(["td", "th"])
        if len(cells) <= idx:
            continue
        name = cells[0].get_text(" ", strip=True)
        m = re.match(r"-?\d+(\.\d+)?", cells[idx].get_text(" ", strip=True))
        if name:
            out[name] = float(m.group(0)) if m else None
    return when, out


def parse_aqhi_cell(text):
    """'2 low risk' becomes (2, 'Low'). 'N/A' becomes (None, None)."""
    m = re.search(r"(\d+)\s*\+?\s*(very high|high|moderate|low)\s*risk", text, re.I)
    if not m:
        return None, None
    return int(m.group(1)), CATEGORIES[m.group(2).lower()]


def parse_aqhi(html):
    """Return (time text, forecast labels, {station: {aqhi, category, forecast}})."""
    soup = BeautifulSoup(html, "html.parser")
    text = soup.get_text(" ", strip=True)
    m = re.search(r"calculated at (\d{1,2}:\d{2} [ap]m) (E[SD]T) (\w+ \d{1,2}, \d{4})", text)
    when = clean_time(m.group(3), m.group(1), m.group(2)) if m else None
    head, rows = station_rows(soup, lambda cells: bool(cells) and cells[0].lower() == "station")
    labels = []
    for row in rows:
        cells = [c.get_text(" ", strip=True) for c in row.find_all(["th", "td"])]
        non_empty = [c for c in cells if c]
        if not row.find("a") and len(non_empty) >= 4:
            labels = non_empty[-4:]
            break
    out = {}
    for row in rows:
        cells = row.find_all(["td", "th"])
        if len(cells) < 2 or not row.find("a"):
            continue
        name = cells[0].get_text(" ", strip=True)
        now_value, now_cat = parse_aqhi_cell(cells[1].get_text(" ", strip=True))
        forecast = []
        for c in cells[2:]:
            v, cat = parse_aqhi_cell(c.get_text(" ", strip=True))
            forecast.append({"aqhi": v, "category": cat})
        out[name] = {"aqhi": now_value, "category": now_cat, "forecast": forecast}
    return when, labels, out


def save_history(name, when, pm25, aqhi):
    """Add one row to the station's history file (never the same time twice)."""
    path = os.path.join(DATA_DIR, "stations", slug(name) + ".csv")
    os.makedirs(os.path.dirname(path), exist_ok=True)
    rows = []
    if os.path.exists(path):
        with open(path, newline="") as f:
            rows = list(csv.reader(f))[1:]
    if any(r and r[0] == when for r in rows):
        return False
    rows.append([when, "" if pm25 is None else pm25, "" if aqhi is None else aqhi])
    with open(path, "w", newline="") as f:
        w = csv.writer(f)
        w.writerow(["datetime", "pm25", "aqhi"])
        w.writerows(rows)
    return True


def main():
    pm_when, pm = None, {}
    aq_when, labels, aq = None, [], {}
    try:
        pm_when, pm = parse_pm25(get(PM25_URL))
    except Exception as e:
        print("PM2.5 page problem:", e)
    try:
        aq_when, labels, aq = parse_aqhi(get(AQHI_URL))
    except Exception as e:
        print("AQHI page problem:", e)
    if not pm and not aq:
        sys.exit("No readings found: the page layout may have changed")

    stations = {}
    for name in sorted(set(pm) | set(aq)):
        a = aq.get(name, {})
        stations[name] = {
            "slug": slug(name),
            "pm25": pm.get(name),
            "aqhi": a.get("aqhi"),
            "category": a.get("category"),
            "forecast": a.get("forecast", []),
        }
    latest = {
        "updated_utc": datetime.now(timezone.utc).strftime("%Y-%m-%d %H:%M UTC"),
        "pm25_time": pm_when,
        "aqhi_time": aq_when,
        "forecast_labels": labels,
        "stations": stations,
    }
    os.makedirs(DATA_DIR, exist_ok=True)
    with open(os.path.join(DATA_DIR, "latest.json"), "w") as f:
        json.dump(latest, f, indent=1)

    when = pm_when or aq_when
    added = 0
    for name, s in stations.items():
        if save_history(name, when, s["pm25"], s["aqhi"]):
            added += 1
    print(f"{len(stations)} stations read, {added} history rows added for {when}")


if __name__ == "__main__":
    main()
