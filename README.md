# Ex04 Time Table

# Date:

# AIM

To write a HTML webpage to display your slot timetable.

# ALGORITHM

## STEP 1

Create a Django-admin Interface.

## STEP 2

Create a static folder and insert HTML code.

## STEP 3

Create a simple table using `<table>` tag in HTML.

## STEP 4

Add header row using `<th>` tag.

## STEP 5

Add your timetable using `<td>` tag.

## STEP 6

Execute the program using runserver command.

# PROGRAM

```html
<!DOCTYPE html>
<html>
<head>
    <title>Slot Time Table</title>
    <style>
        body {
            background-color: ivory;
            font-family: Arial;
            text-align: center;
        }
        table {
            width: 90%;
            margin: 30px auto;
            border-collapse: collapse;
            background-color: white;
        }
        th, td {
            border: 1px solid black;
            padding: 15px;
        }
        th {
            background-color: lightgreen;
        }
        .lunch {
            background-color: lightyellow;
        }
    </style>
</head>
<body>

<h1>Saveetha Engineering College</h1>
<h2>Slot Time Table</h2>
<h3>DHANUSRI B</h3>

<table>
    <tr>
        <th>Day</th>
        <th>8 AM - 10 AM</th>
        <th>10 AM - 12 PM</th>
        <th>12 PM - 1 PM</th>
        <th>1 PM - 3 PM</th>
        <th>3 PM - 5 PM</th>
    </tr>
    <tr>
        <th>Monday</th>
        <td>FWAD</td>
        <td>Free</td>
        <td rowspan="6" class="lunch">Lunch Break</td>
        <td>Free</td>
        <td>Free</td>
    </tr>
    <tr>
        <th>Tuesday</th>
        <td>FCC</td>
        <td>Python</td>
        <td>CMA</td>
        <td>FWAD</td>
    </tr>
    <tr>
        <th>Wednesday</th>
        <td>CMA</td>
        <td>Free</td>
        <td>Mentor Meet</td>
        <td>Free</td>
    </tr>
    <tr>
        <th>Thursday</th>
        <td>FWAD</td>
        <td>Python</td>
        <td>CDS</td>
        <td>DE</td>
    </tr>
    <tr>
        <th>Friday</th>
        <td>FCC</td>
        <td>Free</td>
        <td>Free</td>
        <td>Free</td>
    </tr>
    <tr>
        <th>Saturday</th>
        <td>Python</td>
        <td>BEEE</td>
        <td>DE</td>
        <td>Free</td>
    </tr>
</table>

</body>
</html>
```

# OUTPUT

![Slot Time Table](output.png)

# LIVE WEBSITE

[View Slot Time Table](https://dhanu-sri10.github.io/time_table/)

# RESULT

The program for creating slot timetable using basic HTML tags is executed successfully.
