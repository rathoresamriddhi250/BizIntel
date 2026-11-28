# BizIntel – Live Business Intelligence

**Real public data. Real sources. Better business decisions.**

BizIntel is a browser-based business intelligence dashboard that gathers publicly available information about a company and presents it in one report. Enter a company name to explore its profile, competitors, public-interest trends, news, and rule-based business insights.

## Live Demo

**[Open BizIntel](https://bizintel-sam-531d.vercel.app)**  
**[Open BizIntel (alternate link)](https://bizintel-sam-531d.vercel.app/?utm_source)**

## Features

- **Company overview:** company summary and basic profile information.
- **Company facts:** structured information such as founding date, country, headquarters, industry, CEO, and website when available.
- **Competitor research:** finds companies in the same industry and compares available employee figures.
- **Charts and trends:** employee comparisons, reported revenue history, and Wikipedia page views.
- **Latest news:** displays recent news results related to the searched company.
- **Business insights:** calculates simple indicators from the available data.
- **Strategy suggestions:** generates rule-based recommendations from the figures found.
- **SWOT analysis:** creates a basic strengths, weaknesses, opportunities, and threats view.
- **Sources:** provides links to the public sources used in the report.
- **Document analyzer:** locally summarizes TXT files and basic CSV numeric columns in the browser.
- **Export and print:** download the report data as JSON or print/save the report as a PDF.

## Tech Stack

- HTML5
- CSS3
- JavaScript
- [Three.js](https://threejs.org/) for the animated background
- Wikipedia API
- Wikidata Query Service
- Wikimedia Pageviews API
- GDELT and Hacker News for news results/fallback

## Project Structure

```
BizIntel/
├── index.html
└── README.md
```

The application is currently implemented as a single-page HTML file. No build step or package installation is required.

## Run Locally

1. Clone the repository:

   ```bash
   git clone https://github.com/rathoresamriddhi250/BizIntel.git
   ```

2. Open the project folder:

   ```bash
   cd BizIntel
   ```

3. Open `index.html` in a modern browser, or use the VS Code Live Server extension.

An internet connection is required because the dashboard retrieves information from public online data services and loads Three.js from a CDN.

## How to Use

1. Open the [live demo](https://bizintel-sam-531d.vercel.app) or run the project locally.
2. Enter a company name, such as **Infosys**, **Zomato**, or **Tata Motors**.
3. Select **Analyze**.
4. Follow the progress of the company information, competitor, and news/trends steps.
5. Review the overview, facts, competitor comparisons, trends, news, insights, strategy suggestions, SWOT, and source links.
6. Use **Download JSON** to export the report data, or **Print / Save PDF** to save a printable report.
7. To inspect a local text or CSV file, use the Document Analyzer section.

## Data Sources

BizIntel uses public information services, including:

- [Wikipedia](https://www.wikipedia.org/) – company page summaries and search.
- [Wikidata](https://www.wikidata.org/) – structured company facts, employee counts, revenue records, and industry/peer information.
- [Wikimedia Pageviews](https://pageviews.wmcloud.org/) – Wikipedia page-view trends.
- [GDELT](https://www.gdeltproject.org/) – news discovery, with Hacker News used as a fallback in the application.

## Important Notes

- Results depend on the availability and quality of public data. Some companies may have incomplete or no structured information.
- Revenue and employee figures may be missing, dated, or reported differently across sources.
- Competitor matches are based on available industry and country information; they should be checked for relevance.
- Wikipedia page views measure public attention, not sales or customer demand.
- Strategy suggestions, momentum scores, and SWOT points are simple rule-based outputs. They are informational and are not predictions or professional business advice.
- The TXT/CSV document analyzer runs locally in the browser. Its CSV parser is intentionally basic and does not support quoted commas.

## Project Objective

The objective of BizIntel is to make early-stage business research easier by bringing company information, competitor comparisons, public-interest trends, news, and basic strategic insights together in one accessible dashboard.
