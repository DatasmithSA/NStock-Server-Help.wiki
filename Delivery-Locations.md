<p align="center"><img src="images/logo/logo-small.png"></p>


## Delivery Locations

* This page allows you to view and manage a master list of locations that the warehouse delivers to. Locations can also be synonymous with customers. When receiving a sales order through the Import API, these locations will be first point of call that the system will to determine the route configuration that the customer belongs to and the wave configuration that the route configuration belongs to. It will then link the route and wave configuration to the sales order header record. In this way it will be easy for the system to filter on the wave and route of the sales orders when creating a wave and route instances.

This screen displays the lists of Delivery Location.

![](images/screenshots/delivery_location.png)

  •	Name: the name of the location. This should be the customer code that can be seen on an incoming sales order. Hence when looking up a location 
        for a sales order, this will be the field that the system will search on. For example if the sales order is for store ABC, the system will search 
        for a Location with the name ABC.

  •	Description: a friendly description of the location.

  •	Email Address: the main contact email address of the location (customer).

  •	Contact Name: the main contact person.

  •	Phone Number: the main phone number for the location.

  •	Address: the physical address of the location.

  •	Route: the route configuration that the location is linked to.

  •	Route Sequence Number: there will be multiple locations for a route, and we need to define in which sequence these locations will be delivered 
        to. The first location should have a sequence number of 1, second should be 2 etc.

  •	Date Created: the date when the location was created on the system.


