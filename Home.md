Welcome to the tec-GAMES wiki!

Gigatron TTL has space invaders

- https://www.youtube.com/watch?v=VK8WBsOlMFM

"at67
80 subscribers
An age old classic running on the Gigatron TTL. https://gigatron.io/

- Sound effects, game-play, balancing, levels/difficulty, saucer and Easter Egg are in.
- Runs on ROM v3 or higher.
- Runs at 60 Hz in mode 2 100% of the time.
- Replicates the Saucer scoring system except for the bug in the original code that only accesses 15 out of the 16 score values within the saucer score table.
- So instead of counting 8, then 14, (15th shot hits saucer), you count 8 then 15 and 16th shot hits saucer for your fat 300 bonus points, (as was originally intended); from then on count 15 and shoot until the next level when it repeats over.
- Rarely invaders will shoot through their buddies because they think they have a clear shot, I'm not going to fix this bug as that part of the code is small and efficient and will balloon out with IF statements for an obscure corner case.
- Player's missile always goes through invader missiles, (unlike the original which had 3 missile types with varying defence capabilities).
- Player missile to invader missile collisions will only cause missile to missile explosions for the first collision, subsequent collisions, (for that same player missile), don't get their own collision animation, (it's also fairly rare).
- You can shoot the pixels that make up the saucer bonus score animation if you are quick enough.
- The audio was the most difficult part of this project by far, trying to programmatic match the original synthesised effects with the limited capabilities of the Gigatron's audio was challenging to say the least; I accomplished this feat with varying degrees of success.
- You can fall victim to stray bullet syndrome after clearing a wave.
- There is approximately 2K bytes of RAM available, so I added some bonus animations and audio as well as the Easter Egg if you can get to level 100, (good luck without cheating).

Gigatron TTL Forums: 
- https://forum.gigatron.io/index.php

Source code available at: 
- https://github.com/at67/gigatron-rom/tree/master/Contrib/at67
- https://github.com/kervinck/gigatron-rom
 






