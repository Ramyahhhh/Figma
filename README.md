# Ex09 Event Registration Web Application
## Date:14-12-2026
## NAME : M RAMYA
## REG NO:26017329

## AIM:
To design, develop and deploy a web application for event registration.

## DESIGN STEPS:

### Step 1:
Create a new frame.

### Step 2:
Select any one preset size of your choice.

### Step 3:
Select the shapes you need.

### Step 4:
Import images as needed.

### Step 5:
Create pages based on your need and link them.

### Step 6:

Validate the HTML and CSS code.

### Step 6:

Publish the website in the given URL.

## DESIGN TOOL:
Figma

## CODE:
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Event Registration Web Application</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        body {
            background-color: #f0f2f5;
            color: #333;
            line-height: 1.6;
        }
        header {
            background: linear-gradient(135deg, #1e3c72, #2a5298);
            color: #ffffff;
            text-align: center;
            padding: 25px 15px;
        }
        header h1 {
            font-size: 28px;
            margin-bottom: 5px;
        }
        nav {
            background-color: #162b52;
            text-align: center;
            padding: 10px;
        }
        nav a {
            color: #ffffff;
            text-decoration: none;
            margin: 0 15px;
            font-weight: 600;
        }
        nav a:hover {
            text-decoration: underline;
        }
        .container {
            max-width: 600px;
            margin: 30px auto;
            background: #ffffff;
            padding: 25px 30px;
            border-radius: 10px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
        }
        .event-banner {
            width: 100%;
            height: 140px;
            background-color: #e3eaf5;
            border-radius: 8px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            margin-bottom: 20px;
            color: #1e3c72;
            text-align: center;
            padding: 10px;
        }
        h2 {
            color: #1e3c72;
            margin-bottom: 15px;
            text-align: center;
        }
        .form-group {
            margin-bottom: 15px;
        }
        label {
            display: block;
            margin-bottom: 6px;
            font-weight: 600;
        }
        input[type="text"],
        input[type="email"],
        input[type="tel"],
        select {
            width: 100%;
            padding: 10px;
            border: 1px solid #ccc;
            border-radius: 6px;
            font-size: 15px;
        }
        .radio-group {
            display: flex;
            gap: 20px;
            margin-top: 5px;
        }
        .btn-submit {
            width: 100%;
            padding: 12px;
            background-color: #1e3c72;
            color: #ffffff;
            border: none;
            border-radius: 6px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            margin-top: 10px;
        }
        .btn-submit:hover {
            background-color: #2a5298;
        }
        #confirmation {
            display: none;
            margin-top: 20px;
            padding: 15px;
            background-color: #d4edda;
            color: #155724;
            border: 1px solid #c3e6cb;
            border-radius: 6px;
            text-align: center;
            font-weight: 600;
        }
        footer {
            text-align: center;
            padding: 15px;
            background-color: #162b52;
            color: #ffffff;
            margin-top: 40px;
            font-size: 14px;
        }
    </style>
</head>
<body>

    <header>
        <h1>TECHFEST 2026 &mdash; National Symposium</h1>
        <p>Department of Computer Science &amp; Engineering</p>
    </header>

    <nav>
        <a href="#details">Event Details</a>
        <a href="#register">Register Now</a>
    </nav>

    <main class="container">
        <section id="details" class="event-banner">
            <h3>Annual Technical &amp; Coding Symposium</h3>
            <p>Date: 25th December 2026 | Venue: Main Auditorium</p>
        </section>

        <section id="register">
            <h2>Participant Registration</h2>
            <form id="regForm" onsubmit="submitForm(event)">
                <div class="form-group">
                    <label for="fullname">Full Name:</label>
                    <input type="text" id="fullname" name="fullname" placeholder="Enter your full name" required>
                </div>

                <div class="form-group">
                    <label for="regno">Register Number:</label>
                    <input type="text" id="regno" name="regno" placeholder="Enter your register number" required>
                </div>

                <div class="form-group">
                    <label for="email">Email Address:</label>
                    <input type="email" id="email" name="email" placeholder="example@college.edu" required>
                </div>

                <div class="form-group">
                    <label for="phone">Mobile Number:</label>
                    <input type="tel" id="phone" name="phone" pattern="[0-9]{10}" placeholder="10-digit mobile number" required>
                </div>

                <div class="form-group">
                    <label for="event">Select Event:</label>
                    <select id="event" name="event" required>
                        <option value="">-- Choose an Event --</option>
                        <option value="Web Design Challenge">Web Design Challenge</option>
                        <option value="Python Hackathon">Python Hackathon</option>
                        <option value="Paper Presentation">Paper Presentation</option>
                        <option value="UI/UX Figma Sprint">UI/UX Figma Sprint</option>
                    </select>
                </div>

                <div class="form-group">
                    <label>Participation Mode:</label>
                    <div class="radio-group">
                        <label><input type="radio" name="mode" value="Individual" checked> Individual</label>
                        <label><input type="radio" name="mode" value="Team"> Team (2-3 Members)</label>
                    </div>
                </div>

                <button type="submit" class="btn-submit">Register for Event</button>
            </form>

            <div id="confirmation"></div>
        </section>
    </main>

    <footer>
        <p>&copy; 2026 Event Registration Portal | Validated HTML5 &amp; CSS3</p>
    </footer>

    <script>
        function submitForm(event) {
            event.preventDefault();
            const name = document.getElementById("fullname").value;
            const selectedEvent = document.getElementById("event").value;
            const box = document.getElementById("confirmation");
            box.style.display = "block";
            box.innerText = "Registration Successful! Thank you, " + name + ", for registering in " + selectedEvent + ".";
            document.getElementById("regForm").reset();
        }
    </script>

</body>
</html>
```


## OUTPUT:

![alt text](../Screenshot_19-12-2026_04355_.jpeg)


## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
