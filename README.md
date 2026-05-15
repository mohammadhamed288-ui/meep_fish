<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ميب توصيل المنوفية | سمك طازج يوصل لباب بيتك</title>
    <link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@400;500;700;800;900&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary: #0ea5e9;
            --primary-dark: #0284c7;
            --secondary: #f97316;
            --secondary-light: #fb923c;
            --dark: #0f172a;
            --darker: #020617;
            --light: #f8fafc;
            --gray: #64748b;
            --success: #22c55e;
        }

        * { margin: 0; padding: 0; box-sizing: border-box; }

        body {
            font-family: 'Tajawal', sans-serif;
            background: var(--darker);
            color: var(--light);
            overflow-x: hidden;
        }

        ::-webkit-scrollbar { width: 8px; }
        ::-webkit-scrollbar-track { background: var(--dark); }
        ::-webkit-scrollbar-thumb { background: var(--primary); border-radius: 4px; }

        @keyframes fadeInUp {
            from { opacity: 0; transform: translateY(40px); }
            to { opacity: 1; transform: translateY(0); }
        }
        @keyframes float {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-15px); }
        }
        @keyframes bubble {
            0% { transform: translateY(100vh) scale(0); opacity: 0; }
            10% { opacity: 0.6; }
            90% { opacity: 0.6; }
            100% { transform: translateY(-10vh) scale(1); opacity: 0; }
        }
        @keyframes wave {
            0% { transform: translateX(0) scaleY(1); }
            50% { transform: translateX(-25%) scaleY(0.8); }
            100% { transform: translateX(-50%) scaleY(1); }
        }

        .animate-on-scroll {
            opacity: 0;
            transform: translateY(40px);
            transition: all 0.8s cubic-bezier(0.16, 1, 0.3, 1);
        }
        .animate-on-scroll.visible {
            opacity: 1;
            transform: translateY(0);
        }

        /* ===== NAVBAR ===== */
        .navbar {
            position: fixed;
            top: 0;
            width: 100%;
            z-index: 1000;
            padding: 1rem 2rem;
            transition: all 0.4s ease;
            background: transparent;
        }
        .navbar.scrolled {
            background: rgba(15, 23, 42, 0.95);
            backdrop-filter: blur(20px);
            box-shadow: 0 4px 30px rgba(0,0,0,0.3);
            padding: 0.7rem 2rem;
        }
        .nav-container {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .logo {
            display: flex;
            align-items: center;
            gap: 10px;
            text-decoration: none;
        }
        .logo-icon {
            width: 45px;
            height: 45px;
            background: linear-gradient(135deg, var(--primary), var(--primary-dark));
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.4rem;
            color: white;
            box-shadow: 0 4px 15px rgba(14, 165, 233, 0.4);
        }
        .logo-text {
            font-size: 1.5rem;
            font-weight: 800;
            color: white;
        }
        .logo-text span { color: var(--secondary); }
        .nav-links {
            display: flex;
            gap: 2rem;
            list-style: none;
        }
        .nav-links a {
            color: rgba(255,255,255,0.8);
            text-decoration: none;
            font-weight: 500;
            transition: all 0.3s;
            position: relative;
        }
        .nav-links a:hover { color: var(--primary); }
        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            right: 0;
            width: 0;
            height: 2px;
            background: var(--primary);
            transition: width 0.3s;
        }
        .nav-links a:hover::after { width: 100%; }
        .nav-cta {
            background: linear-gradient(135deg, var(--secondary), var(--secondary-light));
            color: white !important;
            padding: 0.5rem 1.5rem;
            border-radius: 50px;
            font-weight: 700 !important;
        }
        .nav-cta::after { display: none !important; }
        .mobile-menu-btn {
            display: none;
            background: none;
            border: none;
            color: white;
            font-size: 1.5rem;
            cursor: pointer;
        }

        /* ===== HERO ===== */
        .hero {
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
            overflow: hidden;
            background: linear-gradient(180deg, var(--darker) 0%, #0c4a6e 50%, var(--darker) 100%);
        }
        .hero-bg-pattern {
            position: absolute;
            inset: 0;
            background-image: 
                radial-gradient(circle at 20% 50%, rgba(14, 165, 233, 0.15) 0%, transparent 50%),
                radial-gradient(circle at 80% 20%, rgba(249, 115, 22, 0.1) 0%, transparent 50%),
                radial-gradient(circle at 50% 80%, rgba(14, 165, 233, 0.1) 0%, transparent 50%);
        }
        .bubbles {
            position: absolute;
            inset: 0;
            overflow: hidden;
            pointer-events: none;
        }
        .bubble {
            position: absolute;
            border-radius: 50%;
            background: rgba(14, 165, 233, 0.2);
            border: 1px solid rgba(14, 165, 233, 0.3);
            animation: bubble linear infinite;
        }
        .hero-content {
            position: relative;
            z-index: 2;
            text-align: center;
            max-width: 900px;
            padding: 2rem;
            animation: fadeInUp 1s ease-out;
        }
        .hero-badge {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            background: rgba(14, 165, 233, 0.15);
            border: 1px solid rgba(14, 165, 233, 0.3);
            padding: 0.5rem 1.2rem;
            border-radius: 50px;
            font-size: 0.9rem;
            color: var(--primary);
            margin-bottom: 1.5rem;
            backdrop-filter: blur(10px);
        }
        .hero-badge i { color: var(--secondary); }
        .hero h1 {
            font-size: 3.5rem;
            font-weight: 900;
            line-height: 1.2;
            margin-bottom: 1.5rem;
            background: linear-gradient(135deg, #fff 0%, #7dd3fc 50%, #fff 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }
        .hero h1 .highlight {
            background: linear-gradient(135deg, var(--secondary), var(--secondary-light));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }
        .hero-subtitle {
            font-size: 1.3rem;
            color: rgba(255,255,255,0.7);
            margin-bottom: 2.5rem;
            line-height: 1.8;
        }
        .hero-buttons {
            display: flex;
            gap: 1rem;
            justify-content: center;
            flex-wrap: wrap;
        }
        .btn {
            padding: 1rem 2.5rem;
            border-radius: 50px;
            font-size: 1.1rem;
            font-weight: 700;
            text-decoration: none;
            transition: all 0.3s ease;
            display: inline-flex;
            align-items: center;
            gap: 10px;
            border: none;
            cursor: pointer;
            font-family: 'Tajawal', sans-serif;
        }
        .btn-primary {
            background: linear-gradient(135deg, var(--primary), var(--primary-dark));
            color: white;
            box-shadow: 0 10px 40px rgba(14, 165, 233, 0.4);
        }
        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 50px rgba(14, 165, 233, 0.6);
        }
        .btn-secondary {
            background: transparent;
            color: white;
            border: 2px solid rgba(255,255,255,0.3);
        }
        .btn-secondary:hover {
            background: rgba(255,255,255,0.1);
            border-color: var(--primary);
        }
        .btn-whatsapp {
            background: linear-gradient(135deg, #25d366, #128c7e);
            color: white;
            box-shadow: 0 10px 40px rgba(37, 211, 102, 0.3);
        }
        .btn-whatsapp:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 50px rgba(37, 211, 102, 0.5);
        }
        .hero-stats {
            display: flex;
            justify-content: center;
            gap: 3rem;
            margin-top: 3rem;
            flex-wrap: wrap;
        }
        .stat-item { text-align: center; }
        .stat-number {
            font-size: 2.5rem;
            font-weight: 900;
            color: var(--primary);
        }
        .stat-label {
            color: rgba(255,255,255,0.6);
            font-size: 0.9rem;
        }

        /* ===== WAVE DIVIDER ===== */
        .wave-divider {
            position: relative;
            height: 100px;
            overflow: hidden;
        }
        .wave-divider svg {
            position: absolute;
            bottom: 0;
            width: 200%;
            height: 100%;
            animation: wave 8s linear infinite;
        }

        /* ===== SECTIONS ===== */
        section { padding: 5rem 2rem; }
        .container {
            max-width: 1200px;
            margin: 0 auto;
        }
        .section-header {
            text-align: center;
            margin-bottom: 3rem;
        }
        .section-tag {
            display: inline-block;
            background: rgba(14, 165, 233, 0.1);
            border: 1px solid rgba(14, 165, 233, 0.2);
            color: var(--primary);
            padding: 0.4rem 1rem;
            border-radius: 50px;
            font-size: 0.85rem;
            font-weight: 700;
            margin-bottom: 1rem;
        }
        .section-title {
            font-size: 2.5rem;
            font-weight: 900;
            margin-bottom: 1rem;
            color: white;
        }
        .section-subtitle {
            color: var(--gray);
            font-size: 1.1rem;
            max-width: 600px;
            margin: 0 auto;
        }

        /* ===== FEATURES ===== */
        .features { background: var(--dark); }
        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
        }
        .feature-card {
            background: rgba(255,255,255,0.03);
            border: 1px solid rgba(255,255,255,0.05);
            border-radius: 20px;
            padding: 2.5rem 2rem;
            text-align: center;
            transition: all 0.4s ease;
            position: relative;
            overflow: hidden;
        }
        .feature-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 3px;
            background: linear-gradient(90deg, var(--primary), var(--secondary));
            transform: scaleX(0);
            transition: transform 0.4s ease;
        }
        .feature-card:hover::before { transform: scaleX(1); }
        .feature-card:hover {
            transform: translateY(-10px);
            border-color: rgba(14, 165, 233, 0.2);
            box-shadow: 0 20px 60px rgba(0,0,0,0.3);
        }
        .feature-icon {
            width: 70px;
            height: 70px;
            background: linear-gradient(135deg, rgba(14, 165, 233, 0.2), rgba(14, 165, 233, 0.05));
            border-radius: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 1.5rem;
            font-size: 1.8rem;
            color: var(--primary);
            border: 1px solid rgba(14, 165, 233, 0.2);
        }
        .feature-card h3 {
            font-size: 1.3rem;
            margin-bottom: 0.8rem;
            color: white;
        }
        .feature-card p {
            color: var(--gray);
            line-height: 1.7;
        }

        /* ===== PRODUCTS ===== */
        .products { background: var(--darker); }
        .products-filter {
            display: flex;
            justify-content: center;
            gap: 1rem;
            margin-bottom: 3rem;
            flex-wrap: wrap;
        }
        .filter-btn {
            background: rgba(255,255,255,0.05);
            border: 1px solid rgba(255,255,255,0.1);
            color: var(--gray);
            padding: 0.6rem 1.5rem;
            border-radius: 50px;
            cursor: pointer;
            font-family: 'Tajawal', sans-serif;
            font-weight: 600;
            transition: all 0.3s;
        }
        .filter-btn.active, .filter-btn:hover {
            background: linear-gradient(135deg, var(--primary), var(--primary-dark));
            color: white;
            border-color: transparent;
        }
        .products-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 2rem;
        }
        .product-card {
            background: rgba(255,255,255,0.03);
            border: 1px solid rgba(255,255,255,0.05);
            border-radius: 24px;
            overflow: hidden;
            transition: all 0.4s ease;
            position: relative;
        }
        .product-card:hover {
            transform: translateY(-8px);
            border-color: rgba(14, 165, 233, 0.3);
            box-shadow: 0 25px 60px rgba(0,0,0,0.4);
        }
        .product-image {
            height: 220px;
            background: linear-gradient(135deg, #1e293b, #0f172a);
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
            overflow: hidden;
        }
        .product-image i {
            font-size: 4rem;
            color: rgba(14, 165, 233, 0.3);
            transition: all 0.4s;
        }
        .product-card:hover .product-image i {
            transform: scale(1.1);
            color: rgba(14, 165, 233, 0.5);
        }
        .product-badge {
            position: absolute;
            top: 15px;
            right: 15px;
            background: linear-gradient(135deg, var(--secondary), var(--secondary-light));
            color: white;
            padding: 0.3rem 0.8rem;
            border-radius: 50px;
            font-size: 0.75rem;
            font-weight: 700;
        }
        .product-badge.new {
            background: linear-gradient(135deg, var(--success), #16a34a);
        }
        .product-info { padding: 1.5rem; }
        .product-category {
            color: var(--primary);
            font-size: 0.8rem;
            font-weight: 700;
            margin-bottom: 0.5rem;
        }
        .product-name {
            font-size: 1.2rem;
            font-weight: 700;
            color: white;
            margin-bottom: 0.5rem;
        }
        .product-desc {
            color: var(--gray);
            font-size: 0.9rem;
            margin-bottom: 1rem;
            line-height: 1.6;
        }
        .product-footer {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .product-price {
            font-size: 1.4rem;
            font-weight: 900;
            color: var(--secondary);
        }
        .product-price span {
            font-size: 0.85rem;
            color: var(--gray);
            font-weight: 400;
        }
        .product-btn {
            background: rgba(14, 165, 233, 0.1);
            border: 1px solid rgba(14, 165, 233, 0.3);
            color: var(--primary);
            padding: 0.5rem 1rem;
            border-radius: 50px;
            cursor: pointer;
            font-family: 'Tajawal', sans-serif;
            font-weight: 600;
            transition: all 0.3s;
            text-decoration: none;
            display: inline-flex;
            align-items: center;
            gap: 5px;
        }
        .product-btn:hover {
            background: var(--primary);
            color: white;
        }

        /* ===== HOW TO ORDER ===== */
        .how-to-order { background: var(--dark); position: relative; }
        .steps-container {
            display: flex;
            justify-content: center;
            gap: 2rem;
            flex-wrap: wrap;
            position: relative;
        }
        .step-card {
            flex: 1;
            min-width: 250px;
            max-width: 300px;
            background: rgba(255,255,255,0.03);
            border: 1px solid rgba(255,255,255,0.05);
            border-radius: 24px;
            padding: 2.5rem 2rem;
            text-align: center;
            position: relative;
            transition: all 0.4s;
        }
        .step-card:hover {
            transform: translateY(-5px);
            border-color: rgba(14, 165, 233, 0.2);
        }
        .step-number {
            width: 60px;
            height: 60px;
            background: linear-gradient(135deg, var(--primary), var(--primary-dark));
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
            font-weight: 900;
            color: white;
            margin: 0 auto 1.5rem;
            box-shadow: 0 10px 30px rgba(14, 165, 233, 0.3);
        }
        .step-card h3 {
            font-size: 1.2rem;
            margin-bottom: 0.8rem;
            color: white;
        }
        .step-card p {
            color: var(--gray);
            line-height: 1.7;
        }

        /* ===== DELIVERY INFO ===== */
        .delivery-info { background: var(--darker); }
        .delivery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
        }
        .delivery-card {
            background: rgba(255,255,255,0.03);
            border: 1px solid rgba(255,255,255,0.05);
            border-radius: 20px;
            padding: 2rem;
            display: flex;
            align-items: flex-start;
            gap: 1.2rem;
            transition: all 0.3s;
        }
        .delivery-card:hover {
            border-color: rgba(14, 165, 233, 0.2);
            transform: translateX(-5px);
        }
        .delivery-icon {
            width: 55px;
            height: 55px;
            min-width: 55px;
            background: linear-gradient(135deg, rgba(14, 165, 233, 0.2), rgba(14, 165, 233, 0.05));
            border-radius: 16px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.4rem;
            color: var(--primary);
        }
        .delivery-card h4 {
            color: white;
            margin-bottom: 0.5rem;
        }
        .delivery-card p {
            color: var(--gray);
            font-size: 0.95rem;
            line-height: 1.6;
        }

        /* ===== TESTIMONIALS ===== */
        .testimonials { background: var(--dark); }
        .testimonials-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
            gap: 2rem;
        }
        .testimonial-card {
            background: rgba(255,255,255,0.03);
            border: 1px solid rgba(255,255,255,0.05);
            border-radius: 24px;
            padding: 2rem;
            position: relative;
            transition: all 0.3s;
        }
        .testimonial-card:hover {
            border-color: rgba(14, 165, 233, 0.2);
        }
        .testimonial-stars {
            color: #fbbf24;
            margin-bottom: 1rem;
            font-size: 0.9rem;
        }
        .testimonial-text {
            color: rgba(255,255,255,0.8);
            line-height: 1.8;
            margin-bottom: 1.5rem;
            font-size: 1rem;
        }
        .testimonial-author {
            display: flex;
            align-items: center;
            gap: 1rem;
        }
        .author-avatar {
            width: 50px;
            height: 50px;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--primary), var(--primary-dark));
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 800;
            color: white;
            font-size: 1.2rem;
        }
        .author-info h4 {
            color: white;
            font-size: 1rem;
        }
        .author-info p {
            color: var(--gray);
            font-size: 0.85rem;
        }

        /* ===== CTA SECTION ===== */
        .cta-section {
            background: linear-gradient(135deg, #0c4a6e, var(--darker));
            position: relative;
            overflow: hidden;
            padding: 6rem 2rem;
        }
        .cta-section::before {
            content: '';
            position: absolute;
            inset: 0;
            background: radial-gradient(circle at 50% 50%, rgba(14, 165, 233, 0.1) 0%, transparent 70%);
        }
        .cta-content {
            position: relative;
            z-index: 2;
            text-align: center;
            max-width: 700px;
            margin: 0 auto;
        }
        .cta-content h2 {
            font-size: 2.5rem;
            font-weight: 900;
            color: white;
            margin-bottom: 1rem;
        }
        .cta-content p {
            color: rgba(255,255,255,0.7);
            font-size: 1.1rem;
            margin-bottom: 2rem;
            line-height: 1.8;
        }
        .cta-phone {
            display: inline-flex;
            align-items: center;
            gap: 10px;
            background: rgba(255,255,255,0.1);
            border: 1px solid rgba(255,255,255,0.2);
            padding: 1rem 2rem;
            border-radius: 50px;
            color: white;
            font-size: 1.3rem;
            font-weight: 700;
            margin-bottom: 1.5rem;
            text-decoration: none;
            transition: all 0.3s;
        }
        .cta-phone:hover {
            background: rgba(255,255,255,0.2);
            transform: scale(1.05);
        }

        /* ===== FOOTER ===== */
        footer {
            background: #020617;
            border-top: 1px solid rgba(255,255,255,0.05);
            padding: 3rem 2rem 2rem;
        }
        .footer-content {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: 2fr 1fr 1fr 1fr;
            gap: 3rem;
            margin-bottom: 2rem;
        }
        .footer-brand .logo-text {
            font-size: 1.8rem;
            margin-bottom: 1rem;
            display: block;
        }
        .footer-brand p {
            color: var(--gray);
            line-height: 1.8;
            font-size: 0.95rem;
        }
        .footer-links h4 {
            color: white;
            font-size: 1.1rem;
            margin-bottom: 1.2rem;
        }
        .footer-links ul { list-style: none; }
        .footer-links li { margin-bottom: 0.7rem; }
        .footer-links a {
            color: var(--gray);
            text-decoration: none;
            transition: all 0.3s;
            font-size: 0.95rem;
        }
        .footer-links a:hover {
            color: var(--primary);
            padding-right: 5px;
        }
        .social-links {
            display: flex;
            gap: 1rem;
            margin-top: 1.5rem;
        }
        .social-links a {
            width: 42px;
            height: 42px;
            background: rgba(255,255,255,0.05);
            border: 1px solid rgba(255,255,255,0.1);
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--gray);
            text-decoration: none;
            transition: all 0.3s;
            font-size: 1.1rem;
        }
        .social-links a:hover {
            background: var(--primary);
            color: white;
            border-color: var(--primary);
            transform: translateY(-3px);
        }
        .footer-bottom {
            border-top: 1px solid rgba(255,255,255,0.05);
            padding-top: 2rem;
            text-align: center;
            color: var(--gray);
            font-size: 0.9rem;
        }

        /* ===== FLOATING WHATSAPP ===== */
        .floating-whatsapp {
            position: fixed;
            bottom: 30px;
            left: 30px;
            z-index: 999;
            animation: float 3s ease-in-out infinite;
        }
        .floating-whatsapp a {
            width: 60px;
            height: 60px;
            background: linear-gradient(135deg, #25d366, #128c7e);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 1.8rem;
            box-shadow: 0 10px 30px rgba(37, 211, 102, 0.4);
            text-decoration: none;
            transition: all 0.3s;
            position: relative;
        }
        .floating-whatsapp a:hover {
            transform: scale(1.1);
            box-shadow: 0 15px 40px rgba(37, 211, 102, 0.6);
        }
        .floating-whatsapp a::after {
            content: 'اطلب دلوقتي!';
            position: absolute;
            right: 70px;
            top: 50%;
            transform: translateY(-50%);
            background: white;
            color: #128c7e;
            padding: 0.4rem 1rem;
            border-radius: 50px;
            font-size: 0.8rem;
            font-weight: 700;
            white-space: nowrap;
            opacity: 0;
            transition: all 0.3s;
            pointer-events: none;
        }
        .floating-whatsapp a:hover::after {
            opacity: 1;
            right: 75px;
        }

        /* ===== RESPONSIVE ===== */
        @media (max-width: 992px) {
            .footer-content { grid-template-columns: 1fr 1fr; }
        }
        @media (max-width: 768px) {
            .nav-links { display: none; }
            .mobile-menu-btn { display: block; }
            .hero h1 { font-size: 2.2rem; }
            .hero-subtitle { font-size: 1rem; }
            .section-title { font-size: 1.8rem; }
            .footer-content { grid-template-columns: 1fr; gap: 2rem; }
            .hero-stats { gap: 1.5rem; }
            .stat-number { font-size: 1.8rem; }
        }
        @media (max-width: 480px) {
            .hero h1 { font-size: 1.8rem; }
            .btn { padding: 0.8rem 1.5rem; font-size: 1rem; }
            section { padding: 3rem 1rem; }
        }
    </style>
</head>
<body>

    <!-- Navbar -->
    <nav class="navbar" id="navbar">
        <div class="nav-container">
            <a href="#" class="logo">
                <div class="logo-icon">🐟</div>
                <div class="logo-text">ميب <span>توصيل</span></div>
            </a>
            <ul class="nav-links">
                <li><a href="#home">الرئيسية</a></li>
                <li><a href="#features">مميزاتنا</a></li>
                <li><a href="#products">المنتجات</a></li>
                <li><a href="#how-to-order">طريقة الطلب</a></li>
                <li><a href="#contact" class="nav-cta">اطلب الآن</a></li>
            </ul>
            <button class="mobile-menu-btn" onclick="toggleMenu()">
                <i class="fas fa-bars"></i>
            </button>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="hero-bg-pattern"></div>
        <div class="bubbles" id="bubbles"></div>
        
        <div class="hero-content">
            <div class="hero-badge">
                <i class="fas fa-star"></i>
                أجود أنواع السمك الطازج في المنوفية
            </div>
            <h1>
                سمك طازج يوصل
                <br>
                <span class="highlight">لحد باب بيتك!</span>
            </h1>
            <p class="hero-subtitle">
                ميب توصيل المنوفية بيوفرلك أجود أنواع السمك الطازج اليومي من البحر للبيت.
                <br>
                توصيل سريع، أسعار ممتازة، ونظافة مضمونة 100%.
            </p>
            <div class="hero-buttons">
                <a href="https://wa.me/201000000000" class="btn btn-whatsapp" target="_blank">
                    <i class="fab fa-whatsapp"></i>
                    اطلب عبر واتساب
                </a>
                <a href="#products" class="btn btn-secondary">
                    <i class="fas fa-fish"></i>
                    شوف المنتجات
                </a>
            </div>
            <div class="hero-stats">
                <div class="stat-item">
                    <div class="stat-number">+5000</div>
                    <div class="stat-label">طلب سعيد</div>
                </div>
                <div class="stat-item">
                    <div class="stat-number">100%</div>
                    <div class="stat-label">سمك طازج</div>
                </div>
                <div class="stat-item">
                    <div class="stat-number">30</div>
                    <div class="stat-label">دقيقة توصيل</div>
                </div>
                <div class="stat-item">
                    <div class="stat-number">+20</div>
                    <div class="stat-label">نوع سمك</div>
                </div>
            </div>
        </div>
    </section>

    <!-- Wave Divider -->
    <div class="wave-divider">
        <svg viewBox="0 0 1200 120" preserveAspectRatio="none">
            <path d="M0,0V46.29c47.79,22.2,103.59,32.17,158,28,70.36-5.37,136.33-33.31,206.8-37.5C438.64,32.43,512.34,53.67,583,72.05c69.27,18,138.3,24.88,209.4,13.08,36.15-6,69.85-17.84,104.45-29.34C989.49,25,1113-14.29,1200,52.47V0Z" fill="#0f172a" opacity=".5"></path>
            <path d="M0,0V15.81C13,36.92,27.64,56.86,47.69,72.05,99.41,111.27,165,111,224.58,91.58c31.15-10.15,60.09-26.07,89.67-39.8,40.92-19,84.73-46,130.83-49.67,36.26-2.85,70.9,9.42,98.6,31.56,31.77,25.39,62.32,62,103.63,73,40.44,10.79,81.35-6.69,119.13-24.28s75.16-39,116.92-43.05c59.73-5.85,113.28,22.88,168.9,38.84,30.2,8.66,59,6.17,87.09-7.5,22.43-10.89,48-26.93,60.65-49.24V0Z" fill="#0f172a" opacity=".25"></path>
            <path d="M0,0V5.63C149.93,59,314.09,71.32,475.83,42.57c43-7.64,84.23-20.12,127.61-26.46,59-8.63,112.48,12.24,165.56,35.4C827.93,77.22,886,95.24,951.2,90c86.53-7,172.46-45.71,248.8-84.81V0Z" fill="#0f172a"></path>
        </svg>
    </div>

    <!-- Features Section -->
    <section class="features" id="features">
        <div class="container">
            <div class="section-header animate-on-scroll">
                <div class="section-tag">لماذا نحن؟</div>
                <h2 class="section-title">مميزات ميب توصيل</h2>
                <p class="section-subtitle">بنقدملك تجربة تسوق سمك مختلفة عن أي مكان تاني</p>
            </div>
            <div class="features-grid">
                <div class="feature-card animate-on-scroll">
                    <div class="feature-icon"><i class="fas fa-fish"></i></div>
                    <h3>سمك طازج يومي</h3>
                    <p>سمكنا بيجي طازج كل يوم من أجود مصادر الصيد، مضمون 100% طازج ونظيف</p>
                </div>
                <div class="feature-card animate-on-scroll">
                    <div class="feature-icon"><i class="fas fa-shipping-fast"></i></div>
                    <h3>توصيل سريع</h3>
                    <p>توصيل في خلال 30 دقيقة لجميع مناطق المنوفية، سمكك بيوصل لباب بيتك طازج</p>
                </div>
                <div class="feature-card animate-on-scroll">
                    <div class="feature-icon"><i class="fas fa-hand-holding-usd"></i></div>
                    <h3>أفضل الأسعار</h3>
                    <p>أسعارنا تنافسية وممتازة، وعندنا عروض يومية وخصومات على الطلبات الكبيرة</p>
                </div>
                <div class="feature-card animate-on-scroll">
                    <div class="feature-icon"><i class="fas fa-cut"></i></div>
                    <h3>تنظيف وتقطيع</h3>
                    <p>بننظف ونقطع السمك بالطريقة اللي تحبها - مقلي، شوي، صينية، أو صحي كامل</p>
                </div>
                <div class="feature-card animate-on-scroll">
                    <div class="feature-icon"><i class="fas fa-shield-alt"></i></div>
                    <h3>جودة مضمونة</h3>
                    <p>كل منتجاتنا بتمر على فحص جودة صارم، ولو مش عاجبك بنرجعلك فلوسك</p>
                </div>
                <div class="feature-card animate-on-scroll">
                    <div class="feature-icon"><i class="fas fa-headset"></i></div>
                    <h3>خدمة 24/7</h3>
                    <p>فريق خدمة عملاء متاح طول اليوم للرد على استفساراتك وطلباتك</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Products Section -->
    <section class="products" id="products">
        <div class="container">
            <div class="section-header animate-on-scroll">
                <div class="section-tag">قائمتنا</div>
                <h2 class="section-title">منتجاتنا الطازجة</h2>
                <p class="section-subtitle">تشكيلة واسعة من أجود أنواع السمك البحري والنيلي</p>
            </div>
            <div class="products-filter animate-on-scroll">
                <button class="filter-btn active" onclick="filterProducts('all', this)">الكل</button>
                <button class="filter-btn" onclick="filterProducts('sea', this)">سمك بحري</button>
                <button class="filter-btn" onclick="filterProducts('nile', this)">سمك نيلي</button>
                <button class="filter-btn" onclick="filterProducts('shrimp', this)">جمبري</button>
                <button class="filter-btn" onclick="filterProducts('shell', this)">محار وبلح</button>
            </div>
            <div class="products-grid" id="productsGrid">
                <div class="product-card animate-on-scroll" data-category="sea">
                    <div class="product-image">
                        <i class="fas fa-fish"></i>
                        <span class="product-badge">الأكثر مبيعاً</span>
                    </div>
                    <div class="product-info">
                        <div class="product-category">سمك بحري</div>
                        <h3 class="product-name">سمك بوري</h3>
                        <p class="product-desc">سمك بوري طازج من البحر الأحمر، لحم أبيض ناعم وممتاز للقلي والشوي</p>
                        <div class="product-footer">
                            <div class="product-price">85 <span>جنيه/كجم</span></div>
                            <a href="https://wa.me/201000000000?text=عايز+اطلب+سمك+بوري" class="product-btn" target="_blank">
                                <i class="fab fa-whatsapp"></i> اطلب
                            </a>
                        </div>
                    </div>
                </div>
                <div class="product-card animate-on-scroll" data-category="sea">
                    <div class="product-image">
                        <i class="fas fa-fish"></i>
                        <span class="product-badge new">جديد</span>
                    </div>
                    <div class="product-info">
                        <div class="product-category">سمك بحري</div>
                        <h3 class="product-name">سمك موسى</h3>
                        <p class="product-desc">سمك موسى الفاخر، لحم طري وغني بالأوميجا 3، ممتاز للشوي والصينية</p>
                        <div class="product-footer">
                            <div class="product-price">120 <span>جنيه/كجم</span></div>
                            <a href="https://wa.me/201000000000?text=عايز+اطلب+سمك+موسى" class="product-btn" target="_blank">
                                <i class="fab fa-whatsapp"></i> اطلب
                            </a>
                        </div>
                    </div>
                </div>
                <div class="product-card animate-on-scroll" data-category="nile">
                    <div class="product-image">
                        <i class="fas fa-fish"></i>
                    </div>
                    <div class="product-info">
                        <div class="product-category">سمك نيلي</div>
                        <h3 class="product-name">سمك بلطي</h3>
                        <p class="product-desc">بلطي نيلي طازج، من أشهر أنواع السمك المصري، ممتاز للقلي والشوي</p>
                        <div class="product-footer">
                            <div class="product-price">55 <span>جنيه/كجم</span></div>
                            <a href="https://wa.me/201000000000?text=عايز+اطلب+سمك+بلطي" class="product-btn" target="_blank">
                                <i class="fab fa-whatsapp"></i> اطلب
                            </a>
                        </div>
                    </div>
                </div>
                <div class="product-card animate-on-scroll" data-category="nile">
                    <div class="product-image">
                        <i class="fas fa-fish"></i>
                        <span class="product-badge">الأكثر مبيعاً</span>
                    </div>
                    <div class="product-info">
                        <div class="product-category">سمك نيلي</div>
                        <h3 class="product-name">سمك قاروص</h3>
                        <p class="product-desc">قاروص نيلي طازج، لحم أبيض ممتاز، مناسب جداً للشوي على الفحم</p>
                        <div class="product-footer">
                            <div class="product-price">70 <span>جنيه/كجم</span></div>
                            <a href="https://wa.me/201000000000?text=عايز+اطلب+سمك+قاروص" class="product-btn" target="_blank">
                                <i class="fab fa-whatsapp"></i> اطلب
                            </a>
                        </div>
                    </div>
                </div>
                <div class="product-card animate-on-scroll" data-category="shrimp">
                    <div class="product-image">
                        <i class="fas fa-shrimp"></i>
                        <span class="product-badge new">جديد</span>
                    </div>
                    <div class="product-info">
                        <div class="product-category">جمبري</div>
                        <h3 class="product-name">جمبري جامبو</h3>
                        <p class="product-desc">جمبري جامبو حجم كبير، طازج وممتاز للقلي والصينية والشوربة</p>
                        <div class="product-footer">
                            <div class="product-price">180 <span>جنيه/كجم</span></div>
                            <a href="https://wa.me/201000000000?text=عايز+اطلب+جمبري+جامبو" class="product-btn" target="_blank">
                                <i class="fab fa-whatsapp"></i> اطلب
                            </a>
                        </div>
                    </div>
                </div>
                <div class="product-card animate-on-scroll" data-category="shrimp">
                    <div class="product-image">
                        <i class="fas fa-shrimp"></i>
                    </div>
                    <div class="product-info">
                        <div class="product-category">جمبري</div>
                        <h3 class="product-name">جمبري متوسط</h3>
                        <p class="product-desc">جمبري متوسط الحجم، ممتاز للقلي المقرمش والصينية بالخضار</p>
                        <div class="product-footer">
                            <div class="product-price">140 <span>جنيه/كجم</span></div>
                            <a href="https://wa.me/201000000000?text=عايز+اطلب+جمبري+متوسط" class="product-btn" target="_blank">
                                <i class="fab fa-whatsapp"></i> اطلب
                            </a>
                        </div>
                    </div>
                </div>
                <div class="product-card animate-on-scroll" data-category="shell">
                    <div class="product-image">
                        <i class="fas fa-water"></i>
                    </div>
                    <div class="product-info">
                        <div class="product-category">محار</div>
                        <h3 class="product-name">كاليماري (حبار)</h3>
                        <p class="product-desc">حبار طازج، ممتاز للقلي المقرمش والشوي، لحم طري وشهي</p>
                        <div class="product-footer">
                            <div class="product-price">160 <span>جنيه/كجم</span></div>
                            <a href="https://wa.me/201000000000?text=عايز+اطلب+كاليماري" class="product-btn" target="_blank">
                                <i class="fab fa-whatsapp"></i> اطلب
                            </a>
                        </div>
                    </div>
                </div>
                <div class="product-card animate-on-scroll" data-category="shell">
                    <div class="product-image">
                        <i class="fas fa-water"></i>
                        <span class="product-badge">الأكثر مبيعاً</span>
                    </div>
                    <div class="product-info">
                        <div class="product-category">بلح بحر</div>
                        <h3 class="product-name">بلح بحر طازج</h3>
                        <p class="product-desc">بلح بحر طازج وممتاز، مثالي للشوي بالزبدة والثوم والليمون</p>
                        <div class="product-footer">
                            <div class="product-price">95 <span>جنيه/كجم</span></div>
                            <a href="https://wa.me/201000000000?text=عايز+اطلب+بلح+بحر" class="product-btn" target="_blank">
                                <i class="fab fa-whatsapp"></i> اطلب
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- How to Order -->
    <section class="how-to-order" id="how-to-order">
        <div class="container">
            <div class="section-header animate-on-scroll">
                <div class="section-tag">سهل وبسيط</div>
                <h2 class="section-title">طريقة الطلب</h2>
                <p class="section-subtitle">3 خطوات بسيطة وسمكك بيوصل لباب بيتك</p>
            </div>
            <div class="steps-container">
                <div class="step-card animate-on-scroll">
                    <div class="step-number">1</div>
                    <h3>اختار منتجاتك</h3>
                    <p>تصفح قائمتنا واختار السمك والمنتجات اللي تحبها من تشكيلتنا الواسعة</p>
                </div>
                <div class="step-card animate-on-scroll">
                    <div class="step-number">2</div>
                    <h3>تواصل معانا</h3>
                    <p>ابعتلنا طلبك على واتساب مع عنوانك ووقت التوصيل المفضل</p>
                </div>
                <div class="step-card animate-on-scroll">
                    <div class="step-number">3</div>
                    <h3>استلم طلبك</h3>
                    <p>هنوصلك طلبك في خلال 30 دقيقة، طازج ونظيف ومجهز بالطريقة اللي تحبها</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Delivery Info -->
    <section class="delivery-info">
        <div class="container">
            <div class="section-header animate-on-scroll">
                <div class="section-tag">مناطق التوصيل</div>
                <h2 class="section-title">بنوصل فين؟</h2>
                <p class="section-subtitle">بنوصل لجميع مناطق محافظة المنوفية</p>
            </div>
            <div class="delivery-grid">
                <div class="delivery-card animate-on-scroll">
                    <div class="delivery-icon"><i class="fas fa-map-marker-alt"></i></div>
                    <div>
                        <h4>شبين الكوم</h4>
                        <p>توصيل سريع لجميع أحياء شبين الكوم</p>
                    </div>
                </div>
                <div class="delivery-card animate-on-scroll">
                    <div class="delivery-icon"><i class="fas fa-map-marker-alt"></i></div>
                    <div>
                        <h4>منوف والسادات</h4>
                        <p>توصيل لمدينتي منوف والسادات وضواحيهما</p>
                    </div>
                </div>
                <div class="delivery-card animate-on-scroll">
                    <div class="delivery-icon"><i class="fas fa-map-marker-alt"></i></div>
                    <div>
                        <h4>قويسنا وباجة</h4>
                        <p>توصيل لمدينتي قويسنا وباجة والقرى المحيطة</p>
                    </div>
                </div>
                <div class="delivery-card animate-on-scroll">
                    <div class="delivery-icon"><i class="fas fa-map-marker-alt"></i></div>
                    <div>
                        <h4>أشمون والباجور</h4>
                        <p>توصيل لمدينتي أشمون والباجور</p>
                    </div>
                </div>
                <div class="delivery-card animate-on-scroll">
                    <div class="delivery-icon"><i class="fas fa-clock"></i></div>
                    <div>
                        <h4>مواعيد التوصيل</h4>
                        <p>من 10 صباحاً لـ 10 مساءً، كل أيام الأسبوع</p>
                    </div>
                </div>
                <div class="delivery-card animate-on-scroll">
                    <div class="delivery-icon"><i class="fas fa-truck"></i></div>
                    <div>
                        <h4>رسوم التوصيل</h4>
                        <p>توصيل مجاني للطلبات فوق 300 جنيه</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Testimonials -->
    <section class="testimonials">
        <div class="container">
            <div class="section-header animate-on-scroll">
                <div class="section-tag">آراء عملائنا</div>
                <h2 class="section-title">الناس بتقول إيه عننا؟</h2>
                <p class="section-subtitle">شوف تجارب عملائنا السعداء مع ميب توصيل</p>
            </div>
            <div class="testimonials-grid">
                <div class="testimonial-card animate-on-scroll">
                    <div class="testimonial-stars">
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                    </div>
                    <p class="testimonial-text">"أحسن محل سمك في المنوفية بجد! السمك طازج جداً والتوصيل سريع. بوري مقلي كان رهيب، هطلب تاني أكيد!"</p>
                    <div class="testimonial-author">
                        <div class="author-avatar">أ</div>
                        <div class="author-info">
                            <h4>أحمد محمد</h4>
                            <p>شبين الكوم</p>
                        </div>
                    </div>
                </div>
                <div class="testimonial-card animate-on-scroll">
                    <div class="testimonial-stars">
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                    </div>
                    <p class="testimonial-text">"الجمبري الجامبو كان ممتاز، مقرمش وطازج. النظافة ممتازة والتقطيع مظبوط. شكراً ميب توصيل!"</p>
                    <div class="testimonial-author">
                        <div class="author-avatar">م</div>
                        <div class="author-info">
                            <h4>محمد علي</h4>
                            <p>مدينة السادات</p>
                        </div>
                    </div>
                </div>
                <div class="testimonial-card animate-on-scroll">
                    <div class="testimonial-stars">
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star-half-alt"></i>
                    </div>
                    <p class="testimonial-text">"الخدمة سريعة والأسعار كويسة جداً مقارنة بالمحلات التانية. السمك بيجي نظيف ومجهز زي ما بتحب. أنصح بيه جداً!"</p>
                    <div class="testimonial-author">
                        <div class="author-avatar">س</div>
                        <div class="author-info">
                            <h4>سارة أحمد</h4>
                            <p>منوف</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- CTA Section -->
    <section class="cta-section" id="contact">
        <div class="cta-content">
            <h2>مستنى إيه؟ اطلب دلوقتي!</h2>
            <p>سمك طازج يوصل لباب بيتك في خلال 30 دقيقة. تواصل معانا على واتساب واختار اللي تحبه.</p>
            <a href="tel:+201000000000" class="cta-phone">
                <i class="fas fa-phone"></i>
                0100 000 0000
            </a>
            <div>
                <a href="https://wa.me/201000000000" class="btn btn-whatsapp" target="_blank" style="font-size: 1.2rem; padding: 1.2rem 3rem;">
                    <i class="fab f# meep_fish
