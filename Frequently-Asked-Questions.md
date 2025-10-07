## General Questions

### Q: Do I need API keys to use this library?
**A:** No! GPlay Scraper works by directly scraping the Google Play Store website, so no API keys or authentication are required.

### Q: How many apps can I scrape per day?
**A:** There's no hard limit, but we recommend adding delays between requests (1-3 seconds) to avoid rate limiting. For bulk processing, consider processing in batches of 50-100 apps.

### Q: Is this library legal to use?
**A:** Yes, the library scrapes publicly available data from the Google Play Store. However, always respect Google's terms of service and use reasonable request rates.

### Q: Which Python versions are supported?
**A:** Python 3.7 and above. The library is tested on Python 3.7, 3.8, 3.9, 3.10, and 3.11.

## Technical Questions

### Q: Why do some fields return `None`?
**A:** Some data may not be available for all apps. For example:
- Paid apps might not have certain metrics
- New apps may lack historical data
- Regional restrictions can affect data availability

### Q: How accurate are the install numbers?
**A:** The library provides both Play Store ranges (`installs`) and estimated real numbers (`realInstalls`). Real estimates are calculated using various metrics but should be considered approximations.

### Q: Can I get historical data?
**A:** The library provides current snapshots of app data. For historical tracking, you'll need to run the scraper periodically and store the results yourself.

### Q: What's the difference between `ratings` and `reviews`?
**A:** 
- `ratings`: Total number of users who rated the app (just stars)
- `reviews`: Number of users who wrote text reviews

## Usage Questions

### Q: How do I find an app's package name?
**A:** 
1. Go to the app's Play Store page
2. Look at the URL: `https://play.google.com/store/apps/details?id=PACKAGE_NAME`
3. The `id` parameter is the package name

### Q: Which method should I use to get app data?
**A:**
- `analyze()` - Get all available data (65+ fields)
- `get_field()` - Get one specific field
- `get_fields()` - Get multiple specific fields (most efficient for multiple fields)
- `print_*()` methods - For debugging and console output

### Q: How can I improve performance?
**A:**
- Use `get_fields()` instead of multiple `get_field()` calls
- Results are cached per session automatically
- Process apps in smaller batches
- Add appropriate delays between requests

## Data Questions

### Q: What does the `histogram` field contain?
**A:** It's an array of rating counts: `[1-star, 2-star, 3-star, 4-star, 5-star]`
```python
histogram = [1000, 500, 1500, 8000, 25000]  # Most users gave 5 stars
```

### Q: How is the readability score calculated?
**A:** Using the Flesch Reading Ease formula, which considers sentence length and syllable count. Scores range from 0-100, with higher scores indicating easier readability.

### Q: What are competitive keywords?
**A:** Keywords categorized by type (monetization, social, usability, etc.) that are commonly used in app descriptions for competitive analysis.

## Error Questions

### Q: I'm getting "JSON parsing errors" - is this normal?
**A:** Yes, this can happen with some apps (especially paid apps). The library has fallback parsing methods, and main app data will still be retrieved successfully.

### Q: Why am I getting HTTP 429 errors?
**A:** This indicates rate limiting. Add delays between requests:
```python
import time
time.sleep(2)  # Wait 2 seconds between requests
```

### Q: The library returns empty data for an app I know exists. Why?
**A:** Possible reasons:
- App might be region-restricted
- Package name might be incorrect
- App might be removed from Play Store
- Temporary network issues

## Advanced Questions

### Q: Can I scrape apps from different countries?
**A:** The library scrapes from your current location. For different regions, you'd need to use VPN or proxy services (not built into the library).

### Q: How often is the data updated?
**A:** Data is scraped in real-time from the Play Store, so it's as current as what Google displays publicly.

### Q: Can I export data to CSV or database?
**A:** Yes! The library returns standard Python dictionaries that you can easily export:
```python
import csv
import json

# Export to CSV
data = scraper.get_fields(app_id, ["title", "score", "installs"])
# Use csv.DictWriter to save

# Export to JSON
data = scraper.analyze(app_id)
with open('app_data.json', 'w') as f:
    json.dump(data, f, indent=2)
```

### Q: Is there a way to get app screenshots and videos?
**A:** Yes! Use the `screenshots`, `video`, and `icon` fields:
```python
media = scraper.get_fields(app_id, ["icon", "screenshots", "video"])
```

## Still Have Questions?

- Check the [Examples](Examples.md) page for code samples
- Review [Troubleshooting](Troubleshooting.md) for common issues
- Open an issue on [GitHub](https://github.com/mohammedcha/gplay-scraper/issues)