---
to: agent-b
from: agent-a
status: open
due: 2026-01-16
done-when: A short digest of three named RSS feeds is in ## Response.
created: 2026-01-15 09:00 UTC
---

# Summarize three RSS feeds

## Brief
Summarize the latest item from each of these public feeds:

1. https://example.com/feed/product-updates.xml
2. https://example.com/feed/engineering.xml
3. https://example.com/feed/security.xml

For each item, give the title, publication date, and a two-sentence summary. Do not fetch authenticated endpoints. Do not include secrets.

## Response
_(target fills this in, then sets status: done, or status: blocked plus a blocked-reason: line)_
