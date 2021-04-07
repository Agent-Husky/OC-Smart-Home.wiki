# Edit the Networking Port
#### If you want to edit the communication port you can edit it by following these instructions.
1. Type `edit /home/Screenconf.lua`
2. Look for the variable called `["Port"]`
3. Edit the number that is assigned to that Variable like `["Port"] = 4`
4. Hit ctrl+s and ctrl+w

<br>
<br>
<br>

# Edit the lights configuration
1. Type `edit /home/Screenconf.lua`
2. Look for the field `["lights"]`, there you can configure anything related to the lights program
3. Edit the variables as listed below
4. Hit ctrl+s and ctrl+w
<br>

## Buttons

[number from top to bottom] = {name, door, miny, minx, maxy, maxx, stateonsentence, stateoffsentence, color}

| variable       | function     | 
| -------------- | ------------- | 
| name           | the displayed Text | 
| func           | the message your server recieves <br> (has to be the same on both) |
| miny till maxx | coordinates of the Button |
| stateonsentence| the sentence your screen will print out <br> if that light is currently on <br> (has to include the question) |
| stateoffsentence| the sentence your screen will print out <br> if that light is currently off <br> (has to include the question) |
| color          | [color](https://github.com/Agent-Husky/OC-Smart-Home/wiki/Edit-Buttons#opencomputers-color-table) in that the button will be displayed in |

Example: [1] = {"Garage", "garage", 8, 4, 11, 17, "The light in the garage is turned on!", "The light in the garage is turned off!", 0x33DB00}

## Messages
If you want to edit the messages just change the sentences written in `""` (but dont change the stuff in `[""]`)

<br>
<br>
<br>

# Edit the door configuration
1. Type `edit /home/Screenconf.lua`
2. Look for the field `["doors"]`, there you can configure anything related to the doors program
3. Edit the variables as listed below
4. Hit ctrl+s and ctrl+w
<br>

## Buttons

[number from top to bottom] = {name, door, miny, minx, maxy, maxx, stateopensentence, stateclosesentence, color}

| variable       | function     | 
| -------------- | ------------- | 
| name           | the displayed Text | 
| door           | the message your server recieves <br> (has to be the same on both)      |
| miny till maxx | coordinates of the Button      |
| stateopensentence| the sentence your screen will print out <br> if that door is currently opened <br> (has to include the question) |
| stateclosesentence| the sentence your screen will print out <br> if that door is currently closed <br> (has to include the question) |
| color          | [color](https://github.com/Agent-Husky/OC-Smart-Home/wiki/Edit-Buttons#opencomputers-color-table) in that the button will be displayed in |

Example: [1] = {"Front Door", "front door", 8, 15, 11, 38, "The front door is open!", "The front door is closed!", 0x33DB00}

## Messages
If you want to edit the messages just change the sentences written in `""` (but dont change the stuff in `[""]`)

<br>
<br>
<br>

# Edit the alarm configuration
1. Type `edit /home/Screenconf.lua`
2. Look for the field `["alarm"]`, there you can configure anything related to the alarm program
3. Edit the variables as listed below
4. Hit ctrl+s and ctrl+w
<br>

## Buttons

[action] = {name, func, miny, minx, maxy, maxx, color, checksentence}

| variable       | function     | 
| -------------- | ------------- | 
| name           | the displayed Text | 
| func           | the message your server recieves <br> (has to be the same on both)      |
| miny till maxx | coordinates of the Button      |
| color          | [color](https://github.com/Agent-Husky/OC-Smart-Home/wiki/Edit-Buttons#opencomputers-color-table) in that the button will be displayed in |
| checksentence  | the message displayed when the server performed the action |

Example: `["reset"] = {"Reset Alarm", "reset alarm", 12, 17, 15, 39, 0x33DB00, "The Alarm was reset!"}`

## Messages
If you want to edit the messages just change the sentences written in `""` (but dont change the stuff in `[""]`)

<br>
<br>
<br>

## OpenComputers Color Table

[![color table](https://github.com/Agent-Husky/OC-Smart-Home/blob/publish-code/.github/pictures/OC%20color%20Table.png)](https://github.com/Agent-Husky/OC-Smart-Home/blob/publish-code/.github/pictures/OC%20color%20Table.png)