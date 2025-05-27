<p align="center"><img src="images/logo/logo-small.png"></p>


## Slots

* The Slots Manager menu option can be used to manage all Slots across the entire warehouse, regardless of the zone, aisle or bay. As mentioned above, each slot is made of the following location groupings: Zone, Aisle, Bay, Bin and Level (optional i.e. only required if working in a vertical warehouse that has vertical racks). Furthermore, it manages the inventory in each slot showing you the products in each slot and pallet that is in the slot.

This screen displays the lists of slots.

![](images/screenshots/slot/slots_list.png)

**Displayed Details**
* Slot
* Name : Zone -Aisle - Bay - Bin
* Check Digit : Showing check digit
* Site : Name of current site
* Zone : Name of Zone
* Aisle : Name of Aisle
* Bay : Name of Bay
* Bin : Name of Bin
* Level : Showing level number if its available
* Pick : Display check box filled if picked
* Size : Size of slot/item
* Weight : Showing weight
* State : Slot state
* Locked : Display checkbox filled if locked
* Pallet : Showing pallet number
* Item : Showing item number
* Description : Item Description
* Batch : Showing batch number
* Barcode : Display Item Barcode
* Qty : Showing item quantity
* Res.Qty : 
* Label : Showing checkbox filled if labelled

# Search

* : the slots can be searched by entering the zone, aisle, bay, bin and level as well as entering anything into the Search text box which searches across all properties of a slot.

![](images/buttons/search.png)

![](images/screenshots/slot/slot_search.png)

# Create

![](images/buttons/create_button.png)

![](images/screenshots/slot/crerate_slot.png)

# Label

![](images/buttons/generate_label.png)

![](images/screenshots/slot/slot_table_generate.png)


![](images/screenshots/slot/generate_Slot.png)

# Import

* due to a warehouse containing so many slots, creating them manually on the website individually can prove to be a cumbersome task. The import function can be used to import the slots from a CSV file with a predefined format. Clicking the Import button will allow you to select the CSV file to import. Upon clicking OK the import process will begin on a background job on RabbitMQ to read the file and begin importing all the slots. N.B. leaving the Check Digits empty for a slot will cause NStock to generate a random number to set as the Check Digits. The length of the check digits can be configured on the NStock import service’s application settings.

![](images/screenshots/slot/import_slot.png)









