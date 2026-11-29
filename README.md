# Avcado Pitts

Final Project Group 3

We use school locations, playground equipment, and reported crime to compare Pittsburgh neighborhoods and decide which is best for families.

## Group members

- Mohamed Elmashae — melmashae6@gmail.com (moe85@pitt.edu): `schools.ipynb` and `playgrounds.ipynb`.
- Amir Alabed — amiralabed14@gmail.com (aga99@pitt.edu): `Pittsburgh_Neighborhood_Safety_Analysis_Updated (1).ipynb`.

## Datasets

- [Monthly Criminal Activity](https://data.wprdc.org/dataset/monthly-criminal-activity-dashboard): reported crime incidents used in Amir's neighborhood safety analysis.
- [Pittsburgh Public School Locations](https://data.wprdc.org/dataset/pittsburgh-public-school-locations): school programs, including early childhood programs, as of April 2019. We count programs by neighborhood, not school quality.
- [Playground Equipment](https://data.wprdc.org/dataset/playground-equipment): city-maintained equipment records. We count equipment, not separate playgrounds. The publisher says the feed has not updated since 2021. Source: City of Pittsburgh / WPRDC, Creative Commons Attribution.
- [Pittsburgh Neighborhoods](https://data.wprdc.org/dataset/neighborhoods2): supporting boundaries used to match school coordinates to neighborhoods.

## Running Mohamed's notebooks

Use Jupyter with Python 3, pandas, and matplotlib. Keep `school_locations.csv` with `schools.ipynb`, and `playground_equipment.csv` with `playgrounds.ipynb`. Run all cells to see the results and charts. Each notebook exports a ranking CSV.

`schools.csv` is the original school file. `school_locations.csv` adds neighborhoods using the school coordinates and `neighborhoods.geojson`. One unmatched school record is excluded.

## Results so far

Allegheny Center and Squirrel Hill South tie for the most listed school programs with six each. Squirrel Hill South has the most listed playground equipment with 32 records. These are separate measures, not the final group result.

## Still to finish

Create the combined notebook explaining how the three measures are combined, identify the overall winner, and include a personal conclusion from each member.
