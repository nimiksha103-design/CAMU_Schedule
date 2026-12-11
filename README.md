# Ex08 CAMU Schedule using Bootstrap
## Date:11-12-2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
~~~
 <!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CAMU Schedule</title>
    <!-- Bootstrap 5 CSS CDN -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light d-flex flex-column min-vh-100">

    <!-- Navigation Bar -->
    <nav class="navbar navbar-dark bg-primary">
        <div class="container">
            <a class="navbar-brand fw-bold" href="#">CAMU Schedule</a>
        </div>
    </nav>

    <!-- Main Content -->
    <div class="container my-5 flex-grow-1">
        <!-- Heading -->
        <h2 class="text-center mb-4">Weekly Class Timetable</h2>

        <!-- Responsive Bootstrap Table -->
        <div class="table-responsive">
            <table class="table table-bordered table-striped table-hover text-center align-middle bg-white">
                <thead class="table-dark">
                    <tr>
                        <th>Day</th>
                        <th>08:00 AM - 09:29 AM</th>
                        <th>09:45 AM - 11:14 AM</th>
                        <th>12:15 PM - 12:59 PM</th>
                        <th>01:15 PM - 02:44 PM</th>
                        <th>03:00 PM - 04:29 PM</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <th class="table-secondary">Monday</th>
                        <td>Calculus and Matrix Algebra</td>
                        <td>Computer Architecture</td>
                        <td>SCOFT Mentor Meet</td>
                        <td>-</td>
                        <td>-</td>
                    </tr>
                    <tr>
                        <th class="table-secondary">Tuesday</th>
                        <td>Computer Architecture</td>
                        <td>Fundamentals of Web Application Development</td>
                        <td>SCOFT Mentor Meet</td>
                        <td>Fundamentals of Web Application Development</td>
                        <td>-</td>
                    </tr>
                    <tr>
                        <th class="table-secondary">Wednesday</th>
                        <td>Calculus and Matrix Algebra</td>
                        <td>-</td>
                        <td>SCOFT Mentor Meet</td>
                        <td>-</td>
                        <td>Fundamentals of Web Application Development</td>
                    </tr>
                    <tr>
                        <th class="table-secondary">Thursday</th>
                        <td>Public Speaking</td>
                        <td>Python Programming</td>
                        <td>SCOFT Mentor Meet</td>
                        <td>-</td>
                        <td>-</td>
                    </tr>
                    <tr>
                        <th class="table-secondary">Friday</th>
                        <td>Cyber Law and Compliance</td>
                        <td>-</td>
                        <td>-</td>
                        <td>-</td>
                        <td>-</td>
                    </tr>
                    <tr>
                        <th class="table-secondary">Saturday</th>
                        <td>Python Programming</td>
                        <td>Cyber Law and Compliance</td>
                        <td>SCOFT Mentor Meet</td>
                        <td>Public Speaking</td>
                        <td>-</td>
                    </tr>
                </tbody>
            </table>
        </div>
    </div>

    <!-- Footer -->
    <footer class="bg-dark text-white text-center py-3 mt-auto">
        <div class="container">
            <p class="mb-0">Designed by Bharath R</p>
        </div>
    </footer>

    <!-- Bootstrap 5 JS CDN -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>


~~~

## OUTPUT:
<img width="928" height="422" alt="Screenshot 2026-12-11 112629" src="https://github.com/user-attachments/assets/0acaac6d-3803-4be1-8145-e08b4ca47be0" />


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
