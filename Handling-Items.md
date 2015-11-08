### Item Pickup flow
When the player clicks with the left mouse button somewhere on the screen, the GetHitResultUnderCursorByChannel is called to check if there is any item under the cursor, if yes, we will check if the item is in pickup range, if this is also true, we call the AddItem function of the ItemStorage and provide the Item as input. Further steps are explained below.

### ItemStortage
Item handling is done in blueprint ItemStorage_BP. This blueprint has an array of InventorySlot widgets which is populated on startup with empty inventory slots. Most of the logic of the inventory (like storing items, drag and drop function) is handled by the inventory slot itself. 

**Variables**  
InventorySize - The number of slots the inventory has. This variable needs to be set when the inventory is created as the inventory array will be initialized with that size

MaxStackSize - Only used on stackable items. It indicates how many items can be in a stack.

**AddItem**  
Adding items to the inventory is done via function AddItem, this function takes one input variable, a baseItem checks if the item is stackable or not, if the item is not stackable, we know that we don’t need to look for existing entries as every item is a new entry, for that case, we call StoreNewItem to just add a new entry. If the item is stackable, there is a chance that we already have an item of that kind in the inventory whose stack is not full, so we look for such an item. In this search, we loop through all inventory slots, first we check if the slot is empty, if yes, no need to look further here, if it’s not empty, we check if the new item and the current looped item have the same itemID and if the current stack size of the looped item has at least one free slot in the stack. If we have found such an item, we call the function AddItemToStack which is a function of that inventory Slot, not the Inventory_BP, last step we finish the function with return. If we have loop through the whole array but haven’t found any existing entry, we call the StoreNewItem function.

**StoreNewItem**  
This function only handles items that need to take up a new slot in the inventory. It loops through all inventory slots, looks for the first slot that is marked as empty and calls the InventorySlot function StoreItem which will basically at this new item to the slot and mark it as not empty.
If StoreNewItem loops through the array but doesn’t find any empty slot, it returns the message that the inventory is full and returns false.

### InventorySlot
Is basically a widget that has an image and text field to indicate the stack size. The stacksize is only displayed for stackable items.

**Variables**  
SlotEmpty - A boolean variable that indicates if the slot is populated with an item or not. 
Item - The actual item that is stored in the slot. It’s of the type BaseItem_BP. Usually this variable is set to null when the slot is empty but should not be used as a check for the state of the slot, in some cases this variable is still populated even though the item has been moved, this could be a case during a drag and drop operation.

StackSize - Only used in case that we handle a stackable item in this slot. The number indicates how many items are in the stack

MaxStackSize - This number indicates how many items can be stored in a stack max. This value is set when the InventorySlot is created, by the Invenotry_BP

**StoreItem**  
This function is responsible for storing new items to the slot. It doesn’t check if the slot is already populated so it should be handled with caution and a check should be done before calling this function. The function takes one input variable a BaseItem_BP. The function first marks the slot as no longer empty, next it stores the item into a variable, next it sets the InventorySlot image to the item texture. The function continues to check if the item is stackable or not, if it is stackable, it sets the stack text to to “1” and the stack size to the same value. If the item is not stackable, it empties the stack text, as the text is not displayed for non-stackable items and sets the stacksize to “0”. The function finishes execution by setting the actor (new item) to “Hidden in game” as it should no longer be displayed in the world as it’s in the inventory now. 

**RemoveItem**  
This function is used to remove an item from a slot, effectively, resetting the InventorySlot to an empty state like it was when it was just created. The function simply sets the Item to null, sets the slot image to an emptySlotTexture, sets the stackText to an empty string and marks the slot as empty.
AddItemToStack
This function is used to add an additional item to a stack. It’s not looking for the same item in the stack, this needs to be done before (in the inventory_BP), it’s only called when we know that we want to add another example of the same item we already have in slot.
First we compare the itemID’s of the new item and the one already in the lost, we also check if we haven’t reached the maximum stack size, if any of those two is true, we stop execution and return false. If both are false, we destroy the new actor as we don’t need it anymore and we increase the Slot Stacksize by one and we adjust the stack text to the new value and return true for a successful operation.

**MoveItemToSlot**  
This function is used when we are moving an item from one slot to another. The point is that in normal add operation we can’t specify the stack size, so for this kind of specific cases (like drag and drop operation) we have this function.
First, we store the stackSize that was provided, next, we mark the slot as not empty, next we store the item and set the slot image to the item texture. Next we check if the item is stackable or not, if yes, we also set the stack text, if not we just make sure the stack text is empty.

**OnDrop**  
This function handles the end of the drag and drop operation. We have two cases of drags, the first is drag and drop from InventorySlot to InventorySlot, the second is from EquipmenSlot to inventory slot, those two cases are separated by the type of payload of the drag and drop operation. 
First step is to get the payload and try to cast it to inventory slot, if this works, we have the first case, if it doesn’t we will try to cast to EquipmentSlot, this would be the second case, explained later. 
Case one: We check if this slot is empty, if yes we just call MoveItemToSlot function to copy the new item to this slot, when this is done, we call the RemoveItem function on the old slot (the one we’ve been dragging from) to make it empty, operation done. 
When this slot is not empty we need to swap the items in those two slots. First we store the item and stack size of this slot into a temp variable, next we call the MoveItemToSlot of this slot and provide the item and stack size of the dragged slot, next, we call the same function but on the slot the item was dragged from and provide as input the item we stored into temp variables and the stack size we also stored into a temp variables. 
Case two: In this case we check if the payload can be cast into equipment slot, if it can, we check if this slot is empty, if it is, we just simply store the item as before. If it’s not  empty, we will check if we can do a swap operation, for that to work, both items, the one in this slot and the other from the equipment slot, need to be of the same equipment type, if that is true, we perform the swap operation as before. 
