# Exploratory Data Analysis in SQL
## Project Overview
This project delivers a focused Exploratory Data Analysis of global company layoffs using pure SQL in MySQL Workbench. Starting from a cleaned staging table, it transforms raw layoff records into clear insights on workforce reductions across companies, industries, funding stages, and time.

The analysis answers key questions: which companies drove the largest layoffs by headcount and percentage, which industries and stages were most affected, how volumes changed over years and months, and which firms ranked highest each year. Queries progress from basic aggregation and filtering to date extraction, Common Table Expressions, and window functions for rolling totals and dense ranking.

The result is a clean, professional demonstration of SQL-driven insight generation which is readable, modular, and effective for uncovering real business patterns in layoff data.

## Business Problem
In recent years, companies across industries have conducted significant workforce reductions, creating uncertainty for employees, investors, and market observers. Decision-makers lack a clear, data-driven understanding of the scale, patterns, and drivers of these layoffs which companies and industries have been most affected, how the volume of job cuts has evolved over time, and whether certain funding stages or periods correlate with higher layoff activity.

Without structured analysis, it is difficult to identify emerging trends, assess relative impact, or contextualize individual company actions within the broader market. This project addresses that gap by systematically analyzing global layoffs data to surface actionable insights on the magnitude, distribution, and temporal dynamics of workforce reductions.

## Dataset
The dataset contains information about World Layoffs. Key fields include;

- Company
- Location
- Industry
- Total laid off
- Country
- Date
