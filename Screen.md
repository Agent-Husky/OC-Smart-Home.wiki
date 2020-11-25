# Edit the Networking Port
#### If you want to edit the communication port you can edit it by following these instructions.
1. Type `edit /home/Screen.lua`
2. Look for the variable called "Port"
3. Edit the number that is assigned to that Variable like "Port = 4"
4. Hit ctrl+s and ctrl+w

<br>
<br>
<br>

# Edit Text fields
#### If you want to change the displayed text, the position or the color of the text field you can edit it by following these instructions.
1. Type `edit /home/Screen.lua`
2. Look for the text field (button.draw) you want to edit
3. Edit the text field variables as listed below
4. Hit ctrl+s and ctrl+w
<br>

>button.draw(miny, minx, maxy, maxx, text, color, text2)

| variable       | function     | 
| -------------- | ------------- | 
| miny till maxx | coordinates of the Button | 
| text           | the displayed message |
| color          | [color](https://github.com/Agent-Husky/OC-Smart-Home/wiki/Edit-Buttons#opencomputers-color-table) in that the button will be displayed in |
| text2          | the message displayed in the second line <br> (can be left empty) |

<br>
<br>
<br>

# Edit Buttons
#### If you want to change the displayed text, the position or the color of the button you can edit it by following these instructions.
1. Type `edit /home/Screen.lua`
2. Look for the button you want to edit
3. Edit the button variables as listed [below](https://github.com/Agent-Husky/OC-Smart-Home/wiki/Edit-Buttons#normal-buttons)
4. Hit ctrl+s and ctrl+w
<br>

## Normal Buttons

>button.setTable(name, func, miny, minx, maxy, maxx, color)

| variable       | function     | 
| -------------- | ------------- | 
| name           | the displayed Text | 
| func           | the message your server recieves <br> (has to be the same on both)      |
| miny till maxx | coordinates of the Button      |
| color          | [color](https://github.com/Agent-Husky/OC-Smart-Home/wiki/Edit-Buttons#opencomputers-color-table) in that the button will be displayed in |

## Lightbuttons

>lightbutton.setTable(name,  func,  miny,  minx,  maxy,  maxx,  stateonsentence,  stateoffsentence,  color)

| variable       | function     | 
| -------------- | ------------- | 
| name           | the displayed Text | 
| func           | the message your server recieves <br> (has to be the same on both) |
| miny till maxx | coordinates of the Button |
| stateonsentence| the sentence your screen will print out <br> if that light is currently on <br> (has to include the question) |
| stateoffsentence| the sentence your screen will print out <br> if that light is currently off <br> (has to include the question) |
| color          | [color](https://github.com/Agent-Husky/OC-Smart-Home/wiki/Edit-Buttons#opencomputers-color-table) in that the button will be displayed in |

## Doorbuttons

>doorbutton.setTable(name,  door,  miny,  minx,  maxy,  maxx,  stateopensentence,  stateclosesentence,  color)

| variable       | function     | 
| -------------- | ------------- | 
| name           | the displayed Text | 
| door           | the message your server recieves <br> (has to be the same on both)      |
| miny till maxx | coordinates of the Button      |
| stateopensentence| the sentence your screen will print out <br> if that door is currently opened <br> (has to include the question) |
| stateclosesentence| the sentence your screen will print out <br> if that door is currently closed <br> (has to include the question) |
| color          | [color](https://github.com/Agent-Husky/OC-Smart-Home/wiki/Edit-Buttons#opencomputers-color-table) in that the button will be displayed in |
<br>

## OpenComputers Color Table

[![color table](https://github.com/Agent-Husky/OC-Smart-Home/blob/publish-code/.github/pictures/OC%20color%20Table.png)](https://github.com/Agent-Husky/OC-Smart-Home/blob/publish-code/.github/pictures/OC%20color%20Table.png)