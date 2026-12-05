# PepsiCo Social Media Analytics (Excel)

End-to-end analysis of PepsiCo's social media performance across Instagram, Twitter, Facebook and YouTube, built entirely in Excel. Using 300 posts, four campaigns and 50 weeks of follower and ad spend data, it answers one business question: which platforms, content types, hashtags and campaigns deliver results, and where should the budget go?

## Data Preparation
I cleaned the data with Power Query and formulas. I checked for duplicates (none found), converted dates stored as text into real dates, labeled posts without a campaign as "No Campaign", and split the hashtag column into one row per hashtag. Post-level and hashtag-level data are kept in separate sheets to avoid double-counting.

## Analysis
- **Engagement:** calculated engagement rate as (likes + shares + comments) / impressions, ranked the top 10 posts and compared platforms.
- **Platforms:** compared engagement, follower growth and ad spend, including engagement per $1,000 spent.
- **Content and hashtags:** compared content types by platform and ranked hashtags by performance.
- **Campaigns:** measured ROI as engagement per $1,000 of budget and compared engagement during each campaign with an equal-length period before it.
- **Follower retention:** built weekly trend charts, a four-week moving average and a correlation analysis.

## Key Insights
- Instagram has the highest engagement rate (19.33%), while Facebook has the lowest (12.20%).
- Facebook received the highest ad spend (about $1.38M) but delivered weak engagement, while Twitter was the most cost-efficient (241 engagements per $1,000).
- The best content format differs by platform: Reels on Instagram, Stories on Twitter and Facebook, and Carousels on YouTube.
- DailyWellness had the best campaign ROI, but no campaign showed a clear engagement lift over the preceding period.
- Ad spend and follower growth were almost uncorrelated (about 0.09).

## Recommendation
Shift budget toward Instagram and Twitter, and reduce rather than remove Facebook and YouTube. Use Reels and Stories as the main content formats, and test a smaller budget shift first before scaling it.

## Limitations
The data measures engagement, not sales or conversions, so true ROI could not be calculated. Some comparisons rely on small samples.

## Tools
Excel, Power Query, pivot tables, formulas (SUMIFS, AVERAGEIFS, INDEX/MATCH, CORREL) and charts.

## Author
Nisha Dongre | [LinkedIn](https://linkedin.com/in/nisha-dongre-8b0a32255)
