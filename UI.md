# UI

## Workflow of menus
### Intro
When join the game, in the screen, a ninja is looking left and right in the center of the video.Afterwards, the name of the game (忍) will come to the middle and upper part in a swirling animation. At this time, the first screen is completed. In this screen, there are two The company's logo (SEGA) and the year the game was produced.

There will always be a prompt in the center of the screen asking the player to insert coins, if the player does not insert coinsand, will start playing the screen in the game(Player can also insert coins when playing videos).

If the video is finished playing and the player has not invested coins, it will be played again until the player inserts coins.
![Principal](https://user-images.githubusercontent.com/92087408/222180649-c757b2f7-bb58-4832-ac32-c0619d3c96f5.PNG)

![Modo1](https://user-images.githubusercontent.com/92087408/222188639-5d013434-5c00-4c5f-a285-cae0c024dc64.PNG)

![Modo2](https://user-images.githubusercontent.com/92087408/222188659-1c62ecdd-206d-4632-a0f1-1011b1929594.PNG)

### End game
After the player dies three times, two options will appear in the video center, a coin prompt and a time countdown, the two options are [1->continue playing], [2->end game], when the countdown ends, the player still If no choice is made, it will automatically choose to end the game.
![Select option](https://user-images.githubusercontent.com/92087408/222195302-0d5c284d-d0f4-45d3-bd80-beb7f0eb13a4.PNG)

When the player chooses to end the game, the player is asked to choose his own name.

Next to the two sides of this page, there are 3 types of icons, these are the player's skills, nine are in a column, and each icon will become another icon according to the time.
At the top of the middle, the left side is the displayed information, the right side is the player's information, the top one is the score obtained, the middle one is the name the player chooses to input, and the bottom one is the remaining time for entering the name.

Below the middle is the keyboard. Players can choose different letters to form their own names. The middle of the 9 shurikens is the currently selected letter or symbol.

![End](https://user-images.githubusercontent.com/92087408/222197965-1467ce09-cdf9-4bbd-9958-9d1880cea4f3.PNG)


### High scores
There are also icons on both sides of the high score, the name of the game (shinobi) is written on the top, in white and red fonts blink toggle, and the row below it is the information name of each column, in green fonts. Below is the leaderboard, the first place is in red font to highlight the position of the first place

![High Score](https://user-images.githubusercontent.com/92087408/222188672-11444e1d-bf20-4296-9dd9-e0633c3b1bbe.PNG)



## HUD Analysis
HUD Analysis is the method of conveying information about the user interface to the player Most of them are static.

In the shinobi game, the upper left corner is the player [Display 1P], and the number of resurrection chances left below him will be displayed as the player's character avatar. If not, it will be the last time. The number of resurrections will be changed according to the coins thrown. The score on the right of the player is the player's score [display 0 at the beginning of the game], the right of the score is the highest Hihg Score [H1 100000], and next to it is the second player and his score [display 2P] [display 0 at the beginning of the game] , below 2P is the number of his resurrection.
The lower left corner is the task that the player needs to do, rescue the npc, if there are four npc avatars, it means that there are still four npc to be rescued, the lower right corner is the remaining time and skills, different skills will have different patterns.

![捕获4](https://user-images.githubusercontent.com/92087408/222772347-75b2c1e2-d498-418e-b8de-74a456c87a4a.PNG)

## Spritesheet of all the UI elements
### Font
The way we get the Spritesheet is to go to the emulator and press F4 to get the desired font, then go to photoshop to remove the background color, and then remove the color other than the font.
Finally, use the software to export each font individually as a picture.
According to our needs, we have obtained five color fonts, and some color fonts that we cannot obtain from the simulator.

![捕获](https://user-images.githubusercontent.com/92087408/222560129-ef216b50-229c-4c10-81f7-87107259bf5d.PNG)
![捕获2](https://user-images.githubusercontent.com/92087408/222561148-4f406395-51ec-4cb3-9d95-5a0aaf8d8796.PNG)
![捕获3](https://user-images.githubusercontent.com/92087408/222561669-55fe9fff-6b8d-4f7c-83a4-e04dfb4010d7.PNG)

Font color display:


![Rojo1V_85](https://user-images.githubusercontent.com/92087408/222908690-63a1b2f7-ee3a-4d82-8d78-b573cf025752.png)
![Rojo1V_66](https://user-images.githubusercontent.com/92087408/222908757-4aebb756-b4d0-4817-8ddd-a648d60dc33b.png)
![Rojo1V_65](https://user-images.githubusercontent.com/92087408/222910146-59be8e9d-2e55-4178-9f77-6d1490611fa8.png)
![Azul1_61](https://user-images.githubusercontent.com/92087408/222908938-481c2e0a-ee54-477f-9585-c37ceeab4d1e.png)
![Azul1_60](https://user-images.githubusercontent.com/92087408/222909456-2217b0ae-3811-495c-b039-050f444e0e1f.png)
![Ama1_75](https://user-images.githubusercontent.com/92087408/222909556-781030b5-4834-479d-88c6-47e6e53b61a2.png)
![Nar1_65](https://user-images.githubusercontent.com/92087408/222909611-24d99c2e-4bed-4321-bb7d-546adb3f9c27.png)



The following are some fonts that can only be obtained because the corresponding colors cannot be found.




![High ScoreFont_0](https://user-images.githubusercontent.com/92087408/222907053-4f509b24-804a-4170-8a56-ecbadd5c01bf.png)





![Azul1_100](https://user-images.githubusercontent.com/92087408/222907063-2f1df661-b6b0-43fb-8265-304f5fb6382a.png)
![Azul1_101](https://user-images.githubusercontent.com/92087408/222907065-17cf5bf0-992b-4ea8-89f0-3e97b3b02d3d.png)
![Azul1_102](https://user-images.githubusercontent.com/92087408/222907066-c8d98200-2353-4b48-9660-db9dd9ed460f.png)
![Azul1_103](https://user-images.githubusercontent.com/92087408/222907068-dfe38e78-9f52-4d48-b5e8-c874b5ebd5e2.png)
![Azul1_99](https://user-images.githubusercontent.com/92087408/222907069-4bdb9399-0b6c-4a7d-8a99-eb1e74059792.png)



### Cutscene
When the player enters the game or completes the current task and enters the next scene, the Cutscene will appear, and the Cutscene will change as the game progresses.

Cutscene is a wanted warrant. In the upper left corner of the picture is a picture of the boss, next to his file number and name, and a map below. The map has several squares. Each red represents the completed area, and the yellow represents the area that has not yet been reached. Flashing red and white represent the regions that need to pass through now. When the boss is successfully defeated, an orange seal (済) will be stamped on the upper left of the wanted notice.


When entering the game(red and white flashing).


![AlNivel1_Rojo_0](https://user-images.githubusercontent.com/92087408/222904630-cb266cdb-a6a6-472f-8f60-f3562dc76e59.png)
![AlNivel1_Blanco_0](https://user-images.githubusercontent.com/92087408/222904596-b67d7f73-baf1-48e2-8416-65c822d86581.png)



When the first level is completed, enter the second level(red and white flashing).



![AlNivel2_Rojo_0](https://user-images.githubusercontent.com/92087408/222904707-2082fb67-b6a0-46d9-bab7-f25f142e8ef7.png)
![AlNivel2_Blanco_0](https://user-images.githubusercontent.com/92087408/222904708-9ec4d7e1-5eed-4955-8e70-501c2e8215fc.png)


When the second level is completed, enter the third level(red and white flashing).



![AlJefe_Rojo_0](https://user-images.githubusercontent.com/92087408/222904750-8c7a6d36-4a42-4d24-9453-4ced545b9eba.png)
![AlJefe_Blanco_0](https://user-images.githubusercontent.com/92087408/222904747-8d38c7b4-80de-4955-b75a-45bec36a49b6.png)


When defeating the boss.


![JefeDerrotado_0](https://user-images.githubusercontent.com/92087408/222904813-a9c3c272-05e7-4f2f-a498-da768d621777.png)


 
### Icons
Our character has three skills, each of which cleans up enemies that appear on the screen.
<table>
<th>Skill</th>
<td>

![Verde](https://user-images.githubusercontent.com/92087408/222907659-eded802a-e974-4674-9aa5-bd8b7617fb90.png)


</td>

<td>

![Azul](https://user-images.githubusercontent.com/92087408/222907665-1359474f-6bf2-444b-9b53-27181f6f6feb.png)


</td>

<td>


![Rojo](https://user-images.githubusercontent.com/92087408/222907675-c2f6cb6c-b139-4f75-a4b1-cbd81d00baa8.png)


</td>




<table>
<th>Points</th>
<td>

![bonues-200](https://user-images.githubusercontent.com/92087408/222776866-14ca2c69-5cfb-45e5-9575-396bd903e438.png)

</td>

<td>

![bonues-500](https://user-images.githubusercontent.com/92087408/222776884-792a5750-6194-42a1-ac56-88ff266bb40a.png)

</td>

<td>

![bonus_1000](https://user-images.githubusercontent.com/92087408/222777234-5e7c6aa0-e556-45ee-907c-a6f684d2c88b.png)

</td>

When rescuing hostages, you will get a lot of points, and it will appear in the following forms.



<table>
<th>Go</th>
<td>

![go](https://user-images.githubusercontent.com/92087408/222778072-23d17c49-9101-4157-af8e-10773d05fb95.png)

</td>

When the player completes the task of this level, a icon of "Go" will appear to tell the player that they can enter the next level.



<table>
<th>Pow</th>

<td>

![pow](https://user-images.githubusercontent.com/92087408/222778089-4c19987e-6417-4cae-a520-6a1832d2328d.png)

</td>

When rescuing some hostages, the character will get a weapon upgrade. When the character gets this privilege, the following icon will appear.


<table>
<th>Player life</th>

<td>


![vida](https://user-images.githubusercontent.com/92087408/222907688-9a1bed9e-379d-49a1-a0af-2976f3b5bd53.png)



</td>

This icon represents the number of remaining resurrections of the player, and it appears below 1P or 2P. If there is no such icon, it means that the current life is the last time.



<table>
<th>Hostage</th>

<td>

![rescate](https://user-images.githubusercontent.com/92087408/222907695-2c5f0e3b-40d1-472a-82e2-077ae1c1924f.png)



</td>

This indicates the remaining hostages that need to be rescued, which appear on the lower right. If there are four such icons, it means that there are still four hostages to be rescued.



<table>
<th>Boss</th>

<td>


![Azul1_103](https://user-images.githubusercontent.com/92087408/222907787-3877e049-1546-4ffc-b787-55204c23b4e0.png)
![Azul1_102](https://user-images.githubusercontent.com/92087408/222907792-97d2201b-fdf0-4895-8f23-3c84deb46fa3.png)
![Azul1_101](https://user-images.githubusercontent.com/92087408/222907794-fe9573cf-d5ad-4dd0-a4a5-c42c9a6fbe7e.png)
![Azul1_101](https://user-images.githubusercontent.com/92087408/222907796-8ece05d6-95a7-4394-b83a-ed308b759805.png)
&nbsp;
![Azul1_100](https://user-images.githubusercontent.com/92087408/222907834-44c6775f-211d-4f90-9b20-df72838aab71.png)
![Azul1_102](https://user-images.githubusercontent.com/92087408/222907838-0a301ca7-d151-49cd-981c-15c1b0c54c76.png)
![Azul1_99](https://user-images.githubusercontent.com/92087408/222907842-e39eb447-b0ca-4347-a3bd-1f6b91de9cb7.png)

</td>

This font will appear when Boss appears.



<table>
<th>Boss life</th>
<td>

![Azul1_98](https://user-images.githubusercontent.com/92087408/222907856-6504e068-8667-452e-8c05-d2ec0d635f73.png)


</td>


When the Boss appears, the Boss HP will be displayed. When the player attacks the Boss until the icon disappears, it means that the Boss has been defeated.