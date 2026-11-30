# Ex03 Time Table
## Date:30/11/2026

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
~~~

<!DOCTYPE html>
<html>
<head>
    <title>College Timetable</title>
</head>
<body>

<h2 align="center">WEEKLY TIME TABLE</h2>

<table border="1" cellpadding="12" cellspacing="0" align="center">

<tr>
    <th>TIME</th>
    <th>MONDAY</th>
    <th>TUESDAY</th>
    <th>WEDNESDAY</th>
    <th>THURSDAY</th>
    <th>FRIDAY</th>
    <th>SATURDAY</th>
</tr>

<tr>
    <th>08:00 - 09:29</th>
    <td>Python Programming<br>2453</td>
    <td>Python Programming<br>2453</td>
    <td>Python Programming<br>2453</td>
    <td>Communicative English<br>5683</td>
    <td>Communicative English<br>4482</td>
    <td>Free</td>
</tr>

<tr>
    <th>09:45 - 11:14</th>
    <td>Web Development<br>4582</td>
    <td>Free</td>
    <td>Free</td>
    <td>Statistics<br>4483</td>
    <td>Free</td>
    <td>Career Development<br>4581</td>
</tr>

<tr>
    <th>11:30 - 12:14</th>
    <td>SCOFT Mentor Meet<br>2453</td>
    <td>Free</td>
    <td>SCOFT Mentor Meet<br>3612</td>
    <td>Free</td>
    <td>Free</td>
    <td>Free</td>
</tr>

<tr>
    <th>12:15 - 12:59</th>
    <td>Free</td>
    <td>Free</td>
    <td>Free</td>
    <td>SCOFT Mentor Meet<br>2453</td>
    <td>SCOFT Mentor Meet<br>2853</td>
    <td>SCOFT Mentor Meet<br>2453</td>
</tr>

<tr>
    <th>01:15 - 02:44</th>
    <td>Free</td>
    <td>Free</td>
    <td>Free</td>
    <td>Free</td>
    <td>Free</td>
    <td>Statistics<br>4483</td>
</tr>

<tr>
    <th>03:00 - 04:29</th>
    <td>Engineering Design<br>5612</td>
    <td>Engineering Design<br>4652</td>
    <td>Free</td>
    <td>Web Development<br>2853</td>
    <td>Basic Electrical<br>3654</td>
    <td>Web Development<br>2831</td>
</tr>

</table>

</body>
</html>
~~~

## OUTPUT!
<img width="1075" height="500" alt="Screenshot 2026-11-30 185354" src="https://github.com/user-attachments/assets/e939b111-43db-40aa-86b3-8d9c89c52fc9" />



## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
