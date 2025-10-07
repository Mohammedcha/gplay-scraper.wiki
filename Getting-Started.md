# Getting Started

## Installation

```bash
# Install from PyPI
pip install gplay-scraper

# Or install in development mode
pip install -e .
```

## Requirements

- Python 3.7+
- requests
- beautifulsoup4 (optional, for enhanced parsing)

## Quick Start

```python
from gplay_scraper import GPlayScraper

# Initialize the scraper
scraper = GPlayScraper()

# Get app data
app_id = "com.hubolabs.hubo"  # purp - Make new friends
title = scraper.get_field(app_id, "title")
print(f"App Title: {title}")
```

## Finding App Package Names

To use this library, you need the app's package name (app ID):

1. **From Play Store URL**: 
   - URL: `https://play.google.com/store/apps/details?id=com.whatsapp`
   - Package name: `com.whatsapp`

2. **Common Examples**:
   - purp: `com.hubolabs.hubo`
   - WhatsApp: `com.whatsapp`
   - Instagram: `com.instagram.android`

## Next Steps

- Learn about [Basic Usage](Basic-Usage.md)
- Explore [API Reference](API-Reference.md)
- Check out [Examples](Examples.md)