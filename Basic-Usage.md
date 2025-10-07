## Simple App Information

```python
from gplay_scraper import GPlayScraper

scraper = GPlayScraper()
app_id = "com.hubolabs.hubo"

# Get basic info
basic_info = scraper.get_fields(app_id, [
    "title", "developer", "genre", "score", "free"
])

for field, value in basic_info.items():
    print(f"{field}: {value}")
```

**Output:**
```
title: purp - Make new friends
developer: hubo Labs
genre: Social
score: 4.4
free: True
```

## Install Metrics Analysis

```python
# Analyze install performance
install_metrics = scraper.get_fields(app_id, [
    "installs", "realInstalls", "dailyInstalls", "monthlyInstalls"
])

print("Install Performance:")
for metric, value in install_metrics.items():
    print(f"  {metric}: {value:,}" if isinstance(value, int) else f"  {metric}: {value}")
```

## Rating Analysis

```python
# Get rating details
rating_data = scraper.get_fields(app_id, [
    "score", "ratings", "reviews", "histogram"
])

print(f"Rating: {rating_data['score']}")
print(f"Total Ratings: {rating_data['ratings']:,}")
print(f"Reviews: {rating_data['reviews']:,}")
print(f"Rating Distribution: {rating_data['histogram']}")
```

## App Comparison

```python
# Compare multiple apps
apps = ["com.hubolabs.hubo", "net.interpals", "com.hellotalk"]

for app in apps:
    data = scraper.get_fields(app, ["title", "score", "installs"])
    print(f"{data['title']}: {data['score']} stars, {data['installs']}")
```

## Complete App Report

```python
def generate_report(app_id):
    data = scraper.analyze(app_id)
    
    print(f"=== {data['title']} ===")
    print(f"Developer: {data['developer']}")
    print(f"Category: {data['genre']}")
    print(f"Rating: {data['score']} ({data['ratings']:,} ratings)")
    print(f"Installs: {data['installs']}")
    print(f"Price: {'Free' if data['free'] else f'${data['price']}'}")

generate_report("com.hubolabs.hubo")
```