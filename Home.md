# Welcome to the Cubing-Library wiki!

this module contains:

## A scrambler, make WCA (World Cube Association) legal scrambles, illegal but faster scrambles and a function that does both

-----------------------------------------------------------------------------------------
illegal:
Scrambler.randomState( [amount] ) 
    - amount (Number) decides how many scrambles you want bundled

legal:
Scrambler.randomMoves( [amount] )
    - amount (Number) decides how many scrambles you want bundled

Scrambler.scrambler([scrambleType], [amount])
    - scrambleType (Boolean) decides between randomState (true) and randomMoves (false)
    - amount (Number) decides how many scrambles you want bundled

-----------------------------------------------------------------------------------------

## Algorithm module, get OLL and PLL algorithms and list them

-----------------------------------------------------------------------------------------
Algorithms.getPll( [pll] )
    - pll (string) is the name of the pll you want to get   

Algorithms.getOll( [oll] )
    - oll (string) is the name of the oll you want to get

Algorithms.listPlls()

Algorithms.listOlls()

-----------------------------------------------------------------------------------------
