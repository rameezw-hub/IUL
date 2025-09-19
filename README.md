# IUL
<!DOCTYPE html>
<html lang="en" class="scroll-smooth" data-theme="golden-greenship">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Integral University, Lucknow</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            /* Default: Golden Greenship Theme */
            --bg-body: #0A110A;
            --bg-primary: #151B15;
            --bg-secondary: #1F291F;
            --text-primary: #FFD700;
            --text-secondary: #F0E68C;
            --accent-primary: #228B22;
            --accent-secondary: #FFC400;
            --hover-color: #3CB371;
            --border-color: #FFC400;
            --hero-bg: #111111;
            --hero-glow-start: rgba(255, 215, 0, 0.4);
            --hero-glow-end: rgba(255, 215, 0, 0);
            --focus-ring: #FFC400;
        }

        /* Dark-Elegance Theme */
        [data-theme="dark-elegance"] {
            --bg-body: #111111;
            --bg-primary: #111111;
            --bg-secondary: #1A1A1A;
            --text-primary: #E0E0E0;
            --text-secondary: #A0A0A0;
            --accent-primary: #3498DB;
            --accent-secondary: #5DADE2;
            --hover-color: #5DADE2;
            --border-color: #2563EB;
            --hero-bg: #0A0A0A;
            --hero-glow-start: rgba(52, 152, 219, 0.3);
            --hero-glow-end: rgba(52, 152, 219, 0);
            --focus-ring: #2563EB;
        }

        /* Ocean Breeze Theme */
        [data-theme="ocean-breeze"] {
            --bg-body: #F0F4F8;
            --bg-primary: #FFFFFF;
            --bg-secondary: #F0F4F8;
            --text-primary: #1C2E4A;
            --text-secondary: #5A6A85;
            --accent-primary: #2980B9;
            --accent-secondary: #3498DB;
            --hover-color: #205F8F;
            --border-color: #BDC3C7;
            --hero-bg: #DCEAF4;
            --hero-glow-start: rgba(52, 152, 219, 0.2);
            --hero-glow-end: rgba(52, 152, 219, 0);
            --focus-ring: #2980B9;
        }

        /* Sunset Glow Theme */
        [data-theme="sunset-glow"] {
            --bg-body: #1C1C1C;
            --bg-primary: #2A2A2A;
            --bg-secondary: #3D3D3D;
            --text-primary: #F0F0F0;
            --text-secondary: #D4D4D4;
            --accent-primary: #E67E22;
            --accent-secondary: #F39C12;
            --hover-color: #D35400;
            --border-color: #E67E22;
            --hero-bg: #111111;
            --hero-glow-start: rgba(230, 126, 34, 0.4);
            --hero-glow-end: rgba(230, 126, 34, 0);
            --focus-ring: #E67E22;
        }

        /* Rainbow Theme */
        [data-theme="rainbow"] {
            --bg-body: #0A0A0A;
            --bg-primary: #0A0A0A;
            --bg-secondary: #1A1A1A;
            --text-primary: #E0E0E0;
            --text-secondary: #D1D5DB;
            --accent-primary: linear-gradient(120deg, #FF6B6B, #F9D03F, #2ECC71, #3498DB, #9B59B6, #E74C3C);
            --accent-secondary: linear-gradient(90deg, #FF6B6B, #F9D03F, #3498DB);
            --hover-color: #3498DB;
            --border-color: #3498DB;
            --hero-bg: #111111;
            --hero-glow-start: rgba(255, 107, 107, 0.3);
            --hero-glow-end: rgba(255, 107, 107, 0);
            --focus-ring: #3498DB;
        }
        
        body {
            font-family: 'Inter', sans-serif;
            background-color: var(--bg-body);
            color: var(--text-primary);
            line-height: 1.6;
            transition: background-color 0.5s ease;
        }
        .bg-dark-900 {
            background-color: var(--bg-primary);
        }
        .text-light-100 {
            color: var(--text-primary);
        }
        .bg-rainbow {
            background-image: var(--accent-primary);
        }
        .text-rainbow {
            background-image: var(--accent-secondary);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .hero-section {
            background: var(--hero-bg);
            position: relative;
            overflow: hidden;
            background-size: cover;
        }
        .hero-section::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle, var(--hero-glow-start) 0%, var(--hero-glow-end) 70%);
            animation: pulse-glow 10s infinite ease-in-out;
            z-index: 0;
        }
        .hero-section > * {
            position: relative;
            z-index: 1;
            animation: fade-in-up 1s ease-out forwards;
        }
        .hero-section h1 { animation-delay: 0.2s; }
        .hero-section p { animation-delay: 0.4s; }
        .hero-section .mt-10 { animation-delay: 0.6s; }
        @keyframes pulse-glow {
            0% { background: radial-gradient(circle, var(--hero-glow-start) 0%, var(--hero-glow-end) 70%); }
            25% { background: radial-gradient(circle, rgba(249, 208, 63, 0.3) 0%, rgba(249, 208, 63, 0) 70%); }
            50% { background: radial-gradient(circle, rgba(52, 152, 219, 0.3) 0%, rgba(52, 152, 219, 0) 70%); }
            75% { background: radial-gradient(circle, rgba(155, 44, 140, 0.3) 0%, rgba(155, 44, 140, 0) 70%); }
            100% { background: radial-gradient(circle, var(--hero-glow-start) 0%, var(--hero-glow-end) 70%); }
        }
        @keyframes fade-in-up {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .course-card, .dept-card, .testimonial-card, .news-card {
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.2);
            cursor: pointer;
            background-color: var(--bg-secondary);
            color: var(--text-primary);
        }
        .course-card:hover, .dept-card:hover, .testimonial-card:hover, .news-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(0,0,0,0.4);
        }
        .dropdown:hover .dropdown-menu { display: block; }
        
        .btn-primary {
            background: var(--accent-primary);
            color: var(--text-primary);
            transition: background 0.5s ease;
        }
        .btn-primary:hover { 
             background: var(--hover-color);
        }
        
        .btn-secondary {
            background-color: transparent;
            color: var(--text-primary);
            border: 2px solid var(--text-primary);
        }
        .btn-secondary:hover {
            background-color: var(--text-primary);
            color: var(--bg-body);
        }
        .text-accent {
            color: var(--hover-color);
        }
        
        .scroll-to-top {
            position: fixed;
            bottom: 20px;
            right: 20px;
            background: var(--accent-primary);
            color: var(--text-primary);
            padding: 10px 15px;
            border-radius: 50%;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.3);
            transition: opacity 0.3s ease-in-out;
            opacity: 0;
            z-index: 100;
        }
        .scroll-to-top.visible { opacity: 1; }
        .modal {
            position: fixed; top: 0; left: 0; width: 100%; height: 100%; background-color: rgba(0, 0, 0, 0.75); display: flex; justify-content: center; align-items: center; z-index: 1000; opacity: 0; visibility: hidden; transition: opacity 0.3s ease-in-out;
        }
        .modal.open { opacity: 1; visibility: visible; }
        .modal-content {
            background-color: var(--bg-primary); color: var(--text-primary); padding: 2rem; border-radius: 0.75rem; max-width: 90%; max-height: 90%; overflow-y: auto; transform: scale(0.9); transition: transform 0.3s ease-in-out;
        }
        .modal.open .modal-content { transform: scale(1); }
        .header-shadow { box-shadow: 0 2px 4px rgba(0, 0, 0, 0.3); }
        .border-accent { border-left: 4px solid var(--border-color); }
        .border-bottom-accent { border-bottom: 2px solid var(--border-color); }
        .focus-ring { --tw-ring-color: var(--focus-ring); }
        
        [data-theme="golden-greenship"] .hero-section::before {
            animation: pulse-glow-gg 10s infinite ease-in-out;
        }
        @keyframes pulse-glow-gg {
            0% { background: radial-gradient(circle, rgba(255, 215, 0, 0.4) 0%, rgba(255, 215, 0, 0) 70%); }
            50% { background: radial-gradient(circle, rgba(34, 139, 34, 0.4) 0%, rgba(34, 139, 34, 0) 70%); }
            100% { background: radial-gradient(circle, rgba(255, 215, 0, 0.4) 0%, rgba(255, 215, 0, 0) 70%); }
        }
    </style>
</head>
<body class="antialiased">

    <!-- Header & Navigation -->
    <header id="header" class="bg-dark-900 text-light-100 sticky top-0 z-50 transition-shadow duration-300">
        <nav class="container mx-auto px-4 py-4 flex flex-col sm:flex-row justify-between items-center">
            <div class="flex items-center space-x-4">
                <a href="#" class="text-2xl font-bold tracking-wide text-light-100">Integral University</a>
            </div>
            <div class="mt-4 sm:mt-0 flex flex-wrap justify-center space-x-2 sm:space-x-4">
                <a href="#about" class="px-3 py-2 sm:px-4 sm:py-2 text-gray-400 hover:text-accent rounded-full transition-colors duration-300">About</a>
                <a href="#courses" class="px-3 py-2 sm:px-4 sm:py-2 text-gray-400 hover:text-accent rounded-full transition-colors duration-300">Courses</a>
                <a href="#admissions" class="px-3 py-2 sm:px-4 sm:py-2 text-gray-400 hover:text-accent rounded-full transition-colors duration-300">Admissions</a>
                <a href="#contact" class="px-3 py-2 sm:px-4 sm:py-2 text-gray-400 hover:text-accent rounded-full transition-colors duration-300">Contact</a>
                <!-- Theme Switcher -->
                <div class="relative dropdown">
                    <button class="px-3 py-2 sm:px-4 sm:py-2 text-gray-400 hover:text-accent rounded-full transition-colors duration-300 flex items-center">
                        Themes
                        <svg class="w-4 h-4 ml-1" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                    </button>
                    <div class="dropdown-menu hidden absolute top-full left-1/2 -translate-x-1/2 mt-2 w-48 bg-dark-900 text-light-100 rounded-md shadow-lg z-50">
                        <button class="block w-full text-left px-4 py-2 hover:bg-gray-800" onclick="setTheme('golden-greenship')">Golden Greenship</button>
                        <button class="block w-full text-left px-4 py-2 hover:bg-gray-800" onclick="setTheme('rainbow')">Rainbow</button>
                        <button class="block w-full text-left px-4 py-2 hover:bg-gray-800" onclick="setTheme('dark-elegance')">Dark Elegance</button>
                        <button class="block w-full text-left px-4 py-2 hover:bg-gray-800" onclick="setTheme('ocean-breeze')">Ocean Breeze</button>
                        <button class="block w-full text-left px-4 py-2 hover:bg-gray-800" onclick="setTheme('sunset-glow')">Sunset Glow</button>
                    </div>
                </div>
                 <!-- New Quick Links Dropdown -->
                <div class="relative dropdown">
                    <button class="px-3 py-2 sm:px-4 sm:py-2 text-gray-400 hover:text-accent rounded-full transition-colors duration-300 flex items-center">
                        Quick Links
                        <svg class="w-4 h-4 ml-1" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                    </button>
                    <div class="dropdown-menu hidden absolute top-full left-1/2 -translate-x-1/2 mt-2 w-48 bg-dark-900 text-light-100 rounded-md shadow-lg z-50">
                        <a href="#admissions" class="block px-4 py-2 hover:bg-gray-800">Admissions</a>
                        <a href="#placements" class="block px-4 py-2 hover:bg-gray-800">Placements</a>
                        <a href="#scholarships" class="block px-4 py-2 hover:bg-gray-800">Scholarships</a>
                        <a href="#" id="academic-calendar-link" class="block px-4 py-2 hover:bg-gray-800">Academic Calendar</a>
                    </div>
                </div>
                 <!-- New Login/Portal Button -->
                <button id="login-btn" class="px-3 py-2 sm:px-4 sm:py-2 btn-primary rounded-full font-semibold transition-colors duration-300 shadow-md">
                    Student Login
                </button>
            </div>
        </nav>
    </header>

    <!-- Hero Section -->
    <main class="py-20 hero-section text-white">
        <div class="container mx-auto px-4 text-center">
            <h1 class="text-4xl sm:text-6xl font-extrabold leading-tight">
                Welcome to <span class="text-accent">Integral University</span>
            </h1>
            <p class="mt-4 text-xl text-gray-300 max-w-3xl mx-auto">
                "Where Excellence Meets Innovation"
            </p>
            <div class="mt-10 flex flex-col sm:flex-row justify-center space-y-4 sm:space-y-0 sm:space-x-4">
                <a href="#admissions" class="btn-primary py-3 px-8 rounded-full font-semibold transition-colors duration-300 shadow-lg">
                    Apply Now
                </a>
                <a href="#contact" class="btn-secondary py-3 px-8 rounded-full font-semibold transition-colors duration-300 shadow-lg">
                    Contact Us
                </a>
            </div>
        </div>
    </main>

    <!-- About Section -->
    <section id="about" class="py-16 bg-dark-900 opacity-0 transform translate-y-10 transition-all duration-700">
        <div class="container mx-auto px-4 grid grid-cols-1 md:grid-cols-2 gap-12 items-center">
            <div class="md:order-2">
                <img src="https://placehold.co/1280x853/1A1A1A/E0E0E0?text=Integral+University+Main+Gate" alt="Integral University Main Gate" class="rounded-xl shadow-xl transform hover:scale-105 transition-transform duration-500">
            </div>
            <div class="md:order-1 text-light-100">
                <h2 class="text-3xl font-bold text-light-100 mb-4">About the University</h2>
                <p class="text-gray-400 leading-relaxed">
                    Established in **2004**, Integral University is a premier private university in Lucknow, Uttar Pradesh, recognized by the UGC and a member of the Association of Indian Universities. Our campus spans over 120 acres and is dedicated to fostering a holistic educational environment.
                </p>
                <p class="mt-4 text-gray-400 leading-relaxed">
                    Our mission is to provide **quality education and cutting-edge research** across a wide range of academic disciplines. We are committed to nurturing innovation, critical thinking, and social responsibility in our students. Our strong industry collaborations and a focus on hands-on learning prepare students to excel in a competitive global landscape.
                </p>
                <p class="mt-4 text-gray-400 leading-relaxed">
                    Integral University is consistently ranked among the top institutions in the region for its academic excellence, state-of-the-art facilities, and strong placement record. We are proud to be a center of learning that empowers students to become leaders and changemakers.
                </p>
            </div>
        </div>
    </section>

    <!-- Departments Section -->
    <section id="departments" class="py-16 bg-dark-900 opacity-0 transform translate-y-10 transition-all duration-700">
        <div class="container mx-auto px-4">
            <h2 class="text-3xl font-bold text-center text-light-100 mb-8">Our Academic Departments</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
                <div class="bg-gray-900 rounded-xl shadow-md p-6 text-center dept-card" data-department="Engineering & Technology">
                    <h4 class="text-xl font-semibold text-light-100 mb-2">Engineering & Technology</h4>
                    <p class="text-gray-400 text-sm">CSE, ECE, Civil, Mechanical, etc.</p>
                </div>
                <div class="bg-gray-900 rounded-xl shadow-md p-6 text-center dept-card" data-department="Health & Medical Sciences">
                    <h4 class="text-xl font-semibold text-light-100 mb-2">Health & Medical Sciences</h4>
                    <p class="text-gray-400 text-sm">MBBS, BDS, MD/MS, etc.</p>
                </div>
                <div class="bg-gray-900 rounded-xl shadow-md p-6 text-center dept-card" data-department="Commerce & Management">
                    <h4 class="text-xl font-semibold text-light-100 mb-2">Commerce & Management</h4>
                    <p class="text-gray-400 text-sm">MBA, B.Com, M.Com, etc.</p>
                </div>
                <div class="bg-gray-900 rounded-xl shadow-md p-6 text-center dept-card" data-department="Law">
                    <h4 class="text-xl font-semibold text-light-100 mb-2">Law</h4>
                    <p class="text-gray-400 text-sm">BA LL.B, B.Com LL.B, LL.M, etc.</p>
                </div>
                <div class="bg-gray-900 rounded-xl shadow-md p-6 text-center dept-card" data-department="Agriculture">
                    <h4 class="text-xl font-semibold text-light-100 mb-2">Agriculture</h4>
                    <p class="text-gray-400 text-sm">B.Sc. Ag., M.Sc. Ag., etc.</p>
                </div>
                <div class="bg-gray-900 rounded-xl shadow-md p-6 text-center dept-card" data-department="Pharmacy">
                    <h4 class="text-xl font-semibold text-light-100 mb-2">Pharmacy</h4>
                    <p class="text-gray-400 text-sm">B.Pharm., M.Pharm., etc.</p>
                </div>
                <div class="bg-gray-900 rounded-xl shadow-md p-6 text-center dept-card" data-department="Fine Arts">
                    <h4 class="text-xl font-semibold text-light-100 mb-2">Fine Arts</h4>
                    <p class="text-gray-400 text-sm">BFA, etc.</p>
                </div>
                <div class="bg-gray-900 rounded-xl shadow-md p-6 text-center dept-card" data-department="Education">
                    <h4 class="text-xl font-semibold text-light-100 mb-2">Education</h4>
                    <p class="text-gray-400 text-sm">B.Ed., M.Ed., etc.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- B.Tech. Programs Section -->
    <section id="btech-programs" class="py-16 bg-gray-900 opacity-0 transform translate-y-10 transition-all duration-700">
        <div class="container mx-auto px-4">
            <h2 class="text-3xl font-bold text-center text-light-100 mb-6">B.Tech. Programs</h2>
            <p class="text-gray-400 leading-relaxed max-w-4xl mx-auto mb-12 text-center">
                Our Bachelor of Technology (B.Tech.) programs are at the forefront of engineering education, designed to mold students into innovative leaders. We offer a dynamic curriculum that balances theoretical knowledge with extensive hands-on experience, preparing graduates for the challenges of a rapidly evolving technological landscape.
            </p>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-8 items-center">
                <div class="text-left text-light-100">
                    <h3 class="text-2xl font-bold border-l-4 border-accent pl-4 mb-4">Core Specializations</h3>
                    <p class="text-gray-400 leading-relaxed mb-4">
                        We offer a variety of specializations to cater to different interests and career goals. Each program provides a strong foundational curriculum followed by advanced coursework in your chosen field.
                    </p>
                    <ul class="list-disc list-inside text-gray-400 space-y-2">
                        <li>**Computer Science & Engineering:** Focuses on algorithms, data structures, and software development.</li>
                        <li>**Artificial Intelligence & Machine Learning:** A cutting-edge specialization in AI, neural networks, and data science.</li>
                        <li>**Electronics & Communication Engineering:** Covers electronics, signal processing, and telecommunications.</li>
                        <li>**Civil Engineering:** Focuses on structural design, urban planning, and sustainable infrastructure.</li>
                        <li>**Mechanical Engineering:** Deals with the design and analysis of mechanical systems, including robotics and manufacturing.</li>
                        <li>**Information Technology:** Concentrates on software systems, network security, and database management.</li>
                    </ul>
                </div>
                 <div class="text-center">
                    <img src="https://placehold.co/600x400/151B15/FFD700?text=B.Tech+Student+Labs" alt="B.Tech. students in a lab" class="rounded-xl shadow-lg transform hover:scale-105 transition-transform duration-500">
                </div>
            </div>
            
            <div class="mt-16 text-center">
                <h3 class="text-2xl font-bold border-bottom-accent inline-block pb-2 mb-4">Why Choose Our B.Tech. Program?</h3>
                <p class="text-gray-400 leading-relaxed max-w-4xl mx-auto mb-8">
                    Our B.Tech. curriculum is designed to be highly practical and industry-relevant. We emphasize a hands-on approach with dedicated lab sessions, industry projects, and guest lectures from experts.
                </p>
                <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                    <div class="bg-secondary rounded-xl shadow-md p-6 text-left">
                        <h4 class="text-xl font-semibold text-light-100 mb-2">Advanced Laboratories</h4>
                        <p class="text-gray-400 text-sm">
                            Access to state-of-the-art labs for robotics, AI, 3D printing, and more, providing a a robust hands-on experience.
                        </p>
                    </div>
                     <div class="bg-secondary rounded-xl shadow-md p-6 text-left">
                        <h4 class="text-xl font-semibold text-light-100 mb-2">Industry Partnerships</h4>
                        <p class="text-gray-400 text-sm">
                            Strong collaborations with leading companies for internships, live projects, and dedicated placement drives.
                        </p>
                    </div>
                     <div class="bg-secondary rounded-xl shadow-md p-6 text-left">
                        <h4 class="text-xl font-semibold text-light-100 mb-2">Experienced Faculty</h4>
                        <p class="text-gray-400 text-sm">
                            Learn from highly qualified faculty with years of research and industry experience.
                        </p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Courses Section -->
    <section id="courses" class="py-16 bg-dark-900 opacity-0 transform translate-y-10 transition-all duration-700">
        <div class="container mx-auto px-4">
            <h2 class="text-3xl font-bold text-center text-light-100 mb-6">Our Academic Programs</h2>
            <div class="mb-8 max-w-2xl mx-auto">
                <input type="text" id="course-search" placeholder="Search for a course..." class="w-full px-4 py-2 rounded-full border border-gray-700 bg-gray-900 text-light-100 focus:outline-none focus:ring-2 focus-ring transition-all duration-300">
            </div>
            
            <div class="space-y-12">
                <!-- Faculty of Engineering & Technology -->
                <div class="faculty-section">
                    <h3 class="text-2xl font-bold text-light-100 border-l-4 border-accent pl-4 mb-6">Faculty of Engineering & Technology</h3>
                    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6" id="engineering-courses">
                        <div class="course-card rounded-xl shadow-md p-6" data-course="M.Tech.">
                            <h4 class="text-xl font-semibold text-light-100 mb-2">M.Tech. (Master of Technology)</h4>
                            <p class="text-sm text-gray-400 mb-4">2-Year Postgraduate Program</p>
                            <ul class="list-disc list-inside text-gray-400 space-y-1">
                                <li>Computer Science & Engineering</li>
                                <li>Structural Engineering</li>
                                <li>Machine Design</li>
                                <li>VLSI Design</li>
                                <li>Power Systems</li>
                            </ul>
                        </div>
                        <div class="course-card rounded-xl shadow-md p-6" data-course="Polytechnic">
                            <h4 class="text-xl font-semibold text-light-100 mb-2">Polytechnic</h4>
                            <p class="text-sm text-gray-400 mb-4">3-Year Diploma Program</p>
                            <ul class="list-disc list-inside text-gray-400 space-y-1">
                                <li>Civil Engineering</li>
                                <li>Electrical Engineering</li>
                                <li>Mechanical Engineering</li>
                            </ul>
                        </div>
                    </div>
                </div>

                <!-- Faculty of Health & Medical Sciences -->
                <div class="faculty-section">
                    <h3 class="text-2xl font-bold text-light-100 border-l-4 border-accent pl-4 mb-6">Faculty of Health & Medical Sciences</h3>
                    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6" id="health-courses">
                        <div class="course-card rounded-xl shadow-md p-6" data-course="M.B.B.S.">
                            <h4 class="text-xl font-semibold text-light-100 mb-2">M.B.B.S.</h4>
                            <p class="text-sm text-gray-400 mb-4">5.5-Year Undergraduate Program</p>
                            <p class="text-gray-400">
                                Bachelor of Medicine, Bachelor of Surgery.
                            </p>
                        </div>
                        <div class="course-card rounded-xl shadow-md p-6" data-course="M.D.">
                            <h4 class="text-xl font-semibold text-light-100 mb-2">M.D./M.S.</h4>
                            <p class="text-sm text-gray-400 mb-4">3-Year Postgraduate Program</p>
                            <p class="text-gray-400">
                                Postgraduate degrees in various medical specialties.
                            </p>
                        </div>
                        <div class="course-card rounded-xl shadow-md p-6" data-course="B.D.S.">
                            <h4 class="text-xl font-semibold text-light-100 mb-2">B.D.S.</h4>
                            <p class="text-sm text-gray-400 mb-4">5-Year Undergraduate Program</p>
                            <p class="text-gray-400">
                                Bachelor of Dental Surgery.
                            </p>
                        </div>
                    </div>
                </div>

                 <!-- Faculty of Pharmacy -->
                 <div class="faculty-section">
                    <h3 class="text-2xl font-bold text-light-100 border-l-4 border-accent pl-4 mb-6">Faculty of Pharmacy</h3>
                    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6" id="pharmacy-courses">
                        <div class="course-card rounded-xl shadow-md p-6" data-course="B.Pharm.">
                            <h4 class="text-xl font-semibold text-light-100 mb-2">B.Pharm. (Bachelor of Pharmacy)</h4>
                            <p class="text-sm text-gray-400 mb-4">4-Year Undergraduate Program</p>
                            <p class="text-gray-400">
                                A four-year undergraduate program preparing students for careers in pharmaceutical sciences.
                            </p>
                        </div>
                        <div class="course-card rounded-xl shadow-md p-6" data-course="M.Pharm.">
                            <h4 class="text-xl font-semibold text-light-100 mb-2">M.Pharm. (Master of Pharmacy)</h4>
                            <p class="text-sm text-gray-400 mb-4">2-Year Postgraduate Program</p>
                            <ul class="list-disc list-inside text-gray-400 space-y-1">
                                <li>Pharmaceutics</li>
                                <li>Pharmacology</li>
                            </ul>
                        </div>
                    </div>
                </div>
                
                <!-- Faculty of Commerce & Management -->
                <div class="faculty-section">
                    <h3 class="text-2xl font-bold text-light-100 border-l-4 border-accent pl-4 mb-6">Faculty of Commerce & Management</h3>
                    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6" id="commerce-courses">
                        <div class="course-card rounded-xl shadow-md p-6" data-course="MBA">
                            <h4 class="text-xl font-semibold text-light-100 mb-2">MBA (Master of Business Administration)</h4>
                            <p class="text-sm text-gray-400 mb-4">2-Year Postgraduate Program</p>
                            <ul class="list-disc list-inside text-gray-400 space-y-1">
                                <li>Finance</li>
                                <li>Marketing</li>
                                <li>Human Resource Management</li>
                            </ul>
                        </div>
                        <div class="course-card rounded-xl shadow-md p-6" data-course="B.Com. (Hons)">
                            <h4 class="text-xl font-semibold text-light-100 mb-2">B.Com. (Hons)</h4>
                            <p class="text-sm text-gray-400 mb-4">3-Year Undergraduate Program</p>
                            <p class="text-gray-400">
                                A three-year undergraduate program in Commerce with advanced coursework.
                            </p>
                        </div>
                        <div class="course-card rounded-xl shadow-md p-6" data-course="M.Com.">
                            <h4 class="text-xl font-semibold text-light-100 mb-2">M.Com. (Master of Commerce)</h4>
                            <p class="text-sm text-gray-400 mb-4">2-Year Postgraduate Program</p>
                            <p class="text-gray-400">
                                A two-year postgraduate program offering advanced knowledge in commerce and accounting.
                            </p>
                        </div>
                    </div>
                </div>

                <!-- Faculty of Law -->
                <div class="faculty-section">
                    <h3 class="text-2xl font-bold text-light-100 border-l-4 border-accent pl-4 mb-6">Faculty of Law</h3>
                    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6" id="law-courses">
                        <div class="course-card rounded-xl shadow-md p-6" data-course="B.A. LL.B.">
                            <h4 class="text-xl font-semibold text-light-100 mb-2">B.A. LL.B.</h4>
                            <p class="text-sm text-gray-400 mb-4">5-Year Integrated Program</p>
                            <p class="text-gray-400">
                                An integrated five-year program combining arts and law.
                            </p>
                        </div>
                        <div class="course-card rounded-xl shadow-md p-6" data-course="B.Com. LL.B.">
                            <h4 class="text-xl font-semibold text-light-100 mb-2">B.Com. LL.B.</h4>
                            <p class="text-sm text-gray-400 mb-4">5-Year Integrated Program</p>
                            <p class="text-gray-400">
                                An integrated five-year program combining commerce and law.
                            </p>
                        </div>
                        <div class="course-card rounded-xl shadow-md p-6" data-course="LL.M.">
                            <h4 class="text-xl font-semibold text-light-100 mb-2">LL.M. (Master of Laws)</h4>
                            <p class="text-sm text-gray-400 mb-4">1-Year Postgraduate Program</p>
                            <p class="text-gray-400">
                                A postgraduate program for advanced legal studies.
                            </p>
                        </div>
                    </div>
                </div>

                <!-- Faculty of Architecture & Planning -->
                <div class="faculty-section">
                    <h3 class="text-2xl font-bold text-light-100 border-l-4 border-accent pl-4 mb-6">Faculty of Architecture & Planning</h3>
                    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6" id="architecture-courses">
                        <div class="course-card rounded-xl shadow-md p-6" data-course="B.Arch.">
                            <h4 class="text-xl font-semibold text-light-100 mb-2">B.Arch. (Bachelor of Architecture)</h4>
                            <p class="text-sm text-gray-400 mb-4">5-Year Professional Program</p>
                            <p class="text-gray-400">
                                A five-year professional program focused on the art and science of building design.
                            </p>
                        </div>
                    </div>
                </div>
                 <!-- Faculty of Agriculture -->
                 <div class="faculty-section">
                    <h3 class="text-2xl font-bold text-light-100 border-l-4 border-accent pl-4 mb-6">Faculty of Agriculture</h3>
                    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6" id="agriculture-courses">
                        <div class="course-card rounded-xl shadow-md p-6" data-course="B.Sc. Agriculture">
                            <h4 class="text-xl font-semibold text-light-100 mb-2">B.Sc. (Hons) Agriculture</h4>
                            <p class="text-sm text-gray-400 mb-4">4-Year Undergraduate Program</p>
                            <p class="text-gray-400">
                                A four-year program covering agricultural science, technology, and management.
                            </p>
                        </div>
                        <div class="course-card rounded-xl shadow-md p-6" data-course="M.Sc. Agriculture">
                            <h4 class="text-xl font-semibold text-light-100 mb-2">M.Sc. Agriculture</h4>
                            <p class="text-sm text-gray-400 mb-4">2-Year Postgraduate Program</p>
                            <p class="text-gray-400">
                                A two-year program for advanced studies in agricultural sciences.
                            </p>
                        </div>
                    </div>
                </div>
                <!-- Faculty of Fine Arts -->
                <div class="faculty-section">
                    <h3 class="text-2xl font-bold text-light-100 border-l-4 border-accent pl-4 mb-6">Faculty of Fine Arts</h3>
                    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6" id="fine-arts-courses">
                        <div class="course-card rounded-xl shadow-md p-6" data-course="BFA">
                            <h4 class="text-xl font-semibold text-light-100 mb-2">BFA (Bachelor of Fine Arts)</h4>
                            <p class="text-sm text-gray-400 mb-4">4-Year Undergraduate Program</p>
                            <ul class="list-disc list-inside text-gray-400 space-y-1">
                                <li>Painting</li>
                                <li>Sculpture</li>
                                <li>Applied Art</li>
                            </ul>
                        </div>
                    </div>
                </div>
                <!-- Faculty of Education -->
                <div class="faculty-section">
                    <h3 class="text-2xl font-bold text-light-100 border-l-4 border-accent pl-4 mb-6">Faculty of Education</h3>
                    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6" id="education-courses">
                        <div class="course-card rounded-xl shadow-md p-6" data-course="B.Ed.">
                            <h4 class="text-xl font-semibold text-light-100 mb-2">B.Ed. (Bachelor of Education)</h4>
                            <p class="text-sm text-gray-400 mb-4">2-Year Professional Program</p>
                            <p class="text-gray-400">
                                A professional course preparing aspiring teachers for school education.
                            </p>
                        </div>
                        <div class="course-card rounded-xl shadow-md p-6" data-course="M.Ed.">
                            <h4 class="text-xl font-semibold text-light-100 mb-2">M.Ed. (Master of Education)</h4>
                            <p class="text-sm text-gray-400 mb-4">2-Year Postgraduate Program</p>
                            <p class="text-gray-400">
                                An advanced postgraduate program for experienced educators.
                            </p>
                        </div>
                    </div>
                </div>
                 <!-- Faculty of Physical Education & Sports -->
                <div class="faculty-section">
                    <h3 class="text-2xl font-bold text-light-100 border-l-4 border-accent pl-4 mb-6">Faculty of Physical Education & Sports</h3>
                    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6" id="sports-courses">
                        <div class="course-card rounded-xl shadow-md p-6" data-course="B.P.Ed.">
                            <h4 class="text-xl font-semibold text-light-100 mb-2">B.P.Ed. (Bachelor of Physical Education)</h4>
                            <p class="text-sm text-gray-400 mb-4">4-Year Professional Program</p>
                            <p class="text-gray-400">
                                A professional program to train students as physical education teachers and trainers.
                            </p>
                        </div>
                        <div class="course-card rounded-xl shadow-md p-6" data-course="M.P.Ed.">
                            <h4 class="text-xl font-semibold text-light-100 mb-2">M.P.Ed. (Master of Physical Education)</h4>
                            <p class="text-sm text-gray-400 mb-4">2-Year Postgraduate Program</p>
                            <p class="text-gray-400">
                                An advanced postgraduate program for specialization in physical education.
                            </p>
                        </div>
                    </div>
                </div>

                <!-- Other Major Programs -->
                <div class="faculty-section">
                    <h3 class="text-2xl font-bold text-light-100 border-l-4 border-accent pl-4 mb-6">Other Major Programs</h3>
                    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6" id="other-courses">
                        <div class="course-card rounded-xl shadow-md p-6" data-course="B.Sc.">
                            <h4 class="text-xl font-semibold text-light-100 mb-2">B.Sc. (Bachelor of Science)</h4>
                            <p class="text-sm text-gray-400 mb-4">3-Year Undergraduate Program</p>
                            <p class="text-gray-400">
                                With specializations in Physics, Chemistry, Mathematics, and more.
                            </p>
                        </div>
                        <div class="course-card rounded-xl shadow-md p-6" data-course="Ph.D. Programs">
                            <h4 class="text-xl font-semibold text-light-100 mb-2">Ph.D. Programs</h4>
                            <p class="text-sm text-gray-400 mb-4">3-5 Year Research Program</p>
                            <p class="text-gray-400">
                                Research programs available across all faculties for advanced academic pursuits.
                            </p>
                        </div>
                        <div class="course-card rounded-xl shadow-md p-6" data-course="M.C.A.">
                            <h4 class="text-xl font-semibold text-light-100 mb-2">M.C.A. (Master of Computer Applications)</h4>
                            <p class="text-sm text-gray-400 mb-4">2-Year Postgraduate Program</p>
                            <p class="text-gray-400">
                                A two-year program focusing on advanced computer applications, software development.
                            </p>
                        </div>
                         <div class="course-card rounded-xl shadow-md p-6" data-course="B.B.A.">
                            <h4 class="text-xl font-semibold text-light-100 mb-2">B.B.A. (Bachelor of Business Administration)</h4>
                            <p class="text-sm text-gray-400 mb-4">3-Year Undergraduate Program</p>
                            <p class="text-gray-400">
                                An undergraduate program for students aspiring for management roles.
                            </p>
                        </div>
                         <div class="course-card rounded-xl shadow-md p-6" data-course="M.Sc.">
                            <h4 class="text-xl font-semibold text-light-100 mb-2">M.Sc. (Master of Science)</h4>
                            <p class="text-sm text-gray-400 mb-4">2-Year Postgraduate Program</p>
                            <p class="text-gray-400">
                                Specialized programs in various scientific disciplines, including biotechnology.
                            </p>
                        </div>
                         <div class="course-card rounded-xl shadow-md p-6" data-course="B.A.">
                            <h4 class="text-xl font-semibold text-light-100 mb-2">B.A. (Bachelor of Arts)</h4>
                            <p class="text-sm text-gray-400 mb-4">3-Year Undergraduate Program</p>
                            <p class="text-gray-400">
                                A diverse program offering specializations in subjects like Economics, English, and Psychology.
                            </p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Scholarships Section -->
    <section id="scholarships" class="py-16 bg-gray-900 opacity-0 transform translate-y-10 transition-all duration-700">
        <div class="container mx-auto px-4 text-center">
            <h2 class="text-3xl font-bold text-light-100 mb-8">Scholarships & Financial Aid</h2>
            <p class="text-gray-400 leading-relaxed max-w-4xl mx-auto mb-12">
                Integral University offers a wide range of scholarships and financial aid to support meritorious and deserving students. Our goal is to ensure that no deserving student is denied an education due to financial constraints.
            </p>
             <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                <div class="bg-gray-900 rounded-xl shadow-md p-6 transition-transform duration-300 hover:scale-105">
                    <h4 class="text-2xl font-semibold text-light-100 mb-2">Merit-Based Scholarships</h4>
                    <p class="text-gray-400 mt-2">
                        Awarded to students with outstanding academic records in their qualifying examinations. The scholarship amount is based on the student's percentage or rank.
                    </p>
                </div>
                <div class="bg-gray-900 rounded-xl shadow-md p-6 transition-transform duration-300 hover:scale-105">
                    <h4 class="text-2xl font-semibold text-light-100 mb-2">Entrance Test Scholarships</h4>
                    <p class="text-gray-400 mt-2">
                        For students who perform exceptionally well in the Integral University Entrance Test (IUET) or other national-level entrance exams.
                    </p>
                </div>
                <div class="bg-gray-900 rounded-xl shadow-md p-6 transition-transform duration-300 hover:scale-105">
                    <h4 class="text-2xl font-semibold text-light-100 mb-2">Sports Quota Scholarships</h4>
                    <p class="text-gray-400 mt-2">
                        Recognizing talent in sports, these scholarships are for students with achievements at the national or state level.
                    </p>
                </div>
                 <div class="bg-gray-900 rounded-xl shadow-md p-6 transition-transform duration-300 hover:scale-105">
                    <h4 class="text-2xl font-semibold text-light-100 mb-2">Postgraduate Scholarships</h4>
                    <p class="text-gray-400 mt-2">
                        Financial assistance for students pursuing master's and Ph.D. degrees, often based on academic performance and research potential.
                    </p>
                </div>
                 <div class="bg-gray-900 rounded-xl shadow-md p-6 transition-transform duration-300 hover:scale-105">
                    <h4 class="text-2xl font-semibold text-light-100 mb-2">Special Category Aid</h4>
                    <p class="text-gray-400 mt-2">
                        Assistance for students from economically weaker sections or those with special needs.
                    </p>
                </div>
            </div>
            <div class="mt-8">
                <a href="#admissions" class="btn-primary py-3 px-8 rounded-full font-semibold transition-colors duration-300 shadow-lg">
                    Learn More & Apply
                </a>
            </div>
        </div>
    </section>

    <!-- Research & Publications Section -->
    <section id="research" class="py-16 bg-dark-900 opacity-0 transform translate-y-10 transition-all duration-700">
        <div class="container mx-auto px-4 text-center">
            <h2 class="text-3xl font-bold text-light-100 mb-8">Research & Publications</h2>
            <p class="text-gray-400 leading-relaxed max-w-4xl mx-auto mb-12">
                Integral University is a hub for groundbreaking research and innovation. Our faculty and students are actively engaged in projects that contribute to both academic and societal progress.
            </p>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                <div class="bg-gray-900 rounded-xl shadow-md p-6 transition-transform duration-300 hover:scale-105">
                    <h4 class="text-xl font-semibold text-light-100 mb-2">Patents & Innovations</h4>
                    <p class="text-gray-400 mt-2">
                        Our university has a strong record of filing patents for innovative solutions in technology and health. We support our researchers throughout the entire patent lifecycle.
                    </p>
                </div>
                <div class="bg-gray-900 rounded-xl shadow-md p-6 transition-transform duration-300 hover:scale-105">
                    <h4 class="text-xl font-semibold text-light-100 mb-2">Faculty Publications</h4>
                    <p class="text-gray-400 mt-2">
                        Our faculty regularly publish their research in leading national and international journals, contributing to the global body of knowledge.
                    </p>
                </div>
                <div class="bg-gray-900 rounded-xl shadow-md p-6 transition-transform duration-300 hover:scale-105">
                    <h4 class="text-xl font-semibold text-light-100 mb-2">Research Centers</h4>
                    <p class="text-gray-400 mt-2">
                        We have several specialized research centers dedicated to advanced studies in areas like biotechnology, material science, and renewable energy.
                    </p>
                </div>
            </div>
        </div>
    </section>

    <!-- Testimonials Section -->
    <section id="testimonials" class="py-16 bg-gray-900 opacity-0 transform translate-y-10 transition-all duration-700">
        <div class="container mx-auto px-4 text-center">
            <h2 class="text-3xl font-bold text-light-100 mb-8">What Our Students Say</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                <div class="bg-gray-800 rounded-xl shadow-md p-6">
                    <img src="https://placehold.co/80x80/111111/E0E0E0?text=A.S" alt="Student Profile" class="w-20 h-20 rounded-full mx-auto mb-4">
                    <p class="text-lg font-medium text-light-100 italic mb-4">"The faculty here are incredibly supportive and knowledgeable. I've grown so much as a student and as a person."</p>
                    <p class="text-sm font-semibold text-gray-400">- Arshad Saleem, B.Tech. CSE</p>
                </div>
                <div class="bg-gray-800 rounded-xl shadow-md p-6">
                    <img src="https://placehold.co/80x80/9B2C8C/E0E0E0?text=P.S" alt="Student Profile" class="w-20 h-20 rounded-full mx-auto mb-4">
                    <p class="text-lg font-medium text-light-100 italic mb-4">"The campus life is amazing! There are so many clubs and events, and the sports facilities are top-notch."</p>
                    <p class="text-sm font-semibold text-gray-400">- Priya Sharma, M.B.B.S.</p>
                </div>
                <div class="bg-gray-800 rounded-xl shadow-md p-6">
                    <img src="https://placehold.co/80x80/111111/E0E0E0?text=R.K" alt="Student Profile" class="w-20 h-20 rounded-full mx-auto mb-4">
                    <p class="text-lg font-medium text-light-100 italic mb-4">"The placement opportunities are outstanding. I'm confident that my education here will lead to a successful career."</p>
                    <p class="text-sm font-semibold text-gray-400">- Rohan Kumar, BBA</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Campus Life Section -->
    <section id="campus-life" class="py-16 bg-dark-900 opacity-0 transform translate-y-10 transition-all duration-700">
        <div class="container mx-auto px-4 text-center">
            <h2 class="text-3xl font-bold text-light-100 mb-8">Campus Life</h2>
            <p class="text-gray-400 leading-relaxed max-w-4xl mx-auto mb-12">
                Life at Integral University is a vibrant blend of academics, culture, and sports. We provide a supportive and dynamic environment that encourages personal and professional growth outside the classroom. 
            </p>
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-8">
                <div class="rounded-xl overflow-hidden shadow-lg transition-transform duration-300 hover:scale-105 bg-gray-900">
                    <img src="https://placehold.co/600x400/1A1A1A/E0E0E0?text=Modern+Labs" alt="Modern computer labs on campus" class="w-full h-auto object-cover">
                    <div class="p-4 bg-gray-800">
                        <h4 class="text-xl font-semibold text-light-100">Modern Labs & Infrastructure</h4>
                        <p class="text-gray-400 mt-2">
                            State-of-the-art laboratories and research facilities to support hands-on learning and innovation across all disciplines. Our campus is equipped with cutting-edge technology to provide a practical and immersive learning experience.
                        </p>
                    </div>
                </div>
                <div class="rounded-xl overflow-hidden shadow-lg transition-transform duration-300 hover:scale-105 bg-gray-900">
                    <img src="https://placehold.co/600x400/9B2C8C/E0E0E0?text=Sports+Facilities" alt="Sports facilities on campus" class="w-full h-auto object-cover">
                    <div class="p-4 bg-gray-800">
                        <h4 class="text-xl font-semibold text-light-100">Sports & Recreation</h4>
                        <p class="text-gray-400 mt-2">
                            Our university promotes a healthy lifestyle with excellent sports facilities, including grounds for cricket, football, basketball courts, and a fully equipped gymnasium. We host various inter-university tournaments and sports events.
                        </p>
                    </div>
                </div>
                <div class="rounded-xl overflow-hidden shadow-lg transition-transform duration-300 hover:scale-105 bg-gray-900">
                    <img src="https://placehold.co/600x400/1A1A1A/E0E0E0?text=Library" alt="University Library" class="w-full h-auto object-cover">
                    <div class="p-4 bg-gray-800">
                        <h4 class="text-xl font-semibold text-light-100">Resourceful Library</h4>
                        <p class="text-gray-400 mt-2">
                            Our central library is a hub of knowledge with an extensive collection of over 200,000 books, journals, and digital resources to support academic and research needs. It also provides a quiet and comfortable study environment.
                        </p>
                    </div>
                </div>
            </div>
            <div class="mt-8 grid grid-cols-1 sm:grid-cols-2 gap-8">
                <div class="rounded-xl overflow-hidden shadow-lg transition-transform duration-300 hover:scale-105 bg-gray-900">
                    <img src="https://placehold.co/600x400/9B2C8C/E0E0E0?text=Hostel+Life" alt="Hostel facilities on campus" class="w-full h-auto object-cover">
                    <div class="p-4 bg-gray-800">
                        <h4 class="text-xl font-semibold text-light-100">Hostel & Dining</h4>
                        <p class="text-gray-400 mt-2">
                            Separate hostels for boys and girls provide a safe and comfortable living environment. The mess facilities offer hygienic and nutritious meals, catering to diverse tastes.
                        </p>
                    </div>
                </div>
                <div class="rounded-xl overflow-hidden shadow-lg transition-transform duration-300 hover:scale-105 bg-gray-900">
                    <img src="https://placehold.co/600x400/1A1A1A/E0E0E0?text=Student+Clubs" alt="Student clubs and activities" class="w-full h-auto object-cover">
                    <div class="p-4 bg-gray-800">
                        <h4 class="text-xl font-semibold text-light-100">Student Clubs & Societies</h4>
                        <p class="text-gray-400 mt-2">
                            With over 50 student clubs and societies, there's always something happening on campus. From academic and technical clubs to cultural and social groups, you'll find a community that shares your passions.
                        </p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- News & Events Section -->
    <section id="news" class="py-16 bg-gray-900 opacity-0 transform translate-y-10 transition-all duration-700">
        <div class="container mx-auto px-4 text-center">
            <h2 class="text-3xl font-bold text-light-100 mb-8">Latest News & Events</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                <div class="bg-gray-800 rounded-xl shadow-md p-6">
                    <h4 class="text-xl font-semibold text-light-100 mb-2">Annual Sports Meet 2024</h4>
                    <p class="text-sm text-gray-400 mb-4">October 26, 2024</p>
                    <p class="text-gray-400">
                        Join us for our annual sports meet! A day filled with friendly competition, sportsmanship, and fun. All students are encouraged to participate.
                    </p>
                </div>
                <div class="bg-gray-800 rounded-xl shadow-md p-6">
                    <h4 class="text-xl font-semibold text-light-100 mb-2">International Conference on AI</h4>
                    <p class="text-sm text-gray-400 mb-4">November 15-16, 2024</p>
                    <p class="text-gray-400">
                        The Faculty of Engineering & Technology will host a two-day conference on the latest advancements in Artificial Intelligence.
                    </p>
                </div>
                <div class="bg-gray-800 rounded-xl shadow-md p-6">
                    <h4 class="text-xl font-semibold text-light-100 mb-2">University Convocation 2024</h4>
                    <p class="text-sm text-gray-400 mb-4">December 10, 2024</p>
                    <p class="text-gray-400">
                        Join us to celebrate the achievements of our graduating class. All graduating students and their families are invited to attend.
                    </p>
                </div>
            </div>
        </div>
    </section>

    <!-- Placement Section -->
    <section id="placements" class="py-16 bg-dark-900 opacity-0 transform translate-y-10 transition-all duration-700">
        <div class="container mx-auto px-4 text-center">
            <h2 class="text-3xl font-bold text-light-100 mb-8">Placements & Career Services</h2>
            <p class="text-gray-400 leading-relaxed max-w-4xl mx-auto mb-12">
                Our dedicated Training and Placement Department works tirelessly to ensure students are prepared for the professional world. We have a strong network of recruiters and a proven track record of placing students in top companies. 
            </p>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-8 items-center">
                <div>
                    <img src="https://placehold.co/600x400/9B2C8C/E0E0E0?text=Top+Recruiters" alt="Top recruiters and companies" class="rounded-xl shadow-lg transform hover:scale-105 transition-transform duration-500">
                </div>
                <div class="text-left text-light-100">
                    <h4 class="text-2xl font-semibold text-light-100 mb-4">Our Commitment to Your Career</h4>
                    <p class="text-gray-400 leading-relaxed mb-4">
                        We provide comprehensive career support, including resume writing workshops, mock interviews, and industry-specific training. Our goal is to connect students with opportunities that align with their career aspirations.
                    </p>
                    <h5 class="text-xl font-bold text-light-100 mb-2">Key Highlights:</h5>
                    <ul class="list-disc list-inside text-gray-400 space-y-2">
                        <li>**100% Placement Assistance:** Our team works with every student to secure job opportunities.</li>
                        <li>**Industry-Relevant Curriculum:** Programs are designed in consultation with industry experts to meet current demands.</li>
                        <li>**Strong Alumni Network:** A global network of alumni provides mentorship and career opportunities.</li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <!-- Admissions Section -->
    <section id="admissions" class="py-16 bg-gray-900 opacity-0 transform translate-y-10 transition-all duration-700">
        <div class="container mx-auto px-4 text-center max-w-4xl">
            <h2 class="text-3xl font-bold text-light-100 mb-4">Admissions</h2>
            <p class="text-gray-400 leading-relaxed mb-6">
                Explore our admission criteria by selecting a program type below.
            </p>
            <div class="mt-8 flex flex-wrap justify-center gap-4 mb-8">
                <button id="ug-btn" class="px-6 py-3 rounded-full font-semibold transition-colors duration-300 btn-primary">Undergraduate</button>
                <button id="pg-btn" class="px-6 py-3 rounded-full font-semibold transition-colors duration-300 btn-secondary">Postgraduate</button>
                <button id="phd-btn" class="px-6 py-3 rounded-full font-semibold transition-colors duration-300 btn-secondary">Ph.D.</button>
            </div>
            <div id="admissions-info" class="bg-gray-800 p-8 rounded-xl shadow-lg text-left text-light-100">
                <!-- Content will be injected here by JavaScript -->
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="py-16 bg-dark-900 text-light-100 opacity-0 transform translate-y-10 transition-all duration-700">
        <div class="container mx-auto px-4 grid grid-cols-1 md:grid-cols-2 gap-12">
            <div>
                <h2 class="text-3xl font-bold mb-4">Contact Us</h2>
                <p class="mb-4">
                    Have questions about admissions, courses, or anything else? Fill out the form below, and we'll get back to you shortly.
                </p>
                <div class="space-y-4">
                    <div class="flex items-center space-x-2">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-accent" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
                        </svg>
                        <p>Integral University, Kursi Road, Lucknow - 226026 (U.P.) INDIA</p>
                    </div>
                    <div class="flex items-center space-x-2">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-accent" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
                        </svg>
                        <p>+91-522-2890730, +91-9335177775</p>
                    </div>
                    <div class="flex items-center space-x-2">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-accent" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
                        </svg>
                        <p>info@iul.ac.in</p>
                    </div>
                </div>
            </div>
            <div>
                 <form id="contact-form" class="bg-gray-900 p-6 rounded-xl shadow-lg">
                    <h4 class="text-xl font-semibold text-light-100 mb-4">Send us a Message</h4>
                    <div class="mb-4">
                        <label for="name" class="block text-gray-400 text-sm font-bold mb-2">Name</label>
                        <input type="text" id="name" class="w-full px-3 py-2 border rounded-lg focus:outline-none focus:ring focus:ring-focus-ring text-light-100 bg-gray-800 border-gray-700" required>
                    </div>
                    <div class="mb-4">
                        <label for="email" class="block text-gray-400 text-sm font-bold mb-2">Email</label>
                        <input type="email" id="email" class="w-full px-3 py-2 border rounded-lg focus:outline-none focus:ring focus:ring-focus-ring text-light-100 bg-gray-800 border-gray-700" required>
                    </div>
                    <div class="mb-4">
                        <label for="message" class="block text-gray-400 text-sm font-bold mb-2">Message</label>
                        <textarea id="message" rows="4" class="w-full px-3 py-2 border rounded-lg focus:outline-none focus:ring focus:ring-focus-ring text-light-100 bg-gray-800 border-gray-700" required></textarea>
                    </div>
                    <button type="submit" class="w-full btn-primary py-2 px-4 rounded-full font-semibold">
                        Send Message
                    </button>
                    <div id="form-status" class="mt-4 text-center hidden"></div>
                </form>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-dark-900 text-gray-400 py-6 text-center">
        <p>&copy; 2025 Integral University. All Rights Reserved.</p>
        <p>Made by Rameez Raza</p>
    </footer>

    <!-- Scroll to Top Button -->
    <button id="scroll-to-top-btn" class="scroll-to-top transition-all duration-300">
        <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 10l7-7m0 0l7 7m-7-7v18" />
        </svg>
    </button>

    <!-- Modals -->
    <div id="course-modal" class="modal">
        <div class="modal-content text-left max-w-xl mx-auto">
            <h3 id="modal-title" class="text-2xl font-bold text-light-100 mb-2"></h3>
            <p id="modal-duration" class="text-sm text-gray-400 mb-4"></p>
            <p id="modal-details" class="text-gray-400"></p>
            <button id="close-modal-btn" class="mt-6 btn-primary px-6 py-2 rounded-full">Close</button>
        </div>
    </div>
    <div id="department-modal" class="modal">
        <div class="modal-content text-left max-w-xl mx-auto">
            <h3 id="dept-modal-title" class="text-2xl font-bold text-light-100 mb-2"></h3>
            <p id="dept-modal-details" class="text-gray-400"></p>
            <button id="close-dept-modal-btn" class="mt-6 btn-primary px-6 py-2 rounded-full">Close</button>
        </div>
    </div>
    <div id="calendar-modal" class="hidden fixed inset-0 bg-gray-900 bg-opacity-75 flex items-center justify-center z-[100]">
        <div class="bg-gray-800 p-8 rounded-xl shadow-lg text-center max-w-2xl mx-4">
            <h4 class="text-2xl font-bold text-light-100 mb-4">Academic Calendar 2024-25</h4>
            <div class="text-left text-gray-400 space-y-4">
                <p><span class="font-bold text-light-100">July 2024:</span> New Academic Session begins.</p>
                <p><span class="font-bold text-light-100">August 2024:</span> First Mid-Semester Examination.</p>
                <p><span class="font-bold text-light-100">October 2024:</span> Mid-Semester Break.</p>
                <p><span class="font-bold text-light-100">November 2024:</span> Second Mid-Semester Examination.</p>
                <p><span class="font-bold text-light-100">December 2024:</span> End-of-Semester Examinations begin.</p>
                <p><span class="font-bold text-light-100">January 2025:</span> Winter Break begins. New Semester commences for students who passed.</p>
                <p><span class="font-bold text-light-100">February 2025:</span> First Mid-Semester Examination for the new semester.</p>
                <p><span class="font-bold text-light-100">April 2025:</span> Mid-Semester Break.</p>
                <p><span class="font-bold text-light-100">May 2025:</span> End-of-Semester Examinations begin.</p>
                <p><span class="font-bold text-light-100">June 2025:</span> Summer Break begins.</p>
                <p class="mt-4 text-sm text-gray-500">
                    *This is a tentative schedule and may be subject to change. Please refer to official university notices for final dates.
                </p>
            </div>
            <button class="mt-6 btn-primary px-6 py-2 rounded-full" onclick="document.getElementById('calendar-modal').classList.add('hidden')">
                Close
            </button>
        </div>
    </div>


    <script>
        (function() {
             function setTheme(themeName) {
                document.body.dataset.theme = themeName;
                localStorage.setItem('theme', themeName);
            }

            // Load theme from localStorage on page load
            const savedTheme = localStorage.getItem('theme');
            if (savedTheme) {
                setTheme(savedTheme);
            }

            // Event listeners for theme buttons
            document.querySelector("button[onclick=\"setTheme('golden-greenship')\"]").addEventListener('click', () => setTheme('golden-greenship'));
            document.querySelector("button[onclick=\"setTheme('rainbow')\"]").addEventListener('click', () => setTheme('rainbow'));
            document.querySelector("button[onclick=\"setTheme('dark-elegance')\"]").addEventListener('click', () => setTheme('dark-elegance'));
            document.querySelector("button[onclick=\"setTheme('ocean-breeze')\"]").addEventListener('click', () => setTheme('ocean-breeze'));
            document.querySelector("button[onclick=\"setTheme('sunset-glow')\"]").addEventListener('click', () => setTheme('sunset-glow'));


            // Data for admissions content
            const admissionData = {
                undergraduate: `
                    <h4 class="text-xl font-bold text-light-100 mb-2">Undergraduate Admissions</h4>
                    <p class="text-gray-400">
                        Admission to our undergraduate programs is primarily based on performance in the **Integral University Entrance Test (IUET)** or other national-level entrance exams like JEE (for Engineering).
                    </p>
                    <ul class="list-disc list-inside text-gray-400 mt-4 space-y-1">
                        <li>Minimum 50% marks in 10+2 from a recognized board.</li>
                        <li>Successful completion of the relevant entrance exam.</li>
                        <li>Online application and document submission.</li>
                        <li>Specific eligibility criteria may apply to different programs (e.g., PCM for B.Tech.).</li>
                    </ul>
                `,
                postgraduate: `
                    <h4 class="text-xl font-bold text-light-100 mb-2">Postgraduate Admissions</h4>
                    <p class="text-gray-400">
                        Admission to our postgraduate programs is based on merit in your bachelor's degree, followed by a university entrance test or interview.
                    </p>
                    <ul class="list-disc list-inside text-gray-400 mt-4 space-y-1">
                        <li>Minimum 50% marks in the relevant bachelor's degree from a recognized university.</li>
                        <li>Performance in the university's entrance test and/or personal interview.</li>
                        <li>Work experience may be considered for management programs.</li>
                    </ul>
                `,
                phd: `
                    <h4 class="text-xl font-bold text-light-100 mb-2">Ph.D. Admissions</h4>
                    <p class="text-gray-400">
                        Admission to our Ph.D. programs is highly competitive and is based on a qualifying entrance test followed by a personal interview.
                    </p>
                    <ul class="list-disc list-inside text-gray-400 mt-4 space-y-1">
                        <li>Master's degree with a minimum of 55% marks from a recognized university.</li>
                        <li>Successful performance in the entrance test and interview.</li>
                        <li>Candidates with UGC-NET/JRF qualification are exempt from the entrance test.</li>
                    </ul>
                `
            };

            const courseDetailsData = {
                'B.Tech.': {
                    title: 'B.Tech. (Bachelor of Technology)',
                    duration: '4-Year Undergraduate Program',
                    details: 'Our B.Tech. program provides a strong foundation in engineering principles and prepares students for a variety of technical careers. The curriculum is designed in collaboration with industry experts to ensure it is up-to-date and relevant. Specializations include Artificial Intelligence, Machine Learning, and Data Science.'
                },
                'M.Tech.': {
                    title: 'M.Tech. (Master of Technology)',
                    duration: '2-Year Postgraduate Program',
                    details: 'The M.Tech. program is for students who wish to specialize in a particular field of engineering. It involves advanced coursework, research projects, and a dissertation. Our experienced faculty guide students through cutting-edge research and innovation.'
                },
                'Polytechnic': {
                    title: 'Polytechnic',
                    duration: '3-Year Diploma Program',
                    details: 'Our polytechnic program provides hands-on, practical training to prepare students for technical roles. The curriculum focuses on industry-relevant skills and provides a direct path to employment or further studies.'
                },
                'M.B.B.S.': {
                    title: 'M.B.B.S. (Bachelor of Medicine, Bachelor of Surgery)',
                    duration: '5.5-Year Undergraduate Program',
                    details: 'A comprehensive program to train future doctors and medical professionals. The program is recognized by the Medical Council of India and includes extensive clinical training at our attached hospital.'
                },
                'M.D.': {
                    title: 'M.D./M.S. (Postgraduate Medical Degrees)',
                    duration: '3-Year Postgraduate Program',
                    details: 'Designed for doctors to specialize in a specific field of medicine or surgery. Our program provides advanced training, research opportunities, and clinical expertise to prepare you for a specialist role.'
                },
                'B.D.S.': {
                    title: 'B.D.S. (Bachelor of Dental Surgery)',
                    duration: '5-Year Undergraduate Program',
                    details: 'A program focused on the diagnosis, treatment, and prevention of diseases of the oral cavity. We have state-of-the-art dental labs and a dedicated hospital for hands-on training.'
                },
                'B.Pharm.': {
                    title: 'B.Pharm. (Bachelor of Pharmacy)',
                    duration: '4-Year Undergraduate Program',
                    details: 'Our B.Pharm. program combines theoretical knowledge with practical skills in drug formulation, quality control, and pharmacology. You will be prepared for roles in pharmaceutical companies, hospitals, and research.'
                },
                'M.Pharm.': {
                    title: 'M.Pharm. (Master of Pharmacy)',
                    duration: '2-Year Postgraduate Program',
                    details: 'An advanced program for students interested in specialized research in pharmacy. The curriculum includes advanced subjects and a research thesis, preparing you for a career in academia or advanced R&D.'
                },
                'MBA': {
                    title: 'MBA (Master of Business Administration)',
                    duration: '2-Year Postgraduate Program',
                    details: 'Our MBA program focuses on developing leadership and management skills. The curriculum includes case studies, industry projects, and internships to provide real-world experience. You will be prepared for leadership roles in various sectors.'
                },
                'B.Com. (Hons)': {
                    title: 'B.Com. (Hons)',
                    duration: '3-Year Undergraduate Program',
                    details: 'The B.Com. (Hons) program provides a strong foundation in commerce and business principles. The curriculum is designed to prepare you for careers in finance, accounting, and corporate management.'
                },
                'M.Com.': {
                    title: 'M.Com. (Master of Commerce)',
                    duration: '2-Year Postgraduate Program',
                    details: 'The M.Com. program is designed for students who want to deepen their knowledge in commerce and research. The program prepares you for a career in academia, research, or advanced corporate roles.'
                },
                'B.A. LL.B.': {
                    title: 'B.A. LL.B.',
                    duration: '5-Year Integrated Program',
                    details: 'This program is for students who want to enter the legal profession. It combines a Bachelor of Arts degree with a Bachelor of Laws, providing a well-rounded education in social sciences and legal principles.'
                },
                'B.Com. LL.B.': {
                    title: 'B.Com. LL.B.',
                    duration: '5-Year Integrated Program',
                    details: 'This program is designed for students with a keen interest in corporate law, taxation, and business-related legal issues. It combines a Bachelor of Commerce with a Bachelor of Laws degree.'
                },
                'LL.M.': {
                    title: 'LL.M. (Master of Laws)',
                    duration: '1-Year Postgraduate Program',
                    details: 'The LL.M. program allows law graduates to specialize in a specific area of law, such as constitutional law, criminal law, or intellectual property law. The program includes advanced research and a dissertation.'
                },
                'B.Arch.': {
                    title: 'B.Arch. (Bachelor of Architecture)',
                    duration: '5-Year Professional Program',
                    details: 'The B.Arch. program is a professional course approved by the Council of Architecture (COA). It emphasizes studio-based design, sustainable architecture, and urban planning. Our students learn to design innovative and functional spaces.'
                },
                'B.Sc. Agriculture': {
                    title: 'B.Sc. (Hons) Agriculture',
                    duration: '4-Year Undergraduate Program',
                    details: 'This program combines theoretical knowledge of agricultural sciences with practical training in modern farming techniques. The curriculum covers crop production, soil science, plant pathology, and agribusiness management.'
                },
                'M.Sc. Agriculture': {
                    title: 'M.Sc. Agriculture',
                    duration: '2-Year Postgraduate Program',
                    details: 'This program is for students seeking advanced knowledge in specific areas of agriculture. It includes a research component and prepares students for a career in agricultural research, academia, or advanced agribusiness roles.'
                },
                'BFA': {
                    title: 'BFA (Bachelor of Fine Arts)',
                    duration: '4-Year Undergraduate Program',
                    details: 'Our BFA program provides students with the artistic and technical skills needed for a career in the creative industries. The curriculum includes a mix of studio-based work, art history, and practical training.'
                },
                'B.Ed.': {
                    title: 'B.Ed. (Bachelor of Education)',
                    duration: '2-Year Professional Program',
                    details: 'The B.Ed. program is for students who want to become effective teachers. The curriculum covers pedagogical methods, classroom management, and child psychology, with a focus on practical teaching skills.'
                },
                'M.Ed.': {
                    title: 'M.Ed. (Master of Education)',
                    duration: '2-Year Postgraduate Program',
                    details: 'The M.Ed. program is designed for experienced educators seeking to advance their careers in administration, curriculum development, or educational research. It provides advanced coursework and research opportunities.'
                },
                'B.P.Ed.': {
                    title: 'B.P.Ed. (Bachelor of Physical Education)',
                    duration: '4-Year Professional Program',
                    details: 'This program is for students interested in sports science and physical education. It covers coaching, sports medicine, and fitness management, preparing you for a career as a physical education teacher or sports trainer.'
                },
                'M.P.Ed.': {
                    title: 'M.P.Ed. (Master of Physical Education)',
                    duration: '2-Year Postgraduate Program',
                    details: 'The M.P.Ed. program is designed for students seeking advanced knowledge in physical education. It includes advanced research in sports science, athletic training, and physical fitness management.'
                },
                'B.Sc.': {
                    title: 'B.Sc. (Bachelor of Science)',
                    duration: '3-Year Undergraduate Program',
                    details: 'A foundational program for a career in science or research. The B.Sc. program provides a strong theoretical and practical foundation in various scientific disciplines, preparing you for further studies or a career in research.'
                },
                'Ph.D. Programs': {
                    title: 'Ph.D. Programs',
                    duration: '3-5 Year Research Program',
                    details: 'Our Ph.D. programs are designed for students who want to make a significant contribution to their field of study. We provide a supportive environment for research and offer guidance from experienced faculty.'
                },
                'M.C.A.': {
                    title: 'M.C.A. (Master of Computer Applications)',
                    duration: '2-Year Postgraduate Program',
                    details: 'The MCA program is designed for students who want to advance their skills in computer applications. The curriculum includes advanced topics in software engineering, database management, and networking, preparing you for a career in the IT industry.'
                },
                'B.B.A.': {
                    title: 'B.B.A. (Bachelor of Business Administration)',
                    duration: '3-Year Undergraduate Program',
                    details: 'The BBA program provides a strong foundation in business fundamentals and leadership skills. It covers a wide range of subjects, including marketing, finance, and human resource management, preparing you for entry-level management roles.'
                },
                'M.Sc.': {
                    title: 'M.Sc. (Master of Science)',
                    duration: '2-Year Postgraduate Program',
                    details: 'Our M.Sc. programs are for students who want to specialize in a specific scientific field. The curriculum includes advanced theoretical knowledge and hands-on laboratory work, preparing you for a career in research or academia.'
                },
                'B.A.': {
                    title: 'B.A. (Bachelor of Arts)',
                    duration: '3-Year Undergraduate Program',
                    details: 'A diverse program offering specializations in subjects like Economics, Political Science, English, and Psychology. It helps you develop critical thinking, communication, and research skills that are valuable in a variety of careers.'
                },
            };
            
            const departmentDetailsData = {
                'Engineering & Technology': {
                    title: 'Faculty of Engineering & Technology',
                    details: 'The Faculty of Engineering & Technology is committed to providing a top-tier technical education. We offer a wide range of undergraduate and postgraduate programs with specializations in emerging fields like AI, Machine Learning, and Data Science.'
                },
                'Health & Medical Sciences': {
                    title: 'Faculty of Health & Medical Sciences',
                    details: 'This faculty is dedicated to training future medical professionals. Programs like M.B.B.S., B.D.S., and M.D./M.S. are supported by state-of-the-art hospitals and clinics for comprehensive hands-on training.'
                },
                'Commerce & Management': {
                    title: 'Faculty of Commerce & Management',
                    details: 'This faculty focuses on business and leadership education. Our programs, including MBA and B.Com. (Hons), are designed to equip students with the skills needed to thrive in the corporate world, with a strong emphasis on practical knowledge and industry collaboration.'
                },
                'Law': {
                    title: 'Faculty of Law',
                    details: 'The Faculty of Law offers integrated law degrees and postgraduate programs. We focus on developing legal professionals with a strong ethical foundation and a deep understanding of jurisprudence. Programs include B.A. LL.B., B.Com. LL.B., and LL.M.'
                },
                'Agriculture': {
                    title: 'Faculty of Agriculture',
                    details: 'This faculty is at the forefront of agricultural science and technology. Our programs, such as B.Sc. (Hons) Agriculture, prepare students for careers in agribusiness, research, and modern farming, focusing on sustainable practices and food security.'
                },
                'Pharmacy': {
                    title: 'Faculty of Pharmacy',
                    details: 'The Faculty of Pharmacy is a leader in pharmaceutical education. We offer programs like B.Pharm. and M.Pharm. with a focus on drug discovery, formulation, and quality control, preparing students for roles in the pharmaceutical industry and research.'
                },
                'Fine Arts': {
                    title: 'Faculty of Fine Arts',
                    details: 'Our Faculty of Fine Arts nurtures creative talent through a curriculum that balances traditional techniques with contemporary art forms. The BFA program offers specializations in areas like Painting, Sculpture, and Applied Art.'
                },
                'Education': {
                    title: 'Faculty of Education',
                    details: 'The Faculty of Education is dedicated to training future teachers and educational leaders. Our B.Ed. and M.Ed. programs focus on modern teaching methodologies, curriculum development, and educational psychology.'
                }
            };
            
            // JavaScript for course search functionality and details
            const courseSearchInput = document.getElementById('course-search');
            const courseCards = document.querySelectorAll('.course-card');
            const courseModal = document.getElementById('course-modal');
            const modalTitle = document.getElementById('modal-title');
            const modalDuration = document.getElementById('modal-duration');
            const modalDetails = document.getElementById('modal-details');
            const closeModalBtn = document.getElementById('close-modal-btn');
            
            courseSearchInput.addEventListener('keyup', (e) => {
                const searchTerm = e.target.value.toLowerCase();

                courseCards.forEach(card => {
                    const cardText = card.textContent.toLowerCase();
                    const facultySection = card.closest('.faculty-section');
                    
                    if (cardText.includes(searchTerm)) {
                        card.style.display = 'block';
                    } else {
                        card.style.display = 'none';
                    }

                    // Check if any cards in the faculty section are visible
                    const visibleCards = facultySection.querySelectorAll('.course-card[style*="display: block"]');
                    if (visibleCards.length === 0 && searchTerm !== '') {
                        facultySection.style.display = 'none';
                    } else {
                        facultySection.style.display = 'block';
                    }
                });
            });

            courseCards.forEach(card => {
                card.addEventListener('click', () => {
                    const courseName = card.querySelector('h4').textContent.split('(')[0].trim();
                    const data = courseDetailsData[courseName] || {
                        title: 'Details Not Found',
                        duration: '',
                        details: 'Detailed information for this course is not yet available.'
                    };
                    
                    modalTitle.textContent = data.title;
                    modalDuration.textContent = data.duration;
                    modalDetails.textContent = data.details;
                    
                    courseModal.classList.add('open');
                });
            });
            
            closeModalBtn.addEventListener('click', () => {
                courseModal.classList.remove('open');
            });

            window.addEventListener('click', (e) => {
                if (e.target === courseModal) {
                    courseModal.classList.remove('open');
                }
            });

            // JavaScript for dynamic admissions content
            const admissionsInfo = document.getElementById('admissions-info');
            const ugBtn = document.getElementById('ug-btn');
            const pgBtn = document.getElementById('pg-btn');
            const phdBtn = document.getElementById('phd-btn');

            const updateAdmissionsInfo = (type) => {
                admissionsInfo.innerHTML = admissionData[type];
                ugBtn.classList.remove('btn-primary');
                ugBtn.classList.add('btn-secondary');
                pgBtn.classList.remove('btn-primary');
                pgBtn.classList.add('btn-secondary');
                phdBtn.classList.remove('btn-primary');
                phdBtn.classList.add('btn-secondary');

                if (type === 'undergraduate') {
                    ugBtn.classList.remove('btn-secondary');
                    ugBtn.classList.add('btn-primary');
                } else if (type === 'postgraduate') {
                    pgBtn.classList.remove('btn-secondary');
                    pgBtn.classList.add('btn-primary');
                } else if (type === 'phd') {
                    phdBtn.classList.remove('btn-secondary');
                    phdBtn.classList.add('btn-primary');
                }
            };
            
            ugBtn.addEventListener('click', () => updateAdmissionsInfo('undergraduate'));
            pgBtn.addEventListener('click', () => updateAdmissionsInfo('postgraduate'));
            phdBtn.addEventListener('click', () => updateAdmissionsInfo('phd'));

            // Set initial content
            document.addEventListener('DOMContentLoaded', () => {
                updateAdmissionsInfo('undergraduate');
            });
            
            // JavaScript for contact form submission
            const contactForm = document.getElementById('contact-form');
            const formStatus = document.getElementById('form-status');

            contactForm.addEventListener('submit', (e) => {
                e.preventDefault();
                formStatus.classList.remove('hidden');
                formStatus.innerHTML = '<span class="text-accent font-bold">Thank you for your message! We will get back to you soon.</span>';
                contactForm.reset();
            });

            // JavaScript for Login button
            const loginBtn = document.getElementById('login-btn');
            loginBtn.addEventListener('click', () => {
                // Creating a simple, temporary message box
                const loginMessage = document.createElement('div');
                loginMessage.innerHTML = `
                    <div class="fixed inset-0 bg-gray-900 bg-opacity-75 flex items-center justify-center z-[100]">
                        <div class="bg-gray-800 p-8 rounded-xl shadow-lg text-center max-w-sm">
                            <h4 class="text-2xl font-bold text-light-100 mb-4">Student Login</h4>
                            <p class="text-gray-400">This is a simulated login page. Here, students could securely access their portal to view grades, class schedules, and university announcements.</p>
                            <button class="mt-6 btn-primary px-6 py-2 rounded-full" onclick="this.closest('.fixed').remove()">
                                Close
                            </button>
                        </div>
                    </div>
                `;
                document.body.appendChild(loginMessage);
            });
            
            // JavaScript for Academic Calendar modal
            const academicCalendarLink = document.getElementById('academic-calendar-link');
            const calendarModal = document.getElementById('calendar-modal');
            academicCalendarLink.addEventListener('click', (e) => {
                e.preventDefault();
                calendarModal.classList.remove('hidden');
            });

            // Scroll-to-top button functionality
            const scrollToTopBtn = document.getElementById('scroll-to-top-btn');
            window.addEventListener('scroll', () => {
                if (window.scrollY > 300) {
                    scrollToTopBtn.classList.add('visible');
                } else {
                    scrollToTopBtn.classList.remove('visible');
                }
            });
            scrollToTopBtn.addEventListener('click', () => {
                window.scrollTo({
                    top: 0,
                    behavior: 'smooth'
                });
            });

            // Section fade-in animation
            const sections = document.querySelectorAll('section');
            const observer = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        entry.target.classList.remove('opacity-0', 'translate-y-10');
                        observer.unobserve(entry.target);
                    }
                });
            }, { threshold: 0.1 });

            sections.forEach(section => {
                observer.observe(section);
            });

            // New Department Modals
            const departmentCards = document.querySelectorAll('#departments .dept-card');
            const departmentModal = document.getElementById('department-modal');
            const deptModalTitle = document.getElementById('dept-modal-title');
            const deptModalDetails = document.getElementById('dept-modal-details');
            const closeDeptModalBtn = document.getElementById('close-dept-modal-btn');
            
            departmentCards.forEach(card => {
                card.addEventListener('click', () => {
                    const deptName = card.dataset.department;
                    const data = departmentDetailsData[deptName] || {
                        title: 'Department Details Not Found',
                        details: 'Information for this department is not yet available.'
                    };
                    
                    deptModalTitle.textContent = data.title;
                    deptModalDetails.textContent = data.details;
                    
                    departmentModal.classList.add('open');
                });
            });

            closeDeptModalBtn.addEventListener('click', () => {
                departmentModal.classList.remove('open');
            });

            window.addEventListener('click', (e) => {
                if (e.target === departmentModal) {
                    departmentModal.classList.remove('open');
                }
            });
            
            // Dynamic Header Shadow on Scroll
            const header = document.getElementById('header');
            window.addEventListener('scroll', () => {
                if (window.scrollY > 50) {
                    header.classList.add('header-shadow');
                } else {
                    header.classList.remove('header-shadow');
                }
            });
            
        })();
    </script>
</body>
</html>

