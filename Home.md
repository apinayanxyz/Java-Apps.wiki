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

#### Removing Songs

#### Printing all songs

#### Printing songs over a certain number of plays

#### Printing songs from a specified year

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
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|

### Black Box Tests on Remove Song
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|

### Black Box Tests on Print Songs
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|

## Evaluation
The student should add five limitations or useful extensions that could be added to the application

1. Improvement, Extension or limitation
2. Improvement, Extension or limitation
3. Improvement, Extension or limitation
4. Improvement, Extension or limitation
5. Improvement, Extension or limitation

