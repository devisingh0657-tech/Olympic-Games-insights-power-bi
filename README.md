# Olympic Insights Using Data Analytics (1896–2022)

An end-to-end Power BI project that turns six raw Olympic CSV files into a six-page interactive dashboard. It answers who wins medals, in which sports, at which age, and whether hosting a Games helps.

**Author:** Devi Singh
**Tools:** Power BI Desktop · Power Query Editor · DAX · Data Modeling · Python (for validation) · PowerPoint/Slides (for the presentation)

---
## Dashboard preview

![Page 1 - Global Medal Overview](Screenshots/page1.png)

![Page 2 - Country Insights](Screenshots/page2.png)

![Page 3 - Athlete Spotlight](Screenshots/page3.png)

![Page 4 - Sport and Event Analysis](Screenshots/page4.png)

![Page 5 - Host Country Analysis](Screenshots/page5.png)

![Page 6 - Gender and Demographics](Screenshots/page6.png)


## 1. Project overview

The Olympic Games span 126 years of data (1896–2022). Raw files are spread across country, games, event, athlete and medal tables, with inconsistent dates, text values that stand in for blanks, and two-digit birth years. This project cleans and models that data, then builds KPIs and visuals that answer business-style questions.

**Headline numbers from the model**

| Metric | Value |
|---|---|
| Medals awarded | 20,654 (Gold 6,753 · Silver 6,725 · Bronze 7,176) |
| Athletes | 155,867 |
| Events | 7,394 |
| Sports | 112 |
| Countries and teams | 231 (226 countries plus team and neutral entries) |
| Host countries | 25 |

## 2. Business questions

1. Which countries win the most medals, and how does that change over time?
2. Which countries convert athletes into medals most efficiently?
3. Which athletes and age groups dominate the podium?
4. Which sports and events drive the medal count, and when were events added?
5. Does the host country get an advantage?
6. How do gender participation and athlete age change across the Games?

## 3. Dataset

Six CSV files:

| File | What it holds |
|---|---|
| `Olympics_Country.csv` | Country codes (NOC) and names |
| `Olympics_Games.csv` | Each Games edition: year, season, host city and host country |
| `Olympic_Results.csv` | Events per edition: sport, event name, gender, participants |
| `Olympic_Games_Medal_Tally.csv` | Gold, silver, bronze and total medals per country per edition |
| `Olympic_Athlete_Bio_1.csv` | Athlete details: name, sex, height, weight, birth date |
| `Olympic_Athlete_Event_Results1.csv` | One row per athlete per event with position and medal |

Source: [add the dataset link and licence here]

## 4. Tools and methods

### Power Query Editor (data cleaning and transformation)
- Replaced text placeholders such as `na` and empty text with real nulls, and set correct data types.
- Fixed date columns using **Using Locale (English – United States)**, split and merged columns, and built conditional columns.
- Removed a duplicate country code (ROC) with Remove Duplicates.
- Resolved two-digit birth years: used each athlete's first Games year to decide the century, so ages are not negative or inflated. Checked on five known athletes.
- Built reference queries: a **Medal_Events** table (one row per medal won per event, team sports counted once) and a helper **Athlete_FirstYear** table (load disabled).
- Added Games status (Held, Cancelled, Upcoming) to separate editions that never took place.

### Data modeling (Power BI Model view)
- Star-style model with nine Many-to-One, single-direction relationships linking Games, Country, Results, Medal Tally, Athlete Bio, Athlete Event Results, Medal Events and Host Country.
- Handled grain: athlete-event rows count each team member, so team medals come from the Medal Tally or Medal Events tables.

### DAX (measures and calculated columns)
- Core measures: `Total Medals`, `Total Events`, `Total Athletes`, `Total Countries Participated`, `Total Sports`.
- Analytical measures: Medal Efficiency per 100 athletes, Medal Winner %, Host Medal Share %, Female Athlete %, Youngest and Oldest Medal Winner Age.
- Calculated columns: `Age at Games`, `Age Group` (with a sort-order column), `is_host`, `Is new event`.
- Used `CALCULATE`, `KEEPFILTERS`, `ALLEXCEPT`, `RELATED`, `DISTINCTCOUNT`, `AVERAGEX`, `SWITCH(TRUE())` and `DIVIDE`.

```DAX
Medal Efficiency (per 100 Athletes) =
DIVIDE ( [Total Medals], [Total Athletes] ) * 100

Host Medal Share % =
DIVIDE ( [Host Medals], [Total Medals] )

Youngest Medal Winner Age =
CALCULATE (
    MIN ( Olympics_Athlete_event_result[Age at Games] ),
    KEEPFILTERS ( Olympics_Athlete_event_result[medal] <> "No Medal" )
)
```

### Validation
Every KPI was checked against control totals computed from the raw CSV files (for example total medals 20,654 and 155,867 athletes), and sample athletes were checked by hand.

## 5. Dashboard pages

| Page | Focus | Key visuals |
|---|---|---|
| 1. Global Medal Overview | Medals, countries, events, athletes | Top 10 countries, medal trend by year, events by year |
| 2. Country Insights | Country performance | Medal split, medals by sport, medal efficiency |
| 3. Athlete Spotlight | Athletes and ages | Top 10 athletes, age distribution at medal wins, Olympic appearances |
| 4. Sport & Event Analysis | Sports and events | Events added per year, top sports, country dominance |
| 5. Host Country Analysis | Host advantage | Olympics hosted, host vs non-host medals, events by host |
| 6. Gender & Demographics | Gender and age | Male vs female over years, age groups, youngest and oldest winners |

## 6. Key insights

- The top 10 countries hold about **51%** of all medals; the United States alone has 3,009 (14.6%).
- Medal efficiency separates countries: **25.5** medals per 100 athletes for the USA against **3.3** for India (13.25 overall).
- Five sports (Athletics, Swimming, Wrestling, Artistic Gymnastics, Boxing) give about **40%** of medals by sport.
- About **3 in 4** medal entries come from athletes aged 18–29; average age at medal is 26.4.
- Host nations won **11.18%** of all medals.
- Women are **25.88%** of athletes and **27.9%** of medal winners.

## 7. Challenges and solutions

| Challenge | Solution |
|---|---|
| Date columns with text such as "6–13 April" | Split, merged and converted with a locale, then replaced errors with nulls |
| Two-digit birth years | Century inferred from each athlete's first Games |
| Team sports counted once per team member | Separate Medal_Events table and Medal Tally for team medals |
| DAX filter overriding visual context | `KEEPFILTERS` so a table row shows only the medals it should |
| Athletes with the same name merged in charts | Athlete Label column (name plus ID) |

## 8. Limitations

- Data ends at 2022; Paris 2024 and Milan Cortina 2026 are not included.
- Historical entities such as the Soviet Union and Germany are separate country codes.
- Medal Tally (20,654) and event-level medals (20,440) differ slightly; each visual states which it uses.

## 9. Repository structure

```
olympic-insights-power-bi/
├── README.md
├── data/                  raw CSV files
├── dashboard/             Olympic_Insights.pbix
├── screenshots/           page1.png ... page6.png
└── presentation/          project presentation (PDF or PPTX)
```

## 10. How to use

1. Download `Olympic_Insights.pbix` from the `dashboard` folder.
2. Open it in **Power BI Desktop**.
3. If asked, update the data source path to the `data` folder (Transform data ▸ Data source settings).

## 11. Contact

**Devi Singh** · [LinkedIn profile link] · [Email]
