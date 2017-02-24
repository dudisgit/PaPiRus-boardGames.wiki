This area is a detail explanation on how to make and add games to the screen

## Files
When making a game you need to have two files, the python script to run the game in the "games" folder, and an icon for the game in the "gameIcons" folder. If you do not put a game icon the script will crash! The name and the python script have to be EXACTLY the same (apart from the extention)

A gameIcon has to be a PNG file with the size of 200x42 and will be the image displayed on the mainscreen before opening your game

If you are using additional media for your game, you will need to put it in a folder for your game and leave your python script outside of it so you can access media inside the folder. The main screen will only look in the "games" folder for python scripts and nothing else!

## Programming the game

# Structuring your class

Inside your python scripts you can do all you want but there has to be a class specifically named "Main".
This will be your class for your game where the events are called to

In the classes __init__ function, it will be called with 2 parameters. The first is the library for accessing the screen, and the second is a function to call if you want to exit the game. After that you NEED a function called "loop", this can do nothing if you want but its a function that gets called continuously for loops in your game.

# Draw using the screen module

To use any of these commands simply type whatever your paramiter name was for it in the __init__ function followed by a dot with the name of the function and its paramiters. The screen size is 200x96

button(index) - This returns true if button {index} is down on the screen

update() - Updates the screen with the changes you made when drawing

updateFull() - Updates the screen fully so you have no smudges appearing when running on the PI, call this a few times as possible since it takes a few seconds to update. Only call it when big changes happen or you want to clean the screen

rectangle(start_x, start_y, end_x, end_y, fill) - Draw a rectangle at the point [{start_x}, {start_y}] to the point [{end_x}, {end_y}], set fill to true or false depending if you want to make the rectangle filled or not

circle(centre_x, centre_y, radius, fill) - Draw a circle with the centre point [{centre_x}, {centre_y}] and a radius of {radius}, set fill to true or false depending on if you want to make the circle filled or not

line(start_x, start_y, end_x, end_y) - Draw a line from the point [{start_x}, {start_y}] to the point [{end_x}, {end_y}]

text(pos_x, pos_y, text) - Draw some text at the point [{pos_x}, {pos_y}] with the text of <text>

image(pos_x, pos_y, path) - Draw an image at the point [{pos_x>, <pos_y}] and the image path is {path}, This will open any image PIL likes to open, it will also convert it to black and white if there is any colour in it.

# Deal with events using the screen module

You can deal with button events in two ways with the module, button(index) or the binding way.

In the screen module there is a variable called downBind and upBind which you can access using a . on the first parameter in the __init__ function. They both are a list of 5 items (which correspond to which button you need to press), e.g. ``````````screen.downBind[0] = sayHello()`````````` This will call the function sayHello() when you press the first button

downBind will call functions as soon as the button is pressed down

upBind will call functions when a button is released

## Example program

``````````
#A very simple program to display which button you pressed
class Main():
    def __init__(self,game,exitGame):
        self.game = game #So we can access the game whenever we want
        game.downBind[0] = self.button1
        game.downBind[1] = self.button2
        game.downBind[2] = exitGame #Exits the game when the middle button is clicked
        game.downBind[3] = self.button3
        game.downBind[4] = self.button4
        self.displayText("Press any button")
        
    def displayText(self,text): #Updates the screen with the message <text>
        self.game.clear()
        self.game.text(0,0,text)
        self.game.update()
    def button1(self): #Button 1 was pressed
        self.displayText("Button 1 pressed")
    def button2(self): #Button 2 was pressed
        self.displayText("Button 2 pressed")
    #We exclude button 3 because it was used obove to exit the game when pressed
    def button4(self): #Button 4 was pressed
        self.displayText("Button 4 pressed")
    def button5(self): #Button 5 was pressed
        self.displayText("Button 5 pressed")
    def loop(self): #We still have to include "loop" even if it doesen't do anything!
        pass
``````````
