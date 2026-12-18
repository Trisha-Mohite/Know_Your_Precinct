##Know Your Precinct

An interactive story about civilian complaints against NYPD officers, precinct by precinct.

Live site: https://trisha-mohite.github.io/Know_Your_Precinct/

What it is

This website shows the complaints New Yorkers filed against NYPD officers between 2018 and 2024, precinct by precinct. For each precinct you can see what people said happened, and what the independent review board (the CCRB) decided afterwards.

The page is built around one question: does it matter which neighborhood you're in when you report a police officer? It keeps two things apart throughout: what people report, and what CCRB found.

How the page is organized

The page has two tabs at the top:

Explore: the guided story and the interactive map.
How to read this: how to use the page, what a complaint is, and what the data cannot tell you.

Under Explore, the reader follows one precinct through five chapters:

Where: a tile map of 76 precincts, grouped by borough. A toggle recolors the map by total complaints, Force share, Abuse of Authority share, or % substantiated. Right under the map, "What stands out here" and "Biggest gaps vs. the city" summarize the selected precinct.
What people report: allegation type (Force, Abuse of Authority, Discourtesy, Offensive Language) and the victim's race, gender, and age.
The encounter: location, reason for police contact, outcome, officer rank, and complaints over time.
What CCRB found: the substantiation rate for the precinct, plus a citywide view of where complaints are most and least often substantiated.
Compare: put any two precincts side by side with the citywide figures. Outlined tiles on the map mark the three precincts with the most similar allegation and victim mix.

A collapsed Deeper read section (open it with the arrow) adds a precinct fingerprint, a complaints-vs-substantiation scatter, an hour-by-hour chart, a borough picture, and a list of the most similar precincts. The page ends with a takeaway: what people say happened vs. what CCRB found.

Every card compares the selected precinct with the citywide figure. Click a card for a wider view with all categories and a plain-language takeaway. Text in each chapter updates to describe whichever precinct is selected, and you can search by neighborhood name or precinct number.

Data

Civilian Complaint Review Board (CCRB), via NYC Open Data: allegations, complaints, officers, and penalties tables, accessed November 2, 2026. This site uses complaints and allegations from 2018 to 2024, where the incident precinct is the precinct of occurrence. In total: 30,009 complaints across 76 precincts.

What it cannot tell you
A complaint is not proof of misconduct. It shows what people report and what CCRB records.
Counts are raw. They are not adjusted for the number of officers, stops, or residents, so they show where complaints are filed, not where misconduct is more likely.
Substantiation is shown as one rate per precinct. It is not broken down by allegation type.
Victim race is not recorded for about 25% of allegations. "Not recorded" is shown rather than hidden.
The map is a tile grid, not a geographic map, so each precinct has equal visual weight.
Run it locally

Open index.html in a browser. All the data is embedded in the file, so no server or build step is needed. If you use VS Code's Live Server, open the folder that contains index.html first, then right-click the file and choose Open with Live Server.

Built with

Python and pandas for data preparation, and D3.js (v7) for the visualization. The data is embedded in a single HTML file.
