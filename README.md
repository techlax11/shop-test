# shop-test
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tech-Lax | The Digital Edge</title>
    <script src="https://unpkg.com/lucide@latest"></script>
    <style>
        :root {
            --bg: #050505;
            --surface: #121212;
            --accent: #00f2ff; /* Electric Cyan */
            --text-main: #ffffff;
            --text-dim: #a1a1a1;
            --glass: rgba(255, 255, 255, 0.03);
        }

        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { font-family: 'Inter', sans-serif; background: var(--bg); color: var(--text-main); overflow-x: hidden; }

        /* Navigation */
        nav {
            display: flex; justify-content: space-between; align-items: center;
            padding: 1.5rem 5%; background: rgba(5, 5, 5, 0.8);
            backdrop-filter: blur(15px); position: sticky; top: 0; z-index: 1000;
            border-bottom: 1px solid var(--glass);
        }
        .logo { font-weight: 800; font-size: 1.4rem; letter-spacing: -1px; text-transform: uppercase; }
        .logo span { color: var(--accent); }
        .nav-links a { text-decoration: none; color: var(--text-dim); margin-left: 2rem; font-size: 0.9rem; transition: 0.3s; }
        .nav-links a:hover { color: var(--accent); }

        /* Hero Section */
        header {
            height: 80vh; display: flex; flex-direction: column; justify-content: center;
            align-items: center; text-align: center; padding: 0 5%;
            background: radial-gradient(circle at center, #112233 0%, #050505 70%);
        }
        .badge { background: var(--glass); padding: 8px 16px; border-radius: 20px; border: 1px solid var(--accent); color: var(--accent); font-size: 0.7rem; font-weight: bold; letter-spacing: 1px; margin-bottom: 20px; }
        h1 { font-size: clamp(2.5rem, 8vw, 5rem); line-height: 1; letter-spacing: -3px; margin-bottom: 20px; }
        header p { color: var(--text-dim); max-width: 600px; margin-bottom: 30px; font-size: 1.1rem; }

        /* Gear Analysis Grid */
        .section-label { padding: 60px 5% 20px; font-size: 0.8rem; color: var(--accent); letter-spacing: 2px; text-transform: uppercase; }
        .analysis-grid {
            display: grid; grid-template-columns: 2fr 1fr; gap: 20px; padding: 0 5% 80px;
        }
        .featured-post {
            background: var(--surface); border-radius: 20px; overflow: hidden; position: relative;
            border: 1px solid var(--glass); transition: 0.4s;
        }
        .featured-post img { width: 100%; height: 500px; object-fit: cover; opacity: 0.6; }
        .post-content { position: absolute; bottom: 0; padding: 40px; background: linear-gradient(transparent, rgba(0,0,0,0.9)); }
        
        /* The Shop - Lifestyle Integration */
        .shop-preview { background: #0a0a0a; padding: 100px 5%; }
        .shop-header { display: flex; justify-content: space-between; align-items: flex-end; margin-bottom: 40px; }
        .grid-3 { display: grid; grid-template-columns: repeat(3, 1fr); gap: 30px; }
        
        .product-card { background: var(--surface); border-radius: 15px; border: 1px solid var(--glass); padding: 15px; transition: 0.3s; }
        .product-card:hover { transform: translateY(-10px); border-color: var(--accent); }
        .product-img { width: 100%; aspect-ratio: 1/1; background: #1a1a1a; border-radius: 10px; margin-bottom: 15px; overflow: hidden; }
        .product-img img { width: 100%; height: 100%; object-fit: cover; }

        /* Buttons */
        .cta-main { background: var(--accent); color: #000; padding: 15px 35px; border-radius: 30px; text-decoration: none; font-weight: 700; transition: 0.3s; display: inline-block; }
        .cta-main:hover { box-shadow: 0 0 20px var(--accent); }

        @media (max-width: 900px) {
            .analysis-grid, .grid-3 { grid-template-columns: 1fr; }
        }
    </style>
</head>
<body>

    <nav>
        <div class="logo">TECH<span>LAX</span></div>
        <div class="nav-links">
            <a href="#">Reviews</a>
            <a href="#">The Lab</a>
            <a href="#">Shop</a>
            <a href="#">Contact</a>
        </div>
    </nav>

    <header>
        <div class="badge">EST 2024</div>
        <h1>Game Smarter.</h1>
        <p>The world's first platform dedicated to the intersection of elite lacrosse performance and emerging technology.</p>
        <div class="btn-group">
            <a href="#" class="cta-main">Explore the Lab</a>
        </div>
    </header>

    <div class="section-label">Featured Analysis</div>
    <section class="analysis-grid">
        <div class="featured-post">
            <img src="https://images.unsplash.com/photo-1544698310-74ea9d1c8258?q=80&w=2000&auto=format&fit=crop" alt="Lacrosse tech">
            <div class="post-content">
                <h2>Sensory Data: How LiDAR is changing goalie training</h2>
                <p style="color: var(--text-dim); margin-top: 10px;">We spent 48 hours in the lab with the new LiDAR tracking system...</p>
            </div>
        </div>
        <div style="display: flex; flex-direction: column; gap: 20px;">
            <div class="product-card" style="height: 50%;">
                <h3>The Gear Guide 2026</h3>
                <p style="color: var(--text-dim);">Top 10 apps for film review.</p>
            </div>
            <div class="product-card" style="height: 50%;">
                <h3>Speed Sensors</h3>
                <p style="color: var(--text-dim);">Is the data accurate?</p>
            </div>
        </div>
    </section>

    <section class="shop-preview">
        <div class="shop-header">
            <div>
                <div class="badge" style="border-color: #fff; color: #fff;">Lifestyle</div>
                <h2 style="font-size: 2.5rem; letter-spacing: -1px;">The Field Collection</h2>
            </div>
            <a href="#" style="color: var(--accent); text-decoration: none;">View All Items →</a>
        </div>

        <div class="grid-3">
            <div class="product-card">
                <div class="product-img">
                    <img src="https://images.unsplash.com/photo-1515886657613-9f3515b0c78f?q=80&w=1000&auto=format&fit=crop" alt="Lifestyle Hoody">
                </div>
                <h3>Analyst Heavy Hoodie</h3>
                <p style="color: var(--text-dim); margin: 5px 0 15px;">$65.00</p>
                <a href="#" class="cta-main" style="padding: 10px 20px; font-size: 0.8rem;">Add to Bag</a>
            </div>

            <div class="product-card">
                <div class="product-img">
                    <img src="https://images.unsplash.com/photo-1523381210434-271e8be1f52b?q=80&w=1000&auto=format&fit=crop" alt="Lifestyle Tee">
                </div>
                <h3>"Data Point" Tech Tee</h3>
                <p style="color: var(--text-dim); margin: 5px 0 15px;">$35.00</p>
                <a href="#" class="cta-main" style="padding: 10px 20px; font-size: 0.8rem;">Add to Bag</a>
            </div>

            <div class="product-card">
                <div class="product-img">
                    <img src="https://images.unsplash.com/photo-1571945153237-4929e783ee4a?q=80&w=1000&auto=format&fit=crop" alt="Lifestyle Hat">
                </div>
                <h3>Sideline Logic Cap</h3>
                <p style="color: var(--text-dim); margin: 5px 0 15px;">$28.00</p>
                <a href="#" class="cta-main" style="padding: 10px 20px; font-size: 0.8rem;">Add to Bag</a>
            </div>
        </div>
    </section>

    <footer style="padding: 100px 5%; border-top: 1px solid var(--glass); text-align: center;">
        <div class="logo">TECH<span>LAX</span></div>
        <p style="color: var(--text-dim); margin-top: 20px;">The intersection of speed and silicon.</p>
    </footer>

</body>
</html>
