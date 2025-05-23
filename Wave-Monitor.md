<p align="center"><img src="images/logo/logo-small.png"></p>

Wave Monitor

* The waves page serves as the wave monitor and is the starting point for managing waves. On this wave the you will select the date which is defaulted to 
  the current date when opening the screen. You will then create a wave which will prompt you to select one of the wave configurations i.e. do you wan to 
  create a wave for wave 1, 2, or 3 etc. 

* Open Wave monitor from Business Data

![](images/screenshots/wave/wave_menu_option.png)

* Create wave  : the create button allows you to select the Wave Configuration to use to create a wave instance for the selected delivery date. When 
  creating the wave, the system will query all the Route Configurations for the wave and then create instances of the routes for this wave. Lastly go 
  through all the routes and query all the sales orders that are on the specific wave and route. N.B. keep in mind that the sales order will be linked to 
  a route and wave configuration and when it is imported into the system via the Import API. Hence, the system will already know which wave and route a 
  sales order belongs, but at this step we are simply create a wave and route instance (container) to group sales orders.

![](images/screenshots/wave/wave_blank.png)


![](images/screenshots/wave/create_wave.png)


* Wave list after create wave

![](images/screenshots/wave/wave_list.png)

   •	Name: the name of the wave which will be the same as the name of the wave configuration e.g. 1, 2 or 3 etc. This cannot be set by the user, it is 
        set by the system when creating the wave instance.

   •	Description: a friendly name for the wave instance.

   •	Created: when the wave instance was created.

   •	Delivery Date: the day when the wave should run.

   •	Routes: the number of routes on the wave.

   •	Routes Op/Rel/Picked: the number of routes that are open, released and picked on the wave.

   •	Orders: the number of sales orders on the wave.

   •	Orders Op/Rel/Pick: the number of sales orders that are open, released and picked on the wave.

   •	Lines: the number of sales order line items on the wave.

   •	Lines Op/Rel/Pick: the number of sales order lines that are open, released and picked on the ave.

   •	Units: the total number item quantities on the wave.

   •	Units Op/Rel/Pick: the number of quantities of items that are open, released and picked on the wave.

   •	Assignments: the total number of picking assignments completed out the total for the wave.

   •	Edit: allows you to change of the header fields for the wave e.g. description. 

   •	Release: this button releases all the selected orders for all the routes on the wave.

   •	Close: this button will close the wave. Any sales orders that are still in an open status will be decoupled from the wave and route allowing them 
        to be linked to a new wave and route the following day.

   •	Routes: selecting a wave and clicking this button will open the route instances that have been created for this wave.


* Need to release wave


![](images/screenshots/wave/release_wave.png)