<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Portfolio</title>

    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            line-height: 1.6;
            background-color: #ffffff;
            color: #333;
        }

        /* Header (YELLOW) */
        header {
            background-color: #f8b500;
            color: #333;
            text-align: center;
            padding: 30px 20px;
        }

        /* Navigation */
        nav {
            background-color: #ffffff;
            text-align: center;
            padding: 10px;
            border-bottom: 1px solid #ddd;
        }

        nav a {
            color: #333;
            margin: 0 15px;
            text-decoration: none;
            font-weight: bold;
        }

        nav a:hover {
            color: #f8b500;
        }

        /* Section */
        section {
            padding: 40px 20px;
        }

        /* Headings */
        h2 {
            text-align: center;
        }

        /* Lists */
        ul {
            max-width: 400px;
            margin: auto;
        }

        li {
            padding: 5px;
        }

        /* Project Box */
        .project {
            border: 1px solid #ddd;
            padding: 10px;
            margin: 10px auto;
            max-width: 500px;
            text-align: center;
        }

        .project a {
            text-decoration: none;
            color: #333;
        }

        .project a:hover {
            color: #f8b500;
        }

        /* Form */
        form {
            max-width: 400px;
            margin: auto;
        }

        input, textarea {
            width: 100%;
            padding: 10px;
            margin: 8px 0;
            border: 1px solid #ccc;
        }

        input[type="submit"] {
            background-color: #f8b500;
            color: #333;
            border: none;
            cursor: pointer;
        }

        input[type="submit"]:hover {
            background-color: #e0a800;
        }

        /* Footer */
        footer {
            background-color: #ffffff;
            text-align: center;
            padding: 15px;
            border-top: 1px solid #ddd;
        }

        /* Image */
        img {
            width: 150px;
            border-radius: 50%;
            margin-top: 10px;
            border: 3px solid white;
        }
    </style>
</head>

<body>

    <!-- Header -->
    <header>
        <h1>ANYA DANICA CARIÑOZA</h1>
        <p>"Learning, building, improving every day.”</p>

        <img src="https://uploads.onecompiler.io/44enn2ugd/44f2ef9z5/unnamed.png" alt="Anya Danica Cariñoza">
    </header>

    <!-- Navigation -->
    <nav>
        <a href="#about">About</a>
        <a href="#skills">Skills</a>
        <a href="#projects">Projects</a>
        <a href="#contact">Contact</a>
    </nav>

    <!-- About -->
    <section id="about">
        <h2>About Me</h2>
        <p style="text-align:center; max-width:600px; margin:auto;">
            Hello! I'm Anya, first year IT student dedicated to becoming a better programmer through constant practice, project building, and exploring new technologies. This part of my portfolio shares my skills, projects, and hobbies.
        </p>
    </section>

    <!-- Skills -->
    <section id="skills">
        <h2>Skills</h2>
        <ul>
            <li>HTML</li>
            <li>CSS</li>
            <li>Basic Web Design</li>
        </ul>
    </section>

    <!-- Hobbies -->
    <section>
        <h3 style="text-align:center;">Hobbies</h3>
        <ul>
            <li>Practicing code</li>
            <li>Playing online games</li>
            <li>Watching Horror Movies</li>
            <li>Playing Badminton</li>
        </ul>
    </section>

    <!-- Projects -->
    <section id="projects">
        <h2>Projects</h2>

        <div class="project">
            <a href="https://github.com/carinozaanyadanica-commits/Study-Load" target="_blank">Study Load</a>
        </div>

        <div class="project">
            <a href="https://github.com/carinozaanyadanica-commits/Working-with-Links-Images-and-Multimedia" target="_blank">Working with Links Images and Multimedia</a>
        </div>

        <div class="project">
            <a href="https://github.com/carinozaanyadanica-commits/my-mini-website" target="_blank">Mini Website</a>
        </div>

        <div class="project">
            <a href="https://github.com/carinozaanyadanica-commits/classschedule" target="_blank">
                Class Schedule
            </a>
        </div>
    </section>

    <!-- Contact -->
    <section id="contact">
        <h2>Contact Me</h2>
        <ul>
            <li>Gmail: carinozaanyadanica@gmail.com</li>
            <li>Facebook: Anya Danica Cariñoza</li>
            <li>GitHub: carinozaanyadanica-commits</li>
        </ul>

        <form>
            <input type="text" placeholder="Your Name" required>
            <input type="email" placeholder="Your Email" required>
            <textarea rows="5" placeholder="Your Message"></textarea>
            <input type="submit" value="Send Message">
        </form>
    </section>

    <!-- Footer -->
    <footer>
        <p>© 2026 Web Portfolio | All Rights Reserved</p>
    </footer>

</body>
</html>
