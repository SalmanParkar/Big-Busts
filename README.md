# Big-Busts
A fitness webpage. Makes your plan according to your ambitions and body type.


<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>BIG BUSTS | Ultimate Bodybuilding, BMI Check & Physique Roadmaps</title>
  
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            brandDark: '#07090e',
            brandDarker: '#04060a',
            brandCard: 'rgba(18, 24, 38, 0.85)',
            brandRed: '#ff334b',
            brandGold: '#ffb800',
            brandCyan: '#06b6d4',
            brandEmerald: '#10b981',
          }
        }
      }
    }
  </script>

  <!-- FontAwesome 6 Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.2/css/all.min.css">

  <!-- Custom Stylesheet -->
  <link rel="stylesheet" href="css/style.css">
</head>
<body class="bg-[#07090e] text-slate-100 antialiased selection:bg-rose-600 selection:text-white">

  <!-- ==========================================================================
       NAVIGATION BAR
       ========================================================================== -->
  <nav class="fixed top-0 left-0 right-0 z-50 bg-[#07090e]/85 backdrop-blur-md border-b border-white/10 no-print">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-20">
        
        <!-- Brand Logo -->
        <a href="#" class="flex items-center gap-3 group">
          <div class="w-12 h-12 rounded-2xl bg-gradient-to-br from-rose-600 via-rose-500 to-amber-500 flex items-center justify-center text-white shadow-lg shadow-rose-600/30 group-hover:scale-105 transition-transform">
            <i class="fa-solid fa-dumbbell text-xl"></i>
          </div>
          <div>
            <span class="text-2xl font-black tracking-tight text-white block uppercase brand-font">
              BIG <span class="text-transparent bg-clip-text bg-gradient-to-r from-rose-500 to-amber-400">BUSTS</span>
            </span>
            <span class="text-[10px] font-bold tracking-widest text-slate-400 uppercase block -mt-1">
              Physique & Science
            </span>
          </div>
        </a>

        <!-- Desktop Menu Links -->
        <div class="hidden md:flex items-center gap-8 text-sm font-semibold text-slate-300">
          <a href="#bmi-calculator" class="hover:text-rose-400 transition-colors">BMI & Macros</a>
          <a href="#roadmaps" class="hover:text-rose-400 transition-colors">Body Roadmaps</a>
          <a href="#supplements" class="hover:text-rose-400 transition-colors">Supplements Vault</a>
          <a href="#shake-builder" class="hover:text-rose-400 transition-colors">Shake Builder</a>
        </div>

        <!-- Action CTA -->
        <div class="flex items-center gap-3">
          <button id="open-quiz-btn" class="btn-anabolic px-5 py-2.5 rounded-xl text-xs sm:text-sm font-bold flex items-center gap-2">
            <i class="fa-solid fa-bullseye"></i>
            <span>Physique Quiz</span>
          </button>
        </div>
      </div>
    </div>
  </nav>

  <!-- ==========================================================================
       HERO SECTION
       ========================================================================== -->
  <header class="relative pt-32 pb-20 md:pt-40 md:pb-28 hero-mesh border-b border-white/5 overflow-hidden">
    <!-- Ambient Blur Orbs -->
    <div class="absolute top-1/4 left-1/2 -translate-x-1/2 w-96 h-96 bg-rose-600/15 rounded-full blur-3xl pointer-events-none"></div>

    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10 text-center">
      
      <!-- Top Pill Tag -->
      <div class="inline-flex items-center gap-2 px-4 py-2 rounded-full bg-slate-900/90 border border-white/10 text-xs font-bold text-rose-400 mb-6 shadow-xl">
        <span class="w-2 h-2 rounded-full bg-rose-500 animate-ping"></span>
        <span>THE DEFINITIVE BODYBUILDING & FITNESS PLATFORM</span>
      </div>

      <!-- Main Headline -->
      <h1 class="text-4xl sm:text-6xl lg:text-7xl font-black text-white tracking-tight uppercase max-w-5xl mx-auto mb-6 leading-[1.08]">
        Forge Your <span class="text-transparent bg-clip-text bg-gradient-to-r from-rose-500 via-rose-400 to-amber-400 text-glow-red">Ultimate Physique</span>.
      </h1>

      <p class="text-base sm:text-lg md:text-xl text-slate-300 max-w-3xl mx-auto mb-10 leading-relaxed font-normal">
        From calculating your exact body composition and caloric balance to custom 12-week transformation roadmaps for 
        <span class="text-white font-semibold">Athletic, Aesthetic, Bulky, and Lean</span> physiques. Master your protein shakes and muscle-building essentials.
      </p>

      <!-- CTA Buttons -->
      <div class="flex flex-col sm:flex-row items-center justify-center gap-4 mb-14">
        <a href="#bmi-calculator" class="w-full sm:w-auto btn-anabolic px-8 py-4 rounded-2xl text-base font-bold flex items-center justify-center gap-3">
          <i class="fa-solid fa-calculator"></i>
          <span>Check Your BMI & Macros</span>
        </a>
        <button id="hero-quiz-btn" class="w-full sm:w-auto btn-outline-gold px-8 py-4 rounded-2xl text-base font-bold flex items-center justify-center gap-3 bg-slate-900/60">
          <i class="fa-solid fa-wand-magic-sparkles"></i>
          <span>Find Your Body Roadmap</span>
        </button>
      </div>

      <!-- Quick Archetype Shortcut Pills -->
      <div class="flex flex-wrap items-center justify-center gap-3 pt-6 border-t border-white/10 max-w-4xl mx-auto">
        <span class="text-xs uppercase font-bold text-slate-400 mr-1">Roadmaps:</span>
        <a href="#roadmaps" onclick="switchArchetype('athletic')" class="px-3.5 py-1.5 rounded-full bg-slate-900/80 hover:bg-slate-800 border border-white/10 text-xs font-semibold text-cyan-400 transition flex items-center gap-1.5">
          <i class="fa-solid fa-bolt"></i> Athletic Beast
        </a>
        <a href="#roadmaps" onclick="switchArchetype('aesthetic')" class="px-3.5 py-1.5 rounded-full bg-slate-900/80 hover:bg-slate-800 border border-white/10 text-xs font-semibold text-amber-400 transition flex items-center gap-1.5">
          <i class="fa-solid fa-trophy"></i> Aesthetic V-Taper
        </a>
        <a href="#roadmaps" onclick="switchArchetype('bulky')" class="px-3.5 py-1.5 rounded-full bg-slate-900/80 hover:bg-slate-800 border border-white/10 text-xs font-semibold text-rose-400 transition flex items-center gap-1.5">
          <i class="fa-solid fa-dumbbell"></i> Bulky Bearmode
        </a>
        <a href="#roadmaps" onclick="switchArchetype('lean')" class="px-3.5 py-1.5 rounded-full bg-slate-900/80 hover:bg-slate-800 border border-white/10 text-xs font-semibold text-emerald-400 transition flex items-center gap-1.5">
          <i class="fa-solid fa-fire"></i> Lean & Cut
        </a>
      </div>

    </div>
  </header>

  <!-- ==========================================================================
       SECTION 1: BMI & BODY COMPOSITION ENGINE
       ========================================================================== -->
  <section id="bmi-calculator" class="py-24 relative border-b border-white/5">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      
      <!-- Section Header -->
      <div class="text-center max-w-3xl mx-auto mb-16">
        <span class="pill-badge px-3.5 py-1.5 rounded-full bg-rose-600/20 text-rose-400 border border-rose-500/30">
          BIOMETRIC INTELLIGENCE
        </span>
        <h2 class="text-3xl sm:text-5xl font-black text-white uppercase tracking-tight mt-3 mb-4">
          BMI Index & Metabolic Calculator
        </h2>
        <p class="text-slate-400 text-sm sm:text-base leading-relaxed">
          Accurate Body Mass Index calculation enhanced with bodybuilder-specific context, Mifflin-St Jeor BMR, Total Daily Energy Expenditure (TDEE), and daily macronutrient gram targets.
        </p>
      </div>

      <!-- Calculator Grid -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
        
        <!-- Left: Inputs Form (7 cols) -->
        <div class="lg:col-span-7 glass-card-static rounded-3xl p-6 sm:p-8 border border-white/10">
          
          <form id="bmi-form" class="space-y-6">
            
            <!-- Unit Mode Toggle -->
            <div class="flex items-center justify-between pb-5 border-b border-white/10">
              <label class="text-sm font-bold text-slate-300 uppercase tracking-wide">Measurement Unit</label>
              <div class="flex items-center gap-2 bg-slate-950/80 p-1.5 rounded-xl border border-white/10 text-xs font-bold">
                <label class="flex items-center gap-1.5 px-3 py-1.5 rounded-lg cursor-pointer transition has-[:checked]:bg-rose-600 has-[:checked]:text-white text-slate-400">
                  <input type="radio" name="unit" id="unit-metric" value="metric" checked class="hidden">
                  <span>Metric (cm / kg)</span>
                </label>
                <label class="flex items-center gap-1.5 px-3 py-1.5 rounded-lg cursor-pointer transition has-[:checked]:bg-rose-600 has-[:checked]:text-white text-slate-400">
                  <input type="radio" name="unit" id="unit-imperial" value="imperial" class="hidden">
                  <span>Imperial (ft+in / lbs)</span>
                </label>
              </div>
            </div>

            <!-- Dynamic Height & Weight Inputs -->
            <!-- Metric Inputs -->
            <div id="metric-inputs" class="grid grid-cols-1 sm:grid-cols-2 gap-5">
              <div>
                <label for="height-cm" class="block text-xs font-bold text-slate-400 uppercase mb-2">Height (Centimeters)</label>
                <div class="relative">
                  <input type="number" id="height-cm" value="178" min="100" max="250" class="w-full bg-slate-950/80 border border-white/10 rounded-2xl px-4 py-3.5 text-white font-mono text-base focus:outline-none focus:border-rose-500 transition">
                  <span class="absolute right-4 top-1/2 -translate-y-1/2 text-xs font-bold text-slate-500">CM</span>
                </div>
              </div>
              <div>
                <label for="weight-kg" class="block text-xs font-bold text-slate-400 uppercase mb-2">Weight (Kilograms)</label>
                <div class="relative">
                  <input type="number" id="weight-kg" value="78" min="30" max="250" step="0.5" class="w-full bg-slate-950/80 border border-white/10 rounded-2xl px-4 py-3.5 text-white font-mono text-base focus:outline-none focus:border-rose-500 transition">
                  <span class="absolute right-4 top-1/2 -translate-y-1/2 text-xs font-bold text-slate-500">KG</span>
                </div>
              </div>
            </div>

            <!-- Imperial Inputs (Hidden by default) -->
            <div id="imperial-inputs" class="hidden grid grid-cols-1 sm:grid-cols-3 gap-5">
              <div>
                <label for="height-ft" class="block text-xs font-bold text-slate-400 uppercase mb-2">Feet</label>
                <div class="relative">
                  <input type="number" id="height-ft" value="5" min="3" max="8" class="w-full bg-slate-950/80 border border-white/10 rounded-2xl px-4 py-3.5 text-white font-mono text-base focus:outline-none focus:border-rose-500 transition">
                  <span class="absolute right-4 top-1/2 -translate-y-1/2 text-xs font-bold text-slate-500">FT</span>
                </div>
              </div>
              <div>
                <label for="height-in" class="block text-xs font-bold text-slate-400 uppercase mb-2">Inches</label>
                <div class="relative">
                  <input type="number" id="height-in" value="10" min="0" max="11" class="w-full bg-slate-950/80 border border-white/10 rounded-2xl px-4 py-3.5 text-white font-mono text-base focus:outline-none focus:border-rose-500 transition">
                  <span class="absolute right-4 top-1/2 -translate-y-1/2 text-xs font-bold text-slate-500">IN</span>
                </div>
              </div>
              <div>
                <label for="weight-lbs" class="block text-xs font-bold text-slate-400 uppercase mb-2">Weight (Pounds)</label>
                <div class="relative">
                  <input type="number" id="weight-lbs" value="172" min="60" max="500" class="w-full bg-slate-950/80 border border-white/10 rounded-2xl px-4 py-3.5 text-white font-mono text-base focus:outline-none focus:border-rose-500 transition">
                  <span class="absolute right-4 top-1/2 -translate-y-1/2 text-xs font-bold text-slate-500">LBS</span>
                </div>
              </div>
            </div>

            <!-- Age & Gender -->
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
              <div>
                <label for="age-input" class="block text-xs font-bold text-slate-400 uppercase mb-2">Age</label>
                <input type="number" id="age-input" value="25" min="14" max="100" class="w-full bg-slate-950/80 border border-white/10 rounded-2xl px-4 py-3.5 text-white font-mono text-base focus:outline-none focus:border-rose-500 transition">
              </div>
              <div>
                <label for="gender-select" class="block text-xs font-bold text-slate-400 uppercase mb-2">Biological Sex</label>
                <select id="gender-select" class="w-full bg-slate-950/80 border border-white/10 rounded-2xl px-4 py-3.5 text-white text-base focus:outline-none focus:border-rose-500 transition">
                  <option value="male" selected>Male (Higher Lean Mass Constant)</option>
                  <option value="female">Female (Standard BMR Constant)</option>
                </select>
              </div>
            </div>

            <!-- Activity Level -->
            <div>
              <label for="activity-select" class="block text-xs font-bold text-slate-400 uppercase mb-2">Training / Activity Level</label>
              <select id="activity-select" class="w-full bg-slate-950/80 border border-white/10 rounded-2xl px-4 py-3.5 text-white text-sm focus:outline-none focus:border-rose-500 transition">
                <option value="1.2">Sedentary (Desk job, little or no exercise)</option>
                <option value="1.375">Lightly Active (1-3 gym sessions/week)</option>
                <option value="1.55" selected>Moderately Active (3-5 intense lifting sessions/week)</option>
                <option value="1.725">Very Active (6-7 days of heavy bodybuilding)</option>
                <option value="1.9">Elite Athlete / 2x Daily (Two-a-day workouts)</option>
              </select>
            </div>

            <!-- Fitness Goal -->
            <div>
              <label for="goal-select" class="block text-xs font-bold text-slate-400 uppercase mb-2">Current Physique Objective</label>
              <select id="goal-select" class="w-full bg-slate-950/80 border border-white/10 rounded-2xl px-4 py-3.5 text-white text-sm focus:outline-none focus:border-rose-500 transition">
                <option value="aggressive_cut">Aggressive Cut (-500 kcal deficit, maximum fat shred)</option>
                <option value="lean_cut">Lean Cut / Recomp (-300 kcal deficit, steady definition)</option>
                <option value="maintain">Maintenance / Body Recomposition (Even energy balance)</option>
                <option value="lean_bulk" selected>Lean Anabolic Bulk (+250 kcal surplus, pure muscle focus)</option>
                <option value="mass_bulk">Mass Monster Bulk (+500 kcal surplus, heavy iron size)</option>
              </select>
            </div>

          </form>

        </div>

        <!-- Right: Real-Time Results & Gauge (5 cols) -->
        <div class="lg:col-span-5 glass-card rounded-3xl p-6 sm:p-8 border border-white/10 relative overflow-hidden">
          
          <div class="text-center mb-4">
            <span class="text-xs font-bold tracking-widest uppercase text-slate-400">YOUR METABOLIC SCORECARD</span>
            <h3 class="text-xl font-bold text-white mt-1">Calculated Composition</h3>
          </div>

          <!-- Animated Semi-Circle Gauge -->
          <div class="gauge-container mb-2">
            <svg class="gauge-svg" viewBox="0 0 280 160">
              <!-- Background Arc -->
              <path class="gauge-track" d="M 30 140 A 110 110 0 0 1 250 140" />
              <!-- Colored Segments -->
              <path d="M 30 140 A 110 110 0 0 1 75 65" fill="none" stroke="#38bdf8" stroke-width="20" stroke-linecap="round" />
              <path d="M 75 65 A 110 110 0 0 1 140 30" fill="none" stroke="#10b981" stroke-width="20" />
              <path d="M 140 30 A 110 110 0 0 1 205 65" fill="none" stroke="#f59e0b" stroke-width="20" />
              <path d="M 205 65 A 110 110 0 0 1 250 140" fill="none" stroke="#ef4444" stroke-width="20" stroke-linecap="round" />
              <!-- Needle -->
              <g id="bmi-needle" class="gauge-needle" transform="rotate(0 140 140)">
                <line x1="140" y1="140" x2="140" y2="40" stroke="#ff334b" stroke-width="4" stroke-linecap="round" />
                <circle cx="140" cy="140" r="10" fill="#ff334b" stroke="#ffffff" stroke-width="2" />
              </g>
            </svg>
          </div>

          <!-- BMI Number & Category -->
          <div class="text-center mb-6">
            <div class="flex items-baseline justify-center gap-2">
              <span id="bmi-result-number" class="text-5xl font-black text-white font-mono tracking-tight">24.6</span>
              <span class="text-xs font-bold text-slate-400 uppercase">BMI</span>
            </div>
            <div class="mt-2">
              <span id="bmi-result-category" class="inline-flex items-center px-3 py-1 rounded-full text-xs font-bold border bg-emerald-500/20 text-emerald-400 border-emerald-500/40">
                Normal / Athletic Range
              </span>
            </div>
            <div class="text-[11px] text-slate-400 mt-2">
              Healthy weight range for your height: <strong id="healthy-weight-range" class="text-slate-200">58.6 kg – 78.9 kg</strong>
            </div>
          </div>

          <!-- Caloric & Energy Readouts -->
          <div class="grid grid-cols-3 gap-2 bg-slate-950/70 p-4 rounded-2xl border border-white/5 text-center mb-6">
            <div>
              <div class="text-[10px] font-bold text-slate-400 uppercase">Basal BMR</div>
              <div id="bmr-value" class="text-sm sm:text-base font-bold text-slate-200 font-mono mt-0.5">1785 kcal</div>
            </div>
            <div class="border-x border-white/10 px-1">
              <div class="text-[10px] font-bold text-slate-400 uppercase">Daily TDEE</div>
              <div id="tdee-value" class="text-sm sm:text-base font-bold text-amber-400 font-mono mt-0.5">2766 kcal</div>
            </div>
            <div>
              <div class="text-[10px] font-bold text-rose-400 uppercase">Target Daily</div>
              <div id="target-calories-value" class="text-sm sm:text-base font-extrabold text-rose-400 font-mono mt-0.5">3016 kcal</div>
            </div>
          </div>

          <!-- Daily Macro Breakdown -->
          <div class="space-y-3 mb-6">
            <div class="flex items-center justify-between text-xs font-bold">
              <span class="text-slate-400 uppercase tracking-wider">Macronutrient Targets</span>
              <span id="goal-advice-text" class="text-[11px] text-rose-400 font-normal">Lean muscle surplus</span>
            </div>

            <!-- Proportional Bar -->
            <div class="w-full bg-slate-950 h-3 rounded-full overflow-hidden flex">
              <div id="macro-protein-bar" class="bg-rose-500 h-full" style="width: 25%"></div>
              <div id="macro-carbs-bar" class="bg-amber-400 h-full" style="width: 50%"></div>
              <div id="macro-fats-bar" class="bg-cyan-400 h-full" style="width: 25%"></div>
            </div>

            <div class="grid grid-cols-3 gap-2 text-xs">
              <div class="bg-slate-900/60 p-2.5 rounded-xl border border-white/5">
                <div class="flex items-center gap-1.5 text-rose-400 font-bold mb-0.5">
                  <span class="w-2 h-2 rounded-full bg-rose-500"></span> Protein
                </div>
                <div id="macro-protein" class="font-mono font-bold text-white text-xs">172g (688 kcal)</div>
              </div>
              <div class="bg-slate-900/60 p-2.5 rounded-xl border border-white/5">
                <div class="flex items-center gap-1.5 text-amber-400 font-bold mb-0.5">
                  <span class="w-2 h-2 rounded-full bg-amber-400"></span> Carbs
                </div>
                <div id="macro-carbs" class="font-mono font-bold text-white text-xs">377g (1508 kcal)</div>
              </div>
              <div class="bg-slate-900/60 p-2.5 rounded-xl border border-white/5">
                <div class="flex items-center gap-1.5 text-cyan-400 font-bold mb-0.5">
                  <span class="w-2 h-2 rounded-full bg-cyan-400"></span> Fats
                </div>
                <div id="macro-fats" class="font-mono font-bold text-white text-xs">84g (754 kcal)</div>
              </div>
            </div>
          </div>

          <!-- Bodybuilder Reality Check Note -->
          <div class="bg-rose-950/30 border border-rose-500/20 rounded-2xl p-4 text-xs text-slate-300 leading-relaxed mb-6">
            <div class="flex items-center gap-2 font-bold text-rose-400 mb-1">
              <i class="fa-solid fa-triangle-exclamation"></i>
              <span>The Bodybuilder Paradox</span>
            </div>
            Traditional BMI treats all weight equally. If you carry dense pectoral and back muscle mass, your BMI may read "Overweight" while your actual body fat is an athletic 10-12%. Always verify with waist-to-height ratio or skinfold calipers.
          </div>

          <!-- Direct Roadmap Matcher Button -->
          <button id="recommended-roadmap-btn" class="w-full btn-anabolic py-3.5 px-4 rounded-xl text-xs sm:text-sm font-bold flex items-center justify-center gap-2">
            <span>Recommended for You: <strong>Aesthetic (Classic V-Taper)</strong></span>
            <i class="fa-solid fa-arrow-right"></i>
          </button>

        </div>

      </div>

    </div>
  </section>

  <!-- ==========================================================================
       SECTION 2: BODY ARCHETYPE ROADMAPS
       ========================================================================== -->
  <section id="roadmaps" class="py-24 relative border-b border-white/5 bg-[#090d16]/70">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      
      <!-- Section Header -->
      <div class="text-center max-w-3xl mx-auto mb-14">
        <span class="pill-badge px-3.5 py-1.5 rounded-full bg-amber-500/20 text-amber-400 border border-amber-500/30">
          PROVEN BLUEPRINTS
        </span>
        <h2 class="text-3xl sm:text-5xl font-black text-white uppercase tracking-tight mt-3 mb-4">
          Body Archetype Roadmaps
        </h2>
        <p class="text-slate-400 text-sm sm:text-base leading-relaxed">
          Every body type requires a distinct stimulus. Explore our 12-week comprehensive roadmaps tailored for Athletic power, Golden-Era aesthetic symmetry, Bearmode bulky mass, and razor-sharp cuts.
        </p>
      </div>

      <!-- Archetype Selector Tabs -->
      <div id="roadmap-tabs" class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4 mb-10">
        
        <!-- Athletic Tab -->
        <button type="button" class="roadmap-tab glass-card p-4 sm:p-5 rounded-2xl text-left border border-white/10 transition" data-archetype="athletic">
          <div class="flex items-center justify-between mb-2">
            <span class="w-8 h-8 rounded-xl bg-cyan-500/20 text-cyan-400 flex items-center justify-center text-sm">
              <i class="fa-solid fa-bolt"></i>
            </span>
            <span class="text-[10px] font-bold text-cyan-400 uppercase">10-13% BF</span>
          </div>
          <h4 class="text-base sm:text-lg font-bold text-white">Athletic</h4>
          <p class="text-xs text-slate-400 mt-0.5">Explosive Power & Conditioning</p>
        </button>

        <!-- Aesthetic Tab (Active by default) -->
        <button type="button" class="roadmap-tab active glass-card p-4 sm:p-5 rounded-2xl text-left border border-white/10 transition" data-archetype="aesthetic">
          <div class="flex items-center justify-between mb-2">
            <span class="w-8 h-8 rounded-xl bg-amber-500/20 text-amber-400 flex items-center justify-center text-sm">
              <i class="fa-solid fa-trophy"></i>
            </span>
            <span class="text-[10px] font-bold text-amber-400 uppercase">8-10% BF</span>
          </div>
          <h4 class="text-base sm:text-lg font-bold text-white">Aesthetic</h4>
          <p class="text-xs text-slate-400 mt-0.5">Classic Golden-Era V-Taper</p>
        </button>

        <!-- Bulky Tab -->
        <button type="button" class="roadmap-tab glass-card p-4 sm:p-5 rounded-2xl text-left border border-white/10 transition" data-archetype="bulky">
          <div class="flex items-center justify-between mb-2">
            <span class="w-8 h-8 rounded-xl bg-rose-500/20 text-rose-400 flex items-center justify-center text-sm">
              <i class="fa-solid fa-dumbbell"></i>
            </span>
            <span class="text-[10px] font-bold text-rose-400 uppercase">15-18% BF</span>
          </div>
          <h4 class="text-base sm:text-lg font-bold text-white">Bulky</h4>
          <p class="text-xs text-slate-400 mt-0.5">Mass Monster & Bearmode</p>
        </button>

        <!-- Lean Tab -->
        <button type="button" class="roadmap-tab glass-card p-4 sm:p-5 rounded-2xl text-left border border-white/10 transition" data-archetype="lean">
          <div class="flex items-center justify-between mb-2">
            <span class="w-8 h-8 rounded-xl bg-emerald-500/20 text-emerald-400 flex items-center justify-center text-sm">
              <i class="fa-solid fa-fire"></i>
            </span>
            <span class="text-[10px] font-bold text-emerald-400 uppercase">7-9% BF</span>
          </div>
          <h4 class="text-base sm:text-lg font-bold text-white">Lean & Cut</h4>
          <p class="text-xs text-slate-400 mt-0.5">Sub-10% Vascular Striations</p>
        </button>

      </div>

      <!-- Dynamic Roadmap Content (Rendered by JS) -->
      <div id="archetype-content-display">
        <!-- Rendered via renderArchetypeView() in app.js -->
      </div>

    </div>
  </section>

  <!-- ==========================================================================
       SECTION 3: SUPPLEMENTS & ESSENTIALS VAULT
       ========================================================================== -->
  <section id="supplements" class="py-24 relative border-b border-white/5">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      
      <!-- Section Header -->
      <div class="text-center max-w-3xl mx-auto mb-14">
        <span class="pill-badge px-3.5 py-1.5 rounded-full bg-rose-600/20 text-rose-400 border border-rose-500/30">
          ANABOLIC ARSENAL
        </span>
        <h2 class="text-3xl sm:text-5xl font-black text-white uppercase tracking-tight mt-3 mb-4">
          Protein Shakes & Essentials Vault
        </h2>
        <p class="text-slate-400 text-sm sm:text-base leading-relaxed">
          The fitness market is flooded with marketing fluff. Here is the verified clinical guide to protein powders, creatine saturation, nitric oxide boosters, and hormonal recovery micronutrients.
        </p>

        <!-- Category Filter Buttons -->
        <div class="flex flex-wrap items-center justify-center gap-3 mt-8">
          <button type="button" class="supp-filter-btn active px-5 py-2.5 rounded-xl text-xs sm:text-sm font-bold bg-rose-600 text-white transition shadow-lg shadow-rose-600/30" data-category="all">
            All Supplements
          </button>
          <button type="button" class="supp-filter-btn px-5 py-2.5 rounded-xl text-xs sm:text-sm font-bold bg-slate-900/60 text-slate-400 hover:text-white transition" data-category="protein">
            Protein Powders & Blends
          </button>
          <button type="button" class="supp-filter-btn px-5 py-2.5 rounded-xl text-xs sm:text-sm font-bold bg-slate-900/60 text-slate-400 hover:text-white transition" data-category="essentials">
            Core Performance Essentials
          </button>
        </div>
      </div>

      <!-- Supplement Cards Grid -->
      <div id="supplements-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        <!-- Rendered via renderSupplements() in app.js -->
      </div>

    </div>
  </section>

  <!-- ==========================================================================
       SECTION 4: INTERACTIVE SHAKE BUILDER & RECIPE ENGINE
       ========================================================================== -->
  <section id="shake-builder" class="py-24 relative border-b border-white/5 bg-[#090d16]/70">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      
      <!-- Section Header -->
      <div class="text-center max-w-3xl mx-auto mb-16">
        <span class="pill-badge px-3.5 py-1.5 rounded-full bg-cyan-500/20 text-cyan-400 border border-cyan-500/30">
          KITCHEN LAB
        </span>
        <h2 class="text-3xl sm:text-5xl font-black text-white uppercase tracking-tight mt-3 mb-4">
          Custom Protein Shake Builder
        </h2>
        <p class="text-slate-400 text-sm sm:text-base leading-relaxed">
          Select your current body objective and dietary preference to generate instant, delicious, high-protein shake recipes with macro formulas and nutrient timing.
        </p>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
        
        <!-- Controls Column (4 cols) -->
        <div class="lg:col-span-4 glass-card-static rounded-3xl p-6 sm:p-8 border border-white/10 space-y-6">
          <div>
            <label for="shake-goal-select" class="block text-xs font-bold text-slate-400 uppercase mb-2">Physique Target</label>
            <select id="shake-goal-select" class="w-full bg-slate-950/80 border border-white/10 rounded-2xl px-4 py-3.5 text-white text-sm focus:outline-none focus:border-cyan-500 transition">
              <option value="bulking" selected>Maximum Mass Bulking (900+ kcal)</option>
              <option value="shred">Lean Shred / Contest Cut (Low Carb, 50g+ Protein)</option>
              <option value="athletic">Athletic Hybrid Stamina & Recovery (Glycogen Refuel)</option>
              <option value="bedtime">Overnight Anti-Catabolic Bedtime Shield</option>
            </select>
          </div>

          <div>
            <label for="shake-diet-select" class="block text-xs font-bold text-slate-400 uppercase mb-2">Dietary Tolerance</label>
            <select id="shake-diet-select" class="w-full bg-slate-950/80 border border-white/10 rounded-2xl px-4 py-3.5 text-white text-sm focus:outline-none focus:border-cyan-500 transition">
              <option value="standard" selected>Standard Whey & Dairy</option>
              <option value="vegan">100% Plant-Based Vegan Blend</option>
            </select>
          </div>

          <div class="bg-cyan-950/30 p-4 rounded-2xl border border-cyan-500/20 text-xs text-slate-300 leading-relaxed">
            <div class="flex items-center gap-2 font-bold text-cyan-400 mb-1">
              <i class="fa-solid fa-blender"></i> Pro Mixing Tip
            </div>
            Always pour your liquid base (water or milk) into the blender first before dropping your protein powder. This prevents powder from caking onto the bottom blades.
          </div>

          <button onclick="printPhysiquePlan()" class="w-full btn-outline-gold py-3 px-4 rounded-xl text-xs font-bold flex items-center justify-center gap-2">
            <i class="fa-solid fa-print"></i> Print / Save Recipe & Plan
          </button>
        </div>

        <!-- Recipe Display Card (8 cols) -->
        <div class="lg:col-span-8 glass-card rounded-3xl p-6 sm:p-8 border border-white/10 relative overflow-hidden">
          
          <div class="flex flex-wrap items-center justify-between gap-3 mb-3">
            <span class="pill-badge px-3 py-1 rounded-full bg-cyan-500/20 text-cyan-400 border border-cyan-500/30 text-[10px]">
              CHEF-TESTED FORMULA
            </span>
            <div class="flex items-center gap-2 text-xs text-slate-400">
              <i class="fa-regular fa-clock text-cyan-400"></i>
              <span>Optimal Timing: <strong id="shake-timing" class="text-white">Post-Workout</strong></span>
            </div>
          </div>

          <h3 id="shake-recipe-title" class="text-2xl sm:text-3xl font-black text-white mb-1">The Anabolic Mass Monster</h3>
          <p id="shake-goal-text" class="text-cyan-400 font-semibold text-xs sm:text-sm mb-6">Maximum Caloric Surplus & Dense Muscle Hypertrophy</p>

          <!-- Macro Pills -->
          <div class="grid grid-cols-4 gap-3 bg-slate-950/80 p-4 rounded-2xl border border-white/5 text-center mb-6">
            <div>
              <div class="text-[10px] font-bold text-slate-400 uppercase">Calories</div>
              <div id="shake-calories" class="text-base sm:text-lg font-black text-white font-mono mt-0.5">920 kcal</div>
            </div>
            <div>
              <div class="text-[10px] font-bold text-rose-400 uppercase">Protein</div>
              <div id="shake-protein" class="text-base sm:text-lg font-black text-rose-400 font-mono mt-0.5">68g</div>
            </div>
            <div>
              <div class="text-[10px] font-bold text-amber-400 uppercase">Carbs</div>
              <div id="shake-carbs" class="text-base sm:text-lg font-black text-amber-400 font-mono mt-0.5">110g</div>
            </div>
            <div>
              <div class="text-[10px] font-bold text-cyan-400 uppercase">Fats</div>
              <div id="shake-fats" class="text-base sm:text-lg font-black text-cyan-400 font-mono mt-0.5">22g</div>
            </div>
          </div>

          <!-- Ingredients List -->
          <div class="mb-6">
            <h4 class="text-xs font-bold text-slate-400 uppercase tracking-wider mb-3">Exact Ingredients & Measurements</h4>
            <ul id="shake-ingredients-list" class="space-y-1">
              <!-- Rendered via JS -->
            </ul>
          </div>

          <!-- Instructions -->
          <div class="bg-slate-900/80 p-4 rounded-2xl border border-white/5">
            <h4 class="text-xs font-bold text-amber-400 uppercase tracking-wider mb-1">Preparation Instructions</h4>
            <p id="shake-instructions" class="text-xs sm:text-sm text-slate-300 leading-relaxed">
              Blend on high speed for 45 seconds until silky smooth.
            </p>
          </div>

        </div>

      </div>

    </div>
  </section>

  <!-- ==========================================================================
       QUIZ MODAL (Interactive Assessment)
       ========================================================================== -->
  <div id="quiz-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 modal-backdrop">
    <div class="glass-card-static rounded-3xl p-6 sm:p-8 border border-white/10 w-full max-w-xl relative shadow-2xl">
      
      <!-- Close button -->
      <button id="close-quiz-btn" class="absolute top-5 right-5 w-8 h-8 rounded-full bg-slate-800 hover:bg-slate-700 text-slate-400 hover:text-white flex items-center justify-center text-sm transition">
        <i class="fa-solid fa-xmark"></i>
      </button>

      <!-- Quiz Step Container -->
      <div id="quiz-step-container">
        <!-- Rendered via renderQuizStep() in app.js -->
      </div>

    </div>
  </div>

  <!-- ==========================================================================
       FOOTER
       ========================================================================== -->
  <footer class="py-16 bg-[#04060a] border-t border-white/10 no-print text-slate-400 text-xs sm:text-sm">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      
      <div class="grid grid-cols-1 md:grid-cols-4 gap-8 mb-12">
        <div class="md:col-span-2">
          <div class="flex items-center gap-3 mb-4">
            <div class="w-10 h-10 rounded-xl bg-rose-600 flex items-center justify-center text-white">
              <i class="fa-solid fa-dumbbell"></i>
            </div>
            <span class="text-xl font-black tracking-tight text-white uppercase brand-font">
              BIG <span class="text-rose-500">BUSTS</span>
            </span>
          </div>
          <p class="text-xs text-slate-400 max-w-md leading-relaxed mb-4">
            Forging elite physiques through biometric intelligence, precision nutrition splits, and time-tested progressive overload. Built for those who refuse to remain average.
          </p>
          <div class="text-[11px] text-slate-400">
            © 2026 BIG BUSTS. All rights reserved. Always consult a healthcare physician before initiating extreme caloric deficits or heavy compound lifting programs.
          </div>
        </div>

        <div>
          <h4 class="text-xs font-bold text-white uppercase tracking-wider mb-4">Quick Navigation</h4>
          <ul class="space-y-2 text-xs">
            <li><a href="#bmi-calculator" class="hover:text-rose-400 transition">BMI Index Calculator</a></li>
            <li><a href="#roadmaps" class="hover:text-rose-400 transition">Body Archetype Roadmaps</a></li>
            <li><a href="#supplements" class="hover:text-rose-400 transition">Bodybuilding Supplements</a></li>
            <li><a href="#shake-builder" class="hover:text-rose-400 transition">Protein Shake Generator</a></li>
          </ul>
        </div>

        <div>
          <h4 class="text-xs font-bold text-white uppercase tracking-wider mb-4">Archetype Blueprints</h4>
          <ul class="space-y-2 text-xs">
            <li><a href="#roadmaps" onclick="switchArchetype('athletic')" class="hover:text-cyan-400 transition">Athletic Beast (10-13% BF)</a></li>
            <li><a href="#roadmaps" onclick="switchArchetype('aesthetic')" class="hover:text-amber-400 transition">Aesthetic V-Taper (8-10% BF)</a></li>
            <li><a href="#roadmaps" onclick="switchArchetype('bulky')" class="hover:text-rose-400 transition">Bulky Bearmode (15-18% BF)</a></li>
            <li><a href="#roadmaps" onclick="switchArchetype('lean')" class="hover:text-emerald-400 transition">Lean & Shredded (7-9% BF)</a></li>
          </ul>
        </div>
      </div>

      <div class="pt-8 border-t border-white/5 flex flex-col sm:flex-row items-center justify-between gap-4 text-center sm:text-left text-[11px] text-slate-400">
        <div>Crafted with relentless iron & scientific precision.</div>
        <div class="flex items-center gap-4">
          <a href="#" class="hover:text-white transition">Privacy Policy</a>
          <a href="#" class="hover:text-white transition">Terms of Service</a>
          <a href="#" class="hover:text-white transition">Biometric Disclaimer</a>
        </div>
      </div>

    </div>
  </footer>

  <!-- Scripts -->
  <script src="js/data.js"></script>
  <script src="js/app.js"></script>
</body>
</html>
