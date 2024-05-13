# Base Concept & Gameplay: 
The core idea of the game is that the player is a barista (and somewhat also her manager) fulfilling  orders at a coffee shop, correctly putting together customers' drinks and buying upgrades to improve  production. The twist of the game of course is that the barista is allowed to use her own breast milk in the drinks if the customer wants some, and she's very happy to get bigger and milkier to help business boom. 
The main gameplay cycle would involve customers asking for a drink and the player pressing the  correct ingredients to create that drink, accurate drinks sell for more than inaccurate drinks and more  complex ingredient combos also make a drink worth more. The player can purchase new ingredients to add to the pool of possible ingredients in a drink, this makes the possible orders customers can have  more difficult but also means getting those orders correct earns the player more money due to the higher complexity bonus. 
Next to the image for what drink the customer is ordering is a picture of their mood, the stronger their blush the higher percentage of their drink can be replaced with Breast Milk which notably increases the worth of the drink. The player can also purchase upgrades to increase the production rate and max size of the barista which in turn allows her to become larger and the larger she is the higher the chance of blushing customers. In the end-game the most embarrassed the player can make customers would allow them to replace entire drinks with just Breast Milk. 

![grafik](https://github.com/Noa3/Cowtastic-Open-Cafe/assets/8495084/2f21d3d8-8b89-4fb8-922e-32469d09a293)


The barista would need to be kept happy, unhappiness slightly lowers her production rate and if she becomes too unhappy she will quit and the player game overs. The main thing that can make her unhappy is fullness, above somewhere such as 75% full for every percent more full the player lets her become her happiness meter should begin to go down at an increasing rate. Her happiness can be increased slightly by milking her and by a lot in the Management menu by spending money on her. 
The gameplay idea of keeping her happy is to make players balance between trying to keep her large (by keeping her fuller) to make more money off of higher-mood customers while not keeping her too large that the fullness makes her unhappy. Being big breasted does not make the barista unhappy, only being full does.
 
![grafik](https://github.com/Noa3/Cowtastic-Open-Cafe/assets/8495084/fd9909d7-c3f7-4319-93ea-33fda984db13)

For the way the drink mixing works we have two main options as presented as Option 1 and Option 2 in the image below.

![grafik](https://github.com/Noa3/Cowtastic-Open-Cafe/assets/8495084/95f295c6-820c-4258-90aa-e26c6e96177d)
 
- Option 1 would be a rigid layer system where each cup would have something like 5 layers that could be different ingredients and the player simply needs to press the different machines in the correct order.  This would be the simpler gameplay style both to develop and play but might be a lot less engaging to players. 
- Option 2 would be a bit more dynamic, each ingredient is presented only once in the cup but fills it up a percentage of the total, the player would press and hold each ingredient until they think they have matched the requested amount. This might be more difficult to develop but would likely be more engaging to the player and better match how making drinks actually works. 
For both of these options there is also another detail as seen in the below part of the image, this would be how the ingredients would result in the cup as you add them.  
- Option 1 for this would be they simply display as layers in the cup which would be easy for the player to see what they are doing but may be harder to develop due to needing to split the visuals in very specific ways. 
- Option 2 for this would be they combine into a color that is a product of the whole mix, which would likely be easier to develop but slightly more difficult for the player as they only have the fullness of the cup to keep track of their progress. 
The technical details of this make the gameplay seem complex, but for the player it would essentially be just a matching game of seeing a drink and replicating it. It is very important we decide early into development which of these two options seems best. 
It should be noted, whichever option we go with the cup should still fill up from bottom to top as the  player adds ingredients.

# Upgrades & Purchases: 
There will be 2 main kinds of purchases the player can make in the game, the first is buying more equipment to increase the complexity of drinks and thus how much money they are worth, and the second is the set of items the player can buy for their employee in the Management menu to increase her breast capacity/production rate along with increasing her happiness. 

For the drink upgrades I should note as the person writing this I am not a coffee drinker, as such the ideas around which coffee ingredients can be added to drinks may be easy to refine and add ideas to if I missed anything obvious, for now here is what I can come up with: 
– Coffee 
– Milk 
– Sugar 
– Ice 
– Cream 
– Espresso 
– Chocolate 
– Caramel 
– Breast Milk 
Toppings such as whipped cream or chocolate glaze may be a nice addition as well. It may also be fitting to allow the player to purchase larger cup sizes that would be added to the pool of order modifiers the customers would ask for. 
For the expenses related to the barista herself there are 3 kinds, each with 3 tiers. The first kind is caffeine drinks the player can buy her, caffeine can be written into the story as causing  her to produce more milk as a side effect and as such buying these increases her milk production rate.
The three tiers would be: 
– Coffee 
– Espresso 
– Energy Drink 


The second kind is sweets, similar to caffeine this can be written in as something such as most of her body fat goes to her breasts and lets them grow easier, as such buying these increases her maximum fullness. 
The three tiers would be: 
– Candy 
– Cupcake 
– Donut 

Late-game there can also be an extremely expensive one that does both, Coffee Cake.


The third kind is time off work, in gameplay her time off work would pass immediately and would just be implied. This would be for boosting her happiness levels if the player is playing in a way that has drained her of her happiness and she needs a recharge. 
The three tiers would be: 
– Extra Break 
– Spa Day 
– Vacation

![grafik](https://github.com/Noa3/Cowtastic-Open-Cafe/assets/8495084/a109e510-1334-45d6-aae5-2995bdd46c2e)

# Balance: 
While I have not written down any solid numbers in this file for how much items should cost and earn, this will be an important part of the gameplay experience. As we develop we will need to decide what numbers feel right, taking care to avoid issues such as certain upgrades or purchases feeling redundant compared to others, even if some become irrelevant in late-game it is fine so long as they make sense to 
buy in early-game. 
One important note on how to prevent equipment purchases from feeling redundant is to make sure the multiplier value is good for drinks that have many ingredients, this will ensure the player wants to buy the upgrades even though it makes the game harder. 

# Gameplay Modes: 
For now we should develop it as a simple Arcade Mode (Other terms may work) with infinite play until the player gets bored, if development seems to be going well we can add a Story Mode that has more  dialogue and splits gameplay into different days where they must fulfill as many orders as possible and  manage their money at the end of the day instead. 
The core difference in gameplay between these two modes would mostly be that money management  change in Story Mode, we can try different ways of handling this including seeing if it makes sense to  have the player only buy upgrades at the end of each day in Story Mode so they can focus on the main  
gameplay. One part of managing their spending in this mode could be that every day the barista  becomes more demanding and her happiness goes down slightly faster than the day before unless you  pay her slightly more than previously. 

# Development Priorities: 
Gameplay elements should be built in an order of priorities based on the likelihood we will keep them, if we deem the game “complex enough” without including certain features that is probably fine unless we want to add those other features as a separate more complicated mode. 
This order of gameplay priorities would be: 
– Drink mixing mechanics 
– Customer mood mechanics 
– Barista mood mechanics 
– Story Mode 
– Time/day based management mechanics 
For visuals the priorities would be: 
– Barista art/breast expansion mesh 
– UI art 
– Background art 
– More Barista animations 
– Barista alt art 
We should also try to get some sound effects and maybe music added, some little noises the barista can make could also be appealing and help add to the enjoyment of her growth but that would require someone willing to do a few voice clips or existing voice clips.

# Technical Development Details: 
On the more technical side of things the game should actually be quite easy to develop, mostly a lot of value tracking and a bit of math with the most interaction the player does is clicking UI buttons to manage their barista and drinks. 
For the visuals the game will likely end up layered like this: 

![grafik](https://github.com/Noa3/Cowtastic-Open-Cafe/assets/8495084/22ca1468-9952-4cca-bd61-325429ac421a)

 
With 4 main layers of parts displayed flat on an orthographic camera. The background can likely just  be a flat image of the coffee shop wall and shelves, in front of that should be a world space canvas  including the stats and coffee machines, in front of that should be the barista and countertop, and in  front of that should be a screen overlay canvas with the dialogue and cup. This could possibly just be 3 layers with the coffee machines and stats being on the same canvas as the dialogue/cup but her different poses could possibly look weird with those visuals overlaid on top of her. 
Other menus such as the pause menu or management menu should be placed on the Overlay Canvas.


For the barista's model I will be using the same method I use for Lacto in Lacto Escape, a 3D mesh in a 2D world/style. I have already sent Preggo the specifications for what we would need from an artist to commission art for this mesh but here are those specifications also presented below.  

![grafik](https://github.com/Noa3/Cowtastic-Open-Cafe/assets/8495084/c1befbac-4986-473e-a8ce-592d9f15e47f)

Along with this is also a basic idea of maybe how milker cups would overlay on her.  
![grafik](https://github.com/Noa3/Cowtastic-Open-Cafe/assets/8495084/bc04d513-f49e-4700-8635-1f7437a952e7)

These drawings of course are just helpful guidelines and not how the main character will look, Preggo will decide the actual design when they pick an artist.
