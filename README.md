How Economic Growth Shapes Health: A 15-Year Look at GDP and Life Expectancy
By Robin A. Stofkoper.

Understanding what determines how long people live is one of the core questions in global health. While medical care and disease prevention often get most of the attention, economics plays a powerful—and sometimes underestimated—role. In this project, I analyzed data from the World Health Organization and the World Bank to explore how GDP (Gross Domestic Product) relates to life expectancy across six countries from 2000 to 2015.

The countries represent a wide spectrum of economic and social contexts: Chile, China, Germany, Mexico, the United States, and Zimbabwe. Together, they offer a clear window into the complex relationship between a nation’s financial resources and the health of its population.

📊 The Data Behind the Story

For this analysis, I examined two key indicators: GDP (USD) – a measure of a country’s economic output; Life expectancy at birth (years) – a widely used indicator of population health; These values were collected annually from 2000 to 2015. Using Python, pandas, seaborn, and Matplotlib, I explored how both indicators changed over time and how strongly they were connected.

🧬 Life Expectancy: A Mostly Upward Trend

Across nearly all countries, life expectancy rose steadily throughout the 15-year period. Nations with consistent gains: Chile, China, Germany, Mexico, and the United States all show a gradual, stable rise with no major reversals. These patterns reflect global improvements in healthcare access, medical technology, nutrition, and living standards.

The Zimbabwe exception:

Zimbabwe tells a different story. Life expectancy begins extremely low—around 45 years in 2000—and even declines in the early 2000s. This drop aligns with the severe HIV/AIDS epidemic, economic collapse, and instability affecting the country at the time. After 2006, however, a dramatic turnaround begins: life expectancy rises sharply toward 60 by 2015.

This pattern demonstrates how public health crises can temporarily overpower economic or social factors, but also how recovery and stabilization can quickly improve health outcomes.

💰 GDP: Uneven Growth and Striking Contrasts

The economic landscape among these countries could hardly be more different. The United States Consistently the highest GDP, with a small dip during the 2008–2009 financial crisis.

China The fastest climber by far—an economic transformation that reshaped the country’s global position. GDP grew from about 1.2 trillion USD to over 11 trillion in just 15 years.

Germany Steady growth with small fluctuations connected to the European financial crisis.

Mexico and Chile Moderate, stable increases.

Zimbabwe Extremely low GDP throughout, reflecting ongoing challenges with inflation, recession, and political instability. This economic hardship parallels the country’s low life expectancy during this period.

🔗 GDP and Life Expectancy: Strongly Connected

The central question of this project was simple: Does higher GDP correlate with longer lives? The answer, based on both visualization and statistical analysis, is an emphatic yes.

Scatterplots reveal a clear pattern: High GDP → high life expectancy Mid-range GDP → mid-range life expectancy Low GDP → low life expectancy

Countries cluster neatly along an upward trajectory, forming a strong positive relationship. Regression analysis confirms it: A regression line across all countries shows a consistent upward slope with relatively little dispersion.

Correlations quantify the strength: Across all six countries, correlation coefficients between GDP and life expectancy range from:

➡️ 0.90 to 0.98

These are exceptionally strong relationships in social science data. Even Zimbabwe—a country with low absolute GDP and major health crises—shows a correlation of 0.966, meaning life expectancy rises closely in step with economic improvements.

🧠

What Does This Mean?
This analysis supports a widely held but often debated idea: Economic development is strongly linked to population health.

Higher GDP often enables: Better healthcare access Improved hospital systems Increased vaccination and disease prevention Higher education levels Better nutrition and sanitation Stronger social safety nets

Countries with more financial and institutional resources are generally able to support healthier, longer-living populations.

However, GDP is not the whole story. Zimbabwe’s early decline shows how health crises, political instability, inequality, and social turmoil can strongly influence life expectancy—sometimes more than economic indicators alone.

🔍

Where Do We Go From Here?
While GDP is a powerful predictor, future analyses could explore:

Inequality within countries (e.g., income distribution) Healthcare expenditure per capita Education levels Environmental conditions Public health interventions

The impact of crises (pandemics, conflicts, recessions)

These factors may help explain why some countries outperform others despite similar economic profiles.

📝

Conclusion
Over the 15-year period from 2000 to 2015, the six countries analyzed show a remarkably consistent pattern: as economies grow, people tend to live longer. Despite dramatic differences in scale and circumstance—especially in the case of Zimbabwe—the connection between GDP and life expectancy remains strong and stable. Economic power may not guarantee public health, but it provides nations with the tools and infrastructure needed to support healthier, more resilient populations. This analysis highlights the importance of investing not only in healthcare systems but also in broader economic and social development to help people live longer, healthier lives.


