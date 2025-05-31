# Overview:

We will mainly scripting descriptions of character models texture.

## Texture types 

### Diffuse masks
> *example EVE_Costume_Temp_Inner_Skin_A

It often been used for base color map. This type mask is what you can directly know if it's for which models such as skins and suits.

### Normal maps 
> *example EVE_Costume_Temp_Inner_Skin_N

It is used to add details without using more polygons. This type mask often have a preview of purple.

### ORM mask
> *example EVE_Costume_Temp_Inner_Suit_ORM

Game used multiple layered mask that contents different type of map in it's RGBA layers.

### Emissive mask
> *example EVE_Costume_Temp_Inner_Suit_E

It is used for emissive effect on model. Strength of the effect can be adjusted with its own or in Material Instance.
