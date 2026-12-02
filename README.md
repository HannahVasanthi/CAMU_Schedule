# Ex08 CAMU Schedule using Bootstrap
## Date: 02-12-2026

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
<html>
    <head>
        <title>SLOT TIME TABLE (Bootstrap)</title>

        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
        <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
        <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
    </head>

    <body>
        <h2 align="center">SLOT TIME TABLE - Hannah Vasanthi A (26019069)</h2>

    <table class="table table-hover">

    


        <tr class="bg-primary">
            <th>TIME/DATE</th> 
            <th>Monday</th>
            <th>Tuesday</th>
            <th>Wednesday</th>
            <th>Thursday</th>
            <th>Friday</th>
            <th>Saturday</th>
        </tr>

        <tr>
            <th >8:00-9:30</th>
            <td >CA</td>
            <td >FREE SLOT</td>
            <td >FWAD</td>
            <td >PS</td>
            <td >STATISTIC</td>
            <td>PYTHON</td>
        </tr>

         <tr>
            <th >9:45-11:15</th>
            <td >FWAD</td>
            <td >CDS</td>
            <td >FREE SLOT</td>
            <td >STATISTIC</td>
            <td >FREE SLOT</td>
            <td >EDM</td>
        </tr>


         <tr>
            <th >11:15-1:00</th>
            <td >LUNCH BREAK</td>
        </tr>


         <tr>
            <th >1:15-2:45</th>
            <td >FREE SLOT</td>
            <td >FWAD</td>
            <td >FREE SLOT</td>
            <td >PS</td>
            
        </tr>

         <tr>
            <th >3:00-4:30</th>
            <td >EMPD</td>
            <td >EDM</td>
            <td >PYTHON</td>
            <td >CA</td>
            <td >PYTHON</td>
            <td >EMPD</td>
        </tr>
        
    </table><br>



  <table class="table">
    <tr class="bg-warning">
        <th>SL.NO</th>
        <th>Subject Code</th>
        <th align="center">Subject Name</th>

    </tr>

    <tr>
        <th>1</th>
        <td>19AI414</td>
        <td>Fundamentals of Web Application (FWAD)</td>

    </tr>

     
        <th>2</th>
        <td>19AI301</td>
        <td>Python Programming (PYTHON)</td>

    </tr>

    </tr>

     
        <th>3</th>
        <td>19AI303</td>
        <td>Engineering Mechanics and Product Development (EMPD)</td>

    </tr>

    </tr>

     
        <th>4</th>
        <td>19AI302</td>
        <td>Engineering Design and Modelling (EDM)</td>

    </tr>

    </tr>

     
        <th>5</th>
        <td>19EY708</td>
        <td>Career Development Skills (CDS)</td>

    </tr>

    </tr>

     
        <th>6</th>
        <td>19EN105</td>
        <td>Public Speaking (PS)</td>

    </tr>

    </tr>

     
        <th>7</th>
        <td>19MA211</td>
        <td>Statistics and Numerical Methods (STATISTIC)</td>

    </tr>

    </tr>

     
        <th>8</th>
        <td>19CS305</td>
        <td>Computer Architecture (CA)</td>

    </tr>
    </table>
    </body>
    </html>
```

## OUTPUT:
![alt text](image.png)


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
