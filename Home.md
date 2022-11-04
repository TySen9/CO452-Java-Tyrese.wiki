Welcome to the CO452-Java-Tyrese wiki!
# CW1 Assessment: CW1 Testing by Tyrese Senior

## Introduction
This wiki page was created to test out code created for coursework 1. It will demonstrate, explain all elements of the methods used including the classes.
Please remember if you do not show evidence of testing in this page then you will not get marks for any code that has not been tested.

## Song List App
This is a basic application that will mimic features of music streaming software such as Spotify. It has the functions to store song objects in a list. With each object being able to store the artist's name, their song and the amount of current plays that song has. 
  
## Main Features
The main features of this application are:
1. Adding a new song to a list of songs
2. Removing a song from the list of songs
3. Printing the entire list of songs
4. Printing out songs above a certain number of plays

## Testing

_Screenshots of testing._

### Main Menu
![Main Menu Screenshot](https://github.com/TySen9/CO452-Java-Tyrese/blob/main/images/MainMenu.PNG)

### Print All Songs
![Print All Songs Screenshot](https://github.com/TySen9/CO452-Java-Tyrese/blob/main/images/PrintAllSongs.PNG)

### Add Song
![Add Song Screenshot](https://github.com/TySen9/CO452-Java-Tyrese/blob/main/images/AddSongs.PNG)

### Delete Song
![Delete Song Screenshot](https://github.com/TySen9/CO452-Java-Tyrese/blob/main/images/DeleteSongs.PNG)

### Print Top Songs
![Print Top Songs Screenshot](https://github.com/TySen9/CO452-Java-Tyrese/blob/main/images/PrintTopSongs.PNG)

### Quit Menu
![Quit Menu Screenshot](https://github.com/TySen9/CO452-Java-Tyrese/blob/main/images/QuitingMenu.PNG)

### Black Box Tests for the Menu

| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Menu Choice | choice = 1 | Add Song Called | Add Song called | ok |
| Menu Choice | choice = 2 | Delete Song Called | Delete Song called | ok |
| Menu Choice | choice = 3 | Print Songs Called | Print All called | ok |
| Menu Choice | choice = 4 | Print top songs Called | Print Pops called | ok |
| Menu Choice | choice = 5 | Quit App | Repeats Menu | input must be made again to quit |
| Menu Choice | choice = 0 | Error Message | No Message | Displays Menu and tries again |
| Menu Choice | choice = 6 | Error Message | No Message | Displays Menu and tries again |
| Menu Choice | choice = "five" | Error Message | Error Message | Displays Menu and tries again |

### Black Box Tests on Add Song
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Add Song | title="title"<br/>artist="artist"<br/>playcount=69892 | Song added | Adds new song | ok |

### Black Box Tests on Delete Song
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Remove Song | song = deleteconfirm | Song name the same as what is held within deleteconfirm is deleted | Song Deleted  | ok |
| Remove Song | song = 33  | Error Message | Error Message and displays menu | Takes back to main menu |

### Black Box Tests on Print Songs
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Print All | choice=3 | All current Songs Printed | Prints all songs from list  | ok |
| Print Top Songs | plays = 60,000,000 | 5 Songs Printed |  Prints the songs above 60,000,000 |  ok |
| Print Top Songs | plays = 0 | 10 Songs Printed | Prints all songs | ok |
| Print Top Songs | plays = 2,000,000,000 | 0 Songs Printed | 0 Songs Printed  | ok |

## Evaluation

There are a few addition that I have noticed that would improve this console application more.

1. Adding a unique identifier and allow for sorting and an easier time deleting songs.
2. With a unique identifier you can then implement a proper way to display the top 5 songs. 
3. A limitation to this application is that it doesn't save songs that were input while used and keep them in that list.
4. Another limitation to this is that it does not all close correctly and I would have made it so it closes properly and have the correct errors on all methods.
5. Another improvement that could be made is for the application to draw top songs from the real top charts and it could always update to be accurate to those.