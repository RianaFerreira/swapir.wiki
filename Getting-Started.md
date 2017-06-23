Once swapir has been included in a project, use it to start exploring all the fascinating Star Wars information.

The Star Wars Api exposes the following resources for you to interrogate:
* films
* people
* planets
* species
* starships
* vehicles

## The Swapir class has a public interface

### Retrieve a collection of resources
1. get_all_film
2. get_all_person
3. get_all_planet
4. get_all_species
5. get_all_starship
6. get_all_vehicle

### Search for a resource by name
1. search_film(query_str)
2. search_person(query_str)
3. search_planet(query_str)
4. search_species(query_str)
5. search_starship(query_str)
6. search_vehicle(query_str)

### Get information for a specific resource
``When you retrieve or search for a resource, the response will include the url location of for the resource.
``This url will indicate an ID, which can be passed into one of these methods to retrieve the details for that specific resource.

#### GET resource methods
1. find_film(ID)
2. find_person(ID)
3. find_planet(ID)
4. find_species(ID)
5. find_starship(ID)
6. find_vehicle(ID)

Example:
```
find_film(1)
```
