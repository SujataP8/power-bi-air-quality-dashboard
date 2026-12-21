🌍 How clean is the air in the world's biggest cities? I built a Power BI dashboard to find out.

I analysed 4+ years of daily air-quality and weather data (48K rows) for 31 megacities, from Delhi and Beijing to London and São Paulo.

📊 What the report covers
• A global overview: where the air is worst and how often it's unhealthy
• A city deep dive: daily trend, a smog-season heatmap and an AQI gauge
• Pollutants vs WHO guidelines: which cities exceed safe PM2.5 limits, and by how much
• Weather impact: does rain wash the air clean? Does wind blow the smog away?

🔍 What surprised me
• Clean air is rare: only 18% of city-days were "Good", and 64% broke the WHO PM2.5 guideline
• The most polluted city isn't Delhi or Beijing. It's Riyadh, where desert dust pushes the average AQI to 265
• Wind beats rain: AQI is 38% lower on windy days, but only 15% lower on rainy days
• Delhi's worst month is May (pre-monsoon dust), not winter. The monsoon gives it the cleanest air of the year in September
• London, Madrid and Berlin have the cleanest air in the dataset

🛠 Under the hood
• Star-schema model in Power Query, with a parameterised source
• ~60 DAX measures: time intelligence (YoY, 30-day rolling), RANKX/TOPN rankings, WHO benchmarks
• KPI cards with sparklines, a gauge and progress bars, all generated as SVG images directly in DAX (no custom visuals)
• A custom-designed canvas, a dark JSON theme and icon navigation
• Saved as a PBIP project, so the whole model and report are readable in Git

Data: Open-Meteo (Copernicus CAMS / ERA5), public domain via Kaggle.

🔗 Live report: [Publish-to-web link]
💻 GitHub: [repo link]

I'd love feedback from the data community. What would you add next?

#PowerBI #DataAnalytics #DAX #DataVisualization #AirQuality #DataStorytelling #BusinessIntelligence #Portfolio
