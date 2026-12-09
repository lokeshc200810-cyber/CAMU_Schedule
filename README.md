# Ex08 CAMU Schedule using Bootstrap
## Date:9/12/2026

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
```
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>CAMU Schedule</title>
    <link
      rel="stylesheet"
      href="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/css/bootstrap.min.css"
    />
  </head>
  <body class="bg-light">
    <nav class="navbar navbar-expand-sm navbar-dark bg-primary">
      <a class="navbar-brand font-weight-bold" href="#">CAMU Schedule</a>
      <ul class="navbar-nav">
        <li class="nav-item">
          <a class="nav-link text-white" href="#timetable">Timetable</a>
        </li>
        <li class="nav-item">
          <a class="nav-link text-white" href="#subjects">Subjects</a>
        </li>
      </ul>
    </nav>

    <div class="container-fluid">
      <h1 class="text-center text-uppercase font-weight-bold mt-4">
        Class Timetable
      </h1>
      <p class="text-center text-muted small">Semester 1</p>
      <div class="row">
        <div class="col-md-4">
          <div class="alert alert-primary text-center">
            Working days: <b>Monday - Saturday</b>
          </div>
        </div>
        <div class="col-md-4">
          <div class="alert alert-warning text-center">
            Total classes per week: <b>15</b>
          </div>
        </div>
        <div class="col-md-4">
          <div class="alert alert-success text-center">
            Free hours per week: <b>9</b>
          </div>
        </div>
      </div>
      <h2 class="h4 text-center" id="timetable">Weekly Timetable</h2>
      <div class="table-responsive">
        <table
          class="table table-bordered table-striped table-hover text-center"
        >
          <thead>
            <tr class="bg-dark text-white">
              <th>Day</th>
              <th>8:00 AM to 9:30 AM</th>
              <th>9:30 AM to 9:45 AM</th>
              <th>9:45 AM to 11:15 AM</th>
              <th>11:15 AM to 12:00 PM</th>
              <th>12:00 PM to 1:15 PM</th>
              <th>1:15 PM to 2:45 PM</th>
              <th>2:45 PM to 3:00 PM</th>
              <th>3:00 PM to 4:30 PM</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <th>Monday</th>
              <td>FWAD</td>
              <td
                rowspan="6"
                class="bg-secondary text-white font-weight-bold align-middle"
              >
                Break
              </td>
              <td>Pyt</td>
              <td
                rowspan="6"
                class="bg-secondary text-white font-weight-bold align-middle"
              >
                Lunch Break
              </td>
              <td rowspan="6" class="bg-warning font-weight-bold align-middle">
                Mentor Meeting
              </td>
              <td>Free hour</td>
              <td
                rowspan="6"
                class="bg-secondary text-white font-weight-bold align-middle"
              >
                Break
              </td>
              <td>free hour</td>
            </tr>
            <tr>
              <th>Tuesday</th>
              <td>FWAD</td>
              <td>CD</td>
              <td>DIGITAL</td>
              <td>EDM</td>
            </tr>
            <tr>
              <th>Wednesday</th>
              <td>DIGITAL</td>
              <td>Free hour</td>
              <td>Free hour</td>
              <td>Free hour</td>
            </tr>
            <tr>
              <th>Thursday</th>
              <td>Pyt</td>
              <td>Comp Arch</td>
              <td>free hour</td>
              <td>Free hour</td>
            </tr>
            <tr>
              <th>Friday</th>
              <td>Pyt</td>
              <td>Free hour</td>
              <td>free hour</td>
              <td>EEE</td>
            </tr>
            <tr>
              <th>Saturday</th>
              <td>Comp Arch</td>
              <td>EDM</td>
              <td>FWAD</td>
              <td>free hour</td>
            </tr>
          </tbody>
        </table>
      </div>
      <h2 class="h4 text-center mt-4" id="subjects">Subject Details</h2>
      <div class="table-responsive">
        <table class="table table-bordered table-striped table-hover">
          <thead>
            <tr class="bg-dark text-white">
              <th>Subject Code</th>
              <th>Subject Reference</th>
              <th>Subject Name</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td>19AI414</td>
              <td>FWAD</td>
              <td>Fundamentals of Web Application Development</td>
            </tr>
            <tr>
              <td>19AI301</td>
              <td>Pyt</td>
              <td>Python Programming</td>
            </tr>
            <tr>
              <td>19EE404</td>
              <td>Digital</td>
              <td>Digital electronics</td>
            </tr>
            <tr>
              <td>19CS305</td>
              <td>Comp Arch</td>
              <td>Computer Architecture</td>
              <
            </tr>
            <tr>
              <td>19AI302</td>
              <td>EDM</td>
              <td>Engineering Design and Modelling</td>
            </tr>
            <tr>
              <td>19EE301</td>
              <td>EEE</td>
              <td>Basiv Electrical,Electronics and Measurement Engineering</td>
            </tr>
            <tr>
              <td>19EY708</td>
              <td>CD</td>
              <td>Career Development Skills</td>
            </tr>
          </tbody>
        </table>
      </div>

      <a href="#" class="btn btn-primary btn-sm mb-3">Back to Top</a>
    </div>
    <footer class="bg-dark text-white text-center p-3">
      &copy; 1st SEM CAMU Schedule | Designed by YASHWANT RAJ P
    </footer>
  </body>
</html>

```

## OUTPUT:
![alt text](<Screenshot 2026-12-09 142948.png>)
![alt text](<Screenshot 2026-12-09 143038.png>)
![alt text](<Screenshot 2026-12-09 143102.png>)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
