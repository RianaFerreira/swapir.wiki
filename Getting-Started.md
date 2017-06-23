Once swapir has been included in a project, use it to start exploring all the fascinating Star Wars information.

The Star Wars Api exposes the following resources for you to interrogate:
* films
* people
* planets
* species
* starships
* vehicles

## The Swapir class has a public interface
* [Retrieve a collection of resources](https://github.com/RianaFerreira/swapir/wiki/Retrieve-a-collection-of-resources)
* Search for a resource by name
* Get information for a specific resource

### Get information for a specific resource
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
find_person(1)
```
