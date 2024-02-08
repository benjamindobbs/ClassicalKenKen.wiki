# Spreadsheet Integration
The spreadsheet is mostly only complicated because of the responsive grading stuff, the core functionality is actually pretty straight forward

## Spreadsheet Map
- Data Base
- Ranks
- Classes 
- Student Lookup
- Section Grading (Repeating) 

## Database
- Whenever a puzzle is completed a new row is appended with an epoch timestamp, the users email, and their game score

## Ranks
| Email                     | Average Score                                        | Rank                                        |
|---------------------------|------------------------------------------------------|---------------------------------------------|
| =unique(Scores(emailCol)) | =filter(Scores(scoreCol),Scores(emailCol) = emailCol | =vlookup(Average Score, Rank Lookup Table)  |

References this table:
| Rank Threshholds |         |      |            |           |
|:----------------:|:-------:|:----:|:----------:|:---------:|
| Size             | Guesses | Time | Difficulty | Score Min |
|                9 |      11 |   27 |          1 |        16 |
|               16 |      18 |   48 |          2 |        39 |
|               25 |      27 |   75 |          3 |        57 |
|               36 |      38 |  108 |          4 |        72 |
|               49 |      51 |  147 |          5 |        83 |
|               64 |      66 |  192 |          6 |        92 |

True rank is calculated in this sheet as well. True rank (or sub rank) determines the number of hints you receive. This number is Current Rank + Average Score / Next Rank Min Score. This is to find the percent towards the next rank. 

## Classes
This is information used in the grading tabs to modify variables for assignment total points, assignment min grade for submitted/non-submitted. It also contains the PowerSchool data for mailing list to get the student IDs for a given section

## Class Tab
This is where it gets a little whacky. 

This is the PowerSchool grading template for grade importing:
| Teacher Name:    | [Name Present on PowerSchool]   |       |
|------------------|---------------------------------|-------|
| Class:           | [Class Name in PowerSchool]     |       |
| Assignment Name: | =concatenate("Daily KenKen ",   |       |
| Due Date:        |                        2/8/2024 |       |
| Points Possible: | [=Max Score Var in Classes Tab] |       |
| Extra Points:    |                               0 |       |
| Score Type:      | POINTS                          |       |
| Student Num      | Student Name                    | Score |

To get the student number list I used this formula:
```
=transpose(arrayformula(regexextract(SPLIT(Classes!E2,";",true),"\d+")))
```
Where Classes!E2 referenced the mailing list copied from PowerSchool

To convert ID numbers to name I reference another sheet that has a lookup table for ID -> Name
```
=VLOOKUP(value(A9),'Student Lookup'!A1:B466,2,false)
```
To Calculate grade I do a bunch of garbage. Essentially, you find the max score within the selected day, divide that number by the half of min score threshold of their current rank. Then check in that score exceeds the teacher set variable for max score, if so set to max score; check in score exceeds min grade for a submission, if so set to min score, if no submissions were made that day set to hard floor, otherwise set to calculated grade. 

Here is the hell formula for this:
```
=ifna(IFS(MAX(FILTER(Scores!C:C,Scores!B:B=concat(A9,"@students.hartfordschools.org"),EPOCHTODATE(Scores!A:A,2)>B$4,EPOCHTODATE(Scores!A:A,2)<DATEVALUE(B$4)+1))/(vlookup(round(FILTER(Ranks!C:C,Ranks!A:A=CONCAT(A9,"@students.hartfordschools.org")),0),Ranks!J$6:K$11,2,true)/2)*B$5>B$5,B$5,MAX(FILTER(Scores!C:C,Scores!B:B=concat(A9,"@students.hartfordschools.org"),EPOCHTODATE(Scores!A:A,2)>B$4,EPOCHTODATE(Scores!A:A,2)<DATEVALUE(B$4)+1))/(vlookup(round(FILTER(Ranks!C:C,Ranks!A:A=CONCAT(A9,"@students.hartfordschools.org")),0),Ranks!J$6:K$11,2,true)/2)*B$5<=B$5*Classes!C$2,B$5*Classes!C$2,MAX(FILTER(Scores!C:C,Scores!B:B=concat(A9,"@students.hartfordschools.org"),EPOCHTODATE(Scores!A:A,2)>B$4,EPOCHTODATE(Scores!A:A,2)<DATEVALUE(B$4)+1))/(vlookup(round(FILTER(Ranks!C:C,Ranks!A:A=CONCAT(A9,"@students.hartfordschools.org")),0),Ranks!J$6:K$11,2,true)/2)*B$5>B$5*Classes!C$2,MAX(FILTER(Scores!C:C,Scores!B:B=concat(A9,"@students.hartfordschools.org"),EPOCHTODATE(Scores!A:A,2)>B$4,EPOCHTODATE(Scores!A:A,2)<DATEVALUE(B$4)+1))/(vlookup(round(FILTER(Ranks!C:C,Ranks!A:A=CONCAT(A9,"@students.hartfordschools.org")),0),Ranks!J$6:K$11,2,true)/2)*B$5),B$5*Classes!D$2)
```

