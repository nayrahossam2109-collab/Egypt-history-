# Egypt-history-
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Land of the Pharaohs | History of Egypt</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;600;800&family=Cormorant+Garamond:ital,wght@0,400;0,600;1,400&family=Inter:wght@300;400;600&display=swap" rel="stylesheet">
    <style>
        :root {
            --gold: #D4AF37;
            --sand: #F4E4C1;
            --nile: #1B5E5E;
            --papyrus: #F9F6F0;
            --charcoal: #1a1a1a;
        }
        
        body {
            font-family: 'Inter', sans-serif;
            background-color: var(--papyrus);
            overflow-x: hidden;
        }
        
        .font-egypt {
            font-family: 'Cinzel', serif;
        }
        
        .font-body {
            font-family: 'Cormorant Garamond', serif;
        }
        
        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 10px;
        }
        ::-webkit-scrollbar-track {
            background: var(--sand);
        }
        ::-webkit-scrollbar-thumb {
            background: var(--gold);
            border-radius: 5px;
        }
        
        /* Animations */
        @keyframes float {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-20px); }
        }
        
        @keyframes shimmer {
            0% { background-position: -1000px 0; }
            100% { background-position: 1000px 0; }
        }
        
        @keyframes fadeInUp {
            from { opacity: 0; transform: translateY(30px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        .animate-float {
            animation: float 6s ease-in-out infinite;
        }
        
        .animate-shimmer {
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.4), transparent);
            background-size: 1000px 100%;
            animation: shimmer 3s infinite linear;
        }
        
        .reveal {
            opacity: 0;
            transform: translateY(30px);
            transition: all 0.8s ease-out;
        }
        
        .reveal.active {
            opacity: 1;
            transform: translateY(0);
        }
        
        /* Gold Text Effect */
        .text-gold-gradient {
            background: linear-gradient(135deg, #D4AF37 0%, #F4E4C1 50%, #D4AF37 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }
        
        /* Hieroglyphic Pattern Background */
        .pattern-bg {
            background-image: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23D4AF37' fill-opacity='0.05'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
        }
        
        /* Timeline Line */
        .timeline-line {
            background: linear-gradient(to bottom, var(--gold), var(--nile));
        }
        
        /* Card Hover Effects */
        .era-card {
            transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
        }
        .era-card:hover {
            transform: translateY(-10px) scale(1.02);
            box-shadow: 0 20px 40px rgba(212, 175, 55, 0.3);
        }
        
        /* Pyramid Shape */
        .pyramid {
            clip-path: polygon(50% 0%, 0% 100%, 100% 100%);
        }
        
        /* Sun Animation */
        @keyframes pulse-glow {
            0%, 100% { box-shadow: 0 0 60px rgba(212, 175, 55, 0.6); }
            50% { box-shadow: 0 0 100px rgba(212, 175, 55, 0.9); }
        }
        
        .sun-glow {
            animation: pulse-glow 4s ease-in-out infinite;
        }
        
        /* Navigation Blur */
        .nav-blur {
            backdrop-filter: blur(10px);
            background: rgba(249, 246, 240, 0.85);
        }
        
        /* Interactive Map Points */
        .map-point {
            cursor: pointer;
            transition: all 0.3s;
        }
        .map-point:hover {
            r: 8;
            fill: var(--gold);
        }
        
        .map-point.active {
            fill: var(--gold);
            stroke: var(--charcoal);
            stroke-width: 2;
        }
    </style>
</head>
<body class="text-gray-900 pattern-bg">

    <!-- Navigation -->
    <nav class="fixed w-full z-50 nav-blur border-b border-yellow-600/20 transition-all duration-300" id="navbar">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-20">
                <div class="flex items-center space-x-3">
                    <div class="w-10 h-10 bg-gradient-to-br from-yellow-600 to-yellow-800 rounded-full flex items-center justify-center">
                        <span class="text-white font-egypt text-xl">☥</span>
                    </div>
                    <span class="font-egypt text-2xl font-bold text-gray-900">Kemet</span>
                </div>
                <div class="hidden md:flex space-x-8">
                    <a href="#home" class="font-egypt text-sm tracking-widest hover:text-yellow-700 transition-colors">HOME</a>
                    <a href="#timeline" class="font-egypt text-sm tracking-widest hover:text-yellow-700 transition-colors">TIMELINE</a>
                    <a href="#pharaohs" class="font-egypt text-sm tracking-widest hover:text-yellow-700 transition-colors">PHARAOHS</a>
                    <a href="#achievements" class="font-egypt text-sm tracking-widest hover:text-yellow-700 transition-colors">WONDERS</a>
                    <a href="#legacy" class="font-egypt text-sm tracking-widest hover:text-yellow-700 transition-colors">LEGACY</a>
                </div>
                <button class="md:hidden text-gray-900" onclick="toggleMenu()">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/></svg>
                </button>
            </div>
        </div>
        <!-- Mobile Menu -->
        <div id="mobileMenu" class="hidden md:hidden bg-white/95 border-t border-yellow-600/20">
            <div class="px-4 pt-2 pb-6 space-y-2">
                <a href="#home" class="block py-2 font-egypt text-sm">HOME</a>
                <a href="#timeline" class="block py-2 font-egypt text-sm">TIMELINE</a>
                <a href="#pharaohs" class="block py-2 font-egypt text-sm">PHARAOHS</a>
                <a href="#achievements" class="block py-2 font-egypt text-sm">WONDERS</a>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section id="home" class="relative min-h-screen flex items-center justify-center overflow-hidden">
        <!-- Background Layers -->
        <div class="absolute inset-0 bg-gradient-to-b from-amber-50 via-orange-50 to-stone-100"></div>
        
        <!-- Animated Sun -->
        <div class="absolute top-20 right-20 w-32 h-32 bg-gradient-to-br from-yellow-400 to-orange-500 rounded-full sun-glow opacity-80"></div>
        
        <!-- Pyramids Background -->
        <div class="absolute bottom-0 left-0 right-0 h-96 flex items-end justify-center opacity-20">
            <div class="w-0 h-0 border-l-[150px] border-l-transparent border-r-[150px] border-r-transparent border-b-[300px] border-b-stone-600 mx-2"></div>
            <div class="w-0 h-0 border-l-[200px] border-l-transparent border-r-[200px] border-r-transparent border-b-[400px] border-b-stone-700 -ml-20 mb-0"></div>
            <div class="w-0 h-0 border-l-[120px] border-l-transparent border-r-[120px] border-r-transparent border-b-[250px] border-b-stone-600 mx-2 -ml-16"></div>
        </div>

        <div class="relative z-10 max-w-6xl mx-auto px-4 text-center">
            <div class="animate-float">
                <p class="font-egypt text-yellow-700 text-lg tracking-[0.3em] mb-4 reveal">THE CRADLE OF CIVILIZATION</p>
                <h1 class="font-egypt text-6xl md:text-8xl font-bold mb-6 text-gold-gradient reveal" style="transition-delay: 0.2s">
                    ANCIENT EGYPT
                </h1>
                <p class="font-body text-xl md:text-2xl text-gray-700 max-w-3xl mx-auto leading-relaxed reveal" style="transition-delay: 0.4s">
                    Journey through 3,000 years of civilization along the Nile. From the dawn of the Pharaohs to the fall of Cleopatra, discover the mysteries of the Land of the Gods.
                </p>
            </div>
            
            <div class="mt-12 flex flex-col sm:flex-row gap-4 justify-center reveal" style="transition-delay: 0.6s">
                <button onclick="scrollToSection('timeline')" class="px-8 py-4 bg-gradient-to-r from-yellow-600 to-yellow-700 text-white font-egypt tracking-wider rounded-sm hover:from-yellow-700 hover:to-yellow-800 transition-all transform hover:scale-105 shadow-lg">
                    EXPLORE TIMELINE
                </button>
                <button onclick="scrollToSection('pharaohs')" class="px-8 py-4 border-2 border-yellow-700 text-yellow-800 font-egypt tracking-wider rounded-sm hover:bg-yellow-700 hover:text-white transition-all">
                    MEET THE PHARAOHS
                </button>
            </div>

            <!-- Stats -->
            <div class="mt-20 grid grid-cols-2 md:grid-cols-4 gap-8 max-w-4xl mx-auto reveal" style="transition-delay: 0.8s">
                <div class="text-center">
                    <div class="font-egypt text-4xl font-bold text-yellow-700">3100 BCE</div>
                    <div class="text-sm text-gray-600 mt-1">Unification</div>
                </div>
                <div class="text-center">
                    <div class="font-egypt text-4xl font-bold text-yellow-700">30 BCE</div>
                    <div class="text-sm text-gray-600 mt-1">Fall of Ptolemaic</div>
                </div>
                <div class="text-center">
                    <div class="font-egypt text-4xl font-bold text-yellow-700">170</div>
                    <div class="text-sm text-gray-600 mt-1">Pharaohs</div>
                </div>
                <div class="text-center">
                    <div class="font-egypt text-4xl font-bold text-yellow-700">3,000</div>
                    <div class="text-sm text-gray-600 mt-1">Years of Glory</div>
                </div>
            </div>
        </div>

        <!-- Scroll Indicator -->
        <div class="absolute bottom-8 left-1/2 transform -translate-x-1/2 animate-bounce">
            <svg class="w-6 h-6 text-yellow-700" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 14l-7 7m0 0l-7-7m7 7V3"/></svg>
        </div>
    </section>

    <!-- Interactive Timeline Section -->
    <section id="timeline" class="py-24 relative">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16 reveal">
                <h2 class="font-egypt text-5xl font-bold text-gray-900 mb-4">Dynastic Timeline</h2>
                <p class="font-body text-xl text-gray-600 max-w-2xl mx-auto">Explore the great epochs of Egyptian civilization through 31 dynasties</p>
            </div>

            <!-- Era Selector -->
            <div class="flex flex-wrap justify-center gap-4 mb-12 reveal">
                <button onclick="filterEra('all')" class="era-btn px-6 py-2 rounded-full bg-yellow-600 text-white font-egypt text-sm tracking-wider transition-all hover:shadow-lg active" data-era="all">ALL ERAS</button>
                <button onclick="filterEra('early')" class="era-btn px-6 py-2 rounded-full bg-white text-gray-700 border border-yellow-600/30 font-egypt text-sm tracking-wider transition-all hover:bg-yellow-50" data-era="early">EARLY DYNASTIC</button>
                <button onclick="filterEra('old')" class="era-btn px-6 py-2 rounded-full bg-white text-gray-700 border border-yellow-600/30 font-egypt text-sm tracking-wider transition-all hover:bg-yellow-50" data-era="old">OLD KINGDOM</button>
                <button onclick="filterEra('middle')" class="era-btn px-6 py-2 rounded-full bg-white text-gray-700 border border-yellow-600/30 font-egypt text-sm tracking-wider transition-all hover:bg-yellow-50" data-era="middle">MIDDLE KINGDOM</button>
                <button onclick="filterEra('new')" class="era-btn px-6 py-2 rounded-full bg-white text-gray-700 border border-yellow-600/30 font-egypt text-sm tracking-wider transition-all hover:bg-yellow-50" data-era="new">NEW KINGDOM</button>
                <button onclick="filterEra('late')" class="era-btn px-6 py-2 rounded-full bg-white text-gray-700 border border-yellow-600/30 font-egypt text-sm tracking-wider transition-all hover:bg-yellow-50" data-era="late">LATE PERIOD</button>
            </div>

            <!-- Timeline Content -->
            <div class="relative">
                <!-- Central Line -->
                <div class="hidden md:block absolute left-1/2 transform -translate-x-1/2 h-full w-1 timeline-line rounded-full"></div>

                <div class="space-y-12" id="timelineContainer">
                    <!-- Early Dynastic -->
                    <div class="timeline-item relative flex flex-col md:flex-row items-center reveal" data-era="early">
                        <div class="md:w-1/2 md:pr-12 md:text-right mb-4 md:mb-0">
                            <div class="era-card bg-white p-8 rounded-lg shadow-xl border-t-4 border-yellow-600">
                                <span class="text-yellow-600 font-bold tracking-widest text-sm">c. 3100 - 2686 BCE</span>
                                <h3 class="font-egypt text-2xl font-bold mt-2 mb-3">Early Dynastic Period</h3>
                                <p class="font-body text-gray-600 leading-relaxed">The unification of Upper and Lower Egypt under Pharaoh Narmer (Menes). Establishment of Memphis as capital. Development of hieroglyphic writing and the foundation of Egyptian state religion.</p>
                                <div class="mt-4 flex justify-end gap-2">
                                    <span class="px-3 py-1 bg-yellow-100 text-yellow-800 text-xs rounded-full">Dynasties 1-2</span>
                                    <span class="px-3 py-1 bg-stone-100 text-stone-800 text-xs rounded-full">Narmer</span>
                                </div>
                            </div>
                        </div>
                        <div class="hidden md:flex absolute left-1/2 transform -translate-x-1/2 w-4 h-4 bg-yellow-600 rounded-full border-4 border-white shadow-lg z-10"></div>
                        <div class="md:w-1/2 md:pl-12">
                            <div class="h-48 bg-gradient-to-br from-stone-200 to-stone-300 rounded-lg flex items-center justify-center overflow-hidden">
                                <div class="text-6xl opacity-30">𓃻</div>
                            </div>
                        </div>
                    </div>

                    <!-- Old Kingdom -->
                    <div class="timeline-item relative flex flex-col md:flex-row-reverse items-center reveal" data-era="old">
                        <div class="md:w-1/2 md:pl-12 md:text-left mb-4 md:mb-0">
                            <div class="era-card bg-white p-8 rounded-lg shadow-xl border-t-4 border-yellow-600">
                                <span class="text-yellow-600 font-bold tracking-widest text-sm">2686 - 2181 BCE</span>
                                <h3 class="font-egypt text-2xl font-bold mt-2 mb-3">Old Kingdom</h3>
                                <p class="font-body text-gray-600 leading-relaxed">The "Age of the Pyramids." Construction of the Great Pyramid of Giza under Khufu. Development of mummification. The Sphinx. Centralized bureaucracy and the sun god Ra's prominence.</p>
                                <div class="mt-4 flex gap-2">
                                    <span class="px-3 py-1 bg-yellow-100 text-yellow-800 text-xs rounded-full">Dynasties 3-6</span>
                                    <span class="px-3 py-1 bg-stone-100 text-stone-800 text-xs rounded-full">Pyramids</span>
                                </div>
                            </div>
                        </div>
                        <div class="hidden md:flex absolute left-1/2 transform -translate-x-1/2 w-4 h-4 bg-yellow-600 rounded-full border-4 border-white shadow-lg z-10"></div>
                        <div class="md:w-1/2 md:pr-12">
                            <div class="h-48 bg-gradient-to-br from-amber-200 to-yellow-300 rounded-lg flex items-center justify-center overflow-hidden relative">
                                <div class="absolute inset-0 opacity-20 bg-[url('data:image/svg+xml,%3Csvg width=\'20\' height=\'20\' viewBox=\'0 0 20 20\' xmlns=\'http://www.w3.org/2000/svg\'%3E%3Cg fill=\'%239C92AC\' fill-opacity=\'0.4\' fill-rule=\'evenodd\'%3E%3Ccircle cx=\'3\' cy=\'3\' r=\'3\'/%3E%3Ccircle cx=\'13\' cy=\'13\' r=\'3\'/%3E%3C/g%3E%3C/svg%3E')]"></div>
                                <div class="text-6xl">△</div>
                            </div>
                        </div>
                    </div>

                    <!-- Middle Kingdom -->
                    <div class="timeline-item relative flex flex-col md:flex-row items-center reveal" data-era="middle">
                        <div class="md:w-1/2 md:pr-12 md:text-right mb-4 md:mb-0">
                            <div class="era-card bg-white p-8 rounded-lg shadow-xl border-t-4 border-teal-600">
                                <span class="text-teal-600 font-bold tracking-widest text-sm">2055 - 1650 BCE</span>
                                <h3 class="font-egypt text-2xl font-bold mt-2 mb-3">Middle Kingdom</h3>
                                <p class="font-body text-gray-600 leading-relaxed">Classical Age of Egyptian literature and art. Reunification by Mentuhotep II. Expansion into Nubia. Construction of the Karnak Temple begins. The "Tale of Sinuhe" composed.</p>
                                <div class="mt-4 flex justify-end gap-2">
                                    <span class="px-3 py-1 bg-teal-100 text-teal-800 text-xs rounded-full">Dynasties 11-12</span>
                                    <span class="px-3 py-1 bg-stone-100 text-stone-800 text-xs rounded-full">Literature</span>
                                </div>
                            </div>
                        </div>
                        <div class="hidden md:flex absolute left-1/2 transform -translate-x-1/2 w-4 h-4 bg-teal-600 rounded-full border-4 border-white shadow-lg z-10"></div>
                        <div class="md:w-1/2 md:pl-12">
                            <div class="h-48 bg-gradient-to-br from-teal-100 to-cyan-200 rounded-lg flex items-center justify-center">
                                <div class="text-6xl opacity-50">𓏏</div>
                            </div>
                        </div>
                    </div>

                    <!-- New Kingdom -->
                    <div class="timeline-item relative flex flex-col md:flex-row-reverse items-center reveal" data-era="new">
                        <div class="md:w-1/2 md:pl-12 md:text-left mb-4 md:mb-0">
                            <div class="era-card bg-white p-8 rounded-lg shadow-xl border-t-4 border-red-700">
                                <span class="text-red-700 font-bold tracking-widest text-sm">1550 - 1077 BCE</span>
                                <h3 class="font-egypt text-2xl font-bold mt-2 mb-3">New Kingdom</h3>
                                <p class="font-body text-gray-600 leading-relaxed">Egyptian Empire at its zenith. Valley of the Kings. Hatshepsut, Akhenaten's religious revolution, Tutankhamun's treasure, and Ramesses II's monumental building projects.</p>
                                <div class="mt-4 flex gap-2">
                                    <span class="px-3 py-1 bg-red-100 text-red-800 text-xs rounded-full">Dynasties 18-20</span>
                                    <span class="px-3 py-1 bg-stone-100 text-stone-800 text-xs rounded-full">Empire</span>
                                </div>
                            </div>
                        </div>
                        <div class="hidden md:flex absolute left-1/2 transform -translate-x-1/2 w-4 h-4 bg-red-700 rounded-full border-4 border-white shadow-lg z-10"></div>
                        <div class="md:w-1/2 md:pr-12">
                            <div class="h-48 bg-gradient-to-br from-red-100 to-orange-200 rounded-lg flex items-center justify-center">
                                <div class="text-6xl opacity-50">𓁹</div>
                            </div>
                        </div>
                    </div>

                    <!-- Late Period -->
                    <div class="timeline-item relative flex flex-col md:flex-row items-center reveal" data-era="late">
                        <div class="md:w-1/2 md:pr-12 md:text-right mb-4 md:mb-0">
                            <div class="era-card bg-white p-8 rounded-lg shadow-xl border-t-4 border-purple-700">
                                <span class="text-purple-700 font-bold tracking-widest text-sm">664 - 30 BCE</span>
                                <h3 class="font-egypt text-2xl font-bold mt-2 mb-3">Late Period & Ptolemaic</h3>
                                <p class="font-body text-gray-600 leading-relaxed">Assyrian and Persian conquests. Alexander the Great's liberation. The Ptolemaic Dynasty under Greek rule. Cleopatra VII and the fall to Rome in 30 BCE.</p>
                                <div class="mt-4 flex justify-end gap-2">
                                    <span class="px-3 py-1 bg-purple-100 text-purple-800 text-xs rounded-full">Dynasties 26-31</span>
                                    <span class="px-3 py-1 bg-stone-100 text-stone-800 text-xs rounded-full">Cleopatra</span>
                                </div>
                            </div>
                        </div>
                        <div class="hidden md:flex absolute left-1/2 transform -translate-x-1/2 w-4 h-4 bg-purple-700 rounded-full border-4 border-white shadow-lg z-10"></div>
                        <div class="md:w-1/2 md:pl-12">
                            <div class="h-48 bg-gradient-to-br from-purple-100 to-indigo-200 rounded-lg flex items-center justify-center">
                                <div class="text-6xl opacity-50">𓃭</div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Great Pharaohs Section -->
    <section id="pharaohs" class="py-24 bg-stone-900 text-white relative overflow-hidden">
        <div class="absolute inset-0 opacity-10 bg-[url('data:image/svg+xml,%3Csvg width=\'60\' height=\'60\' viewBox=\'0 0 60 60\' xmlns=\'http://www.w3.org/2000/svg\'%3E%3Cg fill=\'none\' fill-rule=\'evenodd\'%3E%3Cg fill=\'%23ffffff\' fill-opacity=\'0.4\'%3E%3Cpath d=\'M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z\'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E')]"></div>
        
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
            <div class="text-center mb-16 reveal">
                <h2 class="font-egypt text-5xl font-bold text-gold-gradient mb-4">Great Pharaohs</h2>
                <p class="font-body text-xl text-gray-300 max-w-2xl mx-auto">The god-kings who shaped civilization</p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <!-- Pharaoh Card 1 -->
                <div class="group relative bg-stone-800 rounded-lg overflow-hidden cursor-pointer transform transition-all duration-500 hover:scale-105 reveal" onclick="togglePharaoh(this)">
                    <div class="h-64 bg-gradient-to-b from-yellow-600/20 to-stone-800 flex items-center justify-center relative overflow-hidden">
                        <div class="absolute inset-0 bg-[url('data:image/svg+xml,%3Csvg width=\'20\' height=\'20\' viewBox=\'0 0 20 20\' xmlns=\'http://www.w3.org/2000/svg\'%3E%3Cpath d=\'M1 1h2v2H1V1zm4 4h2v2H5V5zm-4 4h2v2H1V9zm4 4h2v2H5v-2z\' fill=\'%23D4AF37\' fill-opacity=\'0.1\' fill-rule=\'evenodd\'/%3E%3C/svg%3E')] opacity-30"></div>
                        <div class="text-8xl transform group-hover:scale-110 transition-transform duration-500">𓂀</div>
                        <div class="absolute top-4 right-4 w-12 h-12 rounded-full bg-yellow-600/20 flex items-center justify-center">
                            <span class="text-yellow-500 text-xs">2589</span>
                        </div>
                    </div>
                    <div class="p-6">
                        <h3 class="font-egypt text-2xl font-bold text-yellow-500 mb-1">Khufu</h3>
                        <p class="text-sm text-gray-400 mb-3">Old Kingdom • Dynasty IV</p>
                        <p class="font-body text-gray-300 text-sm leading-relaxed mb-4">Builder of the Great Pyramid of Giza, the last remaining wonder of the ancient world. His pyramid remained the tallest man-made structure for over 3,800 years.</p>
                        <div class="pharaoh-details hidden mt-4 pt-4 border-t border-stone-700">
                            <ul class="text-sm text-gray-400 space-y-2">
                                <li>• Reigned: 2589–2566 BCE</li>
                                <li>• Pyramid: 146.6 meters original height</li>
                                <li>• Greek name: Cheops</li>
                            </ul>
                        </div>
                        <button class="text-yellow-500 text-sm font-egypt tracking-wider mt-2 flex items-center gap-2 group-hover:gap-3 transition-all">
                            LEARN MORE <span class="transform group-hover:translate-x-1 transition-transform">→</span>
                        </button>
                    </div>
                </div>

                <!-- Pharaoh Card 2 -->
                <div class="group relative bg-stone-800 rounded-lg overflow-hidden cursor-pointer transform transition-all duration-500 hover:scale-105 reveal" style="transition-delay: 0.1s" onclick="togglePharaoh(this)">
                    <div class="h-64 bg-gradient-to-b from-teal-600/20 to-stone-800 flex items-center justify-center relative overflow-hidden">
                        <div class="absolute inset-0 bg-[url('data:image/svg+xml,%3Csvg width=\'20\' height=\'20\' viewBox=\'0 0 20 20\' xmlns=\'http://www.w3.org/2000/svg\'%3E%3Cpath d=\'M1 1h2v2H1V1zm4 4h2v2H5V5zm-4 4h2v2H1V9zm4 4h2v2H5v-2z\' fill=\'%231B5E5E\' fill-opacity=\'0.1\' fill-rule=\'evenodd\'/%3E%3C/svg%3E')] opacity-30"></div>
                        <div class="text-8xl transform group-hover:scale-110 transition-transform duration-500">𓁹</div>
                        <div class="absolute top-4 right-4 w-12 h-12 rounded-full bg-teal-600/20 flex items-center justify-center">
                            <span class="text-teal-500 text-xs">1479</span>
                        </div>
                    </div>
                    <div class="p-6">
                        <h3 class="font-egypt text-2xl font-bold text-teal-400 mb-1">Hatshepsut</h3>
                        <p class="text-sm text-gray-400 mb-3">New Kingdom • Dynasty XVIII</p>
                        <p class="font-body text-gray-300 text-sm leading-relaxed mb-4">One of history's first great female rulers. She dressed as a male pharaoh with a false beard and built the magnificent mortuary temple at Deir el-Bahari.</p>
                        <div class="pharaoh-details hidden mt-4 pt-4 border-t border-stone-700">
                            <ul class="text-sm text-gray-400 space-y-2">
                                <li>• Reigned: 1479–1458 BCE</li>
                                <li>• Longest reign of any female pharaoh</li>
                                <li>• Expedition to Punt (Somalia)</li>
                            </ul>
                        </div>
                        <button class="text-teal-400 text-sm font-egypt tracking-wider mt-2 flex items-center gap-2 group-hover:gap-3 transition-all">
                            LEARN MORE <span class="transform group-hover:translate-x-1 transition-transform">→</span>
                        </button>
                    </div>
                </div>

                <!-- Pharaoh Card 3 -->
                <div class="group relative bg-stone-800 rounded-lg overflow-hidden cursor-pointer transform transition-all duration-500 hover:scale-105 reveal" style="transition-delay: 0.2s" onclick="togglePharaoh(this)">
                    <div class="h-64 bg-gradient-to-b from-red-600/20 to-stone-800 flex items-center justify-center relative overflow-hidden">
                        <div class="absolute inset-0 bg-[url('data:image/svg+xml,%3Csvg width=\'20\' height=\'20\' viewBox=\'0 0 20 20\' xmlns=\'http://www.w3.org/2000/svg\'%3E%3Cpath d=\'M1 1h2v2H1V1zm4 4h2v2H5V5zm-4 4h2v2H1V9zm4 4h2v2H5v-2z\' fill=\'%23DC2626\' fill-opacity=\'0.1\' fill-rule=\'evenodd\'/%3E%3C/svg%3E')] opacity-30"></div>
                        <div class="text-8xl transform group-hover:scale-110 transition-transform duration-500">𓀭</div>
                        <div class="absolute top-4 right-4 w-12 h-12 rounded-full bg-red-600/20 flex items-center justify-center">
                            <span class="text-red-400 text-xs">1279</span>
                        </div>
                    </div>
                    <div class="p-6">
                        <h3 class="font-egypt text-2xl font-bold text-red-400 mb-1">Ramesses II</h3>
                        <p class="text-sm text-gray-400 mb-3">New Kingdom • Dynasty XIX</p>
                        <p class="font-body text-gray-300 text-sm leading-relaxed mb-4">The Great Ancestor. Ruled for 66 years, built more monuments than any other pharaoh. His mummy survives, and he signed the world's first peace treaty with the Hittites.</p>
                        <div class="pharaoh-details hidden mt-4 pt-4 border-t border-stone-700">
                            <ul class="text-sm text-gray-400 space-y-2">
                                <li>• Reigned: 1279–1213 BCE</li>
                                <li>• Battle of Kadesh (1274 BCE)</li>
                                <li>• Over 100 children</li>
                            </ul>
                        </div>
                        <button class="text-red-400 text-sm font-egypt tracking-wider mt-2 flex items-center gap-2 group-hover:gap-3 transition-all">
                            LEARN MORE <span class="transform group-hover:translate-x-1 transition-transform">→</span>
                        </button>
                    </div>
                </div>

                <!-- Pharaoh Card 4 -->
                <div class="group relative bg-stone-800 rounded-lg overflow-hidden cursor-pointer transform transition-all duration-500 hover:scale-105 reveal" onclick="togglePharaoh(this)">
                    <div class="h-64 bg-gradient-to-b from-purple-600/20 to-stone-800 flex items-center justify-center relative overflow-hidden">
                        <div class="absolute inset-0 bg-[url('data:image/svg+xml,%3Csvg width=\'20\' height=\'20\' viewBox=\'0 0 20 20\' xmlns=\'http://www.w3.org/2000/svg\'%3E%3Cpath d=\'M1 1h2v2H1V1zm4 4h2v2H5V5zm-4 4h2v2H1V9zm4 4h2v2H5v-2z\' fill=\'%239333EA\' fill-opacity=\'0.1\' fill-rule=\'evenodd\'/%3E%3C/svg%3E')] opacity-30"></div>
                        <div class="text-8xl transform group-hover:scale-110 transition-transform duration-500">𓃭</div>
                        <div class="absolute top-4 right-4 w-12 h-12 rounded-full bg-purple-600/20 flex items-center justify-center">
                            <span class="text-purple-400 text-xs">51</span>
                        </div>
                    </div>
                    <div class="p-6">
                        <h3 class="font-egypt text-2xl font-bold text-purple-400 mb-1">Cleopatra VII</h3>
                        <p class="text-sm text-gray-400 mb-3">Ptolemaic Period • Dynasty XXXI</p>
                        <p class="font-body text-gray-300 text-sm leading-relaxed mb-4">The last active ruler of Egypt. A polymath who spoke nine languages. Allied with Caesar and Antony. Her death marked the end of Egyptian pharaonic rule.</p>
                        <div class="pharaoh-details hidden mt-4 pt-4 border-t border-stone-700">
                            <ul class="text-sm text-gray-400 space-y-2">
                                <li>• Reigned: 51–30 BCE</li>
                                <li>• First Ptolemaic ruler to learn Egyptian</li>
                                <li>• Naval defeat at Actium (31 BCE)</li>
                            </ul>
                        </div>
                        <button class="text-purple-400 text-sm font-egypt tracking-wider mt-2 flex items-center gap-2 group-hover:gap-3 transition-all">
                            LEARN MORE <span class="transform group-hover:translate-x-1 transition-transform">→</span>
                        </button>
                    </div>
                </div>

                <!-- Pharaoh Card 5 -->
                <div class="group relative bg-stone-800 rounded-lg overflow-hidden cursor-pointer transform transition-all duration-500 hover:scale-105 reveal" style="transition-delay: 0.1s" onclick="togglePharaoh(this)">
                    <div class="h-64 bg-gradient-to-b from-orange-600/20 to-stone-800 flex items-center justify-center relative overflow-hidden">
                        <div class="absolute inset-0 bg-[url('data:image/svg+xml,%3Csvg width=\'20\' height=\'20\' viewBox=\'0 0 20 20\' xmlns=\'http://www.w3.org/2000/svg\'%3E%3Cpath d=\'M1 1h2v2H1V1zm4 4h2v2H5V5zm-4 4h2v2H1V9zm4 4h2v2H5v-2z\' fill=\'%23EA580C\' fill-opacity=\'0.1\' fill-rule=\'evenodd\'/%3E%3C/svg%3E')] opacity-30"></div>
                        <div class="text-8xl transform group-hover:scale-110 transition-transform duration-500">☀</div>
                        <div class="absolute top-4 right-4 w-12 h-12 rounded-full bg-orange-600/20 flex items-center justify-center">
                            <span class="text-orange-400 text-xs">1353</span>
                        </div>
                    </div>
                    <div class="p-6">
                        <h3 class="font-egypt text-2xl font-bold text-orange-400 mb-1">Akhenaten</h3>
                        <p class="text-sm text-gray-400 mb-3">New Kingdom • Dynasty XVIII</p>
                        <p class="font-body text-gray-300 text-sm leading-relaxed mb-4">The heretic pharaoh who abandoned traditional polytheism for monotheistic worship of Aten, the sun disk. Father of Tutankhamun. Built a new capital at Amarna.</p>
                        <div class="pharaoh-details hidden mt-4 pt-4 border-t border-stone-700">
                            <ul class="text-sm text-gray-400 space-y-2">
                                <li>• Reigned: 1353–1336 BCE</li>
                                <li>• Amarna Revolution</li>
                                <li>• Nefertiti was his queen</li>
                            </ul>
                        </div>
                        <button class="text-orange-400 text-sm font-egypt tracking-wider mt-2 flex items-center gap-2 group-hover:gap-3 transition-all">
                            LEARN MORE <span class="transform group-hover:translate-x-1 transition-transform">→</span>
                        </button>
                    </div>
                </div>

                <!-- Pharaoh Card 6 -->
                <div class="group relative bg-stone-800 rounded-lg overflow-hidden cursor-pointer transform transition-all duration-500 hover:scale-105 reveal" style="transition-delay: 0.2s" onclick="togglePharaoh(this)">
                    <div class="h-64 bg-gradient-to-b from-blue-600/20 to-stone-800 flex items-center justify-center relative overflow-hidden">
                        <div class="absolute inset-0 bg-[url('data:image/svg+xml,%3Csvg width=\'20\' height=\'20\' viewBox=\'0 0 20 20\' xmlns=\'http://www.w3.org/2000/svg\'%3E%3Cpath d=\'M1 1h2v2H1V1zm4 4h2v2H5V5zm-4 4h2v2H1V9zm4 4h2v2H5v-2z\' fill=\'%232563EB\' fill-opacity=\'0.1\' fill-rule=\'evenodd\'/%3E%3C/svg%3E')] opacity-30"></div>
                        <div class="text-8xl transform group-hover:scale-110 transition-transform duration-500">𓀿</div>
                        <div class="absolute top-4 right-4 w-12 h-12 rounded-full bg-blue-600/20 flex items-center justify-center">
                            <span class="text-blue-400 text-xs">1332</span>
                        </div>
                    </div>
                    <div class="p-6">
                        <h3 class="font-egypt text-2xl font-bold text-blue-400 mb-1">Tutankhamun</h3>
                        <p class="text-sm text-gray-400 mb-3">New Kingdom • Dynasty XVIII</p>
                        <p class="font-body text-gray-300 text-sm leading-relaxed mb-4">The boy king who restored the old gods. His intact tomb discovered by Howard Carter in 1922 sparked worldwide Egyptomania. Died at age 18 or 19.</p>
                        <div class="pharaoh-details hidden mt-4 pt-4 border-t border-stone-700">
                            <ul class="text-sm text-gray-400 space-y-2">
                                <li>• Reigned: 1332–1323 BCE</li>
                                <li>• Tomb: KV62, Valley of the Kings</li>
                                <li>• 5,398 artifacts found</li>
                            </ul>
                        </div>
                        <button class="text-blue-400 text-sm font-egypt tracking-wider mt-2 flex items-center gap-2 group-hover:gap-3 transition-all">
                            LEARN MORE <span class="transform group-hover:translate-x-1 transition-transform">→</span>
                        </button>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Achievements & Wonders -->
    <section id="achievements" class="py-24 bg-gradient-to-b from-stone-100 to-amber-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16 reveal">
                <h2 class="font-egypt text-5xl font-bold text-gray-900 mb-4">Wonders & Achievements</h2>
                <p class="font-body text-xl text-gray-600">Innovations that changed the world</p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                <!-- Achievement 1 -->
                <div class="bg-white rounded-xl p-8 shadow-lg hover:shadow-2xl transition-all duration-300 transform hover:-translate-y-2 reveal">
                    <div class="w-16 h-16 bg-yellow-100 rounded-full flex items-center justify-center mb-6 text-3xl">△</div>
                    <h3 class="font-egypt text-xl font-bold mb-3">Pyramid Construction</h3>
                    <p class="font-body text-gray-600 leading-relaxed">The Great Pyramid remained the world's tallest building for 3,800 years. Built with 2.3 million limestone blocks, each weighing 2.5 tons.</p>
                    <div class="mt-4 pt-4 border-t border-gray-100">
                        <span class="text-xs font-bold text-yellow-600 tracking-wider">ARCHITECTURE</span>
                    </div>
                </div>

                <!-- Achievement 2 -->
                <div class="bg-white rounded-xl p-8 shadow-lg hover:shadow-2xl transition-all duration-300 transform hover:-translate-y-2 reveal" style="transition-delay: 0.1s">
                    <div class="w-16 h-16 bg-teal-100 rounded-full flex items-center justify-center mb-6 text-3xl">𓏏</div>
                    <h3 class="font-egypt text-xl font-bold mb-3">Hieroglyphics</h3>
                    <p class="font-body text-gray-600 leading-relaxed">One of the world's first writing systems with over 700 symbols. Used for religious texts, monumental inscriptions, and administrative records.</p>
                    <div class="mt-4 pt-4 border-t border-gray-100">
                        <span class="text-xs font-bold text-teal-600 tracking-wider">WRITING</span>
                    </div>
                </div>

                <!-- Achievement 3 -->
                <div class="bg-white rounded-xl p-8 shadow-lg hover:shadow-2xl transition-all duration-300 transform hover:-translate-y-2 reveal" style="transition-delay: 0.2s">
                    <div class="w-16 h-16 bg-blue-100 rounded-full flex items-center justify-center mb-6 text-3xl">⚕</div>
                    <h3 class="font-egypt text-xl font-bold mb-3">Medicine</h3>
                    <p class="font-body text-gray-600 leading-relaxed">Advanced medical knowledge including surgery, dentistry, and the first prosthetic toe. The Edwin Smith Papyrus describes 48 surgical cases.</p>
                    <div class="mt-4 pt-4 border-t border-gray-100">
                        <span class="text-xs font-bold text-blue-600 tracking-wider">SCIENCE</span>
                    </div>
                </div>

                <!-- Achievement 4 -->
                <div class="bg-white rounded-xl p-8 shadow-lg hover:shadow-2xl transition-all duration-300 transform hover:-translate-y-2 reveal">
                    <div class="w-16 h-16 bg-purple-100 rounded-full flex items-center justify-center mb-6 text-3xl">𓁹</div>
                    <h3 class="font-egypt text-xl font-bold mb-3">Mummification</h3>
                    <p class="font-body text-gray-600 leading-relaxed">Sophisticated embalming techniques preserving bodies for 3,000+ years. Removed organs, dried bodies with natron, and wrapped in linen.</p>
                    <div class="mt-4 pt-4 border-t border-gray-100">
                        <span class="text-xs font-bold text-purple-600 tracking-wider">FUNERARY</span>
                    </div>
                </div>

                <!-- Achievement 5 -->
                <div class="bg-white rounded-xl p-8 shadow-lg hover:shadow-2xl transition-all duration-300 transform hover:-translate-y-2 reveal" style="transition-delay: 0.1s">
                    <div class="w-16 h-16 bg-orange-100 rounded-full flex items-center justify-center mb-6 text-3xl">☀</div>
                    <h3 class="font-egypt text-xl font-bold mb-3">Solar Calendar</h3>
                    <p class="font-body text-gray-600 leading-relaxed">Developed a 365-day calendar based on the heliacal rising of Sirius. Divided into 12 months of 30 days, plus 5 epagomenal days.</p>
                    <div class="mt-4 pt-4 border-t border-gray-100">
                        <span class="text-xs font-bold text-orange-600 tracking-wider">ASTRONOMY</span>
                    </div>
                </div>

                <!-- Achievement 6 -->
                <div class="bg-white rounded-xl p-8 shadow-lg hover:shadow-2xl transition-all duration-300 transform hover:-translate-y-2 reveal" style="transition-delay: 0.2s">
                    <div class="w-16 h-16 bg-red-100 rounded-full flex items-center justify-center mb-6 text-3xl">⚖</div>
                    <h3 class="font-egypt text-xl font-bold mb-3">Bureaucracy</h3>
                    <p class="font-body text-gray-600 leading-relaxed">The world's first professional civil service. Viziers, scribes, and tax collectors managed a complex economy based on grain redistribution.</p>
                    <div class="mt-4 pt-4 border-t border-gray-100">
                        <span class="text-xs font-bold text-red-600 tracking-wider">GOVERNANCE</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Interactive Map Section -->
    <section class="py-24 bg-stone-900 text-white relative overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
            <div class="text-center mb-12 reveal">
                <h2 class="font-egypt text-4xl font-bold text-gold-gradient mb-4">The Nile Valley</h2>
                <p class="font-body text-lg text-gray-300">Civilization flourished along the world's longest river</p>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
                <!-- Map Visualization -->
                <div class="relative bg-stone-800 rounded-2xl p-8 shadow-2xl reveal">
                    <svg viewBox="0 0 400 600" class="w-full h-auto">
                        <!-- Nile River -->
                        <path d="M 200 50 Q 180 150 200 250 T 200 450 T 200 550" stroke="#4A90E2" stroke-width="8" fill="none" stroke-linecap="round"/>
                        
                        <!-- Delta -->
                        <path d="M 200 50 Q 150 30 120 50 M 200 50 Q 250 30 280 50" stroke="#4A90E2" stroke-width="4" fill="none" opacity="0.6"/>
                        
                        <!-- Sites -->
                        <g class="map-site" data-site="alexandria" onclick="showSiteInfo('alexandria')">
                            <circle cx="150" cy="40" r="6" fill="#D4AF37" class="map-point"/>
                            <text x="150" y="25" text-anchor="middle" fill="#fff" font-size="10" font-family="Cinzel">Alexandria</text>
                        </g>
                        
                        <g class="map-site" data-site="giza" onclick="showSiteInfo('giza')">
                            <circle cx="200" cy="120" r="8" fill="#D4AF37" class="map-point"/>
                            <text x="200" y="105" text-anchor="middle" fill="#fff" font-size="12" font-family="Cinzel" font-weight="bold">Giza</text>
                        </g>
                        
                        <g class="map-site" data-site="memphis" onclick="showSiteInfo('memphis')">
                            <circle cx="200" cy="180" r="6" fill="#D4AF37" class="map-point"/>
                            <text x="200" y="165" text-anchor="middle" fill="#fff" font-size="10" font-family="Cinzel">Memphis</text>
                        </g>
                        
                        <g class="map-site" data-site="luxor" onclick="showSiteInfo('luxor')">
                            <circle cx="200" cy="350" r="8" fill="#D4AF37" class="map-point"/>
                            <text x="200" y="335" text-anchor="middle" fill="#fff" font-size="12" font-family="Cinzel" font-weight="bold">Thebes (Luxor)</text>
                        </g>
                        
                        <g class="map-site" data-site="abu" onclick="showSiteInfo('abu')">
                            <circle cx="200" cy="520" r="6" fill="#D4AF37" class="map-point"/>
                            <text x="200" y="505" text-anchor="middle" fill="#fff" font-size="10" font-family="Cinzel">Abu Simbel</text>
                        </g>
                        
                        <!-- Labels -->
                        <text x="320" y="300" fill="#666" font-size="14" font-family="Inter" transform="rotate(90 320 300)">EASTERN DESERT</text>
                        <text x="80" y="300" fill="#666" font-size="14" font-family="Inter" transform="rotate(-90 80 300)">WESTERN DESERT</text>
                    </svg>
                </div>

                <!-- Info Panel -->
                <div class="space-y-6 reveal">
                    <div id="siteInfo" class="bg-stone-800 rounded-xl p-8 border-l-4 border-yellow-600">
                        <h3 class="font-egypt text-3xl font-bold text-yellow-500 mb-4" id="siteTitle">Select a Site</h3>
                        <p class="font-body text-gray-300 text-lg leading-relaxed mb-6" id="siteDesc">Click on any location on the map to explore the ancient sites of Egypt.</p>
                        
                        <div id="siteDetails" class="hidden">
                            <div class="grid grid-cols-2 gap-4 mb-6">
                                <div class="bg-stone-700/50 p-4 rounded-lg">
                                    <span class="text-xs text-gray-400 uppercase tracking-wider">Period</span>
                                    <p class="text-white font-egypt mt-1" id="sitePeriod">-</p>
                                </div>
                                <div class="bg-stone-700/50 p-4 rounded-lg">
                                    <span class="text-xs text-gray-400 uppercase tracking-wider">Significance</span>
                                    <p class="text-white font-egypt mt-1" id="siteSignificance">-</p>
                                </div>
                            </div>
                            <button class="w-full py-3 bg-yellow-600 hover:bg-yellow-700 text-white font-egypt tracking-wider rounded transition-colors">
                                EXPLORE 360° VIEW
                            </button>
                        </div>
                    </div>

                    <!-- Quick Facts -->
                    <div class="grid grid-cols-3 gap-4">
                        <div class="bg-stone-800/50 p-4 rounded-lg text-center">
                            <div class="text-2xl font-bold text-yellow-500 font-egypt">6,650</div>
                            <div class="text-xs text-gray-400 mt-1">km Nile Length</div>
                        </div>
                        <div class="bg-stone-800/50 p-4 rounded-lg text-center">
                            <div class="text-2xl font-bold text-yellow-500 font-egypt">2</div>
                            <div class="text-xs text-gray-400 mt-1">Kingdoms</div>
                        </div>
                        <div class="bg-stone-800/50 p-4 rounded-lg text-center">
                            <div class="text-2xl font-bold text-yellow-500 font-egypt">118</div>
                            <div class="text-xs text-gray-400 mt-1">Pyramids</div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Legacy Section -->
    <section id="legacy" class="py-24 bg-gradient-to-b from-amber-50 to-white">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center reveal">
            <h2 class="font-egypt text-5xl font-bold text-gray-900 mb-8">The Eternal Legacy</h2>
            <p class="font-body text-2xl text-gray-700 leading-relaxed mb-12 italic">
                "The Egyptians, by the special character of their climate and the nature of their river, 
                were from the first set apart from the rest of the world."
            </p>
            <p class="text-gray-500 font-egypt tracking-widest mb-16">— Herodotus</p>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-8 text-left">
                <div class="p-6 border-t-2 border-yellow-600">
                    <h4 class="font-egypt font-bold text-lg mb-2">Cultural Impact</h4>
                    <p class="text-gray-600 text-sm">Egyptian motifs influenced Greek, Roman, and later European art. Napoleon’s campaign sparked Egyptology.</p>
                </div>
                <div class="p-6 border-t-2 border-yellow-600">
                    <h4 class="font-egypt font-bold text-lg mb-2">Modern Archaeology</h4>
                    <p class="text-gray-600 text-sm">Rosetta Stone deciphered hieroglyphics (1822). Continuous discoveries reshape our understanding of ancient history.</p>
                </div>
                <div class="p-6 border-t-2 border-yellow-600">
                    <h4 class="font-egypt font-bold text-lg mb-2">Living Heritage</h4>
                    <p class="text-gray-600 text-sm">Coptic language preserves Egyptian roots. Tourism supports Egypt's economy while preserving monuments.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-stone-900 text-white py-12 border-t border-yellow-600/20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 md:grid-cols-4 gap-8 mb-8">
                <div>
                    <div class="flex items-center space-x-2 mb-4">
                        <span class="text-2xl">☥</span>
                        <span class="font-egypt text-xl font-bold">Kemet</span>
                    </div>
                    <p class="text-gray-400 text-sm">Exploring the history of civilization's cradle.</p>
                </div>
                <div>
                    <h4 class="font-egypt font-bold mb-4 text-yellow-500">Explore</h4>
                    <ul class="space-y-2 text-sm text-gray-400">
                        <li><a href="#timeline" class="hover:text-white transition-colors">Timeline</a></li>
                        <li><a href="#pharaohs" class="hover:text-white transition-colors">Pharaohs</a></li>
                        <li><a href="#achievements" class="hover:text-white transition-colors">Wonders</a></li>
                    </ul>
                </div>
                <div>
                    <h4 class="font-egypt font-bold mb-4 text-yellow-500">Resources</h4>
                    <ul class="space-y-2 text-sm text-gray-400">
                        <li>British Museum</li>
                        <li>Egyptian Museum Cairo</li>
                        <li>UNESCO World Heritage</li>
                    </ul>
                </div>
                <div>
                    <h4 class="font-egypt font-bold mb-4 text-yellow-500">Newsletter</h4>
                    <div class="flex">
                        <input type="email" placeholder="Your email" class="bg-stone-800 border border-stone-700 px-4 py-2 rounded-l text-sm w-full focus:outline-none focus:border-yellow-600">
                        <button class="bg-yellow-600 px-4 py-2 rounded-r hover:bg-yellow-700 transition-colors">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5l7 7m0 0l-7 7m7-7H3"/></svg>
                        </button>
                    </div>
                </div>
            </div>
            <div class="border-t border-stone-800 pt-8 text-center text-sm text-gray-500">
                <p>&copy; 2024 Land of the Pharaohs. Educational content about Ancient Egyptian history.</p>
            </div>
        </div>
    </footer>

    <script>
        // Scroll Reveal Animation
        const observerOptions = {
            threshold: 0.1,
            rootMargin: "0px 0px -50px 0px"
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('active');
                }
            });
        }, observerOptions);

        document.querySelectorAll('.reveal').forEach(el => observer.observe(el));

        // Navigation Scroll Effect
        let lastScroll = 0;
        const navbar = document.getElementById('navbar');
        
        window.addEventListener('scroll', () => {
            const currentScroll = window.pageYOffset;
            
            if (currentScroll > 100) {
                navbar.classList.add('shadow-lg');
            } else {
                navbar.classList.remove('shadow-lg');
            }
            
            lastScroll = currentScroll;
        });

        // Smooth Scroll
        function scrollToSection(id) {
            const element = document.getElementById(id);
            const offset = 80;
            const bodyRect = document.body.getBoundingClientRect().top;
            const elementRect = element.getBoundingClientRect().top;
            const elementPosition = elementRect - bodyRect;
            const offsetPosition = elementPosition - offset;

            window.scrollTo({
                top: offsetPosition,
                behavior: 'smooth'
            });
            
            // Close mobile menu if open
            document.getElementById('mobileMenu').classList.add('hidden');
        }

        // Mobile Menu Toggle
        function toggleMenu() {
            const menu = document.getElementById('mobileMenu');
            menu.classList.toggle('hidden');
        }

        // Timeline Filter
        function filterEra(era) {
            // Update buttons
            document.querySelectorAll('.era-btn').forEach(btn => {
                if (btn.dataset.era === era) {
                    btn.classList.remove('bg-white', 'text-gray-700');
                    btn.classList.add('bg-yellow-600', 'text-white');
                } else {
                    btn.classList.add('bg-white', 'text-gray-700');
                    btn.classList.remove('bg-yellow-600', 'text-white');
                }
            });

            // Filter items
            document.querySelectorAll('.timeline-item').forEach(item => {
                if (era === 'all' || item.dataset.era === era) {
                    item.style.display = 'flex';
                    setTimeout(() => {
                        item.style.opacity = '1';
                        item.style.transform = 'translateY(0)';
                    }, 50);
                } else {
                    item.style.opacity = '0';
                    item.style.transform = 'translateY(20px)';
                    setTimeout(() => {
                        item.style.display = 'none';
                    }, 300);
                }
            });
        }

        // Pharaoh Card Toggle
        function togglePharaoh(card) {
            const details = card.querySelector('.pharaoh-details');
            const isHidden = details.classList.contains('hidden');
            
            // Close all others
            document.querySelectorAll('.pharaoh-details').forEach(d => {
                d.classList.add('hidden');
            });
            
            // Toggle current
            if (isHidden) {
                details.classList.remove('hidden');
                card.classList.add('ring-2', 'ring-yellow-600');
            } else {
                card.classList.remove('ring-2', 'ring-yellow-600');
            }
        }

        // Map Site Information
        const siteData = {
            alexandria: {
                title: "Alexandria",
                desc: "Founded by Alexander the Great in 331 BCE. Home to the Great Library and the Pharos Lighthouse, one of the Seven Wonders.",
                period: "Greco-Roman",
                significance: "Knowledge Center"
            },
            giza: {
                title: "Giza Plateau",
                desc: "The pyramid complex of Khufu, Khafre, and Menkaure. The Great Sphinx guards the necropolis.",
                period: "Old Kingdom",
                significance: "Royal Necropolis"
            },
            memphis: {
                title: "Memphis",
                desc: "Ancient capital of the Old Kingdom. The 'Balance of the Two Lands' founded by Menes. Center of the Ptah cult.",
                period: "Early Dynastic",
                significance: "First Capital"
            },
            luxor: {
                title: "Thebes (Luxor)",
                desc: "The great capital of the New Kingdom. Karnak and Luxor temples, plus the Valley of the Kings across the Nile.",
                period: "New Kingdom",
                significance: "Religious Capital"
            },
            abu: {
                title: "Abu Simbel",
                desc: "Ramesses II's rock-cut temples. The Great Temple aligns so sunlight illuminates the inner sanctuary twice yearly.",
                period: "New Kingdom",
                significance: "Monumental Temple"
            }
        };

        function showSiteInfo(site) {
            const data = siteData[site];
            if (data) {
                document.getElementById('siteTitle').textContent = data.title;
                document.getElementById('siteDesc').textContent = data.desc;
                document.getElementById('sitePeriod').textContent = data.period;
                document.getElementById('siteSignificance').textContent = data.significance;
                document.getElementById('siteDetails').classList.remove('hidden');
                
                // Highlight map point
                document.querySelectorAll('.map-point').forEach(point => {
                    point.classList.remove('active');
                });
                event.target.classList.add('active');
            }
        }

        // Initialize with Giza selected
        window.addEventListener('load', () => {
            setTimeout(() => {
                showSiteInfo('giza');
            }, 1000);
        });
    </script>
</body>
</html>
