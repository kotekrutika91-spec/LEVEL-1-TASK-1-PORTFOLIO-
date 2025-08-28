# LEVEL-1-TASK-1-PORTFOLIO-
This code creates a modern job board homepage with a blue gradient hero section, a navigation bar, a headline ("Find your Dream Job"), a subheadline, and a green "Upload Your Resume" button. The layout is clean and responsive, featuring sections for job listings, employer/candidate dashboards, and interactive modals for job details and applications



    <!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Elon Musk - Online Portfolio</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <style>
        body { margin: 0; font-family: Arial, sans-serif; background: #f4f4f4; }
        .navbar {
            background: #222;
            color: #fff;
            padding: 0 40px;
            display: flex;
            align-items: center;
            height: 60px;
            justify-content: space-between;
        }
        .navbar .logo { font-weight: bold; font-size: 20px; }
        .navbar ul {
            list-style: none;
            display: flex;
            margin: 0;
            padding: 0;
        }
        .navbar ul li {
            margin: 0 15px;
        }
        .navbar ul li a {
            color: #fff;
            text-decoration: none;
            font-size: 15px;
            transition: color 0.2s;
        }
        .navbar ul li a:hover {
            color: #00aaff;
        }
        .hero {
            background: #333;
            color: #fff;
            padding: 60px 0 30px 0;
            text-align: center;
        }
        .hero h1 {
            font-size: 36px;
            margin-bottom: 10px;
        }
        .hero p {
            font-size: 18px;
            margin-bottom: 20px;
        }
        .hero .btn {
            background: #00aaff;
            color: #fff;
            border: none;
            padding: 12px 30px;
            font-size: 16px;
            border-radius: 4px;
            cursor: pointer;
            transition: background 0.2s;
        }
        .hero .btn:hover {
            background: #0077cc;
        }
        .about-section {
            background: #fff;
            display: flex;
            align-items: center;
            padding: 40px 10%;
        }
        .about-img {
            flex: 1;
            text-align: center;
        }
        .about-img img {
            width: 220px;
            height: 280px;
            object-fit: cover;
            border-radius: 10px;
            border: 4px solid #eee;
        }
        .about-content {
            flex: 2;
            padding-left: 40px;
        }
        .about-content h2 {
            margin-top: 0;
            font-size: 28px;
            color: #222;
        }
        .about-content p {
            font-size: 16px;
            color: #444;
        }
        .about-content .btn {
            margin-top: 20px;
            background: #0077cc;
            color: #fff;
            border: none;
            padding: 10px 24px;
            font-size: 15px;
            border-radius: 4px;
            cursor: pointer;
        }
        .about-content .btn:hover {
            background: #005fa3;
        }
        @media (max-width: 900px) {
            .about-section { flex-direction: column; padding: 30px 5%; }
            .about-content { padding-left: 0; }
            .about-img { margin-bottom: 20px; }
        }
    </style>
</head>
<body>
    <nav class="navbar">
        <div class="logo">Online Portfolio</div>
        <ul>
            <li><a href="#">HOME</a></li>
            <li><a href="#">ABOUT ME</a></li>
            <li><a href="#">SERVICES</a></li>
            <li><a href="#">SKILLS</a></li>
            <li><a href="#">TESTIMONIAL</a></li>
            <li><a href="#">EXPERIENCE</a></li>
            <li><a href="#">WORKS</a></li>
            <li><a href="#">BLOG</a></li>
            <li><a href="#">CONTACT US</a></li>
        </ul>
    </nav>
    <section class="hero">
        <h1>ELON MUSK</h1>
        <p>
            Hi, I am a technology entrepreneur, investor, and engineer. I am the CEO of SpaceX, Tesla, and several other companies, working to revolutionize transportation on Earth and in space.
        </p>
        <button class="btn" onclick="window.location.href='#contact'">Hire Me</button>
    </section>
    <section class="about-section">
        <div class="about-img">
            <img src="c:\Users\Admin\Desktop\WhatsApp Image 2025-08-28 at 22.27.46_fece6f27.jpg"alt="" width=300">
        </div>
        <div class="about-content">
            <h2>ABOUT ME</h2>
            <p>
                I am Elon Musk, known for founding and leading innovative companies such as SpaceX, Tesla, Neuralink, and The Boring Company. My mission is to advance humanity through sustainable energy, interplanetary travel, and cutting-edge technology.
            </p>
            <p>
                With expertise in engineering, product design, and business strategy, I have launched reusable rockets, electric vehicles, and ambitious projects like Starlink and Hyperloop. I am passionate about solving global challenges and pushing the boundaries of what is possible.
            </p>
            <button class="btn" onclick="window.open('https://www.tesla.com/elon-musk', '_blank')">DOWNLOAD RESUME</button>
        </div>
    </section>
    <script>
        // You can add more interactivity here if needed
    </script>
</body>
</html>
