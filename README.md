# Ex09 Event Registration Web Application
## Date: 08/12/2026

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
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Event Registration</title>
  <link rel="stylesheet" href="css/style.css">
</head>
<body>
  <header class="navbar">
    <a class="brand" href="index.html">EVENT<span>HUB</span></a>
    <nav>
      <a href="#about">About</a>
      <a href="#details">Details</a>
      <a href="#register">Register</a>
    </nav>
  </header>

  <main>
    <section class="hero">
      <div class="hero-content">
        <p class="eyebrow">YOU'RE INVITED</p>
        <h1>Ideas meet<br><span>inspiration.</span></h1>
        <p class="intro">Join us for a day of learning, creativity and connection. Meet new people, discover fresh ideas and make great memories.</p>
        <a class="button" href="#register">Register Now</a>
      </div>
      <div class="hero-art" role="img" aria-label="Abstract event illustration">
        <div class="sun"></div><div class="orb orb-one"></div><div class="orb orb-two"></div>
        <div class="art-card"><span>CREATE</span><strong>YOUR<br>NEXT<br>CHAPTER</strong><small>EVENT 2026</small></div>
      </div>
    </section>

    <section class="details section" id="about">
      <p class="eyebrow">ABOUT THE EVENT</p>
      <h2>One event. Many possibilities.</h2>
      <p class="section-copy">Be part of an engaging event featuring inspiring sessions, interactive activities and opportunities to connect with fellow participants.</p>
      <div class="info-grid" id="details">
        <article class="info-card"><div class="icon">📅</div><h3>Date</h3><p>20 December 2026</p></article>
        <article class="info-card"><div class="icon">⏰</div><h3>Time</h3><p>9:00 AM – 4:00 PM</p></article>
        <article class="info-card"><div class="icon">📍</div><h3>Venue</h3><p>Main Auditorium</p></article>
      </div>
    </section>

    <section class="register section" id="register">
      <div class="register-heading">
        <p class="eyebrow">SAVE YOUR SEAT</p>
        <h2>Event Registration</h2>
        <p>Fill in your details to register for the event.</p>
      </div>
      <form id="registrationForm">
        <div class="form-row">
          <label for="name">Full Name</label>
          <input type="text" id="name" name="name" placeholder="Enter your full name" required>
        </div>
        <div class="form-row">
          <label for="email">Email Address</label>
          <input type="email" id="email" name="email" placeholder="Enter your email" required>
        </div>
        <div class="form-row">
          <label for="phone">Phone Number</label>
          <input type="tel" id="phone" name="phone" placeholder="Enter your phone number" pattern="[0-9+() -]{7,}" required>
        </div>
        <div class="form-row">
          <label for="college">College / Organization</label>
          <input type="text" id="college" name="college" placeholder="Enter your college or organization">
        </div>
        <div class="form-row">
          <label for="ticket">Registration Type</label>
          <select id="ticket" name="ticket" required>
            <option value="">Select registration type</option>
            <option>Student</option>
            <option>Guest</option>
            <option>Faculty</option>
          </select>
        </div>
        <button class="button submit-button" type="submit">Submit Registration</button>
        <p class="form-note" id="formMessage" aria-live="polite"></p>
      </form>
    </section>
  </main>

  <footer>
    <p>© 2026 EventHub. Designed by SHRI SAI MATHURYA.</p>
  </footer>
  <script src="js/script.js"></script>
</body>
</html>


## OUTPUT:
<img width="1916" height="867" alt="Screenshot 2026-12-08 101951" src="https://github.com/user-attachments/assets/591f8924-e551-4f24-9e0a-241691bafd46" />
<img width="1862" height="892" alt="Screenshot 2026-12-08 102001" src="https://github.com/user-attachments/assets/aa18487d-c1cb-480b-9cc6-eff29df30ffe" />
<img width="1085" height="895" alt="Screenshot 2026-12-08 102010" src="https://github.com/user-attachments/assets/f7be05c4-09fb-49ef-a6a6-e52348eb8d01" />
<img width="1917" height="475" alt="Screenshot 2026-12-08 102021" src="https://github.com/user-attachments/assets/8075f3a3-80fd-4b8f-938f-18d110489327" />






## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
