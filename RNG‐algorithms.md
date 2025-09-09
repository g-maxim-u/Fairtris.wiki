The original game has only one generator, characterized by the generation of crappy sequences, filled with frequent droughts and floods, which effectively and completely unfairly take away the player's score potential and, consequently, the desire to play. It has its advantages, but it is not suitable for a competitive game, nor for keeping global record statistics, because the point potential largely depends on the pure luck.

In order not to limit the possibilities of the **Fairtris** game and not to spoil it like **[Nintendo](https://www.nintendo.com/)** did, **Fairtris**, in addition to supporting the classic generator, also implements six additional ones, providing different levels of difficulty.

All generators work on the basis of the 16-bit **[Linear-Feedback Shift Register](https://en.wikipedia.org/wiki/Linear-feedback_shift_register)** (**LFSR** in short), which is responsible for generating successive pseudo-random numbers used for various purposes by RNG algorithm. This register was used in the original game. **Fairtris** uses it just to reproduce the **[Classic](#classic)** generator, but nothing stood in the way, to use it also for all other RNGs.

&nbsp;

# 7-Bag

The `7-BAG` generator is the standard implementation of this system. The pieces set (one of each type) is put in the bag and then the pieces are randomly pulled out of it, one by one. Once the bag is empty, the pieces go back in and the whole process is repeated. The history system isn't used, therefore snake sequences are possible, albeit short. The maximum flood is `2`, the longest drought is `12`. Plus, it's predictable.

Puzzle factor — ★★★☆☆<br>
Flood prevention — ★★★☆☆<br>
Drought prevention — ★★★★☆<br>

&nbsp;

# Multi-bag

The `MULTI-BAG` generator is a variation of the **[7-Bag](#7-bag)**, except that instead of one bag, seven are used, and in each of them, instead of seven pieces, there are eight (one Tetrimino type is duplicated). Since there are the same number of pieces of each type in all bags (eight in total), the distribution always tends to be equal. Due to the pieces duplication in the bags, the maximum flood is `3`, while the longest longbar drought can be `14`. The sequence quality is much better than the **[7-Bag](#7-bag)** and more challenging.

However, it is not as predictable as its predecessor — the order of the bags from which the pieces are picked is not known, as is the order of the pieces in each bag. In each game frame, the contents of all other bags than the current one are shuffled — a set of bag indexes as well. This means that the player cannot predict which bag will be next and what type of piece the player will get next.

Puzzle factor — ★★★★☆<br>
Flood prevention — ★★☆☆☆<br>
Drought prevention — ★★★★☆<br>

&nbsp;

# Classic

`CLASSIC` is an implementation of the original generator, existing in **[Nintendo Tetris®](https://en.wikipedia.org/wiki/Tetris_(NES_video_game))**. Its operation is simple and very naive — it generates a pseudo-random number and converts it into a Tetrimino type. If the newly selected piece is the same as the previous one, it generates the number once again and determines the piece type from it.

Annoying RNG, because very often it generates floods up to `8` same pieces in a row, and in each game it causes long droughts that last up to even `80` pieces (although in theory the drought can last forever). Additionally, its operation can be manipulated by using a **soft-drop**. Good job, **Nintendo**.

Puzzle factor — ★★★★★<br>
Flood prevention — ★★☆☆☆<br>
Drought prevention — ☆☆☆☆☆<br>

For more information, see the article **[Applying Artificial Intelligence to Nintendo Tetris](https://meatfighter.com/nintendotetrisai)**, section **[Picking Tetriminos](https://meatfighter.com/nintendotetrisai/#Picking_Tetriminos)**.

&nbsp;

# Balanced

The `BALANCED` generator works very similar to the **[Classic](#classic)** generator. It is also based on determining the type of Tetrimino from a pseudo-random number and the global spawn counter. Just like in the original, it draws again if the new piece is the same as the previous one. The difference, however, is that it stores the history of the last `10` pieces. If the newly generated one exists in the history at least `3` times, the draw is repeated so many times until the Tetrimino that either doesn't exist in the history or there is little of it. It is an effective protection against floods.

Additionally, drought counters of each type of Tetrimino are stored and if any of them reaches the value of `10`, that piece will be returned next without draw. The order of the Tetrimino when checking the drought values is strictly defined, and the longbar has the highest priority. So this is the second way to balance the generator.

This RNG produces challenging sequences, but still fair, allowing you to maximize your score. If you are one of the best players in the world you should be able to hit the killscreen by maintaining over 90% tetris rate. In theory, you can achieve 100% TRT, but only a few who have mastered stacking to perfection will be able to do it. This is the best generator in the **Fairtris** game.

Puzzle factor — ★★★★★<br>
Flood prevention — ★★★★☆<br>
Drought prevention — ★★★★☆<br>

&nbsp;

# TGM

The `TGM` is an implementation of the generator known from the game **[Tetris: The Grand Master](https://tetris.fandom.com/wiki/Tetris_The_Grand_Master)**. Unlike the generator from the **NES** console, it uses the history of four pieces and tries to randomize a new one up to four times. As a result, floods are much less frequent, but also droughts, although these can still happen and destroy the game. Decent RNG.

Puzzle factor — ★★★★☆<br>
Flood prevention — ★★★★☆<br>
Drought prevention — ★★☆☆☆<br>

More information can be found in the article **[The history of Tetris randomizers](https://simon.lc/the-history-of-tetris-randomizers)**.

&nbsp;

# TGM Terror

`TGM TERROR` is the exact implementation of the generator known from the game **[Tetris: The Grand Master 3 - Terror-Instinct](https://tetris.fandom.com/wiki/Tetris_The_Grand_Master_3_Terror-Instinct)**. Very advanced algorithm compared to other RNGs, producing the most interesting, challenging and fair sequences. It uses a pool of `35` pieces and the history of the last four, and tries up to six times when drawing a new piece. It largely solves the problems of the bag and the history, a decent compromise between these systems. If you want to have a good time, choose this RNG.

Puzzle factor — ★★★★☆<br>
Flood prevention — ★★★★☆<br>
Drought prevention — ★★★★☆<br>

Read the article **[The history of Tetris randomizers](https://simon.lc/the-history-of-tetris-randomizers)** for more details.

&nbsp;

# Unfair

The `UNFAIR` generator is the most unstable and unfair, mainly added as a joke. It works the same as **[Classic](#classic)**, but with the difference that it never checks to see if a piece of the same type has been drawn again. As a result, droughts and floods can be incredibly long and the pieces distribution is always uneven. This generator is good for practicing stacking and dealing with difficult situations (and only for that).

Puzzle factor — ★★★★☆<br>
Flood prevention — ☆☆☆☆☆<br>
Drought prevention — ☆☆☆☆☆<br>