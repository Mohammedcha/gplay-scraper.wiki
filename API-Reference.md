## GPlayScraper Class

### Core Methods

#### `analyze(app_id)`
Returns all available data for an app as a complete dictionary.

```python
data = scraper.analyze("com.hubolabs.hubo")
print(f"Total fields: {len(data)}")  # 65+ fields
```

#### `get_field(app_id, field)`
Returns the value of a specific field.

```python
title = scraper.get_field("com.hubolabs.hubo", "title")
score = scraper.get_field("com.hubolabs.hubo", "score")
```

#### `get_fields(app_id, fields)`
Returns a dictionary with specified fields and their values.

```python
fields = ["title", "score", "installs", "developer"]
data = scraper.get_fields("com.hubolabs.hubo", fields)
```

#### `print_field(app_id, field)`
Prints a single field value directly to console.

```python
scraper.print_field("com.hubolabs.hubo", "title")
```

#### `print_fields(app_id, fields)`
Prints multiple field values directly to console.

```python
scraper.print_fields("com.hubolabs.hubo", ["title", "score"])
```

#### `print_all(app_id)`
Prints all available fields and their values as formatted JSON.

```python
scraper.print_all("com.hubolabs.hubo")
```

## Method Selection Guide

**For getting data to use in your code:**
- `analyze()` - When you need comprehensive app analysis
- `get_field()` - When you need just one piece of information
- `get_fields()` - When you need specific fields for processing

**For quick viewing/debugging:**
- `print_field()` - Quick check of one value
- `print_fields()` - Quick check of several values  
- `print_all()` - Explore what data is available

## Error Handling

```python
try:
    data = scraper.get_field("invalid.package.name", "title")
except ValueError as e:
    print(f"Invalid app ID: {e}")
except Exception as e:
    print(f"Unexpected Error: {e}")
```