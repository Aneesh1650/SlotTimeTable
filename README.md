# Ex02 Time Table
## Date:13/12/26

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
## PROGRAM:

### `timetable.html`
```html
<!DOCTYPE html>
<html>
<head>
    <title>SLOT TIME TABLE - ANEESH R</title>
    <style>
        body { font-family: Arial, sans-serif; text-align: center; }
        h1 { color: #1b365d; }
        table { margin: 20px auto; border-collapse: collapse; width: 75%; }
        th, td { border: 1px solid #1b365d; padding: 10px; }
        .timetable th { background-color: #f39c12; }
        .timetable td { background-color: #e8f1f8; }
        .subjects th { background-color: #e0e0e0; }
    </style>
</head>
<body>
    <h1>SLOT TIME TABLE - ANEESH R (26019673)</h1>

    <table class="timetable">
        <tr>
            <th>Day/Time</th>
            <th>8:00 - 10:00</th>
            <th>10:00 - 12:00</th>
            <th>12:00 - 1:00</th>
            <th>1:00 - 3:00</th>
            <th>3:00 - 5:00</th>
        </tr>
        <tr>
            <th>MONDAY</th>
            <td>FREE SLOT</td>
            <td>19AI414</td>
            <td>LUNCH</td>
            <td>19CS305</td>
            <td>FREE SLOT</td>
        </tr>
        <tr>
            <th>TUESDAY</th>
            <td>19AI401</td>
            <td>FREE SLOT</td>
            <td>LUNCH</td>
            <td>19MA201</td>
            <td>19CS402</td>
        </tr>
        <tr>
            <th>WEDNESDAY</th>
            <td>19AI414</td>
            <td>19CS305</td>
            <td>LUNCH</td>
            <td>MENTOR MEET</td>
            <td>FREE SLOT</td>
        </tr>
        <tr>
            <th>THURSDAY</th>
            <td>19CS402</td>
            <td>19AI401</td>
            <td>LUNCH</td>
            <td>FREE SLOT</td>
            <td>19MA201</td>
        </tr>
        <tr>
            <th>FRIDAY</th>
            <td>19MA201</td>
            <td>19AI414</td>
            <td>LUNCH</td>
            <td>19CS402</td>
            <td>FREE SLOT</td>
        </tr>
        <tr>
            <th>SATURDAY</th>
            <td>19CS305</td>
            <td>FREE SLOT</td>
            <td>LUNCH</td>
            <td>19AI401</td>
            <td>FREE SLOT</td>
        </tr>
    </table>

    <table class="subjects">
        <tr>
            <th>S. No.</th>
            <th>Subject Code</th>
            <th>Subject Name</th>
        </tr>
        <tr>
            <td>1.</td>
            <td>19AI414</td>
            <td>Fundamentals of Web Application Development (FWAD)</td>
        </tr>
        <tr>
            <td>2.</td>
            <td>19CS305</td>
            <td>Data Structures and Algorithms</td>
        </tr>
        <tr>
            <td>3.</td>
            <td>19AI401</td>
            <td>Object Oriented Programming</td>
        </tr>
        <tr>
            <td>4.</td>
            <td>19CS402</td>
            <td>Database Management Systems</td>
        </tr>
        <tr>
            <td>5.</td>
            <td>19MA201</td>
            <td>Discrete Mathematics</td>
        </tr>
    </table>
</body>
</html>
```

### `views.py`
```python
from django.shortcuts import render

def timetable(request):
    return render(request, 'timetable.html')
```

### `urls.py`
```python
from django.contrib import admin
from django.urls import path
from myapp import views

urlpatterns = [
    path('admin/', admin.site.urls),
    path('timetable/', views.timetable),
]
```


## OUTPUT
<img width="2688" height="1512" alt="FWAD EXP 4" src="https://github.com/user-attachments/assets/e264c265-4a27-4acd-bcbd-9830558fac0e" />



## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
