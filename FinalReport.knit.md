---
title: "Antarctic Climate Variables And Their Relationship With Sea Ice Levels, Using Historical Data from Palmer Station, LTER"
author: "Wesley Cross, Selina Syed, Jack Donnelley"
date: "2026-12-06"
output: pdf_document
header-includes:
  - \usepackage{indentfirst}
  - \setlength{\parindent}{15pt}
  - \usepackage{float}
  - \usepackage{placeins}
---



## ABSTRACT

The purpose of this analysis is to examine how air temperatures, sea surface temperatures, and location all separately relate to changing sea ice levels on the Western Antarctic Peninsula. This analysis will determine if there is any relationship, correlational or otherwise, between the three variables mentioned and Antarctic sea ice levels. This study seeks to also quantify how much each of the variables has changed over the decades. This study found that air temperatures have increased by \~1°C on average since the 1970s, while ocean temperatures have increased by \~0.1°C on average since the 1990s. At the same time, a loss of sea ice concentration in some areas was observed by as much as \~70%, and \~80,000 km² of sea ice has been lost on average since the late 1970s. A significant negative correlation was established between both temperature variables and sea ice levels. Furthermore, it was found that different locations on the Peninsula are both decreasing in sea ice levels, and they appear to be decreasing at roughly the same rate, but areas that are more South have lower risk of hitting low sea ice levels. However, diagnostic tests on the models indicate limitations for these findings.

## INTRODUCTION

The topic of climate change is not new, and has been reported on for many years via popular media outlets. It has become an increasingly concerning topic, especially for regions such as the Arctic Circle, where reports of drastic sea ice loss and shrinking habitats are affecting both the survival of polar/marine animals, and compounding the global greenhouse effect. However, the focus of this study will be on the planet's opposite pole, Antarctica, and analyzing observational data about changes in selected climate variables and sea ice levels. Sea ice is formed in the polar regions of the world, and it is frozen seawater that creates a floating layer on top of the ocean. It plays a critical role in managing and regulating the temperature of the ocean, has a cooling effect on the atmosphere overall, and it provides a habitat for local animals. However, changing temperatures due to greenhouse gas emissions are expected to correlate with changes in sea ice cover in the Antarctic in a similar way that sea ice cover is changing in the Arctic, and so it is important to understand and evaluate these changes in the climate and sea ice cover. This study expects that as in the Northern Arctic, the Southern Antarctic should experience some negative correctional relationship between increasing sea/air temperatures and decreasing sea ice coverage. The level of effects at different locations on the Peninsula are uncertain.

The central question motivating this analysis is: How are air temperatures, ocean temperatures, and spatial location independently related to sea ice changes on the Western Antarctic Peninsula near Palmer Station, Antarctica? This study aims to visualize the relationship between sea ice and changing air/ocean temperatures over several decades. This project uses data sets of both the past weather patterns and sea ice to determine any correlations and patterns, first plotting how temperatures have changed over the decades, and relating this data to sea ice values over time. In this research, we also compare sea ice concentration across two subregions of the Antarctic Peninsula to see how these relationships differ, and if the effects are widespread or not.

Our research is beneficial to climate scientists and ecologists who study climate change and Antarctic ecosystems, who are interested in determining overall relationships of changing temperatures, and predicting future changes on the Peninsula, that can impact the local biological community. This study will explore the hypothesis that there is a correlation, believed to be negative, between temperatures and sea ice, as increasing temperatures are likely correlated with the reduction of sea ice concentration and coverage in Antarctica. To further our understanding and analysis, this study will use different types of data visualizations and tests to help gather strong statistical support for this hypothesis, analyze the observed trends, and determine statistical strength of the trends, including seasonality in the created models.

## EXECUTIVE SUMMARY

- This study has found that air temperatures in Antarctica have increased by \~1°C since the 1970s, while ocean temperatures have also increased by \~0.1°C since the 1990s.

- This study finds that sea ice concentration in some areas has decreased by as much as \~70%, while sea ice area for the entire Western Antarctic Peninsula region has dropped by \~80,000 km² since the 1970s.

- This study confirms that there is a statistically significant, negative correlation between sea ice level and both ocean and air temperatures over the measured time. Ocean temperature changes appear to have a greater significance with sea ice levels, as smaller ocean temperature changes match the same ice changes. However, diagnostic tests on these models offer only moderate statistical support.

- This study also found that a location closer to the South Pole has a greater concentration of sea ice overall (19.5%) but both southern and northern islands on the Peninsula appear to be decreasing in sea ice concentration at roughly the same rate of change, indicating widespread effects.

- Seasonality was found to be a significant and strong predictor of sea ice levels when paired with both air and ocean temperatures, with Winter/Spring conditions being highly variable in sea ice levels.

## DATA DESCRIPTION

Investigating this question first requires a baseline understanding of how much air and ocean temperatures have changed on average in the Antarctic, as a result of changing greenhouse gas concentrations in the atmosphere. It also requires an understanding of historical and current sea ice concentrations, sea ice area, and surveying several Antarctic sites to determine whether the effects of climate change are widespread or localized on the Peninsula. The data chosen to consider these factors is taken from an NSF LTER (Long Term Ecological Research) site located on Anvers Island, directly off the western coast of the mainland Antarctic Peninsula, known as Palmer Station Antarctica LTER. Scientists at this site have been collecting weather data and sea ice changes for more than 40 years throughout the Western Antarctic Peninsular region, and per NSF requirements, all data collected must be routinely updated and published online freely through the Environmental Data Initiative (EDI) portal. Only an account with EDI is required to examine Palmer Station's data set information, collection information, and download the ".csv" files of various data tables. The citations and links to the data sets used for this preliminary report are included below, as all come from Palmer Station's EDI portal site:

1.  Palmer Station Antarctica LTER and S. Stammerjohn. 2024. Average monthly sea ice coverage for various PAL LTER sub-regions West of the Antarctic Peninsula derived from passive microwave satellite data, 1978 - June 2024. ver 9. Environmental Data Initiative. <https://doi.org/10.6073/pasta/ffbd9858508624cb8bf2b7bd0eca3e0c> (Accessed 2026-10-02).
2.  Palmer Station Antarctica LTER. 2024. Monthly weather averages for Palmer Station, Antarctica (1974-2024) ver 10. Environmental Data Initiative. <https://doi.org/10.6073/pasta/499f9fe0ac882f41c7b92e465a31291c> (Accessed 2026-10-02).

For the purposes of this preliminary analysis, this study will first consider the variables (from Monthly_Weather_Clean.csv) of monthly date tied with that month's mean temperature (°C) and mean sea surface temperature (°C) for every month from 1979 to 2023, or in the case of ocean temps, late 1991 to early 2024. Name of seasons also pairs to monthly date in the future sections. In terms of the other two data sets (SeaIceArea_Clean.csv & SeaIceConc_Clean.csv) the variables this study considers is the year/monthly sea ice area (km²) and mean sea ice concentration (%) for the entire WAP region (sea ice area values only), Anvers, and Avian Islands (both islands used for sea ice concentration values) off the coast of the Peninsula. The WAP region below includes roughly 540 area values for 540 months between January 1979 to December 2023, with the Anvers and Avian Islands including 564 observations per region to include 1978 and 2024. It is important to note that the entire designated WAP region is \~400,000 km² in size, and so all values calculated are relative to that value. It is also important to note that sea ice concentrations are measured in an area that is 200 X 200 km that surrounds the islands, to give context to the numbers described below. The maps below include the regions examined in this preliminary analysis, and what the study considers the entire WAP region, where sea ice area of this region was measured. Other important areas are also designated in the following maps.

![](images/clipboard-1997460727.png)

Figure 1: Map of Antarctica, with red box designating the Peninsula region shown in Figure 2.

![](images/clipboard-21675538.jpeg){width="630"}

Figure 2: Map of Antarctic Peninsula, with Western Antarctic Peninsula (WAP) region highlighted in yellow. When referring to the WAP region in the text, it is referring to the whole area in yellow.

The data set was prepared before being put into the repository by first replacing all of the -999 spaces with NA spaces, and changing the column names to shorter names with underscores instead of spaces, all being done in the .csv Excel files in order to be more friendly to R when loaded in. The names of the .csv files were also changed to show they were cleaned for R sub setting. Data was further cleaned for analysis by combining the year and month columns of SeaIceArea_Clean.csv and SeaIceConc_Clean.csv each into a single "Date" column like the weather data has (m/d/y), which allowed for a proper date column to be formatted and further allowed a subset by date to occur. Once the chosen dates were properly formatted and isolated, the desired regions and variables of those regions were isolated further. This was done in order to determine the visual relationships between a region's chosen variables, Palmer Station's weather data, or against time itself; each relationship is explained under each graph, and each author took subsets of different regions and variables from the data sets, further explained in the repository. Anvers Island was used frequently in the visualizations since it is the closest region to the actual Palmer Station weather instruments, and so was expected to give the most accurate temps-to-sea ice comparisons. The basic summaries of all variables and regions considered in this analysis are recorded below, along with the total number of observations per variable included in the cleaned data sets. NA values are omited from the totals below and were not used in the analysis plots/tests.

**Mean Air Temperature Data Summary (in °C) and \# of Obs. at Palmer Station, Antarctica:**


```
##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max.     NAs 
##  -16.00   -4.23   -1.40   -1.89    0.92    5.20      19
```

```
## [1] 585
```

**Mean Sea Surface Temperature Summary (in °C) and \# of Obs. at Palmer Station, Antarctica:**


```
##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max.     NAs 
##  -2.160  -1.495  -0.810  -0.517   0.420   1.970     225
```

```
## [1] 379
```

**Sea Ice Area Data Summary and \# of Obs. For Total WAP Region, in km²:**


```
##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max.     NAs 
##     665   61907  151690  194689  307494  688100      18
```

```
## [1] 546
```

**Sea Ice Concentration Summary and \# of Obs. for both Anv and Avi Islands, in %:**


```
##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max.     NAs 
##     0.0     2.0    19.0    34.9    71.0    98.0      36
```

```
## [1] 1092
```

## PRELIMINARY VISUALIZATIONS

### Figures 3, 4, and 5: Exploring Sea Ice and Air Temperatures

![](images/clipboard-1065860273.png)

Figure 3 above includes the monthly air temperatures at Palmer Station from 1979 to 2023, along with a linear regression trend line (black) between the two variables. The linear slope of the trend line is +0.00006461468, indicating temperatures are slowly increasing on average over the time surveyed. The "fitted.values" section of the linear model also gave the actual points of the trend line, with the difference between the first and last value of the line being +1.06°C, meaning that on average over the time surveyed, temperatures have increased by 1.06°C according to the linear trend line.

![](images/clipboard-2197351298.png)

Figure 4 above includes the monthly sea ice area for the entire WAP region from 1979 to 2023, along with a linear regression trend line (black) between the two variables. Summaries on the trend line indicate that the slope of the trend line is -4.812, indicating a negative relationship between time and the amount of sea ice in the WAP region. Furthermore, by subtracting the last and first value of the trend line as in Figure 3, we can see the average amount of sea ice area has decreased by -78,942.70 km² over the years surveyed. This area of sea ice loss is roughly equivalent to the size of Panama, paired with only a \~1°C increase in temperatures over the same time frame.

![](images/clipboard-3248070574.png){width="658"}

The above visualization in Figure 5 depicts the conjoined variables (monthly sea ice area in the WAP vs. monthly mean temperatures), with each data point being color-coded to match the season the month corresponds to (for all months from 1979-2023). When looking at the relationship in Figure 5, it appears that mean air temperature and sea ice area have a somewhat linear, negative relationship between them, with the lowest sea ice areas being recorded in the Summer/Fall months and the highest sea ice areas recorded in the Winter/Spring months. However, this graph also notes that the Summer/Fall months have a smaller range of mean temperatures (with sea ice area hovering around 200,000 km² or less in these months), compared to the Winter/Spring months, which appear to have a much greater variation in temperature and corresponding sea ice areas. A plot of only the Winter temps/sea ice values changing over the surveyed years is included in the Appendix (Figure 15), with the sea ice maximum in Winter appearing to vary greatly over time, however lower sea ice values appear to correlate with higher monthly mean air temperatures. This correlation will be explored in Further Analysis and Modeling.

### Figure 6: Examining Two Locations Around 250 Miles Apart

![](images/clipboard-2573376437.png)

Figure 6 above compares yearly average sea ice concentration in two Antarctic subregions, Anvers Island and Avian Island, from 1979 to 2023. The purpose of this analysis is to look at two areas of the WAP region (200 X 200 km areas around each island), and determine if the sea ice loss trends appear to be localized or widespread on the Peninsula. These islands are roughly 398.42 km apart in a straight line. The blue line in the graph indicates Avian Island's area, while the red line indicates Anver's Island. It is expected that the blue line would be above the red line in the graph since Avian Island is more South than Anvers Island, however there is a clear decrease in sea ice concentration over time and both islands appear to follow the same trends annually. Because both of these lines are almost in sync in terms of rising and falling, this suggests that the trends are more widespread, but the effect is lessened on areas closer to the true geographical South Pole (Avian Island), likely due to colder conditions.

### Figures 7, 8, and 9: Exploring Ocean Temperatures and Sea Ice Concentrations

![](images/clipboard-1368534145.png)

Figure 7 above analyzes the monthly sea surface temperatures at Palmer Station vs. Time, again including a linear regression trend line to highlight the relationship between the variables. Using the same "fitted.values" approach for the linear regression, the difference between the first and last value in the fitted line is +0.10°C, indicating that sea surface temperatures have not increased as quickly over the time measured compared to air temperatures at Palmer Station. Sea surface temperatures have increased over the analyzed time, however the range of ocean temperatures is small, only from -2°C to 2°C on this graph. Likely due to the higher specific heat of water, making it resistant to temperature changes.

![](images/clipboard-3658233391.png)

Figure 8 above analyzes the relationship between sea surface temperatures and the total sea ice area measured for the WAP region for all months designated in the subtitle. This graph highlights a negative correlation between sea surface temperature and changes in sea ice, as months that had colder ocean temps also had the highest measured sea ice area for the WAP region. However it's also important to note that unlike air temperatures, sea temperatures have a more L shaped curve, where at about -1°C and higher, the amount of sea ice does not change as much as the decrease we see on the left side of the -1°C mark. Sea ice area appears to level out and fluctuate more predictably despite the ocean temperature increasing by a few degrees. Figure 9 analyzes the relationship between sea surface temperatures and sea ice concentration for Anvers Island (200 X 200 km area) for all months designated in the subtitle. Sea ice concentration also has a negative relationship with sea surface temperatures. It also appears that extremely low sea ice concentrations are recorded as ocean temperatures increase, with a stark downward slope at the start of the graph from -2°C to -1°C, suggesting that sea ice is more sensitive to this 1 degree change in ocean temperature than degree changes in air temperature.

## FURTHER ANALYSIS AND MODELING

### Relationship Between Sea Ice and Air Temperatures

To understand the strength of the seemingly-linear relationship shown in Figure 5, this study chose to run a multiple linear regression model with sea ice area as the response variable, and after testing several different climate variables as standalone predictors or with other predictors (wind speed, precipitation, pressure), some of these climate variables were found to be significant but only increased the Adjusted R² Value by 1-3% overall. By cutting off \~10 years of the data to accommodate these extra climate variables (as these numbers did not become collected until 1989), the low gain did not seem to justify losing more time data. The final linear model, outlined below in Figure 10, maintained the previously used 1979-2023 sea ice area data, with monthly mean air temperature, seasonality, and the year number as the only three predictor variables. These together explained 83% of the variation in sea ice area for the time surveyed (Adjusted R² Value). Seasonality alone predicts almost 59% of the variance, while temperature alone predicts 66% of the variance, and together with year account for 83% of the variation in sea ice changes, with all predictors having extremely low p-values and appear to be strong predictors of sea ice changes. It is also important to note that when looking at the Estimate column for year number as a predictor, this model is showing that -948.4 km² of sea ice area is being lost on average over the time surveyed with this model, with mean temperature also having a negative relationship with the sea ice changes. Furthermore, a Spearman correlation is included at the end of Figure 10 between sea ice area and mean temperature, which establishes that the p-value is less than 2.2e-16, so there is strong significance between the predictor and response variable. The rho, or the Spearman correlation coefficient, shows a -0.76, meaning that these variables share a strongly negative correlation as the value is negative and very close to negative 1. No causation is proven by these tests, only strong support for a negative correlation between the values, and so temperature variability is an important factor when considering changes in sea ice area.

**Figure 10: Linear Model of Sea Ice Area and Spearman Correlation for Sea Ice/Air Temps:**


```
## 
## Call:
## lm(formula = JoinedWAPC$Sea_ice_area ~ JoinedWAPC$season + JoinedWAPC$Mean_Temperature_C + 
##     JoinedWAPC$year_num)
## 
## Residuals:
##     Min      1Q  Median      3Q     Max 
## -176051  -40783    -543   35035  211692 
## 
## Coefficients:
##                               Estimate Std. Error t value  Pr(>|t|)    
## (Intercept)                    1934476     428384    4.52 0.0000078 ***
## JoinedWAPC$seasonSpring         168161       8092   20.78   < 2e-16 ***
## JoinedWAPC$seasonSummer         123032       8673   14.19   < 2e-16 ***
## JoinedWAPC$seasonWinter          97844       9803    9.98   < 2e-16 ***
## JoinedWAPC$Mean_Temperature_C   -35591       1377  -25.84   < 2e-16 ***
## JoinedWAPC$year_num               -948        214   -4.43 0.0000113 ***
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
## 
## Residual standard error: 62500 on 518 degrees of freedom
##   (16 observations deleted due to missingness)
## Multiple R-squared:  0.832,	Adjusted R-squared:  0.831 
## F-statistic:  514 on 5 and 518 DF,  p-value: <2e-16
```

```
## 
## 	Spearman's rank correlation rho
## 
## data:  JoinedWAPC$Sea_ice_area and JoinedWAPC$Mean_Temperature_C
## S = 42311011, p-value <2e-16
## alternative hypothesis: true rho is not equal to 0
## sample estimates:
##      rho 
## -0.76446
```

However, it is important to run diagnostic tests on the model above and indicate its limitations. When looking at the residual plots for the linear model in Figure 16 in the Appendix, in the Residuals vs. Fitted and Scale-Location graphs, the residual data points are not completely randomly distributed on either side of the red fitted lines (with the lines not being perfectly straight), which suggests that the relationship between the model variables isn't completely linear and has some unequal variance. The Residuals vs. Leverage plot demonstrates that most of the residuals do not have high leverage, however there are several outliers (such as 33 and 105) that do contain high leverage on the model and that can impact the model interpretations. Overall, the model described above captures some of the relationship in the data, but some residuals have higher leverage, unequal variance and unequal distribution of residuals around a non-straight linear fit. According to the Adjusted GVIF values being 1.18 and 1.64 in Figure 16, this indicates multicollinearity is not a concern for the model, as seasonality and air temperatures do not appear highly correlated with each other. However, autocorrelation is present in residuals in the ACF plot of Figure 16; the model does not account for strong correlation between consecutive months or annual patterns, hence the positive lag spikes at \~1,2,3 lags and consistently every 12 lags (12, 24, 36, etc.). The residuals do not appear to be independent, and so the data from the linear regression model may be somewhat inaccurate to the true p-values and other correlational values given in the summary of the linear model. The ACF and Residuals Plots of the linear model display its limitations, due to autocorrelation between the residuals and violations of regression assumptions, and so the outcomes of Figure 10 should not be viewed as definitive or perfectly representative.

### Analyzing How Sea Ice Levels Alter with Location

This study looked at the concentration of sea ice changing throughout the years in two sub regions of Antarctica, Anvers and Avian Island, which sit close to 250 miles apart on the Peninsula. Through this statistical analysis this section is examining whether there is a statistically significant difference in sea ice concentration between the same island zones from Figure 6 and how does this difference changes over time. The first statistical test is a paired t-test in which it will examine the average difference in annual sea ice concentration, considering data from the years 1979 to 2023.

**Figure 11 - Paired T-test and Percent Differences in Locations:**

Hypothesis: Null - There is no relationship between the average difference in sea ice concentration between Anv and Avi.

Hypothesis: Alternative - There is an average difference in sea ice concentration between Anv and Avi.


```
## 
## 	Paired t-test
## 
## data:  data$Anv and data$Avi
## t = -25.9, df = 42, p-value <2e-16
## alternative hypothesis: true mean difference is not equal to 0
## 95 percent confidence interval:
##  -21.035 -17.989
## sample estimates:
## mean difference 
##         -19.512
```

![](FinalReport_files/figure-latex/unnamed-chunk-6-1.pdf)<!-- --> 

The test in Figure 11 above resulted in a t-value of -25.853 with 42 degrees of freedom and a p-value of less than 2.2e-16. Since the p-value is below our significance level of 0.05, this study rejects the null hypothesis that the average difference between the two subregions is zero. The true mean difference was around -19.51 which tells us that the Avian Islands, on average, had 19.51% higher sea ice concentration than the Anvers Island over the time surveyed. Also the 95% confidence interval ranged from -21.03 to -17.99 percentage points, meaning that the difference in sea ice concentration varied from year to year (getting closer or farther apart), and did not keep a consistent difference in sea ice concentration. The null hypothesis assumed that because the islands are a set distance away from each other, Avian Island should always maintain a higher sea ice level (more South), however the difference between the two regions should stay somewhat consistent, as their geographic locations aren't changing, and so their abiotic conditions should remain consistently different. According to the supplemental plot Figure 11, these differences in the amount of sea ice can vary widely from year-to-year.

**Figure 12: Linear Regression and Spearman Correlation**:


```
## 
## Call:
## lm(formula = Anv ~ Year, data = data)
## 
## Residuals:
##     Min      1Q  Median      3Q     Max 
## -26.937  -7.288   0.934   7.362  19.367 
## 
## Coefficients:
##             Estimate Std. Error t value Pr(>|t|)   
## (Intercept)  828.372    239.073    3.46   0.0013 **
## Year          -0.401      0.119   -3.36   0.0017 **
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
## 
## Residual standard error: 10.1 on 41 degrees of freedom
## Multiple R-squared:  0.216,	Adjusted R-squared:  0.197 
## F-statistic: 11.3 on 1 and 41 DF,  p-value: 0.00169
```

```
## 
## Call:
## lm(formula = Avi ~ Year, data = data)
## 
## Residuals:
##     Min      1Q  Median      3Q     Max 
## -27.959  -8.370   0.808   8.380  17.982 
## 
## Coefficients:
##             Estimate Std. Error t value Pr(>|t|)   
## (Intercept)  928.757    273.607    3.39   0.0015 **
## Year          -0.442      0.137   -3.23   0.0024 **
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
## 
## Residual standard error: 11.6 on 41 degrees of freedom
## Multiple R-squared:  0.203,	Adjusted R-squared:  0.184 
## F-statistic: 10.4 on 1 and 41 DF,  p-value: 0.00243
```

```
##     Year 
## -0.40138
```

```
##     Year 
## -0.44179
```

![](FinalReport_files/figure-latex/unnamed-chunk-7-1.pdf)<!-- --> 

```
## 
## 	Spearman's rank correlation rho
## 
## data:  data$Year and data$Anv
## S = 18534, p-value = 0.008
## alternative hypothesis: true rho is not equal to 0
## sample estimates:
##      rho 
## -0.39944
```

```
## 
## 	Spearman's rank correlation rho
## 
## data:  data$Year and data$Avi
## S = 18222, p-value = 0.013
## alternative hypothesis: true rho is not equal to 0
## sample estimates:
##      rho 
## -0.37588
```

In Figure 12 above, we used linear regression and Spearman correlation tests to see how sea ice concentration is changing over the surveyed time between the two sub regions of Anvers (Red) and Avian Island (Blue). The linear regression showed us negative slopes for both of them with Anvers Island having a slope of around -0.4014, while Avian Island had a slope of approximately -0.4418. So overall, there has been a decrease in sea ice concentration each year in both islands. However, Avian Island had a steeper decline, but the differences between the slopes are small. On the other hand, the Spearman correlation also demonstrated that there is a negative relationship between sea ice concentration and the years. The Anvers Island had a correlation coefficient of -0.3994 with a p-value of 0.007964, while Avian Island had a correlation coefficient of -0.3759 with a p-value of 0.01299. We know that since both of the p-values are below 0.05 there is statistical evidence that there is a negative correlation between time and sea ice concentration. With any linear model, there are limitations to the strength of the outputs. First, our analysis used yearly averages, which have the ability to hide seasonal changes in sea ice concentration. In addition, linear regression assumes a linear relationship, while actual environmental changes may be more complex and so some of the variation may not be fully explained by this model. However, it appears that the sea ice around both islands is negatively correlated with time, however they seem to be decreasing mostly at a parallel rate, where one island is not experiencing faster sea ice loss than the other, Avian simply had more sea ice to begin with since it is closer to the South Pole and therefore has a colder climate. Residual Plots in Figure 18 support the numerical conclusions of the linear model as the residuals are evenly distributed across the linear fit.

### Relationship Between Sea Ice Levels and Sea Surface Temperatures (1991 - 2024, Sea Ice Area for WAP Region and Sea Ice Conc. for Anvers Island)

**Figure 13: Output of Spearman Correlation Tests Between Ocean Temp & Sea Ice Levels**


```
##                                               Graph   n rho_raw     p_raw
## 1                  Fig 7: Sea Surface Temp vs. Time 379   0.038  4.60e-01
## 2          Fig 8: Sea Surface Temp vs. Sea Ice Area 379  -0.836 2.26e-100
## 3 Fig 9: Sea Surface Temp vs. Sea Ice Concentration 379  -0.695  5.72e-56
##   rho_season p_season n_eff     p_adj
## 1      0.157 2.18e-03    74 0.1830000
## 2     -0.332 3.37e-11   138 0.0000688
## 3     -0.331 4.05e-11   145 0.0000482
```

**Figure 14: Output of Seasonality-Adjusted Linear Models For Sea Temps vs. Time/Sea Ice**


```
##                 Relationship   n R2_no_season R2_season AIC_no_season
## 1          Fig 7: SST ~ Time 379        0.001     0.888        1141.3
## 2  Fig 8: Sea Ice Area ~ SST 379        0.585     0.797        9780.9
## 3 Fig 9: Sea Ice Conc. ~ SST 379        0.435     0.724        3385.8
##   AIC_season slope_no_season    slope_season  p_months
## 1      333.4       8.633e-06      0.00001343 1.70e-166
## 2     9531.5      -1.057e+05 -55810.00000000  1.90e-50
## 3     3136.3      -1.693e+01    -10.89000000  1.78e-50
```

The outputs of Figure 13 and 14 are in direct relation to the 3 preliminary visualizations included for ocean temperature changes earlier in the report. Starting with Figure 13, it appears that seasonality is a strong influence of sea surface temperatures, as the rho values are greatly altered by the presence/absence of season. When considering seasonality, sea surface temps have a positive correlation over time, and a slightly negative correlation with sea ice area and sea ice concentration. P-values are low enough for all tests in this Figure that the study can conclude that sea temperatures have a significant relationship with sea ice levels, however the correlation is much smaller than expected when considering seasonality, however still negative. In these tests, accounting for seasonal temperature differences is important to produce accurate results, and so this test removes months where only one or the other variable exist before testing, and then subtract the month's average temperature to remove seasonal variation for comparison. When looking at the output of the seasonality-adjusted linear models in Figure 14, the slope of the correlation is positive when sea temperatures are in relation to time, and negative when in relation to sea ice levels, and appear to be more steep than when using air temperatures, likely due to the ocean only changing a few degrees but following a large loss/leveling out of sea ice levels. Seasonality substantially improves the output of all linear models, as this data demonstrates that the R2 jumps and AIC drops by substantial amounts when seasonality is included, indicating that seasonality is a critical factor with ocean temperatures. In short, ocean temps are able to explain around half of the variation seen in sea ice levels, however including seasonality pushes the R2 values to around 80%. Overall, sea surface temperature shows very little change (by only a few degrees from 1991-2024) and almost no collinearity with time, rising at a rate of about 0.04°C per decade.

However, all models in this analysis have limitations, and because the relationship between ocean temps and sea levels has such a sharp downward curve before leveling out, a linear model is not a perfect representation of the data. VIF tests are included in Figure 17, both with and without month terms. Variables appear highly correlated, and accounting for seasonality seems to increase the correlation between the variables, which can reduce the statistical strength of the linear model. Accounting for seasonality greatly lowers the autocorrelation issues in Figure 17, however the data appears to be strongly correlated with itself when looking at several years beyond a measurement point. This may be due to ocean temperatures changing slowly over the measured time. Overall, autocorrelation and high VIF correlations between the variables indicates the model outputs are likely not fully reflective of the system and that some of the variation remains unaccounted for in the outputs.

## CONCLUSIONS

The overall purpose of this analysis was to determine how air temperature, sea temperature, and location relate to sea ice changes on the Western Antarctic Peninsula. Starting with air temperatures, this analysis found that air temperatures have increased on average 1.06°C from 1979-2023, and are negatively correlated with an average sea ice loss in the region amounting to -78,942 km² over the same time. Both air temperature and seasonality are strongly associated with the WAP sea ice area (with low p-values), accounting for 83% of the variance in sea ice area and temperatures correlate with a value of -0.76, indicating a strong and significant negative correlation between air temperatures and sea ice area changes. Sea ice appears to be decreasing by 948.4 km² over the years surveyed, and VIF confirms the variables are not strongly correlated with each other. In this way, changing temperatures due to anthropogenic greenhouse gas release can correlate to sea ice changes in the region. However, no direct causation was proven by the statistical tests, and autocorrelation, some non-linearity, unequal variance, and high-leverage points (via the diagnostic tests in the Appendix) reduce the reliability of these findings. Interestingly, Winter/Spring sea ice levels and temperatures vary widely in the surveyed years, and so further analysis can consider how Winter ice maximums are changing over the years in Figure 15 and if these sea ice maximums are increasing or decreasing over time along with temperature.

The next focus was to determine if location made any difference in the amount of sea ice/rate of change of sea ice on the Peninsula. Overall, using the 1979–2023 timeline and using a t-test, this gave a 95% CI [-21.035, -17.989] and mean difference between the locations as -19.512, which means that Avian Island averages 19.51 percentage points higher with its sea ice concentration than Anvers Island, with unexplained year-to-year fluctuations despite their unchanging geographic distance between them. Year has a negative correlation with the sea ice concentrations on both islands (only slightly though, not as strong as between air and sea ice levels). Interestingly, the rate of change of ice for Avian island is slightly steeper in magnitude at -0.442 vs. -0.401 for Anvers Island, though the difference is small. These numbers support the conclusion that the sea ice changes are widespread on the Peninsula and ice seems to be declining generally in sync (one area is not appearing ice loss faster than the other), while Avian Island consistently maintains higher levels due to colder conditions farther South on the ocean. However, using yearly averages smooths out seasonal changes, and so the model does not fully account all climatic variables, however the residual plots suggest a linear relationship, and so the strength of the findings is moderate. In this way, Anvers Island is at greater risk of hitting much lower sea ice concentrations than Avian Island, but future work would be focused on creating a predictive model to see future sea ice concentrations and if ice loss in one location increases loss at another location (Ice Albedo Effect).

Lastly, when considering the relationship between sea ice changes and sea surface temperatures, sea temperatures were found to be very resistant to change (only increasing roughly 0.04°C per decade since 1991 to 2024), however negatively correlating to a steep loss of sea ice, followed by a leveling out of sea ice lost as ocean temperatures increase. This suggests that sea ice is highly vulnerable to ocean warming between -2°C and -1°C, after which continual ocean warming does not generally affect sea ice levels (stabilizes). This critical temperature point should be explored in further analysis. Sea surface temperatures were found to correlate positively with time (though not greatly), while sea ice area in the WAP and sea ice concentration in Anvers Island correlate strongly negative with ocean temperatures on their own (-0.83 and -0.69), with seasonality found to be a strong influence in the environment. Linear models accounting for sea temperatures and seasonality rise to \~80% explained variance in sea ice levels, with low p-values and strong negative slopes and correlation between ocean temperatures and sea ice levels, indicating that sea ice may be more sensitive to changes in ocean temperatures than air temperatures, however this relationship and how the air/ocean interact is the subject of further analysis. Sea ice on its own explains roughly 40-60% of the variation in ice. However, as in the other models tests, autocorrelation in the ACF plots, strong correlation between the predictors in the VIF checks, and the linear model not fully representing the trend in the data all limit the imformative power of this analysis.

In the end, the linear models and parameters used in this analysis did not full capture the variance of sea ice changes in the region, and were repeatedly plagued by autocorrelation, predictors correlating with themselves, and/or the model parameters not perfectly fitting the curve of the data points. However, despite the statistical limitations of the models, they do offer supported findings that both air and ocean temperatures have increased over the examined decades at different speeds, sea ice area and concentration has decreased over the same time frames, and both variables are significant and strong predictors of sea ice when paired with seasonality. Furthermore, the effects of sea ice loss appear to have a widespread effect over the Peninsula, however no one is not experiencing faster sea ice loss than another, and more Northern regions are more vulnerable to hitting very low levels of sea ice concentrations. Increasing temperatures were generally found to be widespread and negatively correlated to decreasing sea ice levels, and so the future fate of sea ice levels in the region, as well as its effects on the global climate and surrounding ecosystem, are uncertain.

## SUMMARY OF CONTRIBUTIONS 

**Jack Donnelley:**

- Creation and Discussion Associated with Figures 7, 8, 9, 13, 14, 17

- Sea Temperatures Portion of Further Analysis section, formerly did Future Analysis section.

**Selina Syed:**

- Creation and Discussion Associated with Figures 6, 11, 12, 18

- Introduction section and Location Portion of Further Analysis section.

**Wesley Cross:**

- Creation and Discussion Associated with Figures 3, 4, 5, 10, 15, 16

- Abstract, Executive Summary, Data Description, Conclusions, and Air Temperature Portion of Further Analysis section.

## GITHUB REPOSITORY LINK

<https://github.com/WesleyC11/AntarcticaProject_STATS107>

A special thanks to Dr. Sánchez Gómez and Nathalie Jones for helping to brainstorm potential projects and helping create amazing R code that was used in this analysis project, along with a thanks to the NSF-funded LTER Network and researchers that helped collect and compile Antarctic data for our public use.

"In the end, we will conserve only what we love; we will love only what we understand, and we will understand only what we are taught." (Baba Dioum, 1968)

![](images/clipboard-785339219.png){width="199"}

![](images/clipboard-2804320011.png)

Above: A Crabeater seal in the South Shetland Islands, a chain of Antarctic islands north of the Antarctic Peninsula. Photo Credits: ravas51, Flicker, found in Columbia Climate School new article.

---

## APPENDIX (WITH DIAGNOSTIC TESTS)

![](images/clipboard-1927102824.png){width="623"}

Figure 15: Above is plot of Winter Temperatures/Sea Ice Area changes over surveyed years.

---

![](FinalReport_files/figure-latex/unnamed-chunk-10-1.pdf)<!-- --> 


```
##                                 GVIF Df GVIF^(1/(2*Df))
## JoinedWAPC$season             2.7360  3          1.1826
## JoinedWAPC$Mean_Temperature_C 2.7658  1          1.6631
## JoinedWAPC$year_num           1.0244  1          1.0121
```

![](FinalReport_files/figure-latex/unnamed-chunk-12-1.pdf)<!-- --> 

Figure 16: Above is Residual plots for Figure 10 lm(), VIF values, and ACF of residuals (diagnostics).

---

Figure 17: Below is VIF tests and ACF plots (with/without seasonality) for Figure 14 linear models and variables.


```
##                    SIA    SIC surfaceTemp MseaSurfaceTemp DateNum
## SIA              1.000  0.733      -0.585          -0.332  -0.202
## SIC              0.733  1.000      -0.474          -0.331  -0.228
## surfaceTemp     -0.585 -0.474       1.000           0.385   0.088
## MseaSurfaceTemp -0.332 -0.331       0.385           1.000   0.157
## DateNum         -0.202 -0.228       0.088           0.157   1.000
```

![![](images/clipboard-3895504915.png){width="571"}](images/clipboard-836455688.png){width="584"}

![](images/clipboard-3327809882.png){width="569"}

---

Figure 18: Below, residual plots for models used in Figure 12 between two different surveyed locations.

![](images/clipboard-188416181.png)
