# Reverse Path Broadcasting
* To distribute the content to specific locations in the city.
* We first choose a bus-stop which has maximum number of trips to start.
* This bus-stop is chosen as the starting point for content distribution.
* From this point the content is taken by all the different route buses starting from here.
* Buses upload the content to all the bus-stops in their route.
* Any other bus route passing by the bus-stop which has the content already will download the content from the bus-stop and upload the content to the bus-stops in its route. (Here bus direction is also taken in to account to differentiate between bus-routes).

## Performance Parameters
```
1) Time taken to upload content in all desired stations.
2) Number of copies replicated
```