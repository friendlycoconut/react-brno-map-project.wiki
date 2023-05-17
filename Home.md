# Welcome to the PV247 React Brno app Wiki!

Team members: Illia Kostenko, Jonna Määttä

## Goals 

As a main goal of this project was creating a new application, that is based on open Data Brno API.
As a main data source we selected [Tourist Places Brno](https://data.brno.cz/datasets/places/explore).
Data is retrieved in a form of `GeoJSON` - [GeoJSON link](https://services6.arcgis.com/fUWVlHWZNxUvTUh8/arcgis/rest/services/PLACES/FeatureServer/0/query?outFields=*&where=1%3D1&f=geojson).

## Used technologies

* User authentication - Firebase Auth + Github auth provider
* Working with BE storage - Firebase Firestore, to store saved starred places per one user
* Built project hosted online - Vercel
* Map - leaflet, Mapbox-gl

## Faced problems
1. Usage of Leaflet was quite problematic. After initial deploy disappeared all markers. However, this problem is not rare, and the difficulties are with the map itself (https://stackoverflow.com/questions/60174040/marker-icon-isnt-showing-in-leaflet).
2. As the map was set in the `<container>` tag - size of the map was limited to the sizes of the container. 
3. Changed API. During implementation of this project, we faced serious problem. API was changed several times - were changed `name` fields. Before the change of the data, `name` field described some generalized type of the place. Name with a full description was stored in the `description` field. Therefore, it made impossible to implement the filtration due to the type. Also, It caused additional problems with code changing, and refactoring, as were changed some fields of the provided `GeoJSON`. 
4. Github Auth provider is not working properly for the mobile devices. As in the Desktop devices, initially opens new Github Log In window, but after that nothing happens.




