The library extracts over 65 different data points about each app. Some fields may return `None` if data is not available.

## Basic Information
| Field | Type | Description | Example |
|-------|------|-------------|---------|
| `appId` | string | App package name | "com.example.app" |
| `title` | string | App title | "Example App" |
| `summary` | string | Short description | "Simple. Reliable. Useful." |
| `description` | string | Full app description | "Example App is a FREE application..." |
| `appUrl` | string | Play Store URL | "https://play.google.com/store/apps/details?id=..." |

## Ratings & Reviews
| Field | Type | Description | Example |
|-------|------|-------------|---------|
| `score` | float | Average rating (1-5) | 3.9 |
| `ratings` | integer | Total number of ratings | 36582 |
| `reviews` | integer | Total number of reviews | 524 |
| `histogram` | list | Rating distribution [1★,2★,3★,4★,5★] | [1000, 500, 1500, 8000, 25000] |
| `reviewsData` | list | Recent reviews with user data | [{"user": "John", "rating": 4, "text": "Good!"}] |

## Install Statistics
| Field | Type | Description | Example |
|-------|------|-------------|---------|
| `installs` | string | Install range | "10,000,000+" |
| `minInstalls` | integer | Minimum installs | 10000000 |
| `realInstalls` | integer | Estimated real installs | 35472463 |
| `dailyInstalls` | integer | Estimated daily installs | 11806 |
| `monthlyInstalls` | integer | Estimated monthly installs | 359386 |

## Technical Details
| Field | Type | Description | Example |
|-------|------|-------------|---------|
| `version` | string | Current version | "1.2.3" |
| `androidVersion` | integer | Required Android version | 7 |
| `maxAndroidApi` | integer | Maximum API level | 34 |
| `minAndroidApi` | integer | Minimum API level | 24 |

## Pricing & Monetization
| Field | Type | Description | Example |
|-------|------|-------------|---------|
| `price` | float | App price | 0.0 |
| `currency` | string | Price currency | "USD" |
| `free` | boolean | Is free app | true |
| `offersIAP` | boolean | Has in-app purchases | false |
| `inAppProductPrice` | string | IAP price range | "$0.99 - $99.99 per item" |
| `sale` | boolean | Currently on sale | false |
| `originalPrice` | float | Original price if on sale | null |

## Developer Information
| Field | Type | Description | Example |
|-------|------|-------------|---------|
| `developer` | string | Developer name | "Office Tools." |
| `developerId` | string | Developer ID | "1234567890123456789" |
| `developerEmail` | string | Contact email | "support@company.com" |
| `developerWebsite` | string | Developer website | "https://www.example.com" |
| `developerAddress` | string | Developer address | "123 Main St, City, State 12345" |

## ASO Analysis
| Field | Type | Description | Example |
|-------|------|-------------|---------|
| `totalWords` | integer | Total words analyzed | 261 |
| `uniqueKeywords` | integer | Unique keywords found | 155 |
| `topKeywords` | object | Most frequent keywords | {"app": 8, "simple": 6} |
| `topBigrams` | object | Top 2-word phrases | {"simple app": 5} |
| `topTrigrams` | object | Top 3-word phrases | {"easy to use": 3} |
| `readability` | object | Text readability score | {"flesch_score": 45.2} |

## Media Content
| Field | Type | Description | Example |
|-------|------|-------------|---------|
| `icon` | string | App icon URL | "https://play-lh.googleusercontent.com/..." |
| `headerImage` | string | Header image URL | "https://play-lh.googleusercontent.com/..." |
| `screenshots` | list | Screenshot URLs | ["https://play-lh.googleusercontent.com/..."] |
| `video` | string | Promo video URL | "https://play-lh.googleusercontent.com/..." |