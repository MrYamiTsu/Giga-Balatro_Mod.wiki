# Wiki

## Giga Data – Dev Guide

`giga_data` provides a set of helper fields used by certain components in the mod.
These fields allow cards, Jokers, enhancements, and seals to interact with Giga-specific upgrade functionnality.

Below is a simple breakdown of each field and how to use it in your mod.

### `is_upgraded`
_Boolean_

Indicates whether the card (seal, enhancement, or any item using giga_data) has been upgraded.

Implementation :
```
SMODS.Enhancement{
    key = 'your_custom_enhancement'
    giga_data = {
        is_upgraded = True/False --if its false, just don't use this field
    }
```
Usage :
```
if card.config.center_key and G.P_CENTERS[card.config.center_key].giga_data and
   G.P_CENTERS[card.config.center_key].giga_data.is_upgraded then
    --for enhancement
end
if card:get_seal() and G.P_SEALS[card:get_seal()].giga_data and
   G.P_SEALS[card:get_seal()].giga_data.is_upgraded then
    --for seal
end
```

Notes:

Your code should always check if giga_data exists before using it.