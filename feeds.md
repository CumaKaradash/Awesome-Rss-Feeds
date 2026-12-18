# RSS Feed List

This file contains all RSS/Atom feed addresses, grouped by category. The list ranges from general news to academic paper archives, and from advanced engineering blogs to technology sources.

## Academic and Scientific Publications

### Peer-Reviewed Journals and Prestigious Publications

- **Nature (Current Issue)**: `http://feeds.nature.com/nature/rss/current`  
  The world's most prestigious multidisciplinary science journal.

- **Science Magazine**: `https://www.science.org/rss/news_current.xml`  
  Current scientific developments published by the AAAS.

- **MIT Technology Review**: `https://www.technologyreview.com/feed/`  
  Academic and industrial analysis of emerging technologies.

- **Scientific American**: `http://rss.sciam.com/ScientificAmerican-Global`  
  Popular science and in-depth articles.

### Paper Archives (Preprint & Research)

- **arXiv (Computer Science)**: `http://export.arxiv.org/rss/cs`  
  Papers on artificial intelligence, cryptography and software engineering.

- **arXiv (Physics)**: `http://export.arxiv.org/rss/physics`  
  Astrophysics and quantum physics updates.

- **IEEE Spectrum**: `https://spectrum.ieee.org/rss/fulltext`  
  News from the world of engineering and applied sciences.

### Research Institutes

- **NASA Breaking News**: `https://www.nasa.gov/rss/dyn/breaking_news.rss`  
  Space research and mission updates.

- **CERN News**: `https://home.cern/feed/rss.xml`  
  Particle physics and laboratory developments.

## Advanced Engineering Blogs

Technical details on software architecture, SRE, data engineering and scalability.

- **Netflix Tech Blog**: `https://netflixtechblog.com/feed`  
  Microservices, chaos engineering and large-scale systems.

- **Uber Engineering**: `https://eng.uber.com/feed/`  
  Logistics algorithms, AI and data infrastructure.

- **Meta (Facebook) Engineering**: `https://engineering.fb.com/feed/`  
  React, data centers and AI infrastructure.

- **AWS Architecture Blog**: `https://aws.amazon.com/blogs/architecture/feed/`  
  Cloud architecture best practices.

- **Stack Overflow Engineering**: `https://stackoverflow.blog/engineering/feed/`  
  The technical infrastructure of the world's largest developer community.

- **Stripe Engineering**: `https://stripe.com/blog/engineering/rss`  
  Fintech, payment systems and API design.

## News Sites

### Global News Sources

- **Google News**: `https://news.google.com/rss`
- **Yahoo News**: `https://news.yahoo.com/rss/`
- **BBC News**: `http://feeds.bbci.co.uk/news/rss.xml`
- **CNN**: `https://rss.cnn.com/rss/edition.rss`
- **Reuters**: `https://www.reuters.com/tools/rss`
- **The Guardian**: `https://www.theguardian.com/uk/rss`
- **New York Times**: `https://rss.nytimes.com/services/xml/rss/nyt/HomePage.xml`

## Technology and Software (General)

- **Hacker News (Top Links)**: `https://news.ycombinator.com/rss`  
  The pulse of the tech world.

- **Hacker News (Filtered - 100+ Points)**: `https://hnrss.org/newest?points=100`  
  Only highly rated discussions.

- **Stack Overflow**: `https://stackoverflow.com/feeds`

- **GitHub**: `https://github.com/{USERNAME}.atom`

- **Adobe Blog**: `https://blog.adobe.com/en/feed.xml`

## Social Media and Communities

- **Reddit**: `https://www.reddit.com/r/{SUBREDDIT}/rss`
- **Pinterest**: `https://www.pinterest.com/{USERNAME}.rss`
- **Medium**: `https://{PUBLICATION_NAME}.medium.com/feed`

## 🛒 Shopping and E-Commerce

- **Amazon**: `https://www.amazon.com/rss/tag/{CATEGORY}`
- **Etsy**: RSS can be generated per shop.

## Gaming and Digital Platforms

- **Steam News**: `https://store.steampowered.com/feeds/news.xml`
- **Epic Games Store**: `https://www.epicgames.com/store/en-US/feed.xml`

## Music and Entertainment

- **YouTube**: `https://www.youtube.com/feeds/videos.xml?channel_id={CHANNEL_ID}`
- **Spotify Podcast**: Available on every podcast page.

## Tips for Using RSS Feeds

### Academic Use
Sources such as arXiv and Nature are perfect for following "new submissions" during a literature review.

### Bot Protection
Some sites (Medium, Twitter, etc.) may block simple requests. Use a User-Agent header (see `fetcher.py`).

### OPML Import
You can add this whole list to your favorite RSS reader (Feedly, Inoreader, Zotero) at once by downloading `feeds.opml`.

---

**Note**: Replace the values inside curly braces `{}` with your own username, channel ID or category name.
