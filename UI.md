# Assets
You can find the UI images in our [repository](https://github.com/ch0m5/Project_1/tree/master/Sprites/User_Interface). 

# Menu Workflow

## Title Screen
The game's intro follows a constant loop, which starts with a black screen showing the NEO GEO logo, the version currently in use and the SNK (Shin Nihon Kikaku) logo. Afterwards, the Visco Games logo appears, and subsequently three more screens show: A gameplay sequence, a title screen, and a player top 10 scoreboard. All three of them are directly related to the same stage of the game, which changes in every sequence of this 3 screens with 3 stages being shown total on every loop.

If at any given moment of the loop a coin is inserted, the game skips to the main menu screen.

### Loop:

1. NEO GEO + Visco Games

![Neo_Geo](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/Intro_Loop_Screenshots/0.neo_geo.png)
![Visco_Games](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/Intro_Loop_Screenshots/0.visco_games.png)

2. Gameplay + Title + Scoreboard (Stage 1)

![gameplay_3](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/Intro_Loop_Screenshots/3_1_gameplay.png)
![menu_3](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/Intro_Loop_Screenshots/3_2_menu.png)
![scoreboard_3](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/Intro_Loop_Screenshots/3_3_gameplay.png)

3. NEO GEO + Visco Games
4. Gameplay + Title + Scoreboard (Stage 2)

![gameplay_1](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/Intro_Loop_Screenshots/1_1_gameplay.png)
![menu_1](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/Intro_Loop_Screenshots/1_2_menu.png)
![scoreboard_1](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/Intro_Loop_Screenshots/1_3_scoreboard.png)

5. NEO GEO + Visco Games
6. Gameplay + Title + Scoreboard (Stage 4)

![gameplay_2](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/Intro_Loop_Screenshots/2_1_gameplay.png)
![menu_2](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/Intro_Loop_Screenshots/2_2_menu.png)
![scoreboard_2](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/Intro_Loop_Screenshots/2_3_scoreboard.png)

7. Return to step 1.

## Main Menu
When a coin is inserted, the player enters the main menu screen where a text pops up in intervals telling the player to press the 1st player button to start. This screen has a timer below, if 30 seconds pass the game starts automatically, but the timer can be reset by inserting another coin, and if such event happens, the pop up text will change and offer the possibility for a second player to join by pressing the 2nd player button instead. Every time a player joins or revives voluntarily after dying without extra lives left, a coin is wasted .

![1P](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/Main_Menu_Screenshots/1.%201P_Player_Start.png)
![2P](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/Main_Menu_Screenshots/2.%202P_Player_Start.png)

When the game starts, a tutorial video shows the different controls and usable features. Afterwards, an intro cutscene of the 1st player's ship launching into space from a hangar plays. If the 2nd player joined at any point before this sequence, his ship will also be shown in it. Both can be skipped by pressing the fire weapon button (one time each).

![Tutorial](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/Main_Menu_Screenshots/3.%20Tutorial.png)
![1P Intro](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/Main_Menu_Screenshots/4.%20Intro_1P.png)
![2P Intro](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/Main_Menu_Screenshots/5.%20Intro_2P.png)

Then, the 1st stage title screen appears before the playable part starts.

![1st Stage](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/Main_Menu_Screenshots/6.%20Stage_1_Moon.png)

Finally, the 1st player is given control of his ship when it appears. If a 2nd player joined beforehand, both appear, nonetheless if he didn't he still can do so at any point by inserting a coin (if there's none left to use) and pressing the 2nd player button.

![Insert Coin](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/Main_Menu_Screenshots/7.%20Insert_Coin.png)
![Press 2P Button](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/Main_Menu_Screenshots/8.%20Press_2P.png)
![2P Gameplay](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/Main_Menu_Screenshots/9.%202P_Gameplay.png)

## Stage Clear
Once the final boss of a stage is defeated, a "Stage Clear" sign pops up, followed by a "Clear Bonus" that shows how many bonus balls each player has collected through the stage, getting +1000 points for each.

![Stage Clear](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/Stage_Clear/1.%20Stage_Clear.png)
![Clear Bonus](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/Stage_Clear/2.%20Clear_Bonus.png)
![Perfect Bonus](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/Stage_Clear/3.%20Perfect_Bonus.png)

If all 7 are collected it's a perfect bonus, and the player who got the most will receive some power ups. Afterwards, the players leave the stage in a white beam to the next, where the correspondent stage screen will appear. An exception for this is the Stage 7, where after defeating the stage boss and going through the "Stage Clear" procedure the player is taken through a tunnel to the game's final boss.

![Power Ups](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/Stage_Clear/4.%20Power_Up.png)
![Power Ups 2](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/Stage_Clear/5.%20Power_Up_2.png)
![Exit](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/Stage_Clear/6.%20Exit.png)

## Continue?
While playing, if there are two players and only one of them dies while out of extra lives, he will have an individual 10 second countdown (9->0, 0 included) while the other still plays, which prompts the dead player to join back. If a coin is used at any point after dying, he will revive with 2 extra lives, bonus firepower and the score restarted to 0. Running out of time will show a "Game Over" text for the dead player, but does not limit or affect the revival if it's used out of this time span.

![Continue](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/Continue_Screenshots/1.%20Individual_Continue.png)
![Revive](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/Continue_Screenshots/2.%20Revive_Bonus.png)
![GameOver](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/Continue_Screenshots/3.%20Individual_Game_Over.png)

When both players are dead and out of lives (or only one if playing alone), shortly after dying the game will freeze and display a large "CONTINUE?" text with a 10 second countdown below, which can be skipped by 1 second for every time you press the fire button. If a coin is used for the 1st or 2nd player, the game resumes with the player which button has been pressed with the reviving bonuses (unless it's the 2nd player joining for the first time).

![Continue](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/Continue_Screenshots/4.%20Continue.png)

## Game Over
If the large "CONTINUE?" timer reaches 0, the stage and game will both quit and a "GAME OVER" message will appear on screen. If a player has a score worth a position on the scoreboard, he will be able to write his initials on a menu before the scoreboard is shown. Then, the title screen loop starts again, specifically with the Visco Games screen followed by one of the 3 possible stages.

![Game_Over](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/Continue_Screenshots/5.%20Game_Over.png)
![Name_Insert](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/Continue_Screenshots/6.%20Name.png)
![Scoreboard](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/Continue_Screenshots/7.%20Top_10.png)

## Credits
After the last boss is defeated, the credits start to roll:

![Credits1](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/Credits/1.%20Andro_Dunos.png)
![Credits4](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/Credits/4.%20Character_Design.png)
![Credits7](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/Credits/7.%20Presented.png)
![Credits2](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/Credits/2.%20Directors.png)
![Credits5](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/Credits/5.%20Special_Thanks_1.png)
![Credits8](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/Credits/8.%20Next_Stage.png)
![Credits3](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/Credits/3.%20Programmer.png)
![Credits6](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/Credits/6.%20Special_Thanks_2.png)

(*Top to bottom, read column by column*)

After the credits end, the game starts over again from the first stage.

# HUD Analysis

![HUD1](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/HUD_Analysis/1.%20HUD.png)
![HUD2](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/HUD_Analysis/2.%20HUD.png)

* Power levels: There are 4 powers with a level counter each, higher level = stronger power.
1. Blue: Main weapon type.
2. Orange: Secondary weapon type.
3. Yellow: Automated seeking missiles.
4. Green: Shields positions and movements.
* Weapon: Charged special attack that deals lots of damage in an area and changes depending on the current "Type" equipped.

![HUD3](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/HUD_Analysis/3.%20HUD.png)
![HUD4](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/HUD_Analysis/4.%20HUD.png)

* Lives: Amount of times you can revive without using a credit.
* Game High-score: Highest score achieved in the game.
* Timer: Individual player death countdown.

![HUD5](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/HUD_Analysis/5.%20HUD.png)
![HUD6](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/HUD_Analysis/6.%20HUD.png)
![HUD7](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/HUD_Analysis/7.%20HUD.png)
![HUD8](https://raw.githubusercontent.com/ch0m5/Project_1/UI-Media/HUD_Analysis/8.%20HUD.png)

* Type: Each type is a different variance of powers.

- [ ] UI (15%):
- [x] Workflow of menus: attract player, high scores, end game, etc.
- [x] HUD Analysis: each area of the ingame UI explained.
- [ ] Spritesheet of all the UI elements: typos, buttons, bars, icons, etc.



Go [Back](https://github.com/ch0m5/Project_1/wiki)