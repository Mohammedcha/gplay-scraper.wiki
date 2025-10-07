Thank you for your interest in contributing to GPlay Scraper! This guide will help you get started.

## Development Setup

### 1. Fork and Clone
```bash
# Fork the repository on GitHub, then clone your fork
git clone https://github.com/yourusername/gplay-scraper.git
cd gplay-scraper
```

### 2. Install Development Dependencies
```bash
# Install in development mode
pip install -e .

# Install testing dependencies
pip install pytest pytest-cov
```

### 3. Verify Installation
```bash
python -c "from gplay_scraper import GPlayScraper; print('Setup successful!')"
```

## Development Workflow

### 1. Create Feature Branch
```bash
git checkout -b feature/your-feature-name
# or
git checkout -b fix/issue-description
```

### 2. Make Changes
- Follow existing code style and patterns
- Add docstrings to new functions
- Include type hints where appropriate
- Keep changes focused and atomic

### 3. Test Your Changes
```bash
# Run all tests
python -m pytest tests/ -v

# Run specific test
python -m pytest tests/test_scraper.py::test_get_field -v

# Test with coverage
python -m pytest tests/ --cov=gplay_scraper
```

### 4. Manual Testing
```bash
# Test with real app
python -c "
from gplay_scraper import GPlayScraper
scraper = GPlayScraper()
print(scraper.get_field('com.whatsapp', 'title'))
"
```

## Code Style Guidelines

### Python Style
- Follow PEP 8
- Use meaningful variable names
- Keep functions focused and small
- Add docstrings to all public methods

### Example Function
```python
def get_app_rating(self, app_id: str) -> float:
    """Get the average rating for an app.
    
    Args:
        app_id: The app's package name (e.g., 'com.example.app')
        
    Returns:
        The average rating as a float between 1.0 and 5.0
        
    Raises:
        ValueError: If app_id is invalid
        RequestException: If network request fails
    """
    # Implementation here
    pass
```

### Error Handling
```python
try:
    # Risky operation
    result = self._make_request(url)
except requests.RequestException as e:
    logger.error(f"Request failed: {e}")
    raise
```

## Testing Guidelines

### Writing Tests
```python
import pytest
from gplay_scraper import GPlayScraper

def test_get_field_title():
    """Test getting app title."""
    scraper = GPlayScraper()
    title = scraper.get_field("com.whatsapp", "title")
    assert title == "WhatsApp Messenger"
    assert isinstance(title, str)

def test_invalid_app_id():
    """Test handling of invalid app ID."""
    scraper = GPlayScraper()
    with pytest.raises(ValueError):
        scraper.get_field("invalid.app.id", "title")
```

### Test Categories
- **Unit tests**: Test individual functions
- **Integration tests**: Test complete workflows
- **Error handling**: Test edge cases and failures

## Documentation

### Docstring Format
```python
def analyze_app(self, app_id: str, include_reviews: bool = True) -> Dict:
    """Analyze an app and return comprehensive data.
    
    This method extracts all available data about an app from the
    Google Play Store, including ratings, install counts, and metadata.
    
    Args:
        app_id: The app's package name (e.g., 'com.example.app')
        include_reviews: Whether to include user reviews in the result
        
    Returns:
        Dictionary containing all app data with 65+ fields
        
    Raises:
        ValueError: If app_id format is invalid
        RequestException: If unable to fetch app data
        
    Example:
        >>> scraper = GPlayScraper()
        >>> data = scraper.analyze_app('com.whatsapp')
        >>> print(data['title'])
        'WhatsApp Messenger'
    """
```

### Wiki Updates
When adding new features, update relevant wiki pages:
- [API Reference](API-Reference.md) for new methods
- [Data Fields Guide](Data-Fields-Guide.md) for new fields
- [Examples](Examples.md) for usage examples

## Submitting Changes

### 1. Commit Guidelines
```bash
# Good commit messages
git commit -m "Add support for app category extraction"
git commit -m "Fix JSON parsing for paid apps"
git commit -m "Update documentation for new ASO fields"

# Include issue number if applicable
git commit -m "Fix rate limiting issue (#123)"
```

### 2. Push and Create PR
```bash
git push origin feature/your-feature-name
```

Then create a Pull Request on GitHub with:
- Clear description of changes
- Reference to related issues
- Screenshots if UI changes
- Test results

### 3. PR Checklist
- [ ] Tests pass locally
- [ ] New tests added for new functionality
- [ ] Documentation updated
- [ ] Code follows style guidelines
- [ ] No breaking changes (or clearly documented)

## Common Contribution Areas

### 1. New Data Fields
Add extraction for new Play Store fields:
```python
# In element_specs.py
'newField': {
    'selector': 'css-selector-here',
    'attribute': 'text',  # or 'href', 'src', etc.
    'type': 'string'      # or 'int', 'float', 'list'
}
```

### 2. Error Handling Improvements
Enhance robustness for edge cases:
```python
def _safe_extract(self, element, default=None):
    """Safely extract data with fallback."""
    try:
        return element.text.strip()
    except (AttributeError, IndexError):
        return default
```

### 3. Performance Optimizations
- Reduce HTTP requests
- Improve parsing efficiency
- Add better caching

### 4. Documentation
- Add more examples
- Improve API documentation
- Create tutorials

## Release Process

### Version Numbering
- Major: Breaking changes (2.0.0)
- Minor: New features (1.1.0)
- Patch: Bug fixes (1.0.1)

### Release Checklist
1. Update version in `setup.py` and `__init__.py`
2. Update `CHANGELOG.md`
3. Run full test suite
4. Create release tag
5. Update documentation

## Getting Help

- **Questions**: Open a GitHub Discussion
- **Bugs**: Create an Issue with reproduction steps
- **Features**: Open an Issue with use case description
- **Code Review**: Request review on your PR

## Recognition

Contributors are recognized in:
- `CONTRIBUTORS.md` file
- Release notes
- GitHub contributors page

Thank you for helping make GPlay Scraper better! 🚀