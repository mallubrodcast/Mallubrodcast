<!DOCTYPE html>
<html lang="ml">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mallu Broadcast | Listen to Malayalam Stories, Books & Podcasts</title>
    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+Malayalam:wght@400;600;700&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    
    <style>
        :root {
            --bg-main: #121212;
            --bg-sec: #181818;
            --bg-card: #282828;
            --bg-card-hover: #333333;
            --primary-accent: #1DB954;
            --primary-accent-hover: #1ed760;
            --text-main: #FFFFFF;
            --text-sec: #B3B3B3;
            --glass-bg: rgba(255, 255, 255, 0.04);
            --glass-border: rgba(255, 255, 255, 0.08);
            --nav-height: 70px;
            --radius-sm: 8px;
            --radius-md: 12px;
            --radius-lg: 20px;
            --transition: all 0.3s cubic-bezier(0.25, 0.8, 0.25, 1);
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            background-color: var(--bg-main);
            color: var(--text-main);
            font-family: 'Plus Jakarta Sans', 'Noto Sans Malayalam', sans-serif;
            line-height: 1.6;
            overflow-x: hidden;
            padding-bottom: 90px; /* Space for sticky player */
        }

        /* Utility Classes */
        .container {
            max-width: 1280px;
            margin: 0 auto;
            padding: 0 24px;
        }

        .btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            padding: 12px 24px;
            border-radius: 50px;
            font-weight: 700;
            font-size: 0.95rem;
            cursor: pointer;
            border: none;
            transition: var(--transition);
            text-decoration: none;
        }

        .btn-primary {
            background-color: var(--primary-accent);
            color: #000000;
        }

        .btn-primary:hover {
            background-color: var(--primary-accent-hover);
            transform: scale(1.04);
        }

        .btn-secondary {
            background-color: transparent;
            color: var(--text-main);
            border: 1px solid var(--text-sec);
        }

        .btn-secondary:hover {
            border-color: var(--text-main);
            background-color: rgba(255, 255, 255, 0.1);
        }

        .btn-icon {
            background: rgba(255, 255, 255, 0.1);
            border: none;
            color: var(--text-main);
            width: 40px;
            height: 40px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            transition: var(--transition);
        }

        .btn-icon:hover {
            background: rgba(255, 255, 255, 0.2);
            color: var(--primary-accent);
            transform: scale(1.08);
        }

        .section-header {
            display: flex;
            justify-content: space-between;
            align-items: flex-end;
            margin-bottom: 24px;
        }

        .section-title {
            font-size: 1.75rem;
            font-weight: 800;
            letter-spacing: -0.5px;
        }

        .section-subtitle {
            color: var(--text-sec);
            font-size: 0.95rem;
            margin-top: 4px;
        }

        .see-all {
            color: var(--text-sec);
            font-size: 0.9rem;
            font-weight: 700;
            text-decoration: none;
            transition: var(--transition);
        }

        .see-all:hover {
            color: var(--primary-accent);
        }

        /* Navbar */
        .navbar {
            position: sticky;
            top: 0;
            height: var(--nav-height);
            background: rgba(18, 18, 18, 0.85);
            backdrop-filter: blur(16px);
            -webkit-backdrop-filter: blur(16px);
            z-index: 1000;
            border-bottom: 1px solid var(--glass-border);
        }

        .nav-container {
            display: flex;
            align-items: center;
            justify-content: space-between;
            height: 100%;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 10px;
            font-weight: 800;
            font-size: 1.35rem;
            color: var(--text-main);
            text-decoration: none;
            letter-spacing: -0.5px;
        }

        .logo-icon {
            width: 32px;
            height: 32px;
            background: var(--primary-accent);
            border-radius: 8px;
            display: grid;
            place-items: center;
        }

        .nav-links {
            display: flex;
            align-items: center;
            gap: 20px;
            list-style: none;
        }

        .nav-links a {
            color: var(--text-sec);
            text-decoration: none;
            font-weight: 600;
            font-size: 0.9rem;
            transition: var(--transition);
        }

        .nav-links a:hover, .nav-links a.active {
            color: var(--text-main);
        }

        .nav-search {
            position: relative;
            width: 220px;
        }

        .nav-search input {
            width: 100%;
            background: var(--bg-card);
            border: 1px solid transparent;
            padding: 8px 16px 8px 36px;
            border-radius: 20px;
            color: var(--text-main);
            font-size: 0.85rem;
            outline: none;
            transition: var(--transition);
        }

        .nav-search input:focus {
            border-color: var(--primary-accent);
            background: var(--bg-sec);
        }

        .nav-search svg {
            position: absolute;
            left: 12px;
            top: 50%;
            transform: translateY(-50%);
            fill: var(--text-sec);
        }

        .auth-btns {
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .mobile-menu-btn {
            display: none;
            background: none;
            border: none;
            color: var(--text-main);
            cursor: pointer;
        }

        /* Hero Section */
        .hero-section {
            padding: 60px 0;
            background: radial-gradient(circle at 20% 20%, rgba(29, 185, 84, 0.15) 0%, rgba(18, 18, 18, 1) 70%);
        }

        .hero-grid {
            display: grid;
            grid-template-columns: 360px 1fr;
            gap: 48px;
            align-items: center;
        }

        .hero-artwork {
            width: 100%;
            aspect-ratio: 1;
            border-radius: var(--radius-lg);
            background: linear-gradient(135deg, #282828 0%, #181818 100%);
            box-shadow: 0 20px 40px rgba(0,0,0,0.6);
            overflow: hidden;
            position: relative;
            border: 1px solid var(--glass-border);
        }

        .hero-artwork img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: var(--transition);
        }

        .hero-content h1 {
            font-size: 3.5rem;
            font-weight: 800;
            line-height: 1.1;
            letter-spacing: -1.5px;
            margin-bottom: 12px;
        }

        .hero-tagline-ml {
            font-size: 1.25rem;
            color: var(--primary-accent);
            font-weight: 600;
            margin-bottom: 8px;
        }

        .hero-subheading {
            font-size: 1.1rem;
            color: var(--text-sec);
            max-width: 600px;
            margin-bottom: 28px;
        }

        .hero-actions {
            display: flex;
            gap: 16px;
        }

        /* Featured Podcast */
        .section-padding {
            padding: 48px 0;
        }

        .featured-card {
            background: var(--bg-sec);
            border-radius: var(--radius-lg);
            padding: 32px;
            border: 1px solid var(--glass-border);
            display: grid;
            grid-template-columns: 200px 1fr;
            gap: 32px;
            align-items: center;
            position: relative;
            overflow: hidden;
        }

        .featured-card::before {
            content: '';
            position: absolute;
            top: 0; right: 0; width: 300px; height: 100%;
            background: radial-gradient(circle, rgba(29,185,84,0.08) 0%, rgba(0,0,0,0) 70%);
            pointer-events: none;
        }

        .featured-img {
            width: 100%;
            aspect-ratio: 1;
            border-radius: var(--radius-md);
            object-fit: cover;
        }

        .featured-meta {
            display: flex;
            gap: 12px;
            font-size: 0.85rem;
            color: var(--text-sec);
            text-transform: uppercase;
            font-weight: 700;
            letter-spacing: 0.5px;
            margin-bottom: 8px;
        }

        .featured-title {
            font-size: 1.8rem;
            font-weight: 800;
            margin-bottom: 12px;
        }

        .featured-desc {
            color: var(--text-sec);
            font-size: 0.95rem;
            margin-bottom: 20px;
            max-width: 750px;
        }

        .featured-controls {
            display: flex;
            align-items: center;
            gap: 20px;
        }

        .progress-container {
            flex-grow: 1;
            max-width: 400px;
        }

        .progress-bar-bg {
            width: 100%;
            height: 6px;
            background: rgba(255,255,255,0.1);
            border-radius: 10px;
            cursor: pointer;
            position: relative;
            overflow: hidden;
        }

        .progress-bar-fill {
            width: 35%;
            height: 100%;
            background: var(--primary-accent);
            border-radius: 10px;
        }

        .time-stamps {
            display: flex;
            justify-content: space-between;
            font-size: 0.75rem;
            color: var(--text-sec);
            margin-top: 4px;
        }

        /* Category Grid */
        .categories-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
            gap: 16px;
        }

        .category-card {
            background: var(--bg-card);
            border-radius: var(--radius-md);
            padding: 20px;
            font-weight: 700;
            font-size: 1.1rem;
            text-decoration: none;
            color: var(--text-main);
            height: 120px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            transition: var(--transition);
            position: relative;
            overflow: hidden;
            border: 1px solid transparent;
        }

        .category-card:hover {
            background: var(--bg-card-hover);
            transform: translateY(-4px);
            border-color: var(--glass-border);
        }

        .category-card::after {
            content: '';
            position: absolute;
            bottom: 0;
            right: 0;
            width: 40px;
            height: 40px;
            background: var(--primary-accent);
            opacity: 0.2;
            border-radius: 50% 0 0 0;
            transition: var(--transition);
        }

        .category-card:hover::after {
            scale: 1.5;
            opacity: 0.4;
        }

        /* Cards Grid Layout (Latest Episodes / Books) */
        .cards-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
            gap: 20px;
        }

        .episode-card, .book-card {
            background: var(--bg-sec);
            border-radius: var(--radius-md);
            padding: 16px;
            transition: var(--transition);
            border: 1px solid var(--glass-border);
            display: flex;
            flex-direction: column;
            position: relative;
        }

        .episode-card:hover, .book-card:hover {
            background: var(--bg-card);
            transform: translateY(-4px);
        }

        .card-img-wrapper {
            position: relative;
            width: 100%;
            aspect-ratio: 1;
            border-radius: var(--radius-sm);
            overflow: hidden;
            margin-bottom: 12px;
        }

        .card-img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .card-play-btn {
            position: absolute;
            bottom: 12px;
            right: 12px;
            width: 44px;
            height: 44px;
            background: var(--primary-accent);
            border-radius: 50%;
            display: grid;
            place-items: center;
            opacity: 0;
            transform: translateY(10px);
            transition: var(--transition);
            box-shadow: 0 8px 16px rgba(0,0,0,0.4);
            border: none;
            cursor: pointer;
        }

        .episode-card:hover .card-play-btn, .book-card:hover .card-play-btn {
            opacity: 1;
            transform: translateY(0);
        }

        .card-badge {
            position: absolute;
            top: 8px;
            left: 8px;
            background: rgba(0,0,0,0.7);
            backdrop-filter: blur(4px);
            color: var(--primary-accent);
            font-size: 0.7rem;
            font-weight: 700;
            padding: 4px 8px;
            border-radius: 4px;
            text-transform: uppercase;
        }

        .card-title {
            font-size: 1rem;
            font-weight: 700;
            margin-bottom: 6px;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }

        .card-desc {
            font-size: 0.825rem;
            color: var(--text-sec);
            margin-bottom: 12px;
            display: -webkit-box;
            -webkit-line-clamp: 2;
            -webkit-box-orient: vertical;
            overflow: hidden;
            flex-grow: 1;
        }

        .card-footer {
            display: flex;
            align-items: center;
            justify-content: space-between;
            font-size: 0.8rem;
            color: var(--text-sec);
            border-top: 1px solid var(--glass-border);
            padding-top: 10px;
            margin-top: auto;
        }

        .card-actions-inline {
            display: flex;
            gap: 8px;
        }

        .icon-btn-sm {
            background: none;
            border: none;
            color: var(--text-sec);
            cursor: pointer;
            transition: var(--transition);
        }

        .icon-btn-sm:hover {
            color: var(--text-main);
        }

        /* Horizontal Carousel (Popular Podcasts) */
        .carousel-wrapper {
            position: relative;
            overflow: hidden;
        }

        .carousel-track {
            display: flex;
            gap: 20px;
            overflow-x: auto;
            scroll-behavior: smooth;
            padding-bottom: 12px;
            scrollbar-width: none; /* Firefox */
        }

        .carousel-track::-webkit-scrollbar {
            display: none; /* Chrome/Safari */
        }

        .carousel-item {
            min-width: 200px;
            width: 200px;
            flex-shrink: 0;
        }

        /* Search & Filter Section */
        .search-section {
            background: var(--bg-sec);
            border-radius: var(--radius-lg);
            padding: 36px;
            border: 1px solid var(--glass-border);
            margin: 32px 0;
        }

        .filter-container {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            margin-top: 20px;
        }

        .filter-pill {
            background: var(--bg-card);
            color: var(--text-sec);
            padding: 8px 18px;
            border-radius: 20px;
            font-size: 0.85rem;
            font-weight: 600;
            border: 1px solid transparent;
            cursor: pointer;
            transition: var(--transition);
        }

        .filter-pill:hover, .filter-pill.active {
            background: var(--primary-accent);
            color: #000000;
        }

        /* About Section */
        .about-card {
            background: linear-gradient(135deg, #181818 0%, #222222 100%);
            border-radius: var(--radius-lg);
            padding: 40px;
            display: grid;
            grid-template-columns: 180px 1fr;
            gap: 32px;
            align-items: center;
            border: 1px solid var(--glass-border);
        }

        .host-avatar {
            width: 180px;
            height: 180px;
            border-radius: 50%;
            object-fit: cover;
            border: 3px solid var(--primary-accent);
            box-shadow: 0 10px 20px rgba(0,0,0,0.5);
        }

        .about-text h3 {
            font-size: 0.9rem;
            text-transform: uppercase;
            letter-spacing: 1.5px;
            color: var(--primary-accent);
            margin-bottom: 6px;
        }

        .about-text h2 {
            font-size: 2.2rem;
            font-weight: 800;
            margin-bottom: 12px;
        }

        .about-text p {
            color: var(--text-sec);
            font-size: 1.05rem;
            line-height: 1.7;
        }

        /* Newsletter Section */
        .newsletter-card {
            background: radial-gradient(circle at 50% 50%, #282828 0%, #181818 100%);
            border-radius: var(--radius-lg);
            padding: 48px;
            text-align: center;
            border: 1px solid var(--glass-border);
        }

        .newsletter-card h2 {
            font-size: 2rem;
            font-weight: 800;
            margin-bottom: 10px;
        }

        .newsletter-card p {
            color: var(--text-sec);
            margin-bottom: 24px;
        }

        .newsletter-form {
            display: flex;
            max-width: 480px;
            margin: 0 auto;
            gap: 10px;
        }

        .newsletter-form input {
            flex-grow: 1;
            padding: 14px 20px;
            border-radius: 30px;
            border: 1px solid var(--glass-border);
            background: var(--bg-main);
            color: var(--text-main);
            outline: none;
        }

        .newsletter-form input:focus {
            border-color: var(--primary-accent);
        }

        /* Footer */
        .footer {
            background: var(--bg-sec);
            border-top: 1px solid var(--glass-border);
            padding: 60px 0 30px;
            margin-top: 60px;
        }

        .footer-grid {
            display: grid;
            grid-template-columns: 2fr repeat(3, 1fr);
            gap: 40px;
            margin-bottom: 40px;
        }

        .footer-brand p {
            color: var(--text-sec);
            font-size: 0.9rem;
            margin-top: 12px;
            max-width: 300px;
        }

        .footer-column h4 {
            font-size: 0.95rem;
            margin-bottom: 16px;
            color: var(--text-main);
        }

        .footer-column ul {
            list-style: none;
        }

        .footer-column li {
            margin-bottom: 10px;
        }

        .footer-column a {
            color: var(--text-sec);
            text-decoration: none;
            font-size: 0.875rem;
            transition: var(--transition);
        }

        .footer-column a:hover {
            color: var(--primary-accent);
        }

        .social-links {
            display: flex;
            gap: 12px;
            margin-top: 16px;
        }

        .footer-bottom {
            border-top: 1px solid var(--glass-border);
            padding-top: 24px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            color: var(--text-sec);
            font-size: 0.85rem;
        }

        /* Sticky Persistent Audio Player */
        .sticky-player {
            position: fixed;
            bottom: 0;
            left: 0;
            width: 100%;
            height: 80px;
            background: rgba(18, 18, 18, 0.95);
            backdrop-filter: blur(20px);
            border-top: 1px solid var(--glass-border);
            z-index: 2000;
            display: flex;
            align-items: center;
            padding: 0 24px;
        }

        .player-grid {
            width: 100%;
            display: grid;
            grid-template-columns: 250px 1fr 250px;
            align-items: center;
        }

        .player-track-info {
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .player-thumb {
            width: 52px;
            height: 52px;
            border-radius: var(--radius-sm);
            object-fit: cover;
        }

        .player-title {
            font-size: 0.9rem;
            font-weight: 700;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }

        .player-subtitle {
            font-size: 0.75rem;
            color: var(--text-sec);
        }

        .player-controls-center {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 6px;
        }

        .player-buttons {
            display: flex;
            align-items: center;
            gap: 16px;
        }

        .player-progress-bar {
            width: 100%;
            max-width: 500px;
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 0.75rem;
            color: var(--text-sec);
        }

        .player-volume {
            display: flex;
            align-items: center;
            justify-content: flex-end;
            gap: 10px;
        }

        .volume-bar {
            width: 80px;
            height: 4px;
            background: rgba(255,255,255,0.2);
            border-radius: 2px;
            position: relative;
            cursor: pointer;
        }

        .volume-fill {
            width: 70%;
            height: 100%;
            background: var(--text-main);
            border-radius: 2px;
        }

        /* Responsive Breakpoints */
        @media (max-width: 992px) {
            .hero-grid {
                grid-template-columns: 1fr;
                text-align: center;
            }
            .hero-artwork {
                max-width: 280px;
                margin: 0 auto;
            }
            .hero-subheading {
                margin: 0 auto 28px;
            }
            .hero-actions {
                justify-content: center;
            }
            .featured-card {
                grid-template-columns: 1fr;
                text-align: center;
            }
            .featured-img {
                max-width: 200px;
                margin: 0 auto;
            }
            .featured-meta, .featured-controls {
                justify-content: center;
            }
            .progress-container {
                max-width: 100%;
            }
            .about-card {
                grid-template-columns: 1fr;
                text-align: center;
            }
            .host-avatar {
                margin: 0 auto;
            }
            .footer-grid {
                grid-template-columns: 1fr 1fr;
            }
            .player-grid {
                grid-template-columns: 1fr 1fr;
            }
            .player-volume {
                display: none;
            }
        }

        @media (max-width: 768px) {
            .nav-links, .nav-search, .auth-btns {
                display: none;
            }
            .mobile-menu-btn {
                display: block;
            }
            .hero-content h1 {
                font-size: 2.5rem;
            }
            .footer-grid {
                grid-template-columns: 1fr;
            }
            .newsletter-form {
                flex-direction: column;
            }
        }
    </style>
</head>
<body>

    <!-- Navigation Bar -->
    <header class="navbar">
        <div class="container nav-container">
            <a href="#" class="logo">
                <div class="logo-icon">
                    <svg width="20" height="20" viewBox="0 0 24 24" fill="#000"><path d="M12 3v10.55c-.59-.34-1.27-.55-2-.55-2.21 0-4 1.79-4 4s1.79 4 4 4 4-1.79 4-4V7h4V3h-6z"/></svg>
                </div>
                Mallu Broadcast
            </a>

            <ul class="nav-links">
                <li><a href="#home" class="active">Home</a></li>
                <li><a href="#podcasts">Podcasts</a></li>
                <li><a href="#stories">Stories</a></li>
                <li><a href="#books">Books</a></li>
                <li><a href="#categories">Categories</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>

            <div class="nav-search">
                <svg width="16" height="16" viewBox="0 0 24 24"><path d="M15.5 14h-.79l-.28-.27C15.41 12.59 16 11.11 16 9.5 16 5.91 13.09 3 9.5 3S3 5.91 3 9.5 5.91 16 9.5 16c1.61 0 3.09-.59 4.23-1.57l.27.28v.79l5 4.99L20.49 19l-4.99-5zm-6 0C7.01 14 5 11.99 5 9.5S7.01 5 9.5 5 14 7.01 14 9.5 11.99 14 9.5 14z"/></svg>
                <input type="text" placeholder="Search episodes, books...">
            </div>

            <div class="auth-btns">
                <button class="btn btn-secondary" style="padding: 8px 16px; font-size: 0.85rem;">Login</button>
                <button class="btn btn-primary" style="padding: 8px 16px; font-size: 0.85rem;">Sign Up</button>
            </div>

            <button class="mobile-menu-btn" aria-label="Toggle Menu">
                <svg width="28" height="28" viewBox="0 0 24 24" fill="currentColor"><path d="M3 18h18v-2H3v2zm0-5h18v-2H3v2zm0-7v2h18V6H3z"/></svg>
            </button>
        </div>
    </header>

    <!-- Main Content Container -->
    <main>

        <!-- Hero Section -->
        <section id="home" class="hero-section">
            <div class="container hero-grid">
                <div class="hero-artwork">
                    <img src="https://images.unsplash.com/photo-1590602847861-f357a9332bbc?auto=format&fit=crop&w=600&q=80" alt="Mallu Broadcast Podcast Art">
                </div>
                <div class="hero-content">
                    <div class="hero-tagline-ml">കേരളത്തിന്റെ കഥകൾ, പുസ്തകങ്ങൾ, ശബ്ദത്തിലൂടെ.</div>
                    <h1>Mallu Broadcast</h1>
                    <p class="hero-subheading">Discover the best Malayalam stories, public-domain literature, and inspiring audiobooks in one place. Listen anytime, anywhere—for free.</p>
                    <div class="hero-actions">
                        <button class="btn btn-primary" onclick="playEpisode('Khasakkinte Ithihasam - Episode 1', 'Audiobook Discussion')">
                            <svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor"><path d="M8 5v14l11-7z"/></svg>
                            Listen Now
                        </button>
                        <a href="#search-section" class="btn btn-secondary">Browse Library</a>
                    </div>
                </div>
            </div>
        </section>

        <!-- Featured Episode Section -->
        <section class="container section-padding">
            <div class="section-header">
                <div>
                    <h2 class="section-title">Featured Episode</h2>
                    <p class="section-subtitle">Handpicked story for this week</p>
                </div>
            </div>

            <div class="featured-card">
                <img src="https://images.unsplash.com/photo-1544716278-ca5e3f4abd8c?auto=format&fit=crop&w=400&q=80" alt="Episode Cover" class="featured-img">
                <div>
                    <div class="featured-meta">
                        <span>Famous Books</span> • <span>45 Mins</span> • <span>Aug 24, 2026</span>
                    </div>
                    <h3 class="featured-title">Chemmeen: The Eternal Tale of Love & Sea</h3>
                    <p class="featured-desc">Immerse yourself in Thakazhi Sivasankara Pillai’s masterpiece. A dramatic journey into the lives, mythologies, and emotions of Kerala's coastal fishing community.</p>
                    <div class="featured-controls">
                        <button class="btn-icon" style="background: var(--primary-accent); color: #000; width: 50px; height: 50px;" onclick="playEpisode('Chemmeen: The Eternal Tale', 'Famous Books')">
                            <svg width="24" height="24" viewBox="0 0 24 24" fill="currentColor"><path d="M8 5v14l11-7z"/></svg>
                        </button>
                        <div class="progress-container">
                            <div class="progress-bar-bg">
                                <div class="progress-bar-fill"></div>
                            </div>
                            <div class="time-stamps">
                                <span>15:40</span>
                                <span>45:00</span>
                            </div>
                        </div>
                        <button class="btn-icon" aria-label="Bookmark"><svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor"><path d="M17 3H7c-1.1 0-1.99.9-1.99 2L5 21l7-3 7 3V5c0-1.1-.9-2-2-2z"/></svg></button>
                        <button class="btn-icon" aria-label="Share"><svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor"><path d="M18 16.08c-.76 0-1.44.3-1.96.77L8.91 12.7c.05-.23.09-.46.09-.7s-.04-.47-.09-.7l7.05-4.11c.54.5 1.25.81 2.04.81 1.66 0 3-1.34 3-3s-1.34-3-3-3-3 1.34-3 3c0 .24.04.47.09.7L8.04 9.81C7.5 9.31 6.79 9 6 9c-1.66 0-3 1.34-3 3s1.34 3 3 3c.79 0 1.5-.31 2.04-.81l7.12 4.16c-.05.21-.08.43-.08.65 0 1.61 1.31 2.92 2.92 2.92 1.61 0 2.92-1.31 2.92-2.92s-1.31-2.92-2.92-2.92z"/></svg></button>
                    </div>
                </div>
            </div>
        </section>

        <!-- Categories Section -->
        <section id="categories" class="container section-padding">
            <div class="section-header">
                <div>
                    <h2 class="section-title">Explore Categories</h2>
                    <p class="section-subtitle">Browse audio content by topics you love</p>
                </div>
            </div>
            <div class="categories-grid">
                <a href="#" class="category-card">Malayalam Stories</a>
                <a href="#" class="category-card">Famous Books</a>
                <a href="#" class="category-card">Audiobooks</a>
                <a href="#" class="category-card">History & Heritage</a>
                <a href="#" class="category-card">Mythology</a>
                <a href="#" class="category-card">Kids Stories</a>
                <a href="#" class="category-card">Motivation</a>
                <a href="#" class="category-card">Education</a>
                <a href="#" class="category-card">Culture & Life</a>
                <a href="#" class="category-card">Poetry & Kavyam</a>
            </div>
        </section>

        <!-- Latest Episodes -->
        <section id="podcasts" class="container section-padding">
            <div class="section-header">
                <div>
                    <h2 class="section-title">Latest Episodes</h2>
                    <p class="section-subtitle">Fresh audio updates every week</p>
                </div>
                <a href="#" class="see-all">See All</a>
            </div>

            <div class="cards-grid">
                <!-- Episode 1 -->
                <div class="episode-card">
                    <div class="card-img-wrapper">
                        <img src="https://images.unsplash.com/photo-1516979187457-637abb4f9353?auto=format&fit=crop&w=400&q=80" class="card-img" alt="Episode Thumbnail">
                        <button class="card-play-btn" onclick="playEpisode('Aitihyamala: The Legend of Kayamkulam Kochunni', 'History')">
                            <svg width="20" height="20" viewBox="0 0 24 24" fill="#000"><path d="M8 5v14l11-7z"/></svg>
                        </button>
                    </div>
                    <div class="card-title">Aitihyamala Legends</div>
                    <div class="card-desc">Tales of Kayamkulam Kochunni and the mystical lore of ancient Travancore.</div>
                    <div class="card-footer">
                        <span>32 mins</span>
                        <div class="card-actions-inline">
                            <button class="icon-btn-sm" aria-label="Like"><svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/></svg></button>
                            <button class="icon-btn-sm" aria-label="Save"><svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M17 3H7c-1.1 0-1.99.9-1.99 2L5 21l7-3 7 3V5c0-1.1-.9-2-2-2z"/></svg></button>
                        </div>
                    </div>
                </div>

                <!-- Episode 2 -->
                <div class="episode-card">
                    <div class="card-img-wrapper">
                        <img src="https://images.unsplash.com/photo-1457369804613-52c61a468e7d?auto=format&fit=crop&w=400&q=80" class="card-img" alt="Episode Thumbnail">
                        <button class="card-play-btn" onclick="playEpisode('Balyakalasakhi - Chapter 1 Analysis', 'Literature')">
                            <svg width="20" height="20" viewBox="0 0 24 24" fill="#000"><path d="M8 5v14l11-7z"/></svg>
                        </button>
                    </div>
                    <div class="card-title">Balyakalasakhi Insights</div>
                    <div class="card-desc">Vaikom Muhammad Basheer's poignant masterpiece on love, friendship, and fate.</div>
                    <div class="card-footer">
                        <span>28 mins</span>
                        <div class="card-actions-inline">
                            <button class="icon-btn-sm"><svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/></svg></button>
                            <button class="icon-btn-sm"><svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M17 3H7c-1.1 0-1.99.9-1.99 2L5 21l7-3 7 3V5c0-1.1-.9-2-2-2z"/></svg></button>
                        </div>
                    </div>
                </div>

                <!-- Episode 3 -->
                <div class="episode-card">
                    <div class="card-img-wrapper">
                        <img src="https://images.unsplash.com/photo-1506744038136-46273834b3fb?auto=format&fit=crop&w=400&q=80" class="card-img" alt="Episode Thumbnail">
                        <button class="card-play-btn" onclick="playEpisode('Western Ghats: History & Ecology', 'Culture')">
                            <svg width="20" height="20" viewBox="0 0 24 24" fill="#000"><path d="M8 5v14l11-7z"/></svg>
                        </button>
                    </div>
                    <div class="card-title">Stories of Western Ghats</div>
                    <div class="card-desc">Exploring the rich bio-diversity and historical heritage embedded in Kerala's green hills.</div>
                    <div class="card-footer">
                        <span>40 mins</span>
                        <div class="card-actions-inline">
                            <button class="icon-btn-sm"><svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/></svg></button>
                            <button class="icon-btn-sm"><svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M17 3H7c-1.1 0-1.99.9-1.99 2L5 21l7-3 7 3V5c0-1.1-.9-2-2-2z"/></svg></button>
                        </div>
                    </div>
                </div>

                <!-- Episode 4 -->
                <div class="episode-card">
                    <div class="card-img-wrapper">
                        <img src="https://images.unsplash.com/photo-1512820790803-83ca734da794?auto=format&fit=crop&w=400&q=80" class="card-img" alt="Episode Thumbnail">
                        <button class="card-play-btn" onclick="playEpisode('Mindset Shift in Malayalam', 'Motivation')">
                            <svg width="20" height="20" viewBox="0 0 24 24" fill="#000"><path d="M8 5v14l11-7z"/></svg>
                        </button>
                    </div>
                    <div class="card-title">Daily Motivation</div>
                    <div class="card-desc">Simple, impactful daily habits and motivational lessons spoken in warm, authentic Malayalam.</div>
                    <div class="card-footer">
                        <span>18 mins</span>
                        <div class="card-actions-inline">
                            <button class="icon-btn-sm"><svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/></svg></button>
                            <button class="icon-btn-sm"><svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M17 3H7c-1.1 0-1.99.9-1.99 2L5 21l7-3 7 3V5c0-1.1-.9-2-2-2z"/></svg></button>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Popular Podcasts (Horizontal Scroll) -->
        <section class="container section-padding">
            <div class="section-header">
                <div>
                    <h2 class="section-title">Popular Shows</h2>
                    <p class="section-subtitle">Trending across listeners in Kerala & abroad</p>
                </div>
            </div>

            <div class="carousel-wrapper">
                <div class="carousel-track">
                    <div class="carousel-item episode-card">
                        <div class="card-img-wrapper">
                            <img src="https://images.unsplash.com/photo-1478737270239-2f02b77fc618?auto=format&fit=crop&w=300&q=80" class="card-img" alt="Popular Show">
                            <button class="card-play-btn" onclick="playEpisode('Kathakalum Kavyangalum', 'Poetry')"><svg width="20" height="20" viewBox="0 0 24 24" fill="#000"><path d="M8 5v14l11-7z"/></svg></button>
                        </div>
                        <div class="card-title">Kathakalum Kavyangalum</div>
                        <div class="card-desc">Host ALFY</div>
                    </div>

                    <div class="carousel-item episode-card">
                        <div class="card-img-wrapper">
                            <img src="https://images.unsplash.com/photo-1461360370896-922624d12aa1?auto=format&fit=crop&w=300&q=80" class="card-img" alt="Popular Show">
                            <button class="card-play-btn" onclick="playEpisode('Charithram Enna Samudram', 'History')"><svg width="20" height="20" viewBox="0 0 24 24" fill="#000"><path d="M8 5v14l11-7z"/></svg></button>
                        </div>
                        <div class="card-title">Charithra Veedhi</div>
                        <div class="card-desc">Kerala History Unfolded</div>
                    </div>

                    <div class="carousel-item episode-card">
                        <div class="card-img-wrapper">
                            <img src="https://images.unsplash.com/photo-1497633762265-9d179a990aa6?auto=format&fit=crop&w=300&q=80" class="card-img" alt="Popular Show">
                            <button class="card-play-btn" onclick="playEpisode('Children Folk Tales', 'Kids')"><svg width="20" height="20" viewBox="0 0 24 24" fill="#000"><path d="M8 5v14l11-7z"/></svg></button>
                        </div>
                        <div class="card-title">Muthassikathakal</div>
                        <div class="card-desc">Bedtime Stories for Kids</div>
                    </div>

                    <div class="carousel-item episode-card">
                        <div class="card-img-wrapper">
                            <img src="https://images.unsplash.com/photo-1519682337058-a94d519337bc?auto=format&fit=crop&w=300&q=80" class="card-img" alt="Popular Show">
                            <button class="card-play-btn" onclick="playEpisode('Public Domain Books', 'Audiobooks')"><svg width="20" height="20" viewBox="0 0 24 24" fill="#000"><path d="M8 5v14l11-7z"/></svg></button>
                        </div>
                        <div class="card-title">Classic Malayalam Audiobooks</div>
                        <div class="card-desc">Narrated by ALFY</div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Search & Filter Section -->
        <section id="search-section" class="container">
            <div class="search-section">
                <h2 class="section-title">Search & Filter Audio Library</h2>
                <p class="section-subtitle">Find exact topics, literary works, or specific durations</p>
                <div class="filter-container">
                    <button class="filter-pill active">All Content</button>
                    <button class="filter-pill">Stories</button>
                    <button class="filter-pill">Books</button>
                    <button class="filter-pill">Authors</button>
                    <button class="filter-pill">Under 20 Mins</button>
                    <button class="filter-pill">Recently Added</button>
                </div>
            </div>
        </section>

        <!-- Book Library Grid -->
        <section id="books" class="container section-padding">
            <div class="section-header">
                <div>
                    <h2 class="section-title">Malayalam Book Library</h2>
                    <p class="section-subtitle">Listen to public-domain literature & book reviews</p>
                </div>
            </div>

            <div class="cards-grid">
                <div class="book-card">
                    <div class="card-img-wrapper">
                        <span class="card-badge">Audio Available</span>
                        <img src="https://images.unsplash.com/photo-1543002588-bfa74002ed7e?auto=format&fit=crop&w=400&q=80" class="card-img" alt="Book Cover">
                    </div>
                    <div class="card-title">Indulekha</div>
                    <div class="card-desc">Author: O. Chandu Menon</div>
                    <button class="btn btn-primary" style="width: 100%; font-size: 0.85rem; padding: 8px;" onclick="playEpisode('Indulekha Audiobook', 'O. Chandu Menon')">
                        ▶ Listen to Book
                    </button>
                </div>

                <div class="book-card">
                    <div class="card-img-wrapper">
                        <span class="card-badge">Audio Available</span>
                        <img src="https://images.unsplash.com/photo-1495640388908-05fa85288e61?auto=format&fit=crop&w=400&q=80" class="card-img" alt="Book Cover">
                    </div>
                    <div class="card-title">Marthandavarma</div>
                    <div class="card-desc">Author: C. V. Raman Pillai</div>
                    <button class="btn btn-primary" style="width: 100%; font-size: 0.85rem; padding: 8px;" onclick="playEpisode('Marthandavarma Audiobook', 'C. V. Raman Pillai')">
                        ▶ Listen to Book
                    </button>
                </div>

                <div class="book-card">
                    <div class="card-img-wrapper">
                        <span class="card-badge">Discussion</span>
                        <img src="https://images.unsplash.com/photo-1532012197267-da84d127e765?auto=format&fit=crop&w=400&q=80" class="card-img" alt="Book Cover">
                    </div>
                    <div class="card-title">Randidangazhi</div>
                    <div class="card-desc">Author: Thakazhi Sivasankara Pillai</div>
                    <button class="btn btn-primary" style="width: 100%; font-size: 0.85rem; padding: 8px;" onclick="playEpisode('Randidangazhi Discussion', 'Thakazhi')">
                        ▶ Listen Review
                    </button>
                </div>

                <div class="book-card">
                    <div class="card-img-wrapper">
                        <span class="card-badge">Audio Available</span>
                        <img src="https://images.unsplash.com/photo-1512820790803-83ca734da794?auto=format&fit=crop&w=400&q=80" class="card-img" alt="Book Cover">
                    </div>
                    <div class="card-title">Khasakkinte Ithihasam</div>
                    <div class="card-desc">Author: O. V. Vijayan</div>
                    <button class="btn btn-primary" style="width: 100%; font-size: 0.85rem; padding: 8px;" onclick="playEpisode('Khasakkinte Ithihasam', 'O. V. Vijayan')">
                        ▶ Listen to Book
                    </button>
                </div>
            </div>
        </section>

        <!-- About Section -->
        <section id="about" class="container section-padding">
            <div class="about-card">
                <img src="https://images.unsplash.com/photo-1534528741775-53994a69daeb?auto=format&fit=crop&w=400&q=80" alt="Host ALFY" class="host-avatar">
                <div class="about-text">
                    <h3>Podcast Host & Creator</h3>
                    <h2>Meet ALFY</h2>
                    <p>"ALFY brings Malayalam stories, literature, educational discussions, and inspiring podcasts together in one place to make learning and entertainment accessible to everyone."</p>
                </div>
            </div>
        </section>

        <!-- Newsletter Subscription -->
        <section class="container section-padding">
            <div class="newsletter-card">
                <h2>Never Miss a New Episode</h2>
                <p>Subscribe to our newsletter for weekly episode releases, book highlights, and exclusive audio stories.</p>
                <form class="newsletter-form" onsubmit="event.preventDefault(); alert('Thank you for subscribing to Mallu Broadcast!');">
                    <input type="email" placeholder="Enter your email address..." required>
                    <button type="submit" class="btn btn-primary">Subscribe</button>
                </form>
            </div>
        </section>

    </main>

    <!-- Footer -->
    <footer id="contact" class="footer">
        <div class="container">
            <div class="footer-grid">
                <div class="footer-brand">
                    <a href="#" class="logo">
                        <div class="logo-icon">
                            <svg width="20" height="20" viewBox="0 0 24 24" fill="#000"><path d="M12 3v10.55c-.59-.34-1.27-.55-2-.55-2.21 0-4 1.79-4 4s1.79 4 4 4 4-1.79 4-4V7h4V3h-6z"/></svg>
                        </div>
                        Mallu Broadcast
                    </a>
                    <p>Discover Malayalam stories, literature, and podcasts in a premium audio-first experience.</p>
                </div>

                <div class="footer-column">
                    <h4>Navigation</h4>
                    <ul>
                        <li><a href="#home">Home</a></li>
                        <li><a href="#podcasts">Podcasts</a></li>
                        <li><a href="#stories">Stories</a></li>
                        <li><a href="#books">Books</a></li>
                    </ul>
                </div>

                <div class="footer-column">
                    <h4>Info & Support</h4>
                    <ul>
                        <li><a href="#about">About Host</a></li>
                        <li><a href="#">Privacy Policy</a></li>
                        <li><a href="#">Terms of Service</a></li>
                        <li><a href="#">FAQ</a></li>
                    </ul>
                </div>

                <div class="footer-column">
                    <h4>Connect With Us</h4>
                    <p style="font-size: 0.85rem; color: var(--text-sec); margin-bottom: 12px;">Follow ALFY on social channels:</p>
                    <div class="social-links">
                        <button class="btn-icon" aria-label="Facebook">FB</button>
                        <button class="btn-icon" aria-label="Instagram">IG</button>
                        <button class="btn-icon" aria-label="YouTube">YT</button>
                        <button class="btn-icon" aria-label="Telegram">TG</button>
                    </div>
                </div>
            </div>

            <div class="footer-bottom">
                <p>&copy; 2026 Mallu Broadcast. All Rights Reserved. Created with passion for Malayalam audio literature.</p>
                <p>Host: ALFY</p>
            </div>
        </div>
    </footer>

    <!-- Sticky Persistent Player (Spotify Style) -->
    <div class="sticky-player">
        <div class="player-grid">
            <div class="player-track-info">
                <img src="https://images.unsplash.com/photo-1544716278-ca5e3f4abd8c?auto=format&fit=crop&w=100&q=80" id="now-playing-img" class="player-thumb" alt="Now Playing">
                <div>
                    <div class="player-title" id="now-playing-title">Chemmeen: The Eternal Tale</div>
                    <div class="player-subtitle" id="now-playing-sub">Mallu Broadcast • ALFY</div>
                </div>
            </div>

            <div class="player-controls-center">
                <div class="player-buttons">
                    <button class="icon-btn-sm" aria-label="Previous"><svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor"><path d="M6 6h2v12H6zm3.5 6l8.5 6V6z"/></svg></button>
                    <button class="btn-icon" id="global-play-btn" style="background: var(--text-main); color: #000; width: 36px; height: 36px;" onclick="togglePlay()" aria-label="Play/Pause">
                        <svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor" id="play-icon"><path d="M8 5v14l11-7z"/></svg>
                    </button>
                    <button class="icon-btn-sm" aria-label="Next"><svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor"><path d="M6 18l8.5-6L6 6v12zM16 6v12h2V6h-2z"/></svg></button>
                </div>
                <div class="player-progress-bar">
                    <span>15:40</span>
                    <div class="progress-bar-bg" style="flex-grow: 1;">
                        <div class="progress-bar-fill" id="sticky-progress"></div>
                    </div>
                    <span>45:00</span>
                </div>
            </div>

            <div class="player-volume">
                <svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor"><path d="M3 9v6h4l5 5V4L7 9H3zm13.5 3c0-1.77-1.02-3.29-2.5-4.03v8.05c1.48-.73 2.5-2.25 2.5-4.02z"/></svg>
                <div class="volume-bar">
                    <div class="volume-fill"></div>
                </div>
            </div>
        </div>
    </div>

    <!-- JavaScript Interactivity -->
    <script>
        let isPlaying = false;

        function togglePlay() {
            const playIcon = document.getElementById('play-icon');
            isPlaying = !isPlaying;

            if (isPlaying) {
                // Pause Icon SVG
                playIcon.innerHTML = '<path d="M6 19h4V5H6v14zm8-14v14h4V5h-4z"/>';
            } else {
                // Play Icon SVG
                playIcon.innerHTML = '<path d="M8 5v14l11-7z"/>';
            }
        }

        function playEpisode(title, subtitle) {
            document.getElementById('now-playing-title').textContent = title;
            document.getElementById('now-playing-sub').textContent = subtitle + ' • ALFY';
            
            if (!isPlaying) {
                togglePlay();
            }
        }

        // Filter Pills Toggle
        const filterPills = document.querySelectorAll('.filter-pill');
        filterPills.forEach(pill => {
            pill.addEventListener('click', () => {
                filterPills.forEach(p => p.classList.remove('active'));
                pill.classList.add('active');
            });
        });
    </script>
</body>
</html>
