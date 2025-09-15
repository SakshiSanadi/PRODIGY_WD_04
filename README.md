<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Developer Portfolio</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&family=Lato:wght@300;400;700&family=Roboto:wght@300;400;500;700&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary: #2d3436;
            --secondary: #0984e3;
            --accent: #00b894;
            --text: #2d3436;
            --background: #ffffff;
            --section-bg: #f5f6fa;
        }

        body {
            font-family: 'Roboto', sans-serif;
            color: var(--text);
            line-height: 1.6;
        }

        nav {
            position: fixed;
            top: 0;
            width: 100%;
            background: var(--background);
            padding: 1rem 2rem;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
            z-index: 1000;
        }

        .nav-content {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-family: 'Poppins', sans-serif;
            font-size: 1.5rem;
            font-weight: 600;
            color: var(--primary);
        }

        .nav-links {
            display: flex;
            gap: 2rem;
        }

        .nav-links a {
            font-family: 'Lato', sans-serif;
            text-decoration: none;
            color: var(--text);
            font-weight: 500;
            transition: color 0.3s ease;
        }

        .nav-links a:hover {
            color: var(--secondary);
        }

        section {
            padding: 5rem 2rem;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
        }

        #hero {
            min-height: 100vh;
            display: flex;
            align-items: center;
            background: linear-gradient(135deg, var(--background) 0%, var(--section-bg) 100%);
        }

        .hero-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
            align-items: center;
        }

        .hero-text h1 {
            font-family: 'Poppins', sans-serif;
            font-size: 3.5rem;
            font-weight: 700;
            margin-bottom: 1rem;
            color: var(--primary);
        }

        .hero-text p {
            font-family: 'Roboto', sans-serif;
            font-size: 1.2rem;
            margin-bottom: 2rem;
            color: var(--text);
            opacity: 0.9;
        }

        .hero-image {
            position: relative;
        }

        .profile-img {
            width: 100%;
            height: 400px;
            object-fit: cover;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
        }

        .btn {
            display: inline-block;
            padding: 1rem 2rem;
            background: var(--secondary);
            color: white;
            text-decoration: none;
            border-radius: 5px;
            font-family: 'Lato', sans-serif;
            font-weight: 500;
            transition: transform 0.3s ease;
        }

        .btn:hover {
            transform: translateY(-2px);
        }

        #about {
            background: var(--section-bg);
        }

        .about-content {
            display: grid;
            grid-template-columns: 1fr 2fr;
            gap: 4rem;
        }

        .section-title {
            font-family: 'Poppins', sans-serif;
            font-size: 2rem;
            margin-bottom: 2rem;
            color: var(--primary);
        }

        .skills-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 1rem;
            margin-top: 2rem;
        }

        .skill-card {
            background: white;
            padding: 1rem;
            border-radius: 10px;
            text-align: center;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
            transition: transform 0.3s ease;
        }

        .skill-card:hover {
            transform: translateY(-5px);
        }

        #projects {
            background: var(--background);
        }

        .projects-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .project-card {
            background: white;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
            transition: transform 0.3s ease;
        }

        .project-card:hover {
            transform: translateY(-5px);
        }

        .project-image {
            width: 100%;
            height: 200px;
            object-fit: cover;
        }

        .project-info {
            padding: 1.5rem;
        }

        .project-title {
            font-family: 'Poppins', sans-serif;
            font-size: 1.2rem;
            margin-bottom: 0.5rem;
        }

        .project-description {
            font-family: 'Roboto', sans-serif;
            color: var(--text);
            opacity: 0.8;
            margin-bottom: 1rem;
        }

        footer {
            background: var(--primary);
            color: white;
            padding: 2rem;
            text-align: center;
        }

        @media (max-width: 768px) {
            .hero-content, .about-content {
                grid-template-columns: 1fr;
                gap: 2rem;
            }

            .hero-text h1 {
                font-size: 2.5rem;
            }

            .nav-links {
                display: none;
            }
        }
    </style>
</head>
<body>
    <nav>
        <div class="nav-content">
            <div class="logo">CtrixPortfolio</div>
            <div class="nav-links">
                <a href="#hero">Home</a>
                <a href="#about">About</a>
                <a href="#projects">Projects</a>
                <a href="#contact">Contact</a>
            </div>
        </div>
    </nav>

    <section id="hero">
        <div class="container hero-content">
            <div class="hero-text">
                <h1>Hi, I'm Sakshi S</h1>
                <p>Full Stack Developer specializing in creating beautiful and functional web experiences</p>
                <a href="#projects" class="btn">View My Work</a>
            </div>
            <div class="hero-image">
                <img src="c:\Users\kinag\OneDrive\Desktop\SS\WhatsApp Image 2025-09-15 at 6.34.10 PM.jpeg" alt="Professional headshot" class="profile-img">
            </div>
        </div>
    </section>

    <section id="about">
        <div class="container about-content">
            <div>
                <h2 class="section-title">About Me</h2>
                <p>With over 5 years of experience in web development, I specialize in building responsive, user-friendly applications using modern technologies. I'm passionate about clean code and intuitive design.</p>
                <div class="skills-grid">
                    <div class="skill-card">HTML5/CSS3</div>
                    <div class="skill-card">JavaScript</div>
                    <div class="skill-card">React.js</div>
                    <div class="skill-card">Node.js</div>
                    <div class="skill-card">Python</div>
                    <div class="skill-card">SQL</div>
                </div>
            </div>
            <div>
                <h3 class="section-title">Experience</h3>
                <p>Currently working as a Senior Developer at TechCorp, leading a team of 5 developers in building enterprise-level web applications. Previously, I worked at StartupX where I developed scalable solutions for e-commerce platforms.</p>
            </div>
        </div>
    </section>

    <section id="projects">
        <div class="container">
            <h2 class="section-title">Recent Projects</h2>
            <div class="projects-grid">
                <div class="project-card">
                    <img src="2.png" alt="Project 1" class="project-image">
                    <div class="project-info">
                        <h3 class="project-title">E-commerce Platform</h3>
                        <p class="project-description">A full-featured online store built with React and Node.js, featuring real-time inventory management and secure payment processing.</p>
                        <a href="#" class="btn">View Project</a>
                    </div>
                </div>
                <div class="project-card">
                    <img src="3.webp" alt="Project 2" class="project-image">
                    <div class="project-info">
                        <h3 class="project-title">Task Management App</h3>
                        <p class="project-description">A collaborative task management tool with real-time updates and team collaboration features.</p>
                        <a href="#" class="btn">View Project</a>
                    </div>
                </div>
                <div class="project-card">
                    <img src="4.jpg" alt="Project 3" class="project-image">
                    <div class="project-info">
                        <h3 class="project-title">Weather Dashboard</h3>
                        <p class="project-description">A weather forecasting application using modern APIs and data visualization.</p>
                        <a href="#" class="btn">View Project</a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <footer>
        <div class="container">
            <p>© 2025 Sakshi S. All rights reserved.</p>
        </div>
    </footer>
</body>
</html>
