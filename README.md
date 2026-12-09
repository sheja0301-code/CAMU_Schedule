# Ex08 CAMU Schedule using Bootstrap
## Date:09-12-2026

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
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>CAMU Schedule</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body>

  <!-- Navigation Bar -->
  <nav class="navbar navbar-dark bg-primary">
    <div class="container">
      <span class="navbar-brand mb-0 h1">CAMU Schedule</span>
      <span class="navbar-text text-white">SHEJASHRI L J (26016939)</span>
    </div>
  </nav>

  <!-- Main Content -->
  <div class="container my-4">
    <h2 class="text-center mb-4">Class Timetable</h2>

    <div class="table-responsive">
      <table class="table table-bordered table-striped table-hover text-center align-middle">
        <thead class="table-dark">
          <tr>
            <th>Day</th>
            <th>8:00 - 9:45</th>
            <th>9:45 - 11:15</th>
            <th>11:15 - 1:15</th>
            <th>1:15 - 3:00</th>
            <th>3:00 - 4:30</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <th scope="row">Monday</th>
            <td>Python</td>
            <td>Web</td>
            <td class="table-secondary">Lunch Break</td>
            <td>Digital Electronics</td>
            <td>BEEE</td>
          </tr>
          <tr>
            <th scope="row">Tuesday</th>
            <td>EMPD</td>
            <td>EDM</td>
            <td class="table-secondary">Lunch Break</td>
            <td>Python</td>
            <td>Jap</td>
          </tr>
          <tr>
            <th scope="row">Wednesday</th>
            <td>Web</td>
            <td>Digital Electronics</td>
            <td class="table-secondary">Lunch Break</td>
            <td>BEEE</td>
            <td>EMPD</td>
          </tr>
          <tr>
            <th scope="row">Thursday</th>
            <td>EDM</td>
            <td>Jap</td>
            <td class="table-secondary">Lunch Break</td>
            <td>Python</td>
            <td>Web</td>
          </tr>
          <tr>
            <th scope="row">Friday</th>
            <td>Digital Electronics</td>
            <td>BEEE</td>
            <td class="table-secondary">Lunch Break</td>
            <td>EMPD</td>
            <td>EDM</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>

  <!-- Footer -->
  <footer class="bg-dark text-white text-center py-3 mt-4">
    <p class="mb-0">Designed by SHEJASHRI L J (26016939)</p>
  </footer>

</body>
</html>
```


## OUTPUT:
![alt text](<Screenshot 2026-12-09 234311.png>)


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
