<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Danganronpa:Last Ultimate</title>
    <style>
        /* Basic Reset & Typography */
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            line-height: 1.6;
            color: #800000;
            background-color: #330000;
        }
        a {
            text-decoration: none;
            color: inherit;
        }

        /* Header & Navigation */
        header {
            background-color: #222;
            color: #fff;
            padding: 1rem 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .logo {
            font-size: 1.5rem;
            font-weight: bold;
        }
        nav ul {
            list-style: none;
            display: flex;
            gap: 1.5rem;
        }
        nav a:hover {
            color: #4da6ff;
        }

        /* Hero Section */
        .hero {
            background-color: #e9ecef;
            text-align: center;
            padding: 4rem 2rem;
            border-bottom: 1px solid #ddd;
        }
        .hero h1 {
            font-size: 2.5rem;
            margin-bottom: 1rem;
        }
        .hero p {
            font-size: 1.1rem;
            color: #555;
            max-width: 600px;
            margin: 0 auto 1.5rem;
        }
        .btn {
            display: inline-block;
            background-color: #0066cc;
            color: #fff;
            padding: 0.75rem 1.5rem;
            border-radius: 4px;
            font-weight: bold;
        }
        .btn:hover {
            background-color: #0052a3;
        }

        /* Main Content Container */
        .container {
            max-width: 1100px;
            margin: 2rem auto;
            padding: 0 2rem;
        }
        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
        }
        .card {
            background: #fff;
            padding: 1.5rem;
            border: 1px solid #ddd;
            border-radius: 6px;
        }
        .card h2 {
            margin-bottom: 0.75rem;
            font-size: 1.25rem;
        }

        /* Footer */
        footer {
            background-color: #222;
            color: #aaa;
            text-align: center;
            padding: 1.5rem;
            margin-top: 3rem;
            font-size: 0.9rem;
        }

        /* Mobile Adjustments */
        @media (max-width: 600px) {
            header {
                flex-direction: column;
                gap: 1rem;
            }
        }
    </style>
</head>
<body>

    <header>
        <div class="logo">BrandName</div>
        <nav>
            <ul>
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#services">Services</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>

    <section class="hero" id="home">
        <h1>Welcome to Your Website</h1>
        <p>A clean, classic HTML and CSS foundation ready for your custom content, images, and styling.</p>
        <a href="#services" class="btn">Learn More</a>
    </section>

    <main class="container" id="services">
        <div class="grid">
            <article class="card">
                <h2>Section One</h2>
                <p>Use this block to highlight a core feature, portfolio piece, or recent update.</p>
            </article>
            <article class="card">
                <h2>Section Two</h2>
                <p>The CSS Grid layout automatically adjusts the columns to fit desktop and mobile screens.</p>
            </article>
            <article class="card">
                <h2>Section Three</h2>
                <p>Keep the CSS inside the style tag for single-page projects, or move it to an external file.</p>
            </article>
        </div>
    </main>

    <footer id="contact">
        <p>&copy; 2026 =Danganronpa Last Ultimate. All rights reserved.</p>
    </footer>

</body>
</html>
