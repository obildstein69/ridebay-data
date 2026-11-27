# Ridebay place search data

The data files Ridebay's app uses to search for places in Greater London on the phone, published here as a second copy of what the Ridebay data site serves. Each [release](../../releases) holds one monthly build:

- `core.db.gz`: stations, streets, areas, postcode units, airports and terminals (bundled in the app)
- `full.db.gz`: named places (restaurants, cafes, pubs, shops, offices, hotels, landmarks, parks, hospitals, universities, schools, car parks, petrol stations) and addresses with a house number
- `core.json`, `full.json`: each file's size and SHA-256, gzipped and unzipped

Each `.db.gz` is a gzipped SQLite database (schema version 1). Nothing else is in this repository.

## Licence

These databases are made available under the [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/) (ODbL). They are derived from OpenStreetMap, which is licensed under the ODbL, and contain data under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/). This repository is Ridebay's offer of the places data under the ODbL.

When you use them, keep these notices:

- © OpenStreetMap contributors, ODbL ([openstreetmap.org/copyright](https://www.openstreetmap.org/copyright))
- OS Open Names: Contains OS data © Crown copyright and database right 2026
- OS Code-Point Open: Contains Ordnance Survey data © Crown copyright and database right 2026. Contains Royal Mail data © Royal Mail copyright and database right 2026. Contains National Statistics data © Crown copyright and database right 2026.
- NaPTAN (Department for Transport): Contains public sector information licensed under the Open Government Licence v3.0

## Contact

Matera Capital Limited: contact@materacapital.com
