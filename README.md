# Sulvo

Sulvo helps publishers investigate a drop in ad revenue, impressions, or fill. Give Claude the public domain of a site you publish. Sulvo checks its ad setup, ads.txt, consent signals, and other public evidence, then returns findings in chat with confidence levels, recommendations, and any limits on what it could verify.

## Run a diagnostic

Enable the plugin and allow Claude to connect to Sulvo when prompted. The public checks work without a Sulvo account. Try one of these requests with your own domain.

- “Ad revenue on my site, example.com, dropped. Run a public diagnostic and show me what to check first.”
- “Check whether robots.txt on example.com blocks Google or Amazon ad crawlers.”
- “Check my site’s HTTPS certificate.”
- “Can an automated ad buyer discover the inventory on my site?”
- “Show me Sulvo’s publisher revenue diagnostic checklist.”

The results appear in your conversation. A public check can identify a configuration issue. To measure its effect on earnings, compare the findings with your publisher reports.

## Outside services and privacy

For a site check, Claude sends your public domain, selected options, and any diagnostic figures you supply to Sulvo’s server, hosted on Railway. Sulvo checks the site’s public pages and configuration files and returns the findings to Claude.

If you request a page-speed check, Sulvo sends the public homepage URL to Google PageSpeed Insights for performance results. The request excludes your email address and any diagnostic figures you supplied.

To receive a PDF, explicitly ask Claude to email a diagnostic report and give the recipient address. SendGrid receives the recipient email address and PDF to deliver the report. Sulvo disables open and click tracking. You can read the results in chat even if sending fails. When the provider accepts a message, inbox delivery is still unconfirmed.

Sulvo processes reports in memory. Its hashed records for duplicate prevention and rate limits expire within 24 hours. SendGrid may retain operational delivery records. Sulvo does not use these diagnostic requests for sales leads or marketing. The checklist and ordinary checks run without an email address.

## Connection and support

The plugin connects to Sulvo’s public diagnostic server at `https://publisher-revenue-audit.sulvo.com/chatgpt/mcp`. Claude reads public results through this connection. Private accounts, publisher reports, and ad-unit management require a separate Sulvo service.

[Developer documentation](https://sulvo.com/developers) · [Contact Sulvo](https://sulvo.com/contact) · [Privacy policy](https://sulvo.com/privacy) · [Terms of service](https://sulvo.com/terms)
