# Public Methods
When you retrieve or search for a resource, the response will include the url location of for the resource.
This url will indicate an ID, which can be passed into one of these methods to retrieve the details for that specific resource.

#### GET resource methods
1. find_film(ID)
2. find_person(ID)
3. find_planet(ID)
4. find_species(ID)
5. find_starship(ID)
6. find_vehicle(ID)

Example:
```
Swapir.find_person(20)
```
The response will be a Hash, with the following keys: 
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