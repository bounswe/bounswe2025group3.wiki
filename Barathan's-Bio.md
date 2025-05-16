# About Me

Email: [barathan.aslan@std.bogazici.edu.tr](mailto:barathan.aslan@std.bogazici.edu.tr)

## Overview

I am a student at Boğaziçi University with a strong interest in dropping out of this university, artificial intelligence, and financial markets. My experience includes working with machine learning models, large language models (LLMs), and deep learning. I have participated in various competitions and projects, focusing on real-world applications of AI.

Beyond academics, I explore different areas of computing, engage in research projects, and continuously expand my knowledge in emerging technologies, basically all I can do just to survive.

Environmental Statistics Service API
You've created an environmental statistics service that fetches real-time environmental data from the global-warming.org API. The service provides three main endpoints:
fetchLatestCO2Level(): Retrieves the latest atmospheric CO₂ levels
fetchLatestArcticIceData(): Retrieves the latest Arctic sea ice extent data
fetchLatestTemperatureData(): Retrieves the latest global temperature data
The main functionality exposed to the application is getRandomEnvironmentalStat(), which:
Attempts to fetch data from all three API endpoints
Adds fallback environmental statistics for reliability
Randomly selects and returns a formatted environmental statistic
Each statistic includes:
A title (e.g., "Atmospheric CO₂", "Arctic Sea Ice Extent")
A numerical value (e.g., "417.32")
A unit (e.g., "ppm", "million km²")
An educational statement about the environmental concern
The API properly handles error cases and ensures the application always receives a valid environmental statistic, even if the external API calls fail.
This service is used by the EnvironmentalStat component to display random environmental facts to users, with appropriate icons and styling based on the statistic type.