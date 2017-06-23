## Public Methods
1. search_films(query_str)
2. search_people(query_str)
3. search_planets(query_str)
4. search_species(query_str)
5. search_starships(query_str)
6. search_vehicles(query_str)

The resource name and title fields, if the attribute is available, will be included in the case-insensitive search query.

Example:
```
Swapir.search_people("yoda")
```

The response will be an Array collection of hashes, with the following keys: 
* name
* height
* mass
* hair_color
* skin_color
* eye_color
* birth_year
* gender
* homeworld
* films
* species
* vehicles
* starships
* created
* edited
* url
