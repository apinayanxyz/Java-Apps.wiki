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

![Initial Menu Screenshot](https://github.com/apinayanxyz/Java-Apps/blob/main/images/image.png)

#### Adding Songs

! [Add Screenshot]((https://github.com/apinayanxyz/Java-Apps/blob/main/images/Screenshot%202022-11-07%2012.32.41%20AM.png)

#### Removing Songs

#### Printing all songs

![Screenshot 2022-11-07 1.06.25 AM.png](https://github.com/apinayanxyz/Java-Apps/blob/main/images/Screenshot%202022-11-07%201.06.25%20AM.png)

#### Printing songs over a certain number of plays

![Screenshot 2022-11-07 1.09.37 AM.png](https://github.com/apinayanxyz/Java-Apps/blob/main/images/Screenshot%202022-11-07%201.09.37%20AM.png)

#### Printing songs from a specified year

!

#### Printing the top 10 songs

### Black Box Tests

#### Black Box Tests on Menu Choice

This test will be used to check if the choice given by the user will result in the correct output. Values from 1 to 7 should result in their specific methods being called while values below 1, above 8 and non-integer values should result in an error message.

| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Menu Choice | choice = 1 | Method Add Song Called | Method Add Song called | intended |
| Menu Choice | choice = 2 | Method Delete Song Called | Method Delete Song called | intended |
| Menu Choice | choice = 3 | Method Print All Song Called | Method Print All called | intended |
| Menu Choice | choice = 4 | Method Print Over Plays Called | Method Print Over Plays called | intended |
| Menu Choice | choice = 5 | Method Print By year Called | Method By year called | intended |
| Menu Choice | choice = 6 | Method Top10 Called | Method Top10 called | intended |
| Menu Choice | choice = 7 | Method Quit App Called | Method Quit App called | intended |
| Menu Choice | choice = 0 | Error Message | Error Message | Menu called again |
| Menu Choice | choice = 8 | Error Message | Error Message | Menu called again |
| Menu Choice | choice = "one" | Error Message | Error Message | Menu called again |

### Black Box Tests on Add Song
This test will be used to check if the provided input is of the right data type and if the user is happy with their result. The seconds provided should also not be over 59.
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
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Beginning of method | arraylist length>0 | moves on | moves on | ok |
| Beginning of method | arraylist length=0 | error message | error message | menu called again |
| Name input choice | choice="Existing song" | Song removed | Song removed | ok |
| Name input choice | choice="Non-Existing song" | Error message | Error message | ok |
| End of method | Automatic | Method startMenu called | Method startMenu called | ok |

### Black Box Tests on Print Songs
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Start of method | Automatic | Prints all songs | Prints all songs | ok |
| End of method | Automatic | Method startMenu called | Method startMenu called | ok |

### Black Box Tests on Print Songs Over a number of plays
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Play Input Choice | choice = 200 | Moves on | Moves on | ok |
| Play Input Choice | choice = "Number" | Error message | Error message | and repeats input |
| End of method | Automatic | Method startMenu called | Method startMenu called | ok |

### Black Box Tests on Print Songs from a year
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Year Input Choice | choice = 2010 | Moves on | Moves on | ok |
| Year Input Choice | choice = "Year" | Error message | Error message | and repeats input |
| End of method | Automatic | Method startMenu called | Method startMenu called | ok |

### Black Box Tests on Print Top 10 Songs
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Length check | Length =<10 | Prints all songs in order | Prints all songs in order | ok |
| Length check | Length >10 | Prints top 10 | Prints top 10 | ok |
| End of method | Automatic | Method startMenu called | Method startMenu called | ok |

## Evaluation
The student should add five limitations or useful extensions that could be added to the application

1. File Reader could be used
2. Print methods can all be put into 1 print method library that then shows the specific prints
3. If list was empty, print functions could be produce errors instead
