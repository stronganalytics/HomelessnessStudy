# Homelessness Study for Southern California

In my Business Analytics course at CSUSB, we were given general instructions to examine homelessness and explore whether solutions being implemented were having a sufficient impact.  It was up to us to find relevant data sources and to determine the processes that we would use to carry out this study.

--------------------------------------------------------------------------------------------------

Tools: ArcGIS Pro, Microsoft Excel, PivotTables/PivotCharts

Data: HUD, U.S. Census Bureau, FRED, Housing Assistance Council

Objective: Evaluate homelessness conditions and intervention effectiveness in Southern California, with a focus on Imperial County

Key finding: Street outreach appears to be a larger performance gap than permanent-housing retention in Imperial County

--------------------------------------------------------------------------------------------------

How serious is homelessness in Southern California?  I began with a high-level overview of the issue by creating the below choropleth map using ArcGIS Pro with geographic boundaries and point-in-time (PIT) estimates of overall homelessness for each Continuum of Care region in Southern California.  PIT estimates of homelessness are obtained by counting the number of homeless people on one night each year in January.  A Continuum of Care is a region set up by the U.S. Department of Housing and Urban Development (HUD) for administration over homelessness care.  Overall homelessness includes those who are unsheltered and those who have been provided with shelter.  Data is from hudexchange.info.  

<img width="943" height="1222" alt="image" src="https://github.com/user-attachments/assets/00cb9274-1930-4eca-8cd5-31badac3962e" />

Los Angeles County showed the number of homeless people in 2024 to be 71,201, and, on our map, it shows as the region with the greatest number of homeless people.  This higher number of homeless people for Los Angeles County relative to other counties reflects a higher total population.  A more useful metric would be to track the number of homeless people per 10,000 residents.  Also, HUD divides LA county into four Continuum of Care regions: Los Angeles City & County CoC, Pasadena CoC, Long Beach CoC, and Glendale CoC.  I will combine totals for these regions into one set of totals for Los Angeles County.  The table below shows Los Angeles County as one region and quotes homeless counts per 10,000 residents.

<img width="895" height="597" alt="image" src="https://github.com/user-attachments/assets/92ae42e2-3e90-4785-9c07-815378eda536" />

This table shows that Imperial County has a higher homelessness rate per 10,000 residents than that of Los Angeles County.  I decided to focus the study on Imperial County.


## Overview of the Context and the Potential Contributing Factors to Homelessness in Imperial County

### Why is homelessness so prevalent in Imperial County?


### Unemployment:
 
<img width="917" height="512" alt="image" src="https://github.com/user-attachments/assets/51aca55c-876b-4f89-bb6c-d1b6b1e318f2" />

It is important to understand that the unemployment rate for Imperial County has, for decades, been at multiple times the state and national rates.  Sources: https://fred.stlouisfed.org/series/UNRATENSA, https://fred.stlouisfed.org/series/CAURN, https://fred.stlouisfed.org/series/CAIMPE5URN.



### Low Wages:

Also, in Imperial County, incomes are lower and a much higher percentage of people live in poverty as compared to the whole of California and the United States.  Seasonal farm work is a significant part of the local economy.  The off-season layoffs and the low wages of seasonal farm work create a risk of eviction if a person has an unexpected medical emergency.  

Median Household Income from 2020-2024 (in 2024 dollars):
<img width="920" height="72" alt="image" src="https://github.com/user-attachments/assets/19c3eefc-44c3-4428-9604-de23cc112694" />


Per Capita Income from 2020-2024 (in 2024 dollars):
<img width="927" height="76" alt="image" src="https://github.com/user-attachments/assets/5d8f4f99-05e2-4000-b6e8-bedce22fe76b" />


Persons in poverty, percentage (2025 estimates):
<img width="915" height="67" alt="image" src="https://github.com/user-attachments/assets/7f81b4d7-e682-4a24-a09a-1efedd7e8cee" />


Sources: https://www.census.gov/quickfacts/fact/table/US,CA,imperialcountycalifornia/INC110224; https://ruralhome.org/wp-content/uploads/2021/05/rvmarch2016-9.pdf 



### Affordable Housing Shortage:

There is a shortage of affordable housing for farmworkers.  There is a problem of poor-quality housing infested with vermin.  A report by the Housing Assistance Council reports poor housing quality enforcement and a shortage of homeless shelters (including mixed gender shelters that allow families to stay together) as contributors to homelessness.

Source: https://ruralhome.org/wp-content/uploads/2021/05/rvmarch2016-9.pdf


## Overview of Interventions we are Funding and whether these Interventions are having an Impact

### Street Outreach

We are funding street outreach, where volunteers engage homeless people living on the streets and attempt to connect them with local resources.  An “exit” from street outreach means that after we made contact with the homeless individual, the outcome was either successful (person placed in some kind of housing) or unsuccessful (we lost contact with the person, the person passed away, the person went to a hospital or jail, etc.)

<img width="932" height="442" alt="image" src="https://github.com/user-attachments/assets/e067b81a-d6fb-499f-86a4-4030012166b3" />

<img width="897" height="661" alt="image" src="https://github.com/user-attachments/assets/960bd6c4-285d-48d7-a9a4-f911bd8b95d7" />

In Imperial County, **we are getting people off the streets,** but we could work to improve our success rate.  2020 is an anomaly because we only made outreach to five people and housed four of them which gave us an 80% success rate.  Imperial County's success rate was previously comparable to those of Riverside and San Bernardino counties, but that success rate has dropped. We might consider being more direct at getting people to housing more quickly before we lose contact.  We might also hold discussions to evaluate what might have occurred in 2023 and 2024 that caused the success to drop.  We might work to make entry to housing services more seamless and prompt.

Source: https://www.hudexchange.info/resource/5691/system-performance-measures-data-since-fy-2015/


### Affordable Housing Interventions 
<img width="927" height="420" alt="image" src="https://github.com/user-attachments/assets/2ee89b5b-7c67-4070-b531-c3bc3650f4d1" />

<img width="952" height="552" alt="image" src="https://github.com/user-attachments/assets/dae0e0c3-6d8d-4aa1-b774-c72775cadfaf" />

The PivotTable shows two columns, the first being the percent of persons who exit emergency shelters (ES), transitional housing (TH), safe havens (SH), and rapid re-housing (RRH) successfully by moving into a stable permanent housing situation.  The second column is the percent who make it to that point and stay at that point.  In Imperial County, **from 2020 to 2022, less than 50% of people were exiting emergency shelters, transitional housing, safe havens, and rapid re-housing and entering permanent housing.**  However, from 2023 to 2024, this percentage rose to 69% in 2023 and 75% in 2024, which placed Imperial County at a better success rate than nearby San Bernardino and Riverside counties.  Based on our data from 2021 to 2024, **once persons enter permanent housing, they overwhelmingly stay in permanent housing or exit to permanent destinations**, both of which are successful outcomes (2020 shows 0% because 0 persons were recorded that year as exiting or remaining in permanent housing).

Source: https://www.hudexchange.info/resource/5691/system-performance-measures-data-since-fy-2015/


## What is the next action to take? ##

There is a pipeline for helping people to progress to better living situations.  It may begin with unsheltered homeless persons and approaching them with **street outreach**.  For those within sheltered homelessness, it will begin with helping them to **transition to permanent housing**.  In Imperial County, we are indeed getting that done and it is working, **though there is room to improve the street outreach and to improve the transition experience to permanent housing**.  We should invest in ways to streamline the transition steps along this pipeline to remove as many bumps and seams as possible.
