```html
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Agatha Christie — The Queen of Crime</title>

  <!-- Google Fonts: Cormorant Garamond, Playfair Display & Plus Jakarta Sans -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,600;0,700;1,500;1,600;1,700&family=Playfair+Display:ital,wght@0,600;0,700;1,600&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />

  <script>
    // Configure custom crimson, ruby, antique gold, and warm parchment design tokens
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            noir: '#140608',
            burgundy: '#2A0910',
            crimson: '#7E1023',
            ruby: '#A81830',
            gold: '#D4A843',
            goldLight: '#EED082',
            parchment: '#FBF6EE',
            parchmentWarm: '#F2E5D3',
            ink: '#1C1012',
            inkMuted: '#5C454A'
          },
          fontFamily: {
            serifDisplay: ['"Cormorant Garamond"', '"Playfair Display"', 'Georgia', 'serif'],
            sansBody: ['"Plus Jakarta Sans"', 'system-ui', '-apple-system', 'sans-serif']
          }
        }
      }
    };
  </script>

  <style>
    /* Base typography and smooth layout behavior */
    body {
      font-family: 'Plus Jakarta Sans', system-ui, -apple-system, sans-serif;
      background-color: #FBF6EE;
      color: #1C1012;
      overflow-x: hidden;
    }

    h1, h2, h3, h4, .font-editorial {
      font-family: 'Cormorant Garamond', 'Playfair Display', Georgia, serif;
    }

    /* Atmospheric dark crimson & gold editorial background */
    .bg-noir-crimson {
      background-color: #140608;
      background-image:
        radial-gradient(circle at 16% 18%, rgba(168, 24, 48, 0.30), transparent 46%),
        radial-gradient(circle at 86% 78%, rgba(212, 168, 67, 0.14), transparent 46%),
        repeating-linear-gradient(
          45deg,
          rgba(212, 168, 67, 0.03) 0px,
          rgba(212, 168, 67, 0.03) 1px,
          transparent 1px,
          transparent 22px
        );
    }

    /* Warm parchment subtle backdrop */
    .bg-parchment-editorial {
      background-color: #FBF6EE;
      background-image: radial-gradient(circle at 92% 12%, rgba(126, 16, 35, 0.05), transparent 42%);
    }

    /* Red & ruby color-graded visual frames */
    .crimson-photo-frame {
      position: relative;
      overflow: hidden;
      background-color: #24070C;
    }

    .crimson-photo-frame img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
      filter: sepia(54%) hue-rotate(-36deg) saturate(220%) contrast(108%) brightness(88%);
      transition: transform 0.65s cubic-bezier(0.22, 1, 0.36, 1), filter 0.65s ease;
    }

    .group:hover .crimson-photo-frame img,
    .crimson-photo-frame:hover img {
      transform: scale(1.05);
      filter: sepia(46%) hue-rotate(-34deg) saturate(240%) contrast(112%) brightness(93%);
    }

    /* Ruby-to-noir editorial gradient overlay */
    .crimson-scrim {
      position: absolute;
      inset: 0;
      background: linear-gradient(
        170deg,
        rgba(168, 24, 48, 0.25) 0%,
        rgba(42, 9, 16, 0.45) 55%,
        rgba(20, 6, 8, 0.84) 100%
      );
      pointer-events: none;
    }

    /* Diamond ornament */
    .gold-diamond {
      width: 9px;
      height: 9px;
      background-color: #D4A843;
      transform: rotate(45deg);
      flex-shrink: 0;
    }

    /* Scroll reveal animations */
    .reveal-block {
      opacity: 0;
      transform: translateY(20px);
      transition: opacity 0.65s ease, transform 0.65s ease;
    }

    .reveal-block.is-visible {
      opacity: 1;
      transform: translateY(0);
    }

    /* Category filter button states */
    .filter-pill-active {
      background: linear-gradient(135deg, #8E1228 0%, #560816 100%);
      color: #FBF6EE;
      border-color: #D4A843;
      box-shadow: 0 10px 22px -6px rgba(126, 16, 35, 0.45);
    }

    .filter-pill-idle {
      background-color: #FBF6EE;
      color: #2A0910;
      border-color: #DECBB2;
    }

    .filter-pill-idle:hover {
      border-color: #8E1228;
      background-color: #F2E5D3;
    }
  </style>
</head>
<body class="antialiased selection:bg-crimson selection:text-parchment">

  <!-- 1. Top Navigation Bar -->
  <header class="sticky top-0 z-50 bg-noir/95 backdrop-blur-md border-b border-gold/25 text-parchment">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-16 sm:h-20">
        <!-- Brand Title -->
        <a href="#hero" class="flex items-center gap-3 group">
          <span class="w-9 h-9 rounded-full bg-crimson/85 border border-gold/60 flex items-center justify-center text-gold group-hover:scale-105 transition">
            <i class="fa-solid fa-feather-pointed text-sm"></i>
          </span>
          <div>
            <span class="font-editorial text-xl sm:text-2xl font-bold tracking-[0.14em] uppercase text-parchment block leading-none">
              AGATHA CHRISTIE
            </span>
            <span class="text-[10px] sm:text-xs uppercase tracking-[0.2em] text-goldLight/85">
              Queen of Crime · 1890–1976
            </span>
          </div>
        </a>

        <!-- Desktop Navigation Links -->
        <nav class="hidden lg:flex items-center gap-6 text-sm font-medium">
          <a href="#biography" class="text-parchment/85 hover:text-goldLight transition py-2">Biography</a>
          <a href="#detectives" class="text-parchment/85 hover:text-goldLight transition py-2">Detectives</a>
          <a href="#works" class="text-parchment/85 hover:text-goldLight transition py-2">Works</a>
          <a href="#mystery-1926" class="text-parchment/85 hover:text-goldLight transition py-2">1926 Mystery</a>
          <a href="#gallery" class="text-parchment/85 hover:text-goldLight transition py-2">Gallery</a>
          <a href="#quiz" class="px-4 py-2 rounded-lg bg-crimson hover:bg-ruby text-parchment border border-gold/50 transition shadow-md flex items-center gap-1.5">
            <i class="fa-solid fa-magnifying-glass text-xs text-goldLight"></i>
            <span>Quiz</span>
          </a>
        </nav>

        <!-- Mobile Menu Toggle -->
        <button id="mobileMenuToggle" type="button" aria-label="Toggle navigation menu"
          class="lg:hidden p-3 rounded-lg border border-gold/35 text-goldLight hover:bg-burgundy transition">
          <i class="fa-solid fa-bars text-lg"></i>
        </button>
      </div>
    </div>

    <!-- Mobile Navigation Drawer -->
    <div id="mobileNavDrawer" class="hidden lg:hidden bg-burgundy border-t border-gold/20 px-4 py-4 space-y-1.5">
      <a href="#biography" class="mobile-link block py-2.5 px-3 rounded-lg text-parchment hover:bg-noir/60">Biography</a>
      <a href="#detectives" class="mobile-link block py-2.5 px-3 rounded-lg text-parchment hover:bg-noir/60">Detectives</a>
      <a href="#works" class="mobile-link block py-2.5 px-3 rounded-lg text-parchment hover:bg-noir/60">Works</a>
      <a href="#mystery-1926" class="mobile-link block py-2.5 px-3 rounded-lg text-parchment hover:bg-noir/60">1926 Mystery</a>
      <a href="#gallery" class="mobile-link block py-2.5 px-3 rounded-lg text-parchment hover:bg-noir/60">Gallery</a>
      <a href="#quiz" class="mobile-link block py-2.5 px-3 rounded-lg bg-crimson text-goldLight font-semibold text-center border border-gold/40 mt-2">
        Quiz
      </a>
    </div>
  </header>

  <main>
    <!-- 2. Hero Section -->
    <section id="hero" class="bg-noir-crimson text-parchment border-b border-gold/30">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12 sm:py-16 lg:py-20">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-12 items-center">
          <div class="lg:col-span-7 space-y-6">
            <div class="inline-flex items-center gap-3 px-4 py-1.5 rounded-full bg-burgundy/90 border border-gold/45 text-goldLight text-xs sm:text-sm font-semibold tracking-[0.2em] uppercase">
              <span class="gold-diamond"></span>
              <span>QUEEN OF CRIME · 1890–1976</span>
            </div>

            <h1 class="font-editorial text-5xl sm:text-6xl lg:text-7xl font-bold leading-[1.03] text-parchment">
              Agatha Christie
              <span class="block italic text-goldLight text-3xl sm:text-4xl lg:text-5xl mt-2 font-semibold">
                Architect of Unforgettable Mysteries
              </span>
            </h1>

            <p class="text-base sm:text-lg text-parchment/85 leading-relaxed max-w-2xl">
              With <strong>over 2 billion books sold worldwide</strong>, Agatha Christie is the best-selling fiction author in history, surpassed only by the Bible and William Shakespeare. Drawing on her signature knowledge of poisons gained from World War I hospital dispensary and pharmacy work, she crafted intricate whodunits led by iconic detectives like Hercule Poirot and Miss Jane Marple.
            </p>

            <!-- Quick Editorial Highlights -->
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-3.5 pt-1">
              <div class="p-4 rounded-xl bg-burgundy/75 border border-gold/25">
                <div class="font-editorial text-3xl font-bold text-goldLight">2 Billion+</div>
                <div class="text-xs sm:text-sm text-parchment/80 mt-0.5">Books sold worldwide</div>
              </div>
              <div class="p-4 rounded-xl bg-burgundy/75 border border-gold/25">
                <div class="font-editorial text-3xl font-bold text-goldLight">66 Novels</div>
                <div class="text-xs sm:text-sm text-parchment/80 mt-0.5">+ 14 short story collections</div>
              </div>
              <div class="p-4 rounded-xl bg-burgundy/75 border border-gold/25">
                <div class="font-editorial text-3xl font-bold text-goldLight">WWI Pharmacy</div>
                <div class="text-xs sm:text-sm text-parchment/80 mt-0.5">Signature poison expertise</div>
              </div>
            </div>

            <!-- CTA Buttons -->
            <div class="flex flex-wrap items-center gap-4 pt-2">
              <a href="#works" class="px-6 py-3.5 rounded-xl bg-gradient-to-r from-ruby to-crimson hover:brightness-110 text-parchment font-semibold border border-gold/60 shadow-lg transition flex items-center gap-2.5">
                <span>Explore Works</span>
                <i class="fa-solid fa-book-open text-xs text-goldLight"></i>
              </a>
              <a href="#quiz" class="px-6 py-3.5 rounded-xl bg-parchment/10 hover:bg-parchment/15 text-goldLight font-semibold border border-gold/50 transition flex items-center gap-2.5">
                <i class="fa-solid fa-magnifying-glass"></i>
                <span>Take the Quiz</span>
              </a>
            </div>
          </div>

          <!-- Crimson Portrait Card -->
          <div class="lg:col-span-5">
            <div class="rounded-2xl p-2.5 bg-gradient-to-br from-gold/50 via-crimson/45 to-burgundy border border-gold/45 shadow-2xl">
              <div class="crimson-photo-frame rounded-xl aspect-[4/5]">
                <img
                  src="https://images.fineartamerica.com/images/artworkimages/mediumlarge/2/agatha-christie-graphic-quote-ii-red-ink-well.jpg"
                  alt="Agatha Christie crimson literary portrait and inkwell"
                  onerror="this.onerror=null;this.src='https://placehold.co/800x1000/5B0C1A/FBF6EE?text=Agatha+Christie';"
                />
                <div class="crimson-scrim"></div>
                <div class="absolute bottom-4 left-4 right-4 z-10 p-4 rounded-xl bg-noir/85 backdrop-blur-sm border border-gold/30">
                  <p class="font-editorial italic text-lg sm:text-xl text-parchment leading-snug">
                    “Every murderer is probably somebody’s old friend.”
                  </p>
                  <p class="text-xs uppercase tracking-widest text-goldLight mt-1.5">
                    Dame Agatha Christie (1890–1976)
                  </p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 3. Biography & Pharmacy/Poisons Section -->
    <section id="biography" class="py-16 sm:py-24 bg-parchment-editorial border-b border-ink/10">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="max-w-3xl mb-12 reveal-block">
          <div class="flex items-center gap-2.5 text-crimson font-semibold text-xs sm:text-sm uppercase tracking-[0.2em] mb-2">
            <span class="gold-diamond"></span>
            <span>Life &amp; Craft</span>
          </div>
          <h2 class="font-editorial text-4xl sm:text-5xl font-bold text-ink mb-4">
            Biography, the Hospital Dispensary &amp; the Art of Poisons
          </h2>
          <p class="text-inkMuted text-base sm:text-lg leading-relaxed">
            From a quiet childhood in seaside England to reshaping crime fiction forever, Agatha Christie turned real-world medical precision and psychological insight into timeless suspense.
          </p>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
          <div class="lg:col-span-7 space-y-6">
            <!-- Early Life in Torquay -->
            <div class="p-6 rounded-2xl bg-parchmentWarm/75 border border-crimson/20 reveal-block">
              <div class="flex items-center gap-3 mb-2.5">
                <span class="w-8 h-8 rounded-full bg-crimson text-parchment font-editorial font-bold flex items-center justify-center">1</span>
                <h3 class="font-editorial text-2xl sm:text-3xl font-bold text-ink">
                  Early Life in Torquay (1890)
                </h3>
              </div>
              <p class="text-inkMuted text-sm sm:text-base leading-relaxed">
                Born Agatha Mary Clarissa Miller on September 15, 1890, in Torquay, Devon, she grew up in a comfortable household, largely educated at home. An imaginative reader with a lively inner world, she spent hours inventing characters and plots long before putting pen to paper.
              </p>
            </div>

            <!-- WWI Nursing & Hospital Dispensary -->
            <div class="p-6 rounded-2xl bg-crimson text-parchment border border-gold/45 shadow-lg reveal-block">
              <div class="flex items-center justify-between flex-wrap gap-2 mb-3">
                <div class="flex items-center gap-3">
                  <span class="w-8 h-8 rounded-full bg-gold text-noir font-editorial font-bold flex items-center justify-center">2</span>
                  <h3 class="font-editorial text-2xl sm:text-3xl font-bold text-parchment">
                    WWI Nursing, Dispensary &amp; Poisons
                  </h3>
                </div>
                <span class="px-3 py-1 rounded-full text-xs font-semibold bg-noir/50 text-goldLight border border-gold/40">
                  1914–1918
                </span>
              </div>
              <p class="text-parchment/90 text-sm sm:text-base leading-relaxed mb-4">
                During World War I, Christie served first as a Voluntary Aid Detachment (VAD) nurse and later in a hospital dispensary and pharmacy. Working closely with medicines, chemicals, and lethal substances gave her thorough, accurate knowledge of <strong>poisons</strong>—how they act, how they are measured, and how easily they can be concealed.
              </p>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-xs sm:text-sm">
                <div class="p-3.5 rounded-xl bg-noir/45 border border-gold/25">
                  <div class="font-semibold text-goldLight mb-1">
                    <i class="fa-solid fa-flask-vial mr-1.5"></i>Toxicological Realism
                  </div>
                  <p class="text-parchment/80">
                    Poisons became a signature murder method across her novels, giving clues authentic clinical detail.
                  </p>
                </div>
                <div class="p-3.5 rounded-xl bg-noir/45 border border-gold/25">
                  <div class="font-semibold text-goldLight mb-1">
                    <i class="fa-solid fa-scale-balanced mr-1.5"></i>Dispensary Discipline
                  </div>
                  <p class="text-parchment/80">
                    Careful attention to dosage and procedure mirrored the exactitude of her detective plots.
                  </p>
                </div>
              </div>
            </div>

            <!-- Debut & Prolific Output -->
            <div class="p-6 rounded-2xl bg-parchmentWarm/75 border border-crimson/20 reveal-block">
              <div class="flex items-center gap-3 mb-2.5">
                <span class="w-8 h-8 rounded-full bg-crimson text-parchment font-editorial font-bold flex items-center justify-center">3</span>
                <h3 class="font-editorial text-2xl sm:text-3xl font-bold text-ink">
                  Debut at Styles (1920) &amp; Prolific Catalog
                </h3>
              </div>
              <p class="text-inkMuted text-sm sm:text-base leading-relaxed">
                Challenged by her sister to write a detective story, Christie published her debut novel, <em>The Mysterious Affair at Styles</em>, in 1920—introducing Hercule Poirot and featuring poisoning at its core. Across her career, she produced <strong>66 detective novels</strong> and <strong>14 short story collections</strong>, alongside plays and memoirs.
              </p>
            </div>
          </div>

          <!-- Right Summary Card -->
          <div class="lg:col-span-5 space-y-6 reveal-block">
            <div class="rounded-2xl overflow-hidden border border-crimson/25 bg-parchmentWarm shadow-md">
              <div class="crimson-photo-frame h-64">
                <img
                  src="https://i.etsystatic.com/56762856/r/il/ba2b14/8974109896/il_fullxfull.8974109896_3lb0.jpg"
                  alt="Antique glass pharmacy bottle in ruby light"
                  onerror="this.onerror=null;this.src='https://placehold.co/800x600/6A0E1F/FBF6EE?text=Hospital+Dispensary';"
                />
                <div class="crimson-scrim"></div>
              </div>
              <div class="p-6">
                <h4 class="font-editorial text-2xl font-bold text-ink mb-2">
                  From Dispensary Shelves to Mystery Fiction
                </h4>
                <p class="text-inkMuted text-sm leading-relaxed">
                  Unlike theatrical swordplay or noisy shootouts, poison turns ordinary teacups, medicine cabinets, and dinner tables into quiet battlegrounds of suspicion and deduction.
                </p>
              </div>
            </div>

            <div class="p-6 rounded-2xl bg-noir text-parchment border border-gold/40">
              <div class="text-xs uppercase tracking-[0.2em] text-goldLight font-semibold mb-2">
                Career Footprint
              </div>
              <p class="font-editorial text-3xl font-bold text-parchment mb-1">
                66 Novels · 14 Story Collections
              </p>
              <p class="text-sm text-parchment/80 leading-relaxed">
                A body of work that defined golden-age detective fiction and continues to captivate readers of every generation.
              </p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 4. Iconic Detectives Section -->
    <section i
