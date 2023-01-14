# Token Sizes and Tiles

Tokens trigger tiles based on their center point. This is the intended behavior currently; Ironmonk chose this method as it was the most reliable and easy to code. You will have to account for the center point of the token & adjust your tiles & setups accordingly.

In the below example, a 2x1 token triggers the 1x1 Enter & Exit tile twice per movement. The token's center point is technically entering & hitting the other edge of the tile, resulting in a double trigger.

[[https://github.com/ironmonk88/monks-module-wiki/blob/5531534ca2ba2eff06fc915f12476931a26f008d/MATT/Token_Sizes_and_Tiles/Token_Sizes_2x1.gif]]

Below is a 3x1 token. It triggers when its center square enters the tile, and again when it exits; the left & right squares are basically dead for the purposes of triggering tiles.

[[https://github.com/ironmonk88/monks-module-wiki/blob/5531534ca2ba2eff06fc915f12476931a26f008d/MATT/Token_Sizes_and_Tiles/Token_Sizes_3x1.gif]]

## Page Last Updated

MATT 10.11