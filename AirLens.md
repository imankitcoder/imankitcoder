[← Ankit Arya](README.md)

# AirLens AI
### Comparing air quality when stations report at different times

An air quality dashboard can give a misleading comparison even when both numbers are correct. In my Bengaluru dataset, Peenya stopped reporting on 14 December, while Bapuji Nagar continued through 23 December. Comparing their latest readings would mix two different days.

I built a Streamlit copilot that answers station comparisons from SQLite and looks up environmental definitions in a separate knowledge base. This case study uses historical OpenAQ measurements. The source repository is private.

## One question, two stations

> How did PM2.5 at Peenya compare with Bapuji Nagar at their latest common hour?

**14 December 2026, 3:00 pm IST** · 09:30 UTC

| Station | PM2.5 | All readings in the dataset |
| --- | ---: | ---: |
| Peenya | 107.0 µg/m³ | 29 |
| Bapuji Nagar | 26.5 µg/m³ | 327 |

The difference was **80.5 µg/m³** at that hour. This single observation cannot establish which neighbourhood usually has higher pollution.

The comparison tool matches the two stations on UTC timestamp, sorts shared observations from newest to oldest and returns the first pair. The interface shows the tool output alongside the answer so the user can verify the arithmetic.

## How the copilot handles a question

| Question | Evidence used |
| --- | --- |
| How do two stations compare? | A SQL query returns measurements from the same hour. |
| What is the average at one station? | A station summary uses the available observations for that station. |
| How does PM2.5 differ from PM10? | FAISS retrieves relevant passages. Gemini explains them with links to the [EPA reference](https://www.epa.gov/pm-pollution/particulate-matter-pm-basics). |

## Data and validation

I collected **428 readings** from the [OpenAQ API](https://openaq.org/), including 72 from Jigani. I cleaned them with pandas, stored timestamps in UTC and displayed station locations with Folium.

I fitted Isolation Forest separately for Bapuji Nagar and Jigani, using the earlier 70% of readings for training and the later 30% for evaluation. Peenya fell below my 60-reading minimum. Its records are marked **Not evaluated**. A flagged value warrants investigation and does not establish a sensor fault.

Eight checks passed for dataset availability, missing fields, duplicates, PM2.5 values, units, SQL row count, anomaly output and the FAISS index. These checks cover pipeline integrity. Answer accuracy and anomaly detection quality still need separate evaluation.

## Limits and next experiment

The stations have uneven coverage and the knowledge base contains six passages. My next test would use a fixed set of questions with known answers, including station pairs with no shared timestamps, to check tool selection, numerical accuracy and citation support.
