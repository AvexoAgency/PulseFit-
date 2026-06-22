<!DOCTYPE html>
<html lang="bg">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PulseFit - Постигни своите фитнес цели</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;700;800&display=swap" rel="stylesheet">
    
    <style>
        /* --- Базови Стиливе --- */
        :root {
            --primary-orange: #FF5722;
            --primary-hover: #E64A19;
            --dark-bg: #0A0A0A;
            --card-bg: #141414;
            --light-bg: #FFFFFF;
            --text-light: #FFFFFF;
            --text-dark: #1A1A1A;
            --text-gray: #AAAAAA;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Montserrat', sans-serif;
        }

        body {
            background-color: var(--light-bg);
            color: var(--text-dark);
            overflow-x: hidden;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        a {
            text-transform: none;
            text-decoration: none;
            color: inherit;
        }

        /* --- Бутони --- */
        .btn {
            display: inline-block;
            background-color: var(--primary-orange);
            color: var(--text-light);
            padding: 12px 28px;
            font-weight: 700;
            border-radius: 6px;
            transition: background 0.3s ease;
            border: none;
            cursor: pointer;
            text-align: center;
        }

        .btn:hover {
            background-color: var(--primary-hover);
        }

        /* --- Навигация --- */
        header {
            background-color: var(--dark-bg);
            padding: 20px 0;
            position: sticky;
            top: 0;
            z-index: 1000;
            border-bottom: 1px solid #222;
        }

        .nav-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            display: flex;
            align-items: center;
            font-size: 24px;
            font-weight: 800;
            color: var(--text-light);
        }

        .logo i {
            color: var(--primary-orange);
            margin-right: 8px;
        }

        .nav-menu {
            display: flex;
            list-style: none;
            gap: 25px;
            align-items: center;
        }

        .nav-menu a {
            color: var(--text-gray);
            font-weight: 600;
            font-size: 14px;
            transition: color 0.3s;
        }

        .nav-menu a:hover, .nav-menu a.active {
            color: var(--primary-orange);
        }

        .nav-btn {
            padding: 8px 20px;
            font-size: 14px;
        }

        /* --- Hero Секция (Тъмна) --- */
        .hero {
            background: linear-gradient(rgba(10, 10, 10, 0.85), rgba(10, 10, 10, 0.85)), 
                        url('https://images.unsplash.com/photo-1517838277536-f5f99be501cd?q=80&w=1920&auto=format&fit=crop') no-repeat center center/cover;
            padding: 100px 0;
            color: var(--text-light);
            min-height: 80vh;
            display: flex;
            align-items: center;
        }

        .hero-content {
            max-width: 650px;
        }

        .hero h1 {
            font-size: 48px;
            font-weight: 800;
            line-height: 1.2;
            margin-bottom: 20px;
            text-transform: uppercase;
        }

        .hero p {
            font-size: 16px;
            color: var(--text-gray);
            line-height: 1.6;
            margin-bottom: 30px;
        }

        /* --- Секция Характеристики (Светла) --- */
        .features {
            padding: 80px 0;
            background-color: var(--light-bg);
            text-align: center;
        }

        .section-tag {
            color: var(--text-gray);
            font-weight: 600;
            font-size: 14px;
            text-transform: uppercase;
            margin-bottom: 5px;
            display: block;
        }

        .section-title {
            font-size: 36px;
            font-weight: 800;
            margin-bottom: 50px;
            text-transform: uppercase;
        }

        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 30px;
        }

        .feature-card {
            padding: 20px;
        }

        .feature-icon {
            font-size: 45px;
            color: var(--primary-orange);
            margin-bottom: 20px;
        }

        .feature-card h3 {
            font-size: 18px;
            font-weight: 700;
            margin-bottom: 15px;
        }

        .feature-card p {
            font-size: 14px;
            color: #666;
            line-height: 1.6;
        }

        /* --- Секция Тренировки (Тъмна) --- */
        .workouts {
            background-color: var(--dark-bg);
            color: var(--text-light);
            padding: 80px 0;
            text-align: center;
        }

        .workouts .section-title {
            color: var(--text-light);
        }

        .workouts-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
            margin-bottom: 40px;
        }

        .workout-card {
            background-color: var(--card-bg);
            border-radius: 12px;
            overflow: hidden;
            text-align: left;
            border: 1px solid #222;
            transition: transform 0.3s ease;
        }

        .workout-card:hover {
            transform: translateY(-5px);
        }

        .workout-img {
            width: 100%;
            height: 220px;
            object-fit: cover;
        }

        .workout-info {
            padding: 25px;
        }

        .workout-info h3 {
            font-size: 20px;
            font-weight: 700;
            margin-bottom: 10px;
        }

        .workout-info p {
            color: var(--text-gray);
            font-size: 14px;
            line-height: 1.5;
            margin-bottom: 20px;
        }

        .workout-meta {
            display: flex;
            gap: 15px;
            font-size: 12px;
            color: var(--primary-orange);
            font-weight: 600;
        }

        .workout-meta span i {
            margin-right: 5px;
        }

        /* --- Секция Отзиви (Светла) --- */
        .testimonials {
            padding: 80px 0;
            background-color: var(--light-bg);
            text-align: center;
        }

        .testimonials-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }

        .testimonial-card {
            background: #F9F9F9;
            padding: 30px;
            border-radius: 8px;
            text-align: left;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
        }

        .stars {
            color: #FFB300;
            margin-bottom: 15px;
            font-size: 14px;
        }

        .testimonial-card p {
            font-size: 14px;
            color: #555;
            line-height: 1.6;
            margin-bottom: 20px;
            font-style: italic;
        }

        .user-info {
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .user-avatar {
            width: 45px;
            height: 45px;
            border-radius: 50%;
            object-fit: cover;
        }

        .user-details h4 {
            font-size: 14px;
            font-weight: 700;
        }

        .user-details span {
            font-size: 12px;
            color: var(--text-gray);
        }

        /* --- Футър (Тъмeн) --- */
        footer {
            background-color: var(--dark-bg);
            color: var(--text-light);
            padding: 60px 0 20px 0;
            border-top: 1px solid #222;
        }

        .footer-grid {
            display: grid;
            grid-template-columns: 2fr 1fr 1fr 2fr;
            gap: 40px;
            margin-bottom: 40px;
        }

        .footer-brand .logo {
            margin-bottom: 15px;
        }

        .footer-brand p {
            color: var(--text-gray);
            font-size: 14px;
            line-height: 1.6;
        }

        .footer-links h4 {
            font-size: 16px;
            margin-bottom: 20px;
            text-transform: uppercase;
        }

        .footer-links ul {
            list-style: none;
        }

        .footer-links ul li {
            margin-bottom: 10px;
        }

        .footer-links ul li a {
            color: var(--text-gray);
            font-size: 14px;
            transition: color 0.3s;
        }

        .footer-links ul li a:hover {
            color: var(--primary-orange);
        }

        .social-icons {
            display: flex;
            gap: 15px;
            margin-top: 15px;
        }

        .social-icons a {
            width: 35px;
            height: 35px;
            background-color: #1A1A1A;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 50%;
            transition: background 0.3s;
        }

        .social-icons a:hover {
            background-color: var(--primary-orange);
        }

        .newsletter h4 {
            font-size: 16px;
            margin-bottom: 20px;
            text-transform: uppercase;
        }

        .newsletter p {
            color: var(--text-gray);
            font-size: 14px;
            margin-bottom: 15px;
        }

        .newsletter-form {
            display: flex;
            gap: 10px;
        }

        .newsletter-form input {
            flex: 1;
            padding: 10px 15px;
            border-radius: 6px;
            border: 1px solid #333;
            background-color: #141414;
            color: #fff;
        }

        .newsletter-form input:focus {
            outline: 1px solid var(--primary-orange);
        }

        .copyright {
            text-align: center;
            padding-top: 20px;
            border-top: 1px solid #1A1A1A;
            font-size: 12px;
            color: #555;
        }

        /* --- Медия Запитвания (Responsive) --- */
        @media (max-width: 992px) {
            .footer-grid {
                grid-template-columns: 1fr 1fr;
                gap: 30px;
            }
        }

        @media (max-width: 768px) {
            .nav-menu {
                display: none; /* За пълно мобилно меню е нужен малко JS, тук го скриваме за чистота */
            }
            
            .hero h1 {
                font-size: 36px;
            }
            
            .section-title {
                font-size: 28px;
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

    <header>
        <div class="container nav-container">
            <a href="#" class="logo">
                <i class="fa-solid fa-heart-pulse"></i>PulseFit
            </a>
            <ul class="nav-menu">
                <li><a href="#" class="active">Home</a></li>
                <li><a href="#features">Features</a></li>
                <li><a href="#workouts">Workouts</a></li>
                <li><a href="#pricing">Pricing</a></li>
                <li><a href="#blog">Blog</a></li>
            </ul>
            <a href="#trial" class="btn nav-btn">START TODAY</a>
        </div>
    </header>

    <section class="hero">
        <div class="container">
            <div class="hero-content">
                <h1>Achieve Your Fitness Goals With PulseFit</h1>
                <p>Your personalized journey to health, strength, and endurance starts here. Transform your body with expert workouts, nutrition plans, and a supportive community.</p>
                <a href="#trial" class="btn">START YOUR 7-DAY FREE TRIAL</a>
            </div>
        </div>
    </section>

    <section class="features" id="features">
        <div class="container">
            <span class="section-tag">Features</span>
            <h2 class="section-title">Train Smarter, Not Harder</h2>
            
            <div class="features-grid">
                <div class="feature-card">
                    <i class="fa-solid fa-dumbbell feature-icon"></i>
                    <h3>Personalized Workout Plans</h3>
                    <p>Transform your body with expert workouts, nutrition plans, and a supportive community.</p>
                </div>
                <div class="feature-card">
                    <i class="fa-solid fa-chart-line feature-icon"></i>
                    <h3>AI-Driven Progress Tracking</h3>
                    <p>Track your sets, reps, and cardiovascular health with our intelligent analysis models.</p>
                </div>
                <div class="feature-card">
                    <i class="fa-solid fa-utensils feature-icon"></i>
                    <h3>Nutrition & Meal Planning</h3>
                    <p>Get custom macronutrient targets and tasty, healthy recipes updated weekly.</p>
                </div>
                <div class="feature-card">
                    <i class="fa-solid fa-users feature-icon"></i>
                    <h3>Supportive Community</h3>
                    <p>Share your achievements, participate in challenges, and find local workout buddies.</p>
                </div>
            </div>
        </div>
    </section>

    <section class="workouts" id="workouts">
        <div class="container">
            <h2 class="section-title">Explore Workouts</h2>
            
            <div class="workouts-grid">
                <div class="workout-card">
                    <img src="https://images.unsplash.com/photo-1517838277536-f5f99be501cd?q=80&w=600&auto=format&fit=crop" alt="HIIT" class="workout-img">
                    <div class="workout-info">
                        <h3>HIIT Session</h3>
                        <p>High-Intensity Interval Training designed to burn maximum fat in minimum time.</p>
                        <div class="workout-meta">
                            <span><i class="fa-regular fa-clock"></i> 30-45 Min</span>
                            <span><i class="fa-solid fa-gauge-high"></i> Advanced</span>
                        </div>
                    </div>
                </div>
                <div class="workout-card">
                    <img src="https://images.unsplash.com/photo-1534438327276-14e5300c3a48?q=80&w=600&auto=format&fit=crop" alt="Strength" class="workout-img">
                    <div class="workout-info">
                        <h3>Strength Training</h3>
                        <p>Build lean muscle mass and boost your metabolism with weighted compound movements.</p>
                        <div class="workout-meta">
                            <span><i class="fa-regular fa-clock"></i> 60 Min</span>
                            <span><i class="fa-solid fa-gauge-high"></i> Intermediate</span>
                        </div>
                    </div>
                </div>
                <div class="workout-card">
                    <img src="https://images.unsplash.com/photo-1544367567-0f2fcb009e0b?q=80&w=600&auto=format&fit=crop" alt="Yoga" class="workout-img">
                    <div class="workout-info">
                        <h3>Yoga Flow</h3>
                        <p>Improve flexibility, core strength, and clear your mind with vinyasa flows.</p>
                        <div class="workout-meta">
                            <span><i class="fa-regular fa-clock"></i> 45 Min</span>
                            <span><i class="fa-solid fa-gauge-high"></i> Beginner</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section class="testimonials">
        <div class="container">
            <h2 class="section-title">Join thousands...</h2>
            <p style="color: #666; margin-top: -40px; margin-bottom: 50px;">With expert testimonials user supportive community.</p>
            
            <div class="testimonials-grid">
                <div class="testimonial-card">
                    <div class="stars">
                        <i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i>
                    </div>
                    <p>"PulseFit completely changed my daily routine. The personalized plans are easy to follow and highly effective."</p>
                    <div class="user-info">
                        <img src="https://images.unsplash.com/photo-1534528741775-53994a69daeb?q=80&w=150&auto=format&fit=crop" alt="User" class="user-avatar">
                        <div class="user-details">
                            <h4>Noma Kames</h4>
                            <span>Member</span>
                        </div>
                    </div>
                </div>
                <div class="testimonial-card">
                    <div class="stars">
                        <i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i>
                    </div>
                    <p>"The AI progress tracking keeps me motivated. Seeing the numbers go up week after week is addictive!"</p>
                    <div class="user-info">
                        <img src="https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?q=80&w=150&auto=format&fit=crop" alt="User" class="user-avatar">
                        <div class="user-details">
                            <h4>Jona Names</h4>
                            <span>Member</span>
                        </div>
                    </div>
                </div>
                <div class="testimonial-card">
                    <div class="stars">
                        <i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i>
                    </div>
                    <p>"The meal planning is incredible. It syncs perfectly with my caloric needs and the food tastes great."</p>
                    <div class="user-info">
                        <img src="https://images.unsplash.com/photo-1494790108377-be9c29b29330?q=80&w=150&auto=format&fit=crop" alt="User" class="user-avatar">
                        <div class="user-details">
                            <h4>Julia Names</h4>
                            <span>Member</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <footer>
        <div class="container footer-grid">
            <div class="footer-brand">
                <a href="#" class="logo"><i class="fa-solid fa-heart-pulse"></i>PulseFit</a>
                <p>Your ultimate digital companion to reach peak physical condition and maintain a healthy lifestyle.</p>
                <div class="social-icons">
                    <a href="#"><i class="fa-brands fa-facebook-f"></i></a>
                    <a href="#"><i class="fa-brands fa-instagram"></i></a>
                    <a href="#"><i class="fa-brands fa-youtube"></i></a>
                </div>
            </div>
            
            <div class="footer-links">
                <h4>Links</h4>
                <ul>
                    <li><a href="#">Features</a></li>
         
