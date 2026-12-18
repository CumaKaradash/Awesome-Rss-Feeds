# Awesome RSS Feeds

## About

This project is a curated, comprehensive RSS/Atom collection not only for popular news sites but also for anyone who wants to follow academic research, engineering blogs and technical documentation.

Beyond being a plain list of links, it includes specialized sources and Python integration code for researchers and software engineers.

## Contents

- [Features](#features)
- [Categories](#categories)
- [Quick Setup (OPML)](#quick-setup-opml)
- [Developer Usage (Python)](#developer-usage-python)
- [Contributing](#contributing)
- [License](#license)

## Features

- 📚 **Academic Focus**: arXiv, Nature, Science and IEEE sources
- 🔧 **Technical Depth**: Engineering blogs from companies such as Netflix, Uber and Google AI
- 📥 **Bulk Import**: Add hundreds of sources to your reader in one click with the .opml file
- 🤖 **Bot-Resistant Script**: Sample code that fetches data without being blocked by Cloudflare or bot protection
- 🌍 **Global Sources**: International news outlets and global authorities in one place

## Categories

See [feeds.md](feeds.md) for the full list. Highlights:

- **Academic & Science**: NASA, CERN, arXiv (CS/Physics)
- **Engineering Blogs**: Technical articles from Big Tech companies
- **News**: Global news agencies
- **Technology**: Hacker News, Stack Overflow
- **Social Media & Entertainment**: YouTube, Reddit, Steam

## Quick Setup (OPML)

Don't bother adding links to your RSS reader (Feedly, Inoreader, Thunderbird, etc.) one by one:

1. Download the `feeds.opml` file from this repository
2. Use your RSS reader's "Import OPML" option
3. All categories are added to your list automatically

## Developer Usage (Python)

Modern websites (especially those behind Cloudflare) may detect simple urllib or feedparser requests as "bots" and block them. The method below fetches data while behaving like a browser.

### Requirements

```bash
pip install feedparser requests
```

### Example Code

```python
import feedparser
import requests
from io import BytesIO

def fetch_rss(url):
    # Add a User-Agent header to mimic a real browser
    headers = {
        'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/91.0.4472.124 Safari/537.36'
    }
    
    try:
        response = requests.get(url, headers=headers, timeout=10)
        response.raise_for_status()  # Catch HTTP errors
        
        feed = feedparser.parse(BytesIO(response.content))
        
        print(f"Source: {feed.feed.get('title', 'Unknown Source')}")
        for entry in feed.entries[:5]:
            print(f"- {entry.title} ({entry.link})")
            
    except Exception as e:
        print(f"An error occurred: {e}")

# Test: Netflix Tech Blog
fetch_rss('https://netflixtechblog.com/feed')
```

See `fetcher.py` in this repository for a more advanced script.

## Contributing

1. Fork the repository
2. Create a new branch (`git checkout -b feature/NewSource`)
3. Commit your changes (`git commit -m 'Add new AI blogs'`)
4. Push your branch (`git push origin feature/NewSource`)
5. Open a Pull Request

## License

This project is licensed under the MIT License.

---

**Note**: Use the issues section to contribute to the project or suggest new RSS sources.
