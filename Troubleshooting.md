## Common Issues and Solutions

### 1. JSON Parsing Errors

**Problem:** "Error parsing ds:11 JSON" in logs
```
ERROR: Error parsing ds:11 JSON for reviews
```

**Solution:** This affects only review data. Main app data will still be retrieved successfully. The library automatically uses fallback parsing methods.

### 2. App Not Found

**Problem:** App data returns empty or None values
```python
title = scraper.get_field("invalid.app.id", "title")  # Returns None
```

**Solutions:**
- Verify the package name is correct
- Check the Play Store URL: `https://play.google.com/store/apps/details?id=PACKAGE_NAME`
- Ensure the app is available in your region

### 3. Rate Limiting

**Problem:** Requests fail with HTTP errors
```
requests.exceptions.HTTPError: 429 Client Error: Too Many Requests
```

**Solutions:**
- Add delays between requests:
```python
import time

for app_id in app_list:
    data = scraper.get_field(app_id, "title")
    time.sleep(2)  # Wait 2 seconds between requests
```
- Use batch processing with `get_fields()` instead of multiple `get_field()` calls

### 4. Unicode Encoding Errors

**Problem:** Encoding errors on Windows when printing data
```
UnicodeEncodeError: 'charmap' codec can't encode character
```

**Solution:** Configure UTF-8 encoding:
```python
import sys
if sys.platform == "win32":
    sys.stdout.reconfigure(encoding='utf-8')
```

### 5. Empty Reviews Array

**Problem:** `reviewsData` field returns empty list
```python
reviews = scraper.get_field(app_id, "reviewsData")  # Returns []
```

**Solution:** This is normal for some apps. The library extracts available reviews, but some apps may have no recent reviews or reviews may be region-restricted.

### 6. Slow Performance

**Problem:** Scraping takes too long

**Solutions:**
- Use `get_fields()` for multiple fields instead of separate `get_field()` calls
- Cache results - data is automatically cached per session
- Process apps in smaller batches

### 7. Import Errors

**Problem:** Module not found
```
ModuleNotFoundError: No module named 'gplay_scraper'
```

**Solutions:**
- Install the package: `pip install gplay-scraper`
- Check Python environment: `pip list | grep gplay`
- For development: `pip install -e .`

## Best Practices

### Error Handling
```python
def safe_scrape(app_id, fields):
    """Safely scrape app data with error handling."""
    try:
        return scraper.get_fields(app_id, fields)
    except ValueError as e:
        print(f"Invalid app ID {app_id}: {e}")
        return None
    except Exception as e:
        print(f"Scraping failed for {app_id}: {e}")
        return None

# Usage
data = safe_scrape("com.example.app", ["title", "score"])
if data:
    print(f"App: {data['title']}")
```

### Rate Limiting Prevention
```python
import time
from random import uniform

def scrape_with_delays(app_ids, fields):
    """Scrape multiple apps with random delays."""
    results = []
    
    for i, app_id in enumerate(app_ids):
        try:
            data = scraper.get_fields(app_id, fields)
            results.append(data)
            
            # Add delay except for last item
            if i < len(app_ids) - 1:
                delay = uniform(1, 3)  # Random delay 1-3 seconds
                time.sleep(delay)
                
        except Exception as e:
            print(f"Error with {app_id}: {e}")
    
    return results
```

### Validation
```python
def validate_app_data(data):
    """Validate scraped app data."""
    required_fields = ['title', 'appId']
    
    for field in required_fields:
        if not data.get(field):
            return False, f"Missing required field: {field}"
    
    if data.get('score') and (data['score'] < 1 or data['score'] > 5):
        return False, "Invalid score range"
    
    return True, "Valid"

# Usage
data = scraper.analyze(app_id)
is_valid, message = validate_app_data(data)
if not is_valid:
    print(f"Data validation failed: {message}")
```

## Getting Help

1. **Check the logs** - Enable debug logging to see detailed error messages
2. **Verify app ID** - Ensure the package name is correct
3. **Test with known apps** - Try with popular apps like "com.whatsapp"
4. **Check network** - Ensure you can access play.google.com
5. **Report issues** - Use GitHub Issues for persistent problems