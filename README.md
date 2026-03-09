<!DOCTYPE html>

<html lang="en">
<head>
  <meta charset=UTF-8">
  <title>MY PORTFOLIO</title>
  <link rel="stylesheet"
    href="style.css">
  </head>
<body>
  <!-Header->
    <header>
      <h1>Musa Zainab</h1>
      <p>HTML & CSS Beginner</p>
    </header>
    <!-About section->
      <section class="about">
        <h2>About Me</h2>
        <h5>
          Hello,i'm a beginner web developer learning HTML and CSS.
          I enjoy building simple and clean websites.
        </h5>
        </section>
      <!-Projects section->
        <section class="projects">
          <h2>My Projects</h2>
          <div class="project-card">
            <h3>Landing Page</h3>
            <h>A simple landing page 
              built with HTML & CSS.</h>
            <hr>
            
          </div>
          <div class="project-card">
            <h3>Registration Form</h3>
            <h>A basic HTML form design 
              project.</h>
            <hr>
            <h3>Portfolio Website</h3>
            <h>This is a personal portfolio website.</h>
            <hr>
          </div>
        </section>
        <!-Contact Section->
          <section class="contact">
            <h2>Contact Me</h2>
            <p>Email:      
          musazeenab@gmail.com</p>
          </section>
          <!-Footer->
            <footer>
              <p>@2026 Zainab Musa|Web Developer</p>
            </footer>
            </body>
          </html>

/*Reset default margin*/
.{
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
/*Body styling*/
body{
  font-family: 10px;
  background-color: whitesmoke;
  color: black;
  line-height: 1.6;
}
/*Header*/
header{
  background-color: black;
  color: white;
  text-align: center;
  padding: 30px 0;
}
/*Sections*/
section{
  padding: 20px 10px;
  max-width: 300px;
  margin: auto;
  color: black;
  border: hr;
}
/*Section Tiles*/
h2{
  margin-bottom: 15px;
  color: black;
}
/*Project Cards*/
project-card{
  background: white;
  padding: 20px;
  margin-top: 15px;
  border-radius: 3px;
}
/*Contact*/
.contact{
  text-align: center;
  background-color: white;
 color: blue;
  padding: 10px 5px;
  margin-top: 5px;
}
/*Footer*/
footer{
  text-align: center;
  padding: 15px;
  background: black;
  color: white;
  margin-top: 20px;
}

