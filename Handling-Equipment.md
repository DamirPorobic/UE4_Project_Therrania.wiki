###Equipment
EquipmentStorage_BP is responsible for handling all equipment related functions. It functions just like the ItemStorage_BP but only with EquipmentSlots. 
Every slot of the equipment storage has a specific equipment type that it will accept.
Items can only be moved to equipment slot from the inventory and in that case they will be removed from the inventory and free the slot.

**Variables**  
Equipment - Is an array of EquipmentSlots, every slot is set to a specific equipment type and can only accept that type. The Array is initialized on construct.
Attributes - Summarized attributes of all equipped items. This variable is updated any time new equipment is added or removed.

**InitStorage**  
Function used on initial load to set up the equipment array. The function creates nine equipment slots, for every widget we set manually the equipment type that can be stored in that slot and we define for every slot the padding, this padding will be later used to position the slot on the character sheet window.

**UpdateAttributes**  
We keep all equipment attributes summarized in one structure and this summarizing is done in this function. This function is called any time equipment changes on any slot. First we set the Attributes back to zero, next looping through all slots, that are not empty, take the stats of every slot and add them to Attributes. When we are done with summarizing, we call the SetMaxCharValues function from the hero, this functions updates the additional health and mana as it eventually has changed after equipment has changed. 

**EquipItem**  
This function is used to visually add an equipment item to the character mesh socket (when it can be attached). Input for this function is the item that needs to be attached to the mesh and the socket where it should be attached. First check the equipment provided is valid and not empty, next check if the socket exists, if both is true, make the item visible again (it was hidden before when picked up) and attach the item to the character. Continue to call the SetWeapon function on the character which will create a reference on the character to the weapon item, for easier access later on and then update the stats.

**UnequipItem**  
This function is called when we are removing an item from the character. We check if the item provided is valid, if yes, hide it again so it’s not visible in game and call again the SetWeapon and UpdateStats function.