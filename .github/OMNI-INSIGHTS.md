# Publishing an Omni Insights article

1. For a private draft, write outside this public repository. Keep unapproved posts, buyer details and proprietary specifications out of GitHub.
2. Once the copy is approved, create a branch and copy [the article layout](templates/insight-post.html.txt) into a new file such as `insights/buying-silica-flux-in-zambia.html`. Replace every placeholder. Keep the page title, canonical URL and social URL consistent.
3. Add a card inside the “Latest guides” grid in `insights.html`, removing the empty-state paragraph for the first post:
   ```html
   <a class="insights-card" href="/insights/buying-silica-flux-in-zambia.html">
     <strong>Approved title</strong><span>Short answer or summary.</span>
   </a>
   ```
4. Add the matching absolute URL to `sitemap.xml`. Preview the page on mobile and desktop and check its quote link. Merge only after review, then verify the article and card on the public site.
