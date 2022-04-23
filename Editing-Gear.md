Editing gear is very simple. As always, make sure to make a backup of your save pre-editing just in case something goes wrong.  
  
1. Find the item in your inventory or chest you want to edit (I would recommend equipping it just to make it easier because your equipped items are at the top of the `items` section).  
  
The item object is made up of a few different tags. We are going to talk about weapons first, but we will get to armor.  
A weapon has a `enchantments`, `equipmentSlot`, `netheriteEnchant` (optional), `power`, `rarity`, `type`, and `upgraded` tag.  
The `enchantments` is an array of objects, 9 total, that specify the details of an enchantment. Each set of three corresponds to an enchantment slot (you can not have multiple active in the same slot). Each object has three tags: `id`, `investedPoints`, and level `level`. For more details, see the (Enchantments)[https://github.com/HecknTarnation/Minecraft-Dungeons-Savefile/wiki/Enchantment] page.  
  
`equipmentSlot` specifies which slot the item belongs in. I don't know what effects putting, say, a bow in the melee slot ("MeleeGear") does so I don't recommend it.  
  
The `netheriteEnchant` is used to specify the gilded enchantment the weapon has. The tag's value is an enchantment object, any enchantment is supported.  
  
`power` is the items power level