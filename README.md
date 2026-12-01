# Ex03 Time Table
## Date:01/12/2026
## Ref.no:26012582
## Name:YUVARAJ C

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create a static folder and inert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html.

### STEP 4
Add header row using ```<th>``` tag.

### STEP 5
Add your timetable using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
```

<html>
<head>
    <title>College Time Table</title>
</head>

<body>

<center>
    <img src="/static/logo.png" height="100" width="540">
</center>

<br>

<table align="center" width="90%" cellspacing="2"
cellpadding="10" border="5" bgcolor="cyan">

<caption><b>COLLEGE TIME TABLE - AIML</b></caption>

<tr align="center" bgcolor="yellow">
    <th>Day</th>
    <th>Time</th>
    <th>Course</th>
</tr>

<!-- Monday -->
<tr align="center">
    <th rowspan="3" bgcolor="yellow">Monday</th>
    <th>8:00 AM - 10:00 AM</th>
    <td>Python Programming</td>
</tr>
<tr align="center">
    <td>10:00 AM - 12:00 PM</td>
    <td>Mathematics for Artificial Intelligence</td>
</tr>
<tr align="center">
    <td>3:00 PM - 5:00 PM</td>
    <td>Engineering Mechanics and Product Development</td>
</tr>

<!-- Tuesday -->
<tr align="center">
    <th rowspan="4" bgcolor="yellow">Tuesday</th>
    <th>8:00 AM - 10:00 AM</th>
    <td>Python Programming</td>
</tr>
<tr align="center">
    <td>10:00 AM - 12:00 PM</td>
    <td>Fundamentals of Web Application Development</td>
</tr>
<tr align="center">
    <td>1:00 PM - 3:00 PM</td>
    <td>Fundamentals of Web Application Development</td>
</tr>
<tr align="center">
    <td>3:00 PM - 5:00 PM</td>
    <td>Engineering Design and Modelling</td>
</tr>

<!-- Wednesday -->
<tr align="center">
    <th rowspan="2" bgcolor="yellow">Wednesday</th>
    <th>8:00 AM - 10:00 AM</th>
    <td>Python Programming</td>
</tr>
<tr align="center">
    <td>3:00 PM - 5:00 PM</td>
    <td>Fundamentals of Web Application Development</td>
</tr>

<!-- Thursday -->
<tr align="center">
    <th bgcolor="yellow">Thursday</th>
    <th>8:00 AM - 10:00 AM</th>
    <td>Public Speaking</td>
</tr>

<!-- Friday -->
<tr align="center">
    <th rowspan="2" bgcolor="yellow">Friday</th>
    <th>8:00 AM - 10:00 AM</th>
    <td>Mathematics for Artificial Intelligence</td>
</tr>
<tr align="center">
    <td>3:00 PM - 5:00 PM</td>
    <td>Basic Electrical, Electronics and Measurement Engineering</td>
</tr>

<!-- Saturday -->
<tr align="center">
    <th rowspan="4" bgcolor="yellow">Saturday</th>
    <th>8:00 AM - 10:00 AM</th>
    <td>Mathematics for Artificial Intelligence</td>
</tr>
<tr align="center">
    <td>10:00 AM - 12:00 PM</td>
    <td>Engineering Design and Modelling</td>
</tr>
<tr align="center">
    <td>1:00 PM - 3:00 PM</td>
    <td>Public Speaking</td>
</tr>
<tr align="center">
    <td>3:00 PM - 5:00 PM</td>
    <td>Engineering Mechanics and Product Development</td>
</tr>

</table>

</body>
</html>

```

## OUTPUT

<img width="1806" height="877" alt="Screenshot 2026-12-01 142311" src="https://github.com/user-attachments/assets/c9801881-e4b5-46ef-8ae4-e49cab9123b1" />

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
