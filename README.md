# ROVE data

Map data that the ROVE iOS app downloads when it's needed.

- `catalog.json`: the list of files (size, SHA-256, id range for each city). The app checks it at most once a day, so new cities can be added without an app update.
- `catalog.sig`: an Ed25519 signature of `catalog.json`. The app only accepts a catalog signed with ROVE's key and newer than the one it has, and only files that match the catalog's size and SHA-256.

- `places/US-places.bin`: US cities and towns (US Census Bureau 2024 cartographic boundary places, public domain).
- `neighbourhoods/<city>.bin`: one city's neighbourhoods.

The files use ROVE's compact boundary format (see `tools/build_boundaries.py` in the app's source). Nothing here contains personal information.

## Sources and licences

| City | Data | Source and licence |
|---|---|---|
| Montréal | Quartiers de référence en habitation | Ville de Montréal, CC BY 4.0 |
| Calgary | Community District Boundaries | City of Calgary, Open Government Licence – City of Calgary |
| Ottawa | Ottawa Neighbourhood Study, Gen 2 | City of Ottawa, Open Government Licence – City of Ottawa |
| Edmonton | City of Edmonton – Neighbourhoods | City of Edmonton, Open Government Licence – Edmonton |
| New York | 2020 Neighborhood Tabulation Areas | NYC Department of City Planning, NYC Open Data |
| Los Angeles | Neighborhood Councils (Certified) | City of Los Angeles, Bureau of Engineering |
| Chicago | Neighborhoods | City of Chicago Data Portal |
| Houston | Super Neighborhoods | City of Houston, Planning & Development |
| Phoenix | Urban Villages | City of Phoenix |
| Philadelphia | Philadelphia Neighborhoods | Robert Cheetham / OpenDataPhilly, CC BY 4.0 |
| San Antonio | Registered Neighborhood Associations (names and shapes only) | City of San Antonio |
| San Diego | Community Planning Areas | City of San Diego |
| Dallas | Neighborhood Associations | City of Dallas |

Contains information licensed under the Open Government Licence – City of Calgary, the Open Government Licence – City of Ottawa and the Open Government Licence – Edmonton. Boundaries are simplified to about 10 m and same-named pieces are merged.
