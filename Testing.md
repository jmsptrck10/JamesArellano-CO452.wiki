# CW1 Assessment: Testing by James Patrick Arellano

## Introduction
The application will list the details for songs. Each song will contain the title, name of the artist, and play count.

##  Main Feature

The application has the following features:

Add a new song to the list of songs
Remove a new song from the list of songs
Print a list of all the songs stored
Print a list of songs over a given number of plays

## Testing

### Main Menu

### Main Menu Print All Songs

### Add Song

### Delete Song

### Print Top Songs

## Black Box Tests on Menu Choice
You need to test all the valid choices in the menu such as 1 to 5 and a values < 1 and > 5, and a value that is not a valid integer.
<html>
<body>
<!--StartFragment-->

Test | Data | Expected Result | Actual Result | Comment
-- | -- | -- | -- | --
Menu Choice | choice = 1 | Add Song Called | Add Song called | ok
Menu Choice | choice = 2 | Delete Song Called | Delete Song called | ok
Menu Choice | choice = 3 | Print All Song Called | Print All called | ok
Menu Choice | choice = 4 | Print Pops Called | Print Pops called | ok
Menu Choice | choice = 5 | Quit App | Quit App | ok
Menu Choice | choice = 0 | Error Message | Error Message | and try again
Menu Choice | choice = 6 | Error Message | Error Message | and try again
Menu Choice | choice = "one" | Error Message | Error Message | and try again

<!--EndFragment-->
</body>
</html>
