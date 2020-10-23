# Edit Buttons
#### If you want to change the displayed text, the position or the color of the button you can edit it by following these instructions.
1. Type `edit ...`
2. Look for the button you want to edit
3. Edit the button variables as listed [below](https://github.com/Agent-Husky/OC-Smart-Home/wiki/Edit-Buttons#normal-buttons)
4. Hit ctrl+s and ctrl+w

## Normal Buttons

>button.setTable(name, func, miny, minx, maxy, maxx, color)

| variable       | function     | 
| -------------- | ------------- | 
| name           | the displayed Text | 
| func           | the message your server recieves <br> (has to be the same on both)      |
| miny till maxx | coordinates of the Button      |
| color          | [color](https://github.com/Agent-Husky/OC-Smart-Home/blob/publish-code/.github/pictures/OC%20color%20Table.png) in that the button will be displayed in |

## Lightbuttons

>lightbutton.setTable(name,  func,  miny,  minx,  maxy,  maxx,  stateonsentence,  stateoffsentence,  color)

| variable       | function     | 
| -------------- | ------------- | 
| name           | the displayed Text | 
| func           | the message your server recieves <br> (has to be the same on both) |
| miny till maxx | coordinates of the Button |
| stateonsentence| the sentence your screen will print out <br> if that light is currently on <br> (has to include the question) |
| stateoffsentence| the sentence your screen will print out <br> if that light is currently off <br> (has to include the question) |
| color          | [color](https://github.com/Agent-Husky/OC-Smart-Home/blob/publish-code/.github/pictures/OC%20color%20Table.png) in that the button will be displayed in |

## Doorbuttons

>doorbutton.setTable(name,  door,  miny,  minx,  maxy,  maxx,  stateopensentence,  stateclosesentence,  color)

| variable       | function     | 
| -------------- | ------------- | 
| name           | the displayed Text | 
| door           | the message your server recieves <br> (has to be the same on both)      |
| miny till maxx | coordinates of the Button      |
| stateopensentence| the sentence your screen will print out <br> if that door is currently opened <br> (has to include the question) |
| stateclosesentence| the sentence your screen will print out <br> if that door is currently closed <br> (has to include the question) |
| color          | [color](https://github.com/Agent-Husky/OC-Smart-Home/blob/publish-code/.github/pictures/OC%20color%20Table.png) in that the button will be displayed in |

## OpenComputers Color Table

[![color table](https://github.com/Agent-Husky/OC-Smart-Home/blob/publish-code/.github/pictures/OC%20color%20Table.png)](https://github.com/Agent-Husky/OC-Smart-Home/blob/publish-code/.github/pictures/OC%20color%20Table.png)