## Real-World Use Cases

### 1. App Market Research

```python
from gplay_scraper import GPlayScraper

def market_research(competitor_apps):
    """Analyze competitor apps for market research."""
    scraper = GPlayScraper()
    
    print("=== Market Research Report ===\n")
    
    for app_id in competitor_apps:
        data = scraper.get_fields(app_id, [
            "title", "developer", "score", "ratings", "installs", 
            "realInstalls", "topKeywords", "readability"
        ])
        
        print(f"📱 {data['title']}")
        print(f"   Developer: {data['developer']}")
        print(f"   Rating: {data['score']} ({data['ratings']:,} ratings)")
        print(f"   Installs: {data['installs']} (Est: {data['realInstalls']:,})")
        print(f"   Top Keywords: {list(data['topKeywords'].keys())[:3]}")
        print(f"   Readability: {data['readability']['flesch_level']}")
        print()

# Social networking competitors
competitors = [
    "com.hubolabs.hubo",  # purp
    "net.interpals",      # InterPals
    "com.hellotalk"       # HelloTalk
]

market_research(competitors)
```

### 2. ASO Optimization Analysis

```python
def aso_analysis(app_id):
    """Comprehensive ASO analysis for app optimization."""
    scraper = GPlayScraper()
    
    data = scraper.get_fields(app_id, [
        "title", "description", "topKeywords", "topBigrams", 
        "topTrigrams", "readability", "competitiveKeywords"
    ])
    
    print(f"=== ASO Analysis: {data['title']} ===\n")
    
    # Keyword Analysis
    print("🔍 Keyword Analysis:")
    print(f"   Top Keywords: {dict(list(data['topKeywords'].items())[:5])}")
    print(f"   Top Phrases: {dict(list(data['topBigrams'].items())[:3])}")
    
    # Readability Score
    readability = data['readability']
    print(f"\n📖 Readability:")
    print(f"   Score: {readability['flesch_score']}")
    print(f"   Level: {readability['flesch_level']}")
    
    # Competitive Keywords
    print(f"\n🏆 Competitive Keywords:")
    for category, keywords in data['competitiveKeywords'].items():
        print(f"   {category.title()}: {keywords}")

aso_analysis("com.hubolabs.hubo")
```

### 3. Performance Tracking

```python
def track_app_performance(app_ids):
    """Track performance metrics for multiple apps."""
    scraper = GPlayScraper()
    
    performance_data = []
    
    for app_id in app_ids:
        try:
            data = scraper.get_fields(app_id, [
                "title", "score", "ratings", "realInstalls", 
                "dailyInstalls", "monthlyInstalls"
            ])
            performance_data.append(data)
        except Exception as e:
            print(f"Error tracking {app_id}: {e}")
    
    # Sort by daily growth
    performance_data.sort(key=lambda x: x['dailyInstalls'], reverse=True)
    
    print("📈 Performance Ranking (by daily installs):")
    for i, app in enumerate(performance_data, 1):
        print(f"{i}. {app['title']}")
        print(f"   Daily: {app['dailyInstalls']:,} | Monthly: {app['monthlyInstalls']:,}")
        print(f"   Total: {app['realInstalls']:,} | Rating: {app['score']}")
        print()

# Track social apps
social_apps = [
    "com.hubolabs.hubo",
    "net.interpals", 
    "com.hellotalk",
    "de.tellonym.app"
]

track_app_performance(social_apps)
```

### 4. Category Comparison

```python
def compare_categories(apps_by_category):
    """Compare apps across different categories."""
    scraper = GPlayScraper()
    
    category_stats = {}
    
    for category, app_ids in apps_by_category.items():
        scores = []
        installs = []
        
        print(f"\n📊 {category} Category:")
        
        for app_id in app_ids:
            try:
                data = scraper.get_fields(app_id, [
                    "title", "score", "realInstalls"
                ])
                scores.append(data['score'])
                installs.append(data['realInstalls'])
                
                print(f"   {data['title']}: {data['score']} stars, {data['realInstalls']:,} installs")
            except Exception as e:
                print(f"   Error: {app_id} - {e}")
        
        if scores:
            category_stats[category] = {
                'avg_score': sum(scores) / len(scores),
                'avg_installs': sum(installs) / len(installs),
                'total_apps': len(scores)
            }
    
    print("\n📈 Category Summary:")
    for category, stats in category_stats.items():
        print(f"{category}:")
        print(f"   Avg Rating: {stats['avg_score']:.2f}")
        print(f"   Avg Installs: {stats['avg_installs']:,.0f}")

# Compare different categories
apps_by_category = {
    "Social": ["com.hubolabs.hubo", "net.interpals"],
    "Communication": ["com.whatsapp", "com.viber.voip"],
    "Entertainment": ["com.netflix.mediaclient", "com.spotify.music"]
}

compare_categories(apps_by_category)
```

### 5. Complete App Audit

```python
def complete_app_audit(app_id):
    """Comprehensive app audit with all available data."""
    scraper = GPlayScraper()
    
    # Get all data
    data = scraper.analyze(app_id)
    
    print(f"=== Complete Audit: {data['title']} ===\n")
    
    # Basic Info
    print("📱 Basic Information:")
    print(f"   Title: {data['title']}")
    print(f"   Developer: {data['developer']}")
    print(f"   Category: {data['genre']}")
    print(f"   Released: {data['released']}")
    print(f"   Last Updated: {data['lastUpdated']}")
    
    # Performance Metrics
    print(f"\n📊 Performance:")
    print(f"   Rating: {data['score']} ({data['ratings']:,} ratings)")
    print(f"   Installs: {data['installs']} (Real: {data['realInstalls']:,})")
    print(f"   Daily Growth: {data['dailyInstalls']:,}")
    print(f"   Monthly Growth: {data['monthlyInstalls']:,}")
    
    # Monetization
    print(f"\n💰 Monetization:")
    print(f"   Price: {'Free' if data['free'] else f'${data['price']}'}")
    print(f"   In-App Purchases: {'Yes' if data['offersIAP'] else 'No'}")
    print(f"   Contains Ads: {'Yes' if data['containsAds'] else 'No'}")
    
    # ASO Analysis
    print(f"\n🔍 ASO Analysis:")
    print(f"   Keywords: {data['uniqueKeywords']} unique")
    print(f"   Top Keywords: {list(data['topKeywords'].keys())[:5]}")
    print(f"   Readability: {data['readability']['flesch_level']}")
    
    # Technical Details
    print(f"\n⚙️ Technical:")
    print(f"   Version: {data['version']}")
    print(f"   Android: {data['androidVersion']}+")
    print(f"   Content Rating: {data['contentRating']}")
    
    print(f"\n📈 Total Data Points: {len(data)}")

complete_app_audit("com.hubolabs.hubo")
```