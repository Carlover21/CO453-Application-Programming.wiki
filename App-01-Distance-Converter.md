Welcome to the CO453-Application-Programming wiki!
# App01: Distance Converter
## Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example it will convert a distance measured in miles into the same distance measured in feet.

## User Requirements 
### Basic Features (45%)
The application should:-

1. Output a heading with the name of the application and the name of the programmer.
2. Input any valid distance measured in miles
3. Convert that distance into feet
4. Output the equivalent distance in feet
5. Input a distance in feet and convert it to miles     
6. Input a distance in miles and convert it to metres     

The input and output should accept numbers that include the decimal point.     
This app can use the fact that 1.0 miles is exactly 5280 feet.      
This app can use the fact that 1.0 miles contains 1609.34 metres     

### Advanced Features (75%)
To develop these advanced features the whole application needs to be refactored and needs to make use of a static library class in order to avoid a serious amount of code duplication.

The Application should:

 7. Prompt the user to select which unit to convert from (Miles, Feet or Metres)
 8. Prompt the user to select which unit to convert to (Miles, feet or Metres)
 9. Convert the from distance entered into the to distance using the selected units.
10. Output the distance in the to distance units.     
11. Output an error message when an invalid distance is entered
12. Output an error message when an invalid unit choice is entered

### Outstanding Features (>=85%)
Only one of the the following features is required to achieve an outstanding application

13. A Mobile Phone App version of the distance converter or
14. A console version that offers a choice of at least 6 different units of length 
([See Unit Converters](https://www.unitconverters.net/))

## UML Design
### Activity Diagram
*The student should replace this diagram with their own activity or use case diagram using a different colour other than blue.*
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01_ActivityDiagram.jpg)
### Class Diagram
*The student should add a Class diagram of their completed App01 here*

## Required Screen Shots
### Screen Shot 1 
![Screenshot (13)](https://user-images.githubusercontent.com/82425897/222986181-3c973c84-e910-472e-b9af-73fc0a69c486.png)



### Screen Shot 2 
![Screenshot (14)](https://user-images.githubusercontent.com/82425897/222986198-45252a6f-d1a2-4933-9f15-555416f16510.png)

### Screen Shot 3
![Screenshot (15)](https://user-images.githubusercontent.com/82425897/222986210-f4f48d50-7c6b-40c6-b116-c471c7f0cef8.png)

### Advanced features screenshot

added more choices in the input and output units

![Screenshot (14)](https://user-images.githubusercontent.com/82425897/222986952-66085d17-5f3f-4331-8bd0-80a35009782c.png)




### Valid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 2.0 | 10560 | 10560 | accurate  |
| 02 | Feet to Miles | feet = 10560 | 2.0 | 2.0 | accurate |
| 03 | Miles to Metres | metres = 2.0 | 3218.69 | 3218.69 | accurate |
| 04 | Metres to Miles | metres = 3218.69 | 2.0 | 2.0 | accurate |
| 05 | Metres to Feet | metres = 2.0 | 6.56168 | 6.56168 | accurate |
| 06 | Feet to Metres | feet = 6.56168 | 2.0 | 2.0 | accurate |

### Invalid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message & repeat| error message no repeat | almost accurate but no repeat |
| 02 | Invalid distance | miles = -50 | Error Message & repeat |  error message no repeat | almost accurate but no repeat |
| 03 | Invalid unit choice | choice = 55 | Error Message & & repeat | error message no repeat | almost accurate but no repeat |

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. As Mr.Derek our tutor was ill and the timing for nicks classes and our classes were not the same we didn't have the support that we needed to fix the issues with the code and we had online classes but it wasn't enough for understanding and fixing the issues as face to face classes are more effective 
