# Ex02 Time Table
## Date:

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create an App inside the Django project.

### STEP 2
Create a static folder uder the created App and insert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html with the relevant attributes.

### STEP 4
Add rows using ```<tr>``` tag.

### STEP 5
Add your course schedule using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
```
<!DOCTYPE html>
<html>
<head>
    <title>Slot Timetable</title>
</head>

<body style="background-color: cyan;">

<center>

    <img src="sec-logo-01as.webp" width="1400">
    <br><br>

    <table border="3" cellspacing="5" cellpadding="10">

        <caption>
            <h3>Slot Timetable - SETHURAMAN (26017348)</h3>
        </caption>

        <tr align="center" bgcolor="orange">
            <th>Day/Time</th>
            <th>Monday</th>
            <th>Tuesday</th>
            <th>Wednesday</th>
            <th>Thursday</th>
            <th>Friday</th>
            <th>Saturday</th>
        </tr>

        <tr align="center">
            <th bgcolor="orange">8-10</th>
            <td bgcolor="red">C.E</td>
            <td bgcolor="red">C.E</td>
            <td bgcolor="green">FWAD</td>
            <td bgcolor="pink">Py</td>
            <td>Free Slot</td>
            <td bgcolor="green">FWAD</td>
        </tr>

        <tr align="center">
            <th bgcolor="orange">10-12</th>
            <td bgcolor="green">FWAD</td>
            <td bgcolor="green">FWAD</td>
            <td bgcolor="green">FWAD</td>
            <td colspan="2">Free Slot</td>
            <td bgcolor="red">C.E</td>
        </tr>

        <tr align="center">
            <th bgcolor="orange">12-1</th>
            <td colspan="6" bgcolor="brown">LUNCH</td>
        </tr>

        <tr align="center">
            <th bgcolor="orange">1-3</th>
            <td bgcolor="pink">Py</td>
            <td>Free Slot</td>
            <td bgcolor="silver">Mentor Meet</td>
            <td bgcolor="red">C.E</td>
            <td>Free Slot</td>
            <td bgcolor="pink">Py</td>
        </tr>

        <tr align="center">
            <th bgcolor="orange">3-5</th>
            <td bgcolor="pink">Py</td>
            <td colspan="3">Free Slot</td>
            <td bgcolor="pink">Py</td>
            <td>Free Slot</td>
        </tr>

    </table>

    <br><br>

    <table border="3" cellspacing="5" cellpadding="10">

        <tr bgcolor="orange" align="center">
            <th>S.No</th>
            <th>Subject Code</th>
            <th>Subject Name</th>
        </tr>

        <tr align="center">
            <td bgcolor="orange">1.</td>
            <td>19AI414</td>
            <td>Fundamentals of Web Application Development</td>
        </tr>

        <tr align="center">
            <td bgcolor="orange">2.</td>
            <td>19EN101</td>
            <td>Communicative English</td>
        </tr>

        <tr align="center">
            <td bgcolor="orange">3.</td>
            <td>19AI301</td>
            <td>Python Programming</td>
        </tr>

    </table>

</center>

</body>
</html>
```


## OUTPUT
<img width="1872" height="910" alt="Screenshot 2026-12-12 183738" src="https://github.com/user-attachments/assets/29310b00-e092-473e-bb05-61e4e6bdf62c" />



## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
