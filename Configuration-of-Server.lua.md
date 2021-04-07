# Edit important Variables
## Edit the Networking Port
#### If you want to edit the communication port you can edit it by following these instructions.
1. Type `edit /home/Serverconf.lua`
2. Look for the variable called `["Port"]`
3. Edit the number that is assigned to that Variable like `["Port"] = 4`
4. Hit ctrl+s and ctrl+w

## Edit the location of the logfile
#### If you want to edit the location of the logfile you can edit it by following these instructions.
1. Type `edit /home/Serverconf.lua`
2. Look for the variable called `["Logfile"]`
3. Edit the number that is assigned to that Variable like `["Logfile"] = "/home/log.txt"`
4. Hit ctrl+s and ctrl+w

## Edit the message the server displays while it is running
#### If you want to edit the serverrunningmessage you can edit it by following these instructions.
1. Type `edit /home/Serverconf.lua`
2. Look for the variable called `["Serverrunningmessage"]`
3. Edit the string that is assigned to that Variable like `["Serverrunningmessage"] = "The Server is currently running"`
4. Hit ctrl+s and ctrl+w

## Edit the log-messages
#### If you want to edit the log-messages you can edit it by following these instructions.
1. Type `edit /home/Serverconf.lua`
2. Look for the message you want to edit f.e. `Checklightmessage`
3. Edit the string that is assigned to that Variable like: <br>
  `["Checklightmessage"] = {"part of the message before the name of the device f.e. the kitchen light", "part of the message after the name of the device"}` <br>
4. Hit ctrl+s and ctrl+w

<br>
<br>
<br>

# Edit the devices

## Config of the lights
#### If you want to configure the lights you can do it by following these instructions.
1. Type `edit /home/Serverconf.lua`
2. Look for the table called `["Lights"]`
3. Edit the light variables as listed below
4. Hit ctrl+s and ctrl+w

[number from top to bottom] = {room, logname, side, color}

| variable       | function     | 
| -------------- | ------------- | 
| room           | the room or the name of the light (has to respond with the one sent by Screen.lua) | 
| logname        | the name of the device in the logmessages |
| side           | the redstone config for the side f.e. `sides.front` |
| color          | the redstone config for the color f.e. `colors.red` |

## Config of the doors
#### If you want to configure the doors you can do it by following these instructions.
1. Type `edit /home/Serverconf.lua`
2. Look for the table called `["Doors"]`
3. Edit the door variables as listed below
4. Hit ctrl+s and ctrl+w

[number from top to bottom] = {name, logname, side, color, pass}

| variable       | function     | 
| -------------- | ------------- | 
| name           | the name of the door (has to respond with the one sent by Screen.lua) | 
| logname        | the name of the device in the logmessages |
| side           | the redstone config for the side f.e. `sides.front` |
| color          | the redstone config for the color f.e. `colors.red` |
| pass           | the password for the door f.e. `"1234"` |

## Config of the garage door
#### If you want to configure the garage door you can do it by following these instructions.
1. Type `edit /home/Serverconf.lua`
2. Look for the table called `["Garage"]`
3. Look for the variable you want to edit f.e. `["Garageopenside"]` <br>
   (this program is made to work with command blocks)
4. Edit the value that is assigned to that Variable like `["Garageopenside"] = sides.left`
5. Hit ctrl+s and ctrl+w

## Config of the alarm
#### If you want to configure the alarm you can do it by following these instructions.
1. Type `edit /home/Serverconf.lua`
2. Look for the table called `["Alarm"]`
3. Look for the variable you want to edit f.e. `["Alarmenableside"]` <br>
   (this program is made to work with an alarm circuit that looks like [this](https://github.com/Agent-Husky/OC-Smart-Home/blob/publish-code/.github/pictures/alarm%20circuit.png))
4. Edit the value that is assigned to that Variable like `["Alarmenableside"] = sides.left`
5. Hit ctrl+s and ctrl+w

## Config of the passcodes
#### If you want to edit the passcodes for the alarm, the garage door and the lock house function you can do it by following these instructions.
1. Type `edit /home/Server.lua`
2. Look for the table called `["Passcodes"]`
3. Look for the passcode you want to edit f.e. `["Alarmpass"]`
4. Edit the string that is assigned to that Variable like `["Alarmpass"] = "1234"`
5. Hit ctrl+s and ctrl+w