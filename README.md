# Know_Your_Precinct
An interactive D3 tool for exploring civilian complaints against NYPD officers: look up any of 76 NYC precincts and compare the police side and the victim side with the rest of the city (CCRB data, 2018-2024).

# Know Your Precinct

An interactive tool for exploring civilian complaints against NYPD officers, precinct by precinct.

**Live site:** https://YOUR-USERNAME.github.io/know-your-precinct/

## What it does
Where in New York City do complaints against police officers concentrate, what do they allege, and who files them?

The map is a grid of 76 precinct tiles, grouped by borough and shaded by complaint volume (darker = more complaints). Selecting a precinct opens 12 panels in two sections:

- **Police side:** complaint volume, allegation type (Force, Abuse of Authority, Discourtesy, Offensive Language), officer rank, time of day, substantiation rate, and complaints over time
- **Victim side:** race, gender, age, reason for police contact, encounter outcome, and location

Every panel compares the selected precinct with the citywide figure. Click a panel for a wider view with all categories and a plain-language takeaway. A "Deeper read" section ranks the precinct against the other 75, and pink outlines mark the three precincts with the most similar allegation and victim mix.

## Data
Civilian Complaint Review Board (CCRB), via NYC Open Data: allegations, complaints, officers, and penalties tables, accessed November 2, 2026. This site uses complaints and allegations from 2018 to 2024, where the incident precinct is the precinct of occurrence.

## What it cannot tell you
- A complaint is not proof of misconduct. It shows what people report and what CCRB records.
- Counts are raw. They are not adjusted for the number of officers, stops, or residents.
- Victim race is not recorded for about 25% of allegations. "Not recorded" is shown rather than hidden.
- The map is a tile grid, not a geographic map, so each precinct has equal visual weight.

## Built with
Python and pandas for data preparation, and D3.js (v7) for the visualization. The data is embedded in a single HTML file, so no server is needed.

