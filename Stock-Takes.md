![](images/logo/ok-2.png)

# About StockTake Process : 
The stock take process in a warehouse serves the purpose of counting all the stock in all the slots across the warehouse. Unlike the cycle count process, the stock take is performed without any information about what items or quantities exist in any slots i.e. it is a blind count allowing the operators to provide the item details are found in each slot and their quantities. Each slot is counted a minimum of two times, or three times if the first and second count do not match. 

NStock provides a feature to compare expected quantities from the ERP system with actual quantities counted. The totals quantities for each item are stored in stock valuation records. The results can be posted back to the ERP system. Every slot being counted is referred to as a stock take entry. After each entry is counted and the quantity is finalized, the total quantity of that item is summed up across all slots (entries) in the warehouse and this total quantity is set on the stock valuation record. After all items have been counted the stock take is marked as completed and the stock valuations can be sent back to the ERP system.

Summary of steps to complete a stock take:

   •   Create a Stock Take on the NStock website. When using the Slots Based option, it will also create a stock take entry for each Slot setup on 
       NStock. If the Slots based option is disabled, the stock take entries will not be created upon creating the Stock Take.

   •    Download Stock Valuations from the ERP system. These will contain the item details and expected quantities for each item. Stock Valuation is a 
        term used within the NStock system, while the ERP system might refer to these stock valuations using different terminology e.g. D365 refers to 
        the document that holds the items as a Physical Inventory Order.

   •    Operators start counting at each location using the mobile devices.

        o   Each location needs to be counted a minimum of two times. The first and second count need to be performed by different operators. A third 
            count may be required if the first and second counts don’t match.

        o   Once two of three counts match, the final quantity will be set on the entry (slot).

        o   Once the final quantity for the entry is set, the total quantity of the item is calculated for all entries that can contain the given item 
            This total quantity for the item is then set on the stock valuation record.

   •   Stock Take is marked as completed once all entries (slots) have been counted. This is done manually on the website.

   •   Stock Valuations are uploaded back to the source system i.e. ERP system.

* On the Stock Takes page one will be able to see all Stock Takes that exist on the system for the warehouse.

## List (Data)

This screen displays the lists of stock takes on the system.

![](images/screenshots/stockStake/stock_takes_list.png)

The following features are available on this page:

•	Search: you can search for a stock take by its name and filter the stock takes by a start and end date of when they were created.

•	Entries: selecting a stock take and clicking the Entries button will open the page showing all the entries (slots) for the stock take.

•	Valuations: selecting a stock take and clicking the Valuations button will take you to the Stock Valuations page that shows all the valuations 
        downloaded from the ERP system. For example, when using D365 as an ERP system the valuations will be the lines on the Physical Inventory Order. 
        These will initially contain the item numbers and expected quantity of each item. These will be updated by NStock throughout the stock take 
        process as each entry (slot) has been counted. At the end od the stock take process, the valuations will be uploaded back to the ERP system.

•	Assignments: some warehouses may not have slots. Such stock takes are not slot based, but product based. For example this to a retail stores. For 
        Stock Takes that are based on Products we cannot rely on slots because they do not exist. For such stores or warehouses, the store may be split 
        into only zones, aisles, and perhaps bays. The supervisor may still want to allocate operators to certain areas of the store to keep track of 
        which areas are counted by whom. Selecting a Stock Takes and clicking on the Assignments button allows you to view and manage the areas (location 
        groups) an operator is assigned to. 

•	Download: clicking the Download button on one of the Stock Takes will allow you to download the Stock Valuations for the stock take from the ERP 
        system.

•	Source: clicking the Source button on one of the Stock Takes allows you to upload the Stock Valuations back to the source system i.e. the ERP 
        system. This button is only available once the stock take has been marked as completed.

•	Edit: clicking the Edit button allows you to change the properties of a stock take.

•	Delete: deletes the Stock Take from the system which includes all entries and valuations for the stock take.

•	Stock Take Properties: 
o	Name: this is a user chosen name to identify the stock take. 
o	Completed: shows the date and time of when the stock take was completed, if it is completed.
o	Created: shows the date and time of when the stock take was created.
o	Source Document: this is the document number on the source system (ERP) which will be updated with the stock valuations once the stock take has 
        been completed. For example, 

## Create 

Click button to display the create dialog.

![](images/buttons/create_button.png)

This dialog will display the required fields for a Stock Take.

![](images/screenshots/stockStake/create_stock_stake.png)

**Details**
* Name 
* Completed

**Buttons**
* Ok Button     : Save new stock take details.
* Cancel Button : Close button.

## Record buttons:

These are the buttons which appear after you select a record (stock take).

![](images/buttons/stocktake_record_buttons.png)

* Entries Button : This button will redirect the user to the [Entries](Stock-Take-Entries) page, which will show all related records for selected device

![](images/screenshots/stockStake/stock_take_entries.png)


* Valuations Button: This button will redirect the user to the [Valuations](Stock-Take-Valuations)  page, which will show all related records for selected device

![](images/screenshots/stockStake/stock_valuation.png)


# Edit

![](images/buttons/edit.png)

This dialog will display the current details for a registered device operator.

![](images/screenshots/dialogs/edit_stocktake_dialog.png)

**Details**
* Name 
* Completed

**Buttons**
* Ok Button     : Update stock take details.
* Cancel Button : Close button.

# Delete

This button will prompt the delete device dialog:

![](images/screenshots/dialogs/delete_stocktake_dialog.png)

The dialog will display the identifier of the device you are deleting.

**Buttons**
* Ok Button : Will delete the selected record.
* Cancel Button : Will close the dialog.






