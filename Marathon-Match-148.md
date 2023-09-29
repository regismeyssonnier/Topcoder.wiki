## 1. MM 148

The marathon match 148 was hard. I post 2 versions. The first, **frogs.cpp** and the best solution **frogs2.cpp**.

## 2. Frogs.cpp

This file use a **MCTS**(_**Monte Carlo Tree Search**_) to find the best move.


## 3. Frogs2.cpp

This file use this technique 🥇 :


In my best search function _**`Simulate3`**_, i look at all the possible cell and I move.

Each search do a score and a safety score and, I choose the best.

I move in 3 phase: descending, searching coin, and go to the beach.

You have to change `MAX_COIN `Variable of the ` GameFrog class ` to adapt at each case . It's not automatic. 

I haven't implemented that because I found this technique too late after the end of the challenge.

## 4. Best score.

I do my best score with this parameter in the tester.jar: **46697 points** with this parameter.

_**`-seed 12 -H 30 -W 30 -F 5 -PC 0.6`**_ 





