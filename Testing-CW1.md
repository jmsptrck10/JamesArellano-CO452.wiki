# CW1 Assessment: Testing by James Patrick Arellano

## Introduction
All of a song's information will be displayed in the app. There will be a title, artist, and a total number of plays for each song.

##  Main Feature

The application has the following features:

Add a new song to the list of songs
Remove a new song from the list of songs
Print a list of all the songs stored
Print a list of songs over a given number of plays

## Testing

### Main Menu
![test1](https://github.com/jmsptrck10/JamesArellano-CO452/blob/main/Friday10/images/Main%20Menu.png)
### Main Menu Print All Songs
![test2](https://github.com/jmsptrck10/JamesArellano-CO452/blob/main/Friday10/images/Print%20all%20songs%20menu.png)
### Add Song
![test3](https://github.com/jmsptrck10/JamesArellano-CO452/blob/main/Friday10/images/Add%20song.png)
### Delete Song
![test4](https://github.com/jmsptrck10/JamesArellano-CO452/blob/main/Friday10/images/Delete%20songs.png)
### Print Top Songs
![test5](https://github.com/jmsptrck10/JamesArellano-CO452/blob/main/Friday10/images/Top%20songs.png)
## Black Box Tests on Menu Choice

Test | Data | Expected Result | Actual Result | Comment
-- | -- | -- | -- | --
Menu Choice | choice = 1 | Add Song Called | Add Song called | ok
Menu Choice | choice = 2 | Delete Song Called | Delete Song called | ok
Menu Choice | choice = 3 | Print All Song Called | Print All called | ok
Menu Choice | choice = 4 | Print Pops Called | Print Pops called | ok
Menu Choice | choice = 5 | Quit App | Quit App | ok
Menu Choice | choice = 0 | Error Message | Error Message | and try again
Menu Choice | choice = 6 | Error Message | Error Message | and try again
Menu Choice | choice = "0" | Error Message | Error Message | and try again

## Black Box Tests on Add Song

Test | Data | Expected Result | Actual Result | Comment
-- | -- | -- | -- | --
Add Song | title="Through The Wire" artist="Kanye West" play count "366574" | Add Song Called | Add Song called | ok
Add Song | title="After Party" artist="Don Toliver" play count "265530237" | Add Song Called | Add Song called | ok
Add Song | title="Too Much" artist="Drake" play count "3159527" | Add Song Called | Add Song called | ok
Add Song | title="Too Comfortable" artist="Future" play count "1827423" | Add Song Called | Add Song called | ok
Add Song | title="It Was A Good Day" artist="Ice Cube" play count "52637438" | Add Song Called | Add Song called | ok
Add Song | title="Touch The Sky" artist="Kanye West" play count "449224" | Add Song Called | Add Song called | ok
Add Song | title="Money Trees" artist="Kendrick Lamar" play count "239606269" | Add Song Called | Add Song called | ok
Add Song | title="Poetic Justice" artist="Kendrick Lamar" play count "10099" | Add Song Called | Add Song called | ok
Add Song | title="Freestyle" artist="Lil Baby" play count "41528695" | Add Song Called | Add Song called | ok
Add Song | title="Jocelyn Flores" artist="XXXTENTACION" play count "1557614471" | Add Song Called | Add Song called | ok

## Black Box Tests on Remove Song
Test | Data | Expected Result | Actual Result | Comment
-- | -- | -- | -- | --
Remove Song | No. = 1 | Song 1 removed | Song 1 removed | ok
Remove Song | No. = 2 | Song 2 removed | Song 2 removed | ok
Remove Song | No. = 3 | Song 3 removed | Song 3 removed | ok
Remove Song | No. = 4 | Song 4 removed | Song 4 removed | ok
Remove Song | No. = 5 | Song 5 removed | Song 5 removed | ok
Remove Song | No. = 6 | Song 6 removed | Song 6 removed | ok
Remove Song | No. = 7 | Song 7 removed | Song 7 removed | ok
Remove Song | No. = 8 | Song 8 removed | Song 8 removed | ok
Remove Song | No. = 9 | Song 9 removed | Song 9 removed | ok
Remove Song | No. = 10 | Song 10 removed | Song 10 removed | ok

## Black Box Test on Print Songs
Test | Data | Expected Result | Actual Result | Comment
-- | -- | -- | -- | --
Print All | choice=3 | 10 Songs Printed | 10 Songs Printed | ok
Print Top Songs | plays = 0 | 10 Songs Printed | 10 Songs Printed | ok
Print Top Songs | plays = 1 | 10 Songs Printed | 10 Songs Printed | ok
Print Top Songs | plays = 1000000 | 7 Songs Printed | 7 Songs Printed | ok
Print Top Songs | plays = 10000000 | 5 Songs Printed | 5 Songs Printed | ok
Print Top Songs | plays = 1000000000 | 3 Songs Printed | 3 Songs Printed | ok
Print Top Songs | plays = 1000000000 | 3 Songs Printed | 3 Songs Printed | ok

# Evaluation
These are the  limitations or useful extensions that could be added to the application
1.	Would be improved by having a Graphical user interface.
2.	An extension that is able to print all the songs by play count, sorted in either ascending or descending order.
3.	Have an extension that can alphabetically sort the songs in alphabetical order when printing the song lists.
4.	It would be great if the user could print top songs numerous times based on their input of minimum play counts.



