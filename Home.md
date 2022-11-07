# CW1 Assessment

## Introduction
This program will emulate the main feature of a music streaming service, allowing the user to store a list of songs. The list will contain the song's name, it's artist and its current number of plays.
  
## Main Features
The application has the following main features:
1. Add a new song to the list of songs
2. Remove a new song from the list of songs
3. Print a list of all the songs stored
4. Print a list of songs over a given number of plays
5. Allow the user to close the application

## Additional Features
Additional features have been added to help the program emulate the features of most music streaming services more accurately.
1. Print songs that were released in a certain year
2. Print the top 10 songs by their number of plays

## Testing

### Screenshot of features

#### Main Menu

![Screenshot 2022-11-07 12.11.52 PM.png](https://github.com/apinayanxyz/Java-Apps/blob/main/images/Screenshot%202022-11-07%2012.11.52%20PM.png)

#### Adding Songs

![Screenshot 2022-11-07 12.16.50 PM.png](https://github.com/apinayanxyz/Java-Apps/blob/main/images/Screenshot%202022-11-07%2012.16.50%20PM.png)

#### Removing Songs

![Screenshot 2022-11-07 12.23.09 PM.png](https://github.com/apinayanxyz/Java-Apps/blob/main/images/Screenshot%202022-11-07%2012.23.09%20PM.png)

#### Printing all songs

![Screenshot 2022-11-07 12.27.40 PM.png](https://github.com/apinayanxyz/Java-Apps/blob/main/images/Screenshot%202022-11-07%2012.27.40%20PM.png)

#### Printing songs over a certain number of plays

![Screenshot 2022-11-07 12.25.09 PM.png](https://github.com/apinayanxyz/Java-Apps/blob/main/images/Screenshot%202022-11-07%2012.25.09%20PM.png)

#### Printing songs from a specified year

![Screenshot 2022-11-07 12.31.31 PM.png](https://github.com/apinayanxyz/Java-Apps/blob/main/images/Screenshot%202022-11-07%2012.31.31%20PM.png)

#### Printing the top 10 songs

![Screenshot 2022-11-07 12.39.18 PM.png](https://github.com/apinayanxyz/Java-Apps/blob/main/images/Screenshot%202022-11-07%2012.39.18%20PM.png)

### Black Box Tests
#### Data used for tests

Below are the main 10 songs that were used during the testing of these methods.

Format: Song Title, Artist Name, Plays, Year of Release, Minutes, Seconds

| Did you see the sunrise? | Chogakusei | 145602 | 2022 | 3 | 43 |
| Welcome to the Black Parade | My Chemical Romance | 582013499 | 2006 | 5 | 11 |
| The Ghost Show | Arai Tasuku | 9380 | 2022 | 4 | 54 |
| Happier Than Ever | Billie Eilish | 824758798 | 2021 | 5 | 58 |
| Photograph | Ed Sheeran | 1995299615 | 2014 | 4 | 18 |
| Shivers | Ed Sheeran | 1004216748 | 2021 | 3 | 27 |
| Glimpse of Us | Joji | 597247251 | 2022 | 3 | 53 |
| I'll Be Good | James Young | 181015008 | 2017 | 4 | 07 |
| Nascence | Austin Wintory | 15635781 | 2012 | 1 | 46 |
| Threshold | Austin Wintory | 4921553 | 2012 | 6 | 05 |

#### Black Box Tests on Menu Choice

This test will be used to check if the choice given by the user will result in the correct output. Values from 1 to 7 should result in their specific methods being called while values below 1, above 8 and non-integer values should result in an error message.

| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Menu Choice | choice = 1 | Method Add Song Called | Method Add Song called | intended |
| Menu Choice | choice = 2 | Method Delete Song Called | Method Delete Song called | intended |
| Menu Choice | choice = 3 | Method Print All Song Called | Method Print All called | intended |
| Menu Choice | choice = 4 | Method Print Over Plays Called | Method Print Over Plays called | intended |
| Menu Choice | choice = 6 | Method Print By year Called | Method By year called | intended |
| Menu Choice | choice = 5 | Method Top10 Called | Method Top10 called | intended |
| Menu Choice | choice = 7 | Method Quit App Called | Method Quit App called | intended |
| Menu Choice | choice = 0 | Error Message | Error Message | Menu called again |
| Menu Choice | choice = 8 | Error Message | Error Message | Menu called again |
| Menu Choice | choice = "one" | Error Message | Error Message | Menu called again |

### Black Box Tests on Add Song

This test will be used to check if the provided input is of the right data type and if the user is happy with their result. The seconds provided should also not be over 60. This will also check if the program returns to the menu

| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Play Input Choice | choice = 10000 | Moves on | Moves on | ok |
| Play Input Choice | choice = "Letters" | Error message | Error message | and repeats input |
| Year Input Choice | choice = 1200 | Moves on | Moves on | ok |
| Year Input Choice | choice = "Letters" | Error message | Error message | and repeats input |
| Minute Input Choice | choice = 4 | Moves on | Moves on | ok |
| Minute Input Choice | choice = "Letters" | Error message | Error message | and repeats input |
| Second Input Choice | choice = 50 | Moves on | Moves on | ok |
| Second Input Choice | choice = "Letters" | Error message | Error message | and repeats input |
| Second Input Choice | choice = 70 | Repeat input | Repeat input | ok |
| If sure Choice | choice="yes" | Song added to list | Song added to list | ok |
| If sure Choice | choice="no" | Song not added to list | Song not  added to list | repeats add |
| If sure Choice | choice="random" | Song not added to list | Song not  added to list | repeats add and error message |
| End of method | Automatic | Method startMenu called | Method startMenu called | ok |

### Black Box Tests on Remove Song

This test will be used to check if the program still tries to remove values even when the list is empty, and check if the program outputs the correct response when an existing song is given, resulting in it being removed, and a song that doesn't exits, which should produce an error message. This will also show if the program returns to the menu.

| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Beginning of method | arraylist length>0 | moves on | moves on | ok |
| Beginning of method | arraylist length=0 | error message | error message | menu called again |
| Name input choice | choice="Existing song" | Song removed | Song removed | ok |
| Name input choice | choice="Non-Existing song" | Error message | Error message | ok |
| End of method | Automatic | Method startMenu called | Method startMenu called | ok |

### Black Box Tests on Print Songs

This test will be used to see if the programs output all values stored in the list, regardless of its size, and see if the program returns to the main menu.

| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Start of method | Automatic | Prints all songs | Prints all songs | ok |
| Output | songList = 3 | Outputs all songs | Outputs all songs | ok |
| Output | songList <= 10 | Outputs all songs | Outputs all songs | ok |
| Output | songList > 15 | Outputs all songs | Outputs all songs | ok |
| End of method | Automatic | Method startMenu called | Method startMenu called | ok |

### Black Box Tests on Print Songs Over a number of plays

This test will be used to check if the value inputted by the user is valid. Integer values should continue the program while non integer values cause the program to ask for the input again. The method should also print all songs that follow the condition, regardless of size, and send the user to the main menu.

| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Play Input Choice | choice = 200 | Moves on | Moves on | ok |
| Play Input Choice | choice = "Number" | Error message | Error message | and repeats input |
| Output | songList = 3 | Outputs all songs that follow condition | Outputs all songs that follow condition | ok |
| Output | songList <= 10 | Outputs all songs that follow condition | Outputs all songs that follow condition | ok |
| Output | songList > 15 | Outputs all songs that follow condition | Outputs all songs that follow condition | ok |
| End of method | Automatic | Method startMenu called | Method startMenu called | ok |

### Black Box Tests on Print Songs from a year

This test will be similar to the one done for printing over a certain number of plays, checking if the user input is valid and outputting all songs, regardless of size. This should also return the user to the main menu.

| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Year Input Choice | choice = 2010 | Moves on | Moves on | ok |
| Year Input Choice | choice = "Year" | Error message | Error message | and repeats input |
| Output | songList = 3 | Outputs all songs that follow condition | Outputs all songs that follow condition | ok |
| Output | songList <= 10 | Outputs all songs that follow condition | Outputs all songs that follow condition | ok |
| Output | songList > 15 | Outputs all songs that follow condition | Outputs all songs that follow condition | ok |
| End of method | Automatic | Method startMenu called | Method startMenu called | ok |

### Black Box Tests on Print Top 10 Songs

This test will be used to see if the method sorts the items and outputs the top songs, and outputs the correct amount of songs depending on its length. If the list is greater than 10, the list should output the top 10. If less than or equal to 10, the list should output all values in descending order.

| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Length check | Length =<10 | Prints all songs in order | Prints all songs in order | ok |
| Length check | Length >10 | Prints top 10 | Prints top 10 | ok |
| Order of items | songList | Items should be printed in the correct order | Items are printed in the correct order | ok |
| End of method | Automatic | Method startMenu called | Method startMenu called | ok |

## Evaluation

###Possible extensions
Below are a list of items that could have been implemented to help the code be more streamlined or easier top use.
1. File Reader could be used
2. Print methods can all be put into 1 print method library that then shows the specific prints
3. If list was empty, print functions could be produce errors instead
