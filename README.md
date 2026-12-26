<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-title" content="Aura Studio" />
  <meta name="theme-color" content="#B88E28" />
  <title>Aura Studio — Mosaïque Italienne</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: { sans: ['Inter', 'system-ui', 'sans-serif'] },
          colors: {
            travertine: '#F7F2E9',
            cream: '#EFE8DC',
            sand: '#E6DCCE',
            espresso: '#2B2620',
            taupe: '#7A6B5D',
            brand: '#B88E28',
            'brand-dark': '#9E781E',
            'brand-soft': '#F6EFDB',
            gold: '#B88E28'
          }
        }
      }
    };
  </script>
  <style>
    :root {
      --bg-base: #F7F2E9;
      --border-sand: #E6DCCE;
      --brand: #B88E28;
      --brand-hover: #9E781E;
      --brand-soft: #F6EFDB;
      --gold: #B88E28;
      --espresso: #2B2620;
    }

    body {
      font-family: 'Inter', system-ui, sans-serif;
      background-color: #F7F2E9;
      color: var(--espresso);
      background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='96' height='96' viewBox='0 0 96 96'%3E%3Crect width='96' height='96' fill='%23E6DCCE'/%3E%3Cg stroke='%23E6DCCE' stroke-width='2'%3E%3Crect x='1' y='1' width='22' height='22' rx='2' fill='%23FFFFFF'/%3E%3Crect x='25' y='1' width='22' height='22' rx='2' fill='%23EFE8DC'/%3E%3Crect x='49' y='1' width='22' height='22' rx='2' fill='%23F6EFDB'/%3E%3Crect x='73' y='1' width='22' height='22' rx='2' fill='%23F7F2E9'/%3E%3Crect x='1' y='25' width='22' height='22' rx='2' fill='%23F6EFDB'/%3E%3Crect x='25' y='25' width='22' height='22' rx='2' fill='%23FFFFFF'/%3E%3Crect x='49' y='25' width='22' height='22' rx='2' fill='%23F7F2E9'/%3E%3Crect x='73' y='25' width='22' height='22' rx='2' fill='%23EFE8DC'/%3E%3Crect x='1' y='49' width='22' height='22' rx='2' fill='%23EFE8DC'/%3E%3Crect x='25' y='49' width='22' height='22' rx='2' fill='%23F3ECE0'/%3E%3Crect x='49' y='49' width='22' height='22' rx='2' fill='%23FFFFFF'/%3E%3Crect x='73' y='49' width='22' height='22' rx='2' fill='%23F6EFDB'/%3E%3Crect x='1' y='73' width='22' height='22' rx='2' fill='%23F7F2E9'/%3E%3Crect x='25' y='73' width='22' height='22' rx='2' fill='%23EFE8DC'/%3E%3Crect x='49' y='73' width='22' height='22' rx='2' fill='%23F6EFDB'/%3E%3Crect x='73' y='73' width='22' height='22' rx='2' fill='%23FFFFFF'/%3E%3C/g%3E%3C/svg%3E");
      background-size: 96px 96px;
      background-attachment: fixed;
    }

    .mosaic-bg-layer {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 0;
    }

    .mosaic-card {
      background: #FFFFFF;
      border: 1px solid #E6DCCE;
      box-shadow: 0 8px 24px rgba(44, 36, 30, 0.05), 0 1px 2px rgba(44, 36, 30, 0.04);
    }

    .mosaic-banner {
      background: #FFFFFF;
      border: 1px solid #E6DCCE;
      box-shadow: 0 10px 28px rgba(44, 36, 30, 0.06);
      position: relative;
      overflow: hidden;
    }

    .mosaic-banner::before {
      content: '';
      position: absolute;
      top: 0;
      left: 0;
      right: 0;
      height: 7px;
      pointer-events: none;
      background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='64' height='7' viewBox='0 0 64 7'%3E%3Crect width='64' height='7' fill='%23E6DCCE'/%3E%3Crect x='0' y='0' width='15' height='7' fill='%23B88E28'/%3E%3Crect x='16' y='0' width='15' height='7' fill='%23F7F2E9'/%3E%3Crect x='32' y='0' width='15' height='7' fill='%23D8BC73'/%3E%3Crect x='48' y='0' width='15' height='7' fill='%23FFFFFF'/%3E%3C/svg%3E");
      background-repeat: repeat-x;
    }

    .btn-primary {
      background-color: #B88E28;
      color: #FFFFFF;
      transition: background-color 0.2s ease, transform 0.12s ease;
    }
    .btn-primary:hover { background-color: #9E781E; }
    .btn-primary:active { transform: scale(0.98); }

    .btn-secondary {
      background-color: #F7F2E9;
      color: #2B2620;
      border: 1px solid #E6DCCE;
      transition: background-color 0.2s ease, border-color 0.2s ease;
    }
    .btn-secondary:hover { background-color: #F6EFDB; border-color: #B88E28; }

    .prayer-pill {
      background-color: #F3EDE2;
      color: #2B2620;
      border: 1px solid #E6DCCE;
      transition: background-color 0.22s ease, color 0.22s ease, border-color 0.22s ease, transform 0.12s ease;
    }
    .prayer-pill:hover { border-color: #B88E28; background-color: #F6EFDB; }
    .prayer-pill.prayed {
      background-color: #B88E28;
      color: #FFFFFF;
      border-color: #9E781E;
      box-shadow: 0 4px 12px rgba(184, 142, 40, 0.28);
    }

    .studio-input {
      background-color: #F7F2E9;
      border: 1px solid #E6DCCE;
      color: #2B2620;
    }
    .studio-input:focus {
      outline: none;
      background-color: #FFFFFF;
      border-color: #B88E28;
      box-shadow: 0 0 0 3px rgba(184, 142, 40, 0.16);
    }

    input[type="checkbox"] { accent-color: #B88E28; }

    .perspective-1000 { perspective: 1000px; }
    .flip-inner {
      transition: transform 0.55s cubic-bezier(0.4, 0.2, 0.2, 1);
      transform-style: preserve-3d;
      position: relative;
    }
    .flip-card.flipped .flip-inner { transform: rotateY(180deg); }
    .flip-face {
      backface-visibility: hidden;
      -webkit-backface-visibility: hidden;
    }
    .flip-back {
      transform: rotateY(180deg);
      position: absolute;
      inset: 0;
    }
  </style>
</head>
<body class="min-h-screen antialiased pb-24 sm:pb-24">
  <div class="mosaic-bg-layer" aria-hidden="true"></div>
  <div class="relative z-10 max-w-6xl mx-auto px-3 sm:px-6 py-4 sm:py-6 space-y-5">
    <header class="mosaic-banner rounded-3xl p-4 sm:p-6 pt-6 sm:pt-7">
      <div class="flex flex-col lg:flex-row lg:items-center lg:justify-between gap-4">
        <div class="space-y-2 max-w-2xl">
          <div class="flex items-center gap-2.5">
            <span class="inline-flex items-center justify-center w-9 h-9 rounded-2xl bg-brand-soft border border-sand">
              <svg width="20" height="20" viewBox="0 0 32 32" fill="none" aria-hidden="true">
                <circle cx="16" cy="16" r="5" fill="#B88E28"/>
                <path d="M16 3v4M16 25v4M3 16h4M25 16h4M6.8 6.8l2.8 2.8M22.4 22.4l2.8 2.8M25.2 6.8l-2.8 2.8M9.6 22.4l-2.8 2.8" stroke="#9E781E" stroke-width="2" stroke-linecap="round"/>
              </svg>
            </span>
            <h1 class="text-xl sm:text-2xl font-bold tracking-tight text-espresso">Aura Studio</h1>
            <span class="text-xs font-semibold px-2.5 py-0.5 rounded-full bg-brand-soft border border-sand text-gold">Mosaïque Claire</span>
          </div>
          <div class="flex flex-wrap items-center gap-2">
            <p id="dailyQuote" class="text-sm sm:text-base italic font-medium text-brand-dark">“I can do this all day.”</p>
            <button id="newQuoteBtn" type="button" class="btn-secondary text-xs font-medium px-2.5 py-1 rounded-xl">New quote</button>
          </div>
        </div>

        <div class="flex flex-wrap items-center gap-2 sm:gap-3 text-xs sm:text-sm">
          <div class="px-3 py-2 rounded-2xl bg-travertine border border-sand">
            <div class="text-[11px] uppercase tracking-wide text-taupe font-semibold">Date</div>
            <div id="liveDate" class="font-semibold text-espresso capitalize">—</div>
          </div>
          <div class="px-3 py-2 rounded-2xl bg-travertine border border-sand">
            <div class="text-[11px] uppercase tracking-wide text-taupe font-semibold">Heure</div>
            <div id="liveClock" class="font-semibold text-espresso tabular-nums">—:—:—</div>
          </div>
          <div class="px-3 py-2 rounded-2xl bg-travertine border border-sand">
            <div class="text-[11px] uppercase tracking-wide text-taupe font-semibold">Machelen</div>
            <div id="liveTemp" class="font-semibold text-espresso">—°C</div>
          </div>
        </div>
      </div>
    </header>

    <div id="toast" class="hidden fixed bottom-24 right-5 z-50 px-4 py-2.5 rounded-2xl bg-brand text-white text-sm font-medium shadow-lg"></div>

    <main id="appMain" class="space-y-5"></main>

    <footer class="pt-4 pb-4 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-taupe">
      <span>Aura Studio · Sauvegarde locale automatique (hors-ligne)</span>
      <button id="resetDemoBtn" type="button" class="underline hover:text-brand font-medium">Réinitialiser la démo</button>
    </footer>
  </div>

  <nav id="mainNav" class="fixed bottom-0 inset-x-0 z-50 bg-white/95 backdrop-blur border-t border-sand shadow-[0_-6px_24px_rgba(43,38,32,0.06)] px-2 py-2" aria-label="Navigation principale">
    <div class="max-w-4xl mx-auto flex items-center justify-start sm:justify-center gap-1.5 overflow-x-auto no-scrollbar">
      <button type="button" data-tab="today" class="nav-tab shrink-0 px-3 sm:px-3.5 py-2.5 rounded-xl text-xs sm:text-sm font-semibold transition">Ma journée</button>
      <button type="button" data-tab="uni" class="nav-tab shrink-0 px-3 sm:px-3.5 py-2.5 rounded-xl text-xs sm:text-sm font-semibold transition">Université</button>
      <button type="button" data-tab="revisions" class="nav-tab shrink-0 px-3 sm:px-3.5 py-2.5 rounded-xl text-xs sm:text-sm font-semibold transition">Révisions</button>
      <button type="button" data-tab="mistakes" class="nav-tab shrink-0 px-3 sm:px-3.5 py-2.5 rounded-xl text-xs sm:text-sm font-semibold transition">Fautes</button>
      <button type="button" data-tab="pomodoro" class="nav-tab shrink-0 px-3 sm:px-3.5 py-2.5 rounded-xl text-xs sm:text-sm font-semibold transition">Pomodoro</button>
      <button type="button" data-tab="budget" class="nav-tab shrink-0 px-3 sm:px-3.5 py-2.5 rounded-xl text-xs sm:text-sm font-semibold transition">Budget</button>
      <button type="button" data-tab="personal" class="nav-tab shrink-0 px-3 sm:px-3.5 py-2.5 rounded-xl text-xs sm:text-sm font-semibold transition">Vie perso</button>
    </div>
  </nav>

  <script>
    (function () {
      'use strict';

      const STORAGE_KEY = 'aura_studio_v5_gold';
      const DAYS = ['L', 'M', 'M', 'J', 'V', 'S', 'D'];
      const WEEK_DAYS = ['Lundi', 'Mardi', 'Mercredi', 'Jeudi', 'Vendredi', 'Samedi', 'Dimanche'];
      const MARVEL_QUOTES = [
        '“I can do this all day.” — Steve Rogers',
        '“Part of the journey is the end.” — Tony Stark',
        '“Proof that Tony Stark has a heart.” — Pepper Potts',
        '“With great power comes great responsibility.” — Peter Parker',
        '“I am Iron Man.” — Tony Stark',
        '“We are Groot.” — Groot',
        '“Wakanda Forever.” — T’Challa',
        '“It’s not about how much we lost. It’s about how much we have left.” — Tony Stark'
      ];

      const getIsoWeekKey = (date = new Date()) => {
        const d = new Date(Date.UTC(date.getFullYear(), date.getMonth(), date.getDate()));
        const dayNum = d.getUTCDay() || 7;
        d.setUTCDate(d.getUTCDate() + 4 - dayNum);
        const yearStart = new Date(Date.UTC(d.getUTCFullYear(), 0, 1));
        const weekNo = Math.ceil((((d - yearStart) / 86400000) + 1) / 7);
        return `${d.getUTCFullYear()}-W${String(weekNo).padStart(2, '0')}`;
      };

      const createEmptyWeekDays = () => ({
        Lundi: [], Mardi: [], Mercredi: [], Jeudi: [], Vendredi: [], Samedi: [], Dimanche: []
      });

      const safeGet = () => {
        try {
          const raw = window.localStorage.getItem(STORAGE_KEY);
          return raw ? JSON.parse(raw) : null;
        } catch (e) {
          return null;
        }
      };

      const safeSet = (data) => {
        try {
          window.localStorage.setItem(STORAGE_KEY, JSON.stringify(data));
        } catch (e) {}
      };

      const uid = () => 'id_' + Math.random().toString(36).slice(2, 9);
      const escapeHtml = (str) => String(str || '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#39;');

      const shuffleArray = (arr) => {
        const copy = arr.slice();
        for (let i = copy.length - 1; i > 0; i--) {
          const j = Math.floor(Math.random() * (i + 1));
          const tmp = copy[i];
          copy[i] = copy[j];
          copy[j] = tmp;
        }
        return copy;
      };

      const playChime = () => {
        try {
          const Ctx = window.AudioContext || window.webkitAudioContext;
          if (!Ctx) return;
          const ctx = new Ctx();
          const osc = ctx.createOscillator();
          const gain = ctx.createGain();
          osc.type = 'sine';
          osc.frequency.setValueAtTime(587.33, ctx.currentTime);
          osc.frequency.exponentialRampToValueAtTime(880, ctx.currentTime + 0.18);
          gain.gain.setValueAtTime(0.08, ctx.currentTime);
          gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.6);
          osc.connect(gain);
          gain.connect(ctx.destination);
          osc.start();
          osc.stop(ctx.currentTime + 0.62);
        } catch (e) {}
      };

      const createDefaultState = () => ({
        activeTab: 'today',
        quoteIndex: Math.floor(Date.now() / 86400000) % MARVEL_QUOTES.length,
        habits: [
          { id: 'h1', name: 'Réveil 6h', days: [true, true, false, true, true, false, false] },
          { id: 'h2', name: 'Boire 1,5 L d’eau', days: [true, true, true, true, false, false, false] },
          { id: 'h3', name: 'Vitamines / Comprimés', days: [true, true, true, false, true, false, false] },
          { id: 'h4', name: 'Marche / Sortir', days: [false, true, true, false, true, false, false] }
        ],
        weeklyTodo: {
          weekKey: getIsoWeekKey(),
          showHistory: false,
          days: createEmptyWeekDays(),
          history: []
        },
        religion: {
          prayers: [
            { id: 'p1', name: 'Fajr', done: true },
            { id: 'p2', name: 'Dhuhr', done: true },
            { id: 'p3', name: 'Asr', done: false },
            { id: 'p4', name: 'Maghrib', done: false },
            { id: 'p5', name: 'Isha', done: false }
          ],
          quran: false,
          learning: false,
          custom: [
            { id: 'rc1', name: 'Dhikr du matin', done: true }
          ]
        },
        timeBlocks: [
          { id: 'tb1', time: '08:30 – 10:30', title: 'Chimie générale (CM)', locked: true },
          { id: 'tb2', time: '10:45 – 12:15', title: 'Créneau libre — Réviser Ch. 1', locked: false },
          { id: 'tb3', time: '14:00 – 16:00', title: 'TP Biologie moléculaire', locked: true },
          { id: 'tb4', time: '17:00 – 18:30', title: 'Exercices Mathématiques 1', locked: false }
        ],
        courses: [
          {
            id: 'chim-gen',
            name: 'Chimie générale',
            chapters: [
              { id: 'ch1', title: 'Chapitre 1 : Atomistique', prof: 'Structure de l’atome, orbitales s, p, d.', notes: 'Revoir les nombres quantiques n, l, m, s.', exercises: 'Série 1 : ex 1 à 5.', tp: 'TP1 : Mesures de densité et incertitudes.' },
              { id: 'ch2', title: 'Chapitre 2 : Liaisons chimiques', prof: 'Structures de Lewis, géométrie VSEPR.', notes: 'Comparer liaisons ioniques et covalentes.', exercises: 'Dessiner H2O, CO2, NH3.', tp: 'Aucun TP cette semaine.' }
            ]
          },
          {
            id: 'chim-org',
            name: 'Chimie organique',
            chapters: [
              { id: 'ch1', title: 'Chapitre 1 : Nomenclature', prof: 'Alcanes, alcènes, groupes fonctionnels.', notes: 'Priorité des fonctions principales.', exercises: 'Nommer 10 molécules ramifiées.', tp: 'Préparation sécurité laboratoire.' }
            ]
          },
          {
            id: 'bio-gen',
            name: 'Biologie générale',
            chapters: [
              { id: 'ch1', title: 'Chapitre 1 : La cellule', prof: 'Procaryotes vs eucaryotes, organites.', notes: 'Schéma mitochondrie et réticulum.', exercises: 'QCM chapitre 1.', tp: 'Observation microscope optique.' }
            ]
          },
          {
            id: 'bio-mol',
            name: 'Biologie moléculaire',
            chapters: [
              { id: 'ch1', title: 'Chapitre 1 : Structure de l’ADN', prof: 'Double hélice, bases azotées, antiparallélisme.', notes: 'Liaisons hydrogène : A-T (2), G-C (3).', exercises: 'Calcul de pourcentage de bases.', tp: 'Extraction d’ADN simple.' }
            ]
          },
          {
            id: 'math-1',
            name: 'Mathématiques 1',
            chapters: [
              { id: 'ch1', title: 'Chapitre 1 : Fonctions & limites', prof: 'Continuité, théorème des valeurs intermédiaires.', notes: 'Maîtriser les formes indéterminées.', exercises: 'Feuille d’exercices 1.', tp: 'N/A' }
            ]
          },
          {
            id: 'math-2',
            name: 'Mathématiques 2',
            chapters: [
              { id: 'ch1', title: 'Chapitre 1 : Matrices & systèmes', prof: 'Pivot de Gauss, déterminant, inverse.', notes: 'Vérifier les conditions d’inversibilité.', exercises: 'Résoudre 4 systèmes linéaires.', tp: 'N/A' }
            ]
          }
        ],
        selectedCourseId: 'chim-gen',
        selectedChapterId: 'ch1',
        courseSubtab: 'notes',
        icsLink: '',
        deadlines: [
          { id: 'd1', courseId: 'chim-gen', text: 'Rapport TP1 Chimie générale', due: '2026-12-30', done: false },
          { id: 'd2', courseId: 'math-1', text: 'Devoir Fonctions & Limites', due: '2027-01-04', done: false }
        ],
        studyPlan: [
          { id: 'sp1', courseId: 'bio-mol', text: 'Relire Chapitre 1 ADN + faire 5 flashcards', done: false },
          { id: 'sp2', courseId: 'chim-org', text: 'S’entraîner sur la nomenclature (20 min)', done: false }
        ],
        revisions: {
          filterCourse: 'ALL',
          mode: 'flashcards',
          orderIds: [],
          index: 0,
          flipped: false,
          selectedQuizOpt: null
        },
        cards: [
          {
            id: 'c1',
            courseId: 'chim-gen',
            front: 'Quels sont les 4 nombres quantiques ?',
            back: 'n (principal), l (azimutal), m (magnétique), s (spin).',
            level: 1,
            fails: 0,
            quizOptions: ['n, l, m, s', 'p, v, n, t', 'a, b, c, d', 'x, y, z, t'],
            quizAnswer: 0,
            openQuestion: 'Explique le rôle de chaque nombre quantique pour décrire une orbitale.',
            criteria: ['Cite n (énergie/couche)', 'Cite l (forme de l’orbitale)', 'Cite m (orientation)', 'Cite s (spin ±1/2)']
          },
          {
            id: 'c2',
            courseId: 'bio-mol',
            front: 'Combien de liaisons hydrogène relient G et C ?',
            back: '3 liaisons hydrogène (contre 2 entre A et T).',
            level: 2,
            fails: 0,
            quizOptions: ['1 liaison', '2 liaisons', '3 liaisons', '4 liaisons'],
            quizAnswer: 2,
            openQuestion: 'Pourquoi un ADN riche en G-C est-il plus stable thermiquement ?',
            criteria: ['Mentionne les 3 liaisons H entre G et C', 'Compare avec les 2 liaisons A-T', 'Relie à la température de fusion']
          },
          {
            id: 'c3',
            courseId: 'math-1',
            front: 'Quelle est la dérivée de ln(x) ?',
            back: '1 / x (pour x > 0).',
            level: 1,
            fails: 0,
            quizOptions: ['x', '1/x', 'e^x', '-1/x'],
            quizAnswer: 1,
            openQuestion: 'Quel est le domaine de définition de ln(x) et pourquoi ?',
            criteria: ['Indique x > 0', 'Mentionne l’asymptote verticale en 0']
          },
          {
            id: 'c4',
            courseId: 'chim-org',
            front: 'Quelle est la formule générale des alcanes acycliques ?',
            back: 'CnH(2n+2).',
            level: 1,
            fails: 0,
            quizOptions: ['CnH2n', 'CnH(2n+2)', 'CnH(2n-2)', 'CnHn'],
            quizAnswer: 1,
            openQuestion: 'Donne la différence structurale entre un alcane et un alcène.',
            criteria: ['Alcane : liaisons simples uniquement', 'Alcène : au moins une double liaison C=C']
          }
        ],
        mistakes: [
          { id: 'm1', cardId: 'c2', courseId: 'bio-mol', question: 'Combien de liaisons hydrogène relient G et C ?', count: 2, note: 'Confondu avec A-T la première fois.' }
        ],
        mistakeFilter: 'ALL',
        pomodoro: {
          focusMin: 25,
          breakMin: 5,
          targetCycles: 4,
          completedCycles: 1,
          phase: 'focus',
          durationSec: 25 * 60,
          remainingSec: 25 * 60,
          courseId: 'chim-gen'
        },
        monthlyBudget: 650,
        savingsGoal: 120,
        buyCheckResult: null,
        wishlist: [
          { id: 'w1', name: 'Nouveau casque audio', price: 79, status: 'saved' },
          { id: 'w2', name: 'Sac à dos université beige', price: 45, status: 'pending' }
        ],
        budget: [
          { id: 'b1', label: 'Bourse / Job étudiant', amount: 650, type: 'income', category: 'Revenus' },
          { id: 'b2', label: 'Courses alimentaires', amount: 85, type: 'expense', category: 'Alimentation' },
          { id: 'b3', label: 'Syllabus & papeterie', amount: 34, type: 'expense', category: 'Études' },
          { id: 'b4', label: 'Café campus', amount: 12, type: 'expense', category: 'Sorties' }
        ],
        personal: {
          marvelTab: 'Phase 1',
          marvelMovies: [
            { id: 'mv1', title: 'Iron Man (2008)', phase: 'Phase 1', watched: true },
            { id: 'mv2', title: 'The Incredible Hulk (2008)', phase: 'Phase 1', watched: false },
            { id: 'mv3', title: 'Iron Man 2 (2010)', phase: 'Phase 1', watched: true },
            { id: 'mv4', title: 'Thor (2011)', phase: 'Phase 1', watched: false },
            { id: 'mv5', title: 'Captain America: The First Avenger (2011)', phase: 'Phase 1', watched: true },
            { id: 'mv6', title: 'The Avengers (2012)', phase: 'Phase 1', watched: true },
            { id: 'mv7', title: 'Iron Man 3 (2013)', phase: 'Phase 2', watched: false },
            { id: 'mv8', title: 'Thor: The Dark World (2013)', phase: 'Phase 2', watched: false },
            { id: 'mv9', title: 'Captain America: The Winter Soldier (2014)', phase: 'Phase 2', watched: true },
            { id: 'mv10', title: 'Guardians of the Galaxy (2014)', phase: 'Phase 2', watched: false },
            { id: 'mv11', title: 'Avengers: Age of Ultron (2015)', phase: 'Phase 2', watched: false },
            { id: 'mv12', title: 'Ant-Man (2015)', phase: 'Phase 2', watched: false },
            { id: 'mv13', title: 'Captain America: Civil War (2016)', phase: 'Phase 3', watched: false },
            { id: 'mv14', title: 'Doctor Strange (2016)', phase: 'Phase 3', watched: false },
            { id: 'mv15', title: 'Guardians of the Galaxy Vol. 2 (2017)', phase: 'Phase 3', watched: false },
            { id: 'mv16', title: 'Spider-Man: Homecoming (2017)', phase: 'Phase 3', watched: false },
            { id: 'mv17', title: 'Thor: Ragnarok (2017)', phase: 'Phase 3', watched: false },
            { id: 'mv18', title: 'Black Panther (2018)', phase: 'Phase 3', watched: false },
            { id: 'mv19', title: 'Avengers: Infinity War (2018)', phase: 'Phase 3', watched: false },
            { id: 'mv20', title: 'Ant-Man and the Wasp (2018)', phase: 'Phase 3', watched: false },
            { id: 'mv21', title: 'Captain Marvel (2019)', phase: 'Phase 3', watched: false },
            { id: 'mv22', title: 'Avengers: Endgame (2019)', phase: 'Phase 3', watched: false },
            { id: 'mv23', title: 'Spider-Man: Far From Home (2019)', phase: 'Phase 3', watched: false },
            { id: 'mv24', title: 'Black Widow (2021)', phase: 'Phase 4', watched: false },
            { id: 'mv25', title: 'Shang-Chi and the Legend of the Ten Rings (2021)', phase: 'Phase 4', watched: false },
            { id: 'mv26', title: 'Eternals (2021)', phase: 'Phase 4', watched: false },
            { id: 'mv27', title: 'Spider-Man: No Way Home (2021)', phase: 'Phase 4', watched: false },
            { id: 'mv28', title: 'Doctor Strange in the Multiverse of Madness (2022)', phase: 'Phase 4', watched: false },
            { id: 'mv29', title: 'Thor: Love and Thunder (2022)', phase: 'Phase 4', watched: false },
            { id: 'mv30', title: 'Black Panther: Wakanda Forever (2022)', phase: 'Phase 4', watched: false },
            { id: 'mv31', title: 'Ant-Man and the Wasp: Quantumania (2023)', phase: 'Phase 5', watched: false },
            { id: 'mv32', title: 'Guardians of the Galaxy Vol. 3 (2023)', phase: 'Phase 5', watched: false },
            { id: 'mv33', title: 'The Marvels (2023)', phase: 'Phase 5', watched: false },
            { id: 'mv34', title: 'Deadpool & Wolverine (2024)', phase: 'Phase 5', watched: false },
            { id: 'mv35', title: 'Captain America: Brave New World (2025)', phase: 'Phase 5', watched: false },
            { id: 'mv36', title: 'Thunderbolts* (2025)', phase: 'Phase 5', watched: false },
            { id: 'mv37', title: 'The Fantastic Four: First Steps (2025)', phase: 'Phase 6', watched: false },
            { id: 'mv38', title: 'Spider-Man: Brand New Day (2026)', phase: 'Phase 6', watched: false },
            { id: 'mv39', title: 'Avengers: Doomsday (2026)', phase: 'Phase 6', watched: false },
            { id: 'mv40', title: 'Avengers: Secret Wars (2027)', phase: 'Phase 6', watched: false },
            { id: 'xm1', title: 'X-Men (2000)', phase: 'X-Men', watched: false },
            { id: 'xm2', title: 'X2 (2003)', phase: 'X-Men', watched: false },
            { id: 'xm3', title: 'X-Men: The Last Stand (2006)', phase: 'X-Men', watched: false },
            { id: 'xm4', title: 'X-Men Origins: Wolverine (2009)', phase: 'X-Men', watched: false },
            { id: 'xm5', title: 'X-Men: First Class (2011)', phase: 'X-Men', watched: false },
            { id: 'xm6', title: 'The Wolverine (2013)', phase: 'X-Men', watched: false },
            { id: 'xm7', title: 'X-Men: Days of Future Past (2014)', phase: 'X-Men', watched: false },
            { id: 'xm8', title: 'Deadpool (2016)', phase: 'X-Men', watched: false },
            { id: 'xm9', title: 'X-Men: Apocalypse (2016)', phase: 'X-Men', watched: false },
            { id: 'xm10', title: 'Logan (2017)', phase: 'X-Men', watched: false },
            { id: 'xm11', title: 'Deadpool 2 (2018)', phase: 'X-Men', watched: false },
            { id: 'xm12', title: 'Dark Phoenix (2019)', phase: 'X-Men', watched: false },
            { id: 'xm13', title: 'The New Mutants (2020)', phase: 'X-Men', watched: false }
          ],
          marvelQuotes: [
            '“I love you 3000.” — Morgan & Tony Stark',
            '“Higher, further, faster, baby.” — Carol Danvers'
          ],
          marvelNotes: 'Timeline rewatch idea: start with Captain America: The First Avenger, then Iron Man.',
          books: [
            { id: 'bk1', title: 'Atomic Habits', author: 'James Clear', status: 'En cours' },
            { id: 'bk2', title: 'Le Petit Prince', author: 'Antoine de Saint-Exupéry', status: 'Lu' }
          ],
          crochet: [
            { id: 'cr1', title: 'Écharpe beige chunky', progress: '40%' },
            { id: 'cr2', title: 'Granny squares sac', progress: 'En projet' }
          ]
        }
      });

      const ensureWeeklyTodo = (s) => {
        if (!s.weeklyTodo) {
          s.weeklyTodo = {
            weekKey: getIsoWeekKey(),
            showHistory: false,
            days: createEmptyWeekDays(),
            history: []
          };
        }
        const currentWeek = getIsoWeekKey();
        if (s.weeklyTodo.weekKey !== currentWeek) {
          const hasTasks = WEEK_DAYS.some((d) => (s.weeklyTodo.days[d] || []).length > 0);
          if (hasTasks) {
            s.weeklyTodo.history = [
              {
                id: uid(),
                weekKey: s.weeklyTodo.weekKey,
                archivedAt: new Date().toLocaleDateString('fr-BE'),
                days: JSON.parse(JSON.stringify(s.weeklyTodo.days))
              },
              ...(s.weeklyTodo.history || [])
            ].slice(0, 16);
          }
          s.weeklyTodo.weekKey = currentWeek;
          s.weeklyTodo.days = createEmptyWeekDays();
        }
        WEEK_DAYS.forEach((d) => {
          if (!Array.isArray(s.weeklyTodo.days[d])) s.weeklyTodo.days[d] = [];
        });
      };

      let state = safeGet() || createDefaultState();
      ensureWeeklyTodo(state);
      if (!state.revisions.orderIds || state.revisions.orderIds.length === 0) {
        state.revisions.orderIds = shuffleArray(state.cards.map((c) => c.id));
      }

      let pomoInterval = null;
      const save = () => safeSet(state);

      const toast = (msg) => {
        const el = document.getElementById('toast');
        if (!el) return;
        el.textContent = msg;
        el.classList.remove('hidden');
        clearTimeout(toast._t);
        toast._t = setTimeout(() => el.classList.add('hidden'), 2400);
      };

      const updateClock = () => {
        const now = new Date();
        const dateEl = document.getElementById('liveDate');
        const clockEl = document.getElementById('liveClock');
        if (dateEl) {
          dateEl.textContent = now.toLocaleDateString('fr-BE', { weekday: 'long', day: 'numeric', month: 'long', year: 'numeric' });
        }
        if (clockEl) {
          clockEl.textContent = now.toLocaleTimeString('fr-BE', { hour: '2-digit', minute: '2-digit', second: '2-digit' });
        }
      };

      const fetchTemp = () => {
        const el = document.getElementById('liveTemp');
        if (!el || !window.fetch) return;
        fetch('https://api.open-meteo.com/v1/forecast?latitude=50.9167&longitude=4.4333&current=temperature_2m')
          .then((r) => r.json())
          .then((d) => {
            if (d && d.current && typeof d.current.temperature_2m === 'number') {
              el.textContent = Math.round(d.current.temperature_2m) + '°C';
            }
          })
          .catch(() => { el.textContent = '—°C'; });
      };

      const renderHeaderQuote = () => {
        const qEl = document.getElementById('dailyQuote');
        if (qEl) qEl.textContent = MARVEL_QUOTES[state.quoteIndex % MARVEL_QUOTES.length];
      };

      const updateNavStyles = () => {
        document.querySelectorAll('.nav-tab').forEach((btn) => {
          const active = btn.dataset.tab === state.activeTab;
          btn.className = active
            ? 'nav-tab shrink-0 px-3 sm:px-3.5 py-2.5 rounded-xl text-xs sm:text-sm font-semibold transition btn-primary shadow-sm'
            : 'nav-tab shrink-0 px-3 sm:px-3.5 py-2.5 rounded-xl text-xs sm:text-sm font-semibold transition text-espresso hover:bg-brand-soft';
        });
      };

      const getCourseName = (id) => {
        const c = state.courses.find((x) => x.id === id);
        return c ? c.name : 'Cours';
      };

      const renderWeeklyTodoSection = () => {
        const wt = state.weeklyTodo;
        const totalTasks = WEEK_DAYS.reduce((sum, d) => sum + (wt.days[d] || []).length, 0);
        const doneTasks = WEEK_DAYS.reduce((sum, d) => sum + (wt.days[d] || []).filter((t) => t.done).length, 0);

        const dayCards = WEEK_DAYS.map((day) => {
          const tasks = wt.days[day] || [];
          return `
            <div class="p-3 rounded-2xl bg-travertine border border-sand flex flex-col gap-2.5">
              <div class="flex items-center justify-between">
                <span class="text-xs font-bold uppercase tracking-wide text-gold">${day}</span>
                <span class="text-[11px] font-semibold text-taupe">${tasks.filter((t) => t.done).length}/${tasks.length}</span>
              </div>
              <form data-action="add-week-task" data-day="${day}" class="flex gap-1.5">
                <input type="text" placeholder="Ajouter..." class="studio-input flex-1 min-w-0 rounded-xl px-2.5 py-1.5 text-xs" required />
                <button type="submit" class="btn-primary px-2.5 py-1.5 rounded-xl text-xs font-bold">+</button>
              </form>
              <div class="space-y-1.5">
                ${tasks.length === 0 ? `<p class="text-[11px] text-taupe italic">Rien de prévu</p>` : tasks.map((t) => `
                  <div class="flex items-center justify-between gap-1.5 p-2 rounded-xl bg-white border border-sand/80">
                    <label class="flex items-center gap-2 cursor-pointer text-xs min-w-0 flex-1">
                      <input type="checkbox" ${t.done ? 'checked' : ''} data-action="toggle-week-task" data-day="${day}" data-id="${t.id}" class="w-3.5 h-3.5 shrink-0" />
                      <span class="truncate ${t.done ? 'line-through text-taupe' : 'text-espresso font-medium'}">${escapeHtml(t.text)}</span>
                    </label>
                    <button type="button" data-action="del-week-task" data-day="${day}" data-id="${t.id}" class="text-[11px] text-taupe hover:text-brand shrink-0">✕</button>
                  </div>
                `).join('')}
              </div>
            </div>
          `;
        }).join('');

        const historyHtml = !wt.showHistory ? '' : `
          <div class="pt-4 border-t border-sand space-y-2.5">
            <h3 class="text-sm font-bold text-espresso">Historique des semaines</h3>
            ${wt.history.length === 0
              ? `<p class="text-xs text-taupe">Aucune semaine archivée pour le moment. Les semaines passées s’enregistrent ici automatiquement.</p>`
              : wt.history.map((h) => `
                <details class="p-3 rounded-2xl bg-cream border border-sand">
                  <summary class="text-xs font-bold text-espresso cursor-pointer">
                    ${escapeHtml(h.weekKey)} · Archivée le ${escapeHtml(h.archivedAt)}
                  </summary>
                  <div class="mt-2.5 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-2">
                    ${WEEK_DAYS.map((d) => {
                      const items = (h.days && h.days[d]) || [];
                      return `
                        <div class="p-2 rounded-xl bg-white border border-sand text-xs">
                          <div class="font-bold text-gold mb-1">${d}</div>
                          ${items.length === 0 ? `<div class="text-taupe italic">—</div>` : items.map((it) => `
                            <div class="${it.done ? 'line-through text-taupe' : 'text-espresso'}">• ${escapeHtml(it.text)}</div>
                          `).join('')}
                        </div>
                      `;
                    }).join('')}
                  </div>
                </details>
              `).join('')}
          </div>
        `;

        return `
          <section class="mosaic-card rounded-3xl p-5 lg:col-span-3 space-y-4">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <div>
                <h2 class="text-lg font-bold text-espresso">To-do list de la semaine (Lundi → Dimanche)</h2>
                <p class="text-xs text-taupe">Semaine ${escapeHtml(wt.weekKey)} · Reset auto chaque semaine + archivage dans l’historique (${doneTasks}/${totalTasks} faites).</p>
              </div>
              <div class="flex flex-wrap gap-2">
                <button type="button" data-action="archive-week-now" class="btn-secondary px-3 py-1.5 rounded-xl text-xs font-semibold">Archiver la semaine</button>
                <button type="button" data-action="toggle-week-history" class="btn-primary px-3.5 py-1.5 rounded-xl text-xs font-semibold">
                  ${wt.showHistory ? 'Masquer l’historique' : `Historique (${wt.history.length})`}
                </button>
              </div>
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 xl:grid-cols-7 gap-2.5">${dayCards}</div>
            ${historyHtml}
          </section>
        `;
      };

      const renderToday = () => {
        let checkedTotal = 0;
        let maxTotal = state.habits.length * 7;
        state.habits.forEach((h) => h.days.forEach((d) => { if (d) checkedTotal++; }));
        const pct = maxTotal > 0 ? Math.round((checkedTotal / maxTotal) * 100) : 0;

        const habitRows = state.habits.map((h) => `
          <tr class="border-t border-sand/70">
            <td class="py-2.5 pr-2 text-sm font-medium text-espresso">${escapeHtml(h.name)}</td>
            ${h.days.map((done, idx) => `
              <td class="py-2.5 text-center">
                <input type="checkbox" ${done ? 'checked' : ''} data-action="toggle-habit" data-id="${h.id}" data-day="${idx}" class="w-4 h-4 cursor-pointer" />
              </td>
            `).join('')}
            <td class="py-2.5 pl-2 text-right">
              <button type="button" data-action="del-habit" data-id="${h.id}" class="text-xs text-taupe hover:text-brand">✕</button>
            </td>
          </tr>
        `).join('');

        const prayerItems = state.religion.prayers.map((p) => `
          <button type="button" data-action="toggle-prayer" data-id="${p.id}" class="prayer-pill ${p.done ? 'prayed' : ''} w-full px-3.5 py-3 rounded-2xl text-sm font-semibold flex items-center justify-between cursor-pointer">
            <span>${escapeHtml(p.name)}</span>
            <span class="text-xs font-bold">${p.done ? 'Priée ✓' : 'À prier'}</span>
          </button>
        `).join('');

        const customRelItems = state.religion.custom.map((item) => `
          <div class="flex items-center justify-between p-2 rounded-xl bg-travertine border border-sand">
            <label class="flex items-center gap-2 cursor-pointer text-sm">
              <input type="checkbox" ${item.done ? 'checked' : ''} data-action="toggle-rel-custom" data-id="${item.id}" class="w-4 h-4" />
              <span>${escapeHtml(item.name)}</span>
            </label>
            <button type="button" data-action="del-rel-custom" data-id="${item.id}" class="text-xs text-taupe hover:text-brand">✕</button>
          </div>
        `).join('');

        const blockItems = state.timeBlocks.map((b) => `
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 p-3 rounded-2xl border ${b.locked ? 'bg-cream border-sand' : 'bg-white border-sand'}">
            <div>
              <div class="text-xs font-semibold text-gold">${escapeHtml(b.time)}</div>
              <div class="text-sm font-medium text-espresso">${escapeHtml(b.title)}</div>
            </div>
            <div class="flex items-center gap-2">
              <button type="button" data-action="toggle-lock" data-id="${b.id}" class="btn-secondary text-xs px-2.5 py-1 rounded-xl font-medium">
                ${b.locked ? '🔒 Verrouillé' : '🔓 Libre'}
              </button>
              <button type="button" data-action="del-block" data-id="${b.id}" class="text-xs text-taupe hover:text-brand px-1">✕</button>
            </div>
          </div>
        `).join('');

        return `
          <div class="grid grid-cols-1 lg:grid-cols-3 gap-5">
            <section class="mosaic-card rounded-3xl p-5 lg:col-span-2 space-y-4">
              <div class="flex flex-wrap items-center justify-between gap-2">
                <div>
                  <h2 class="text-lg font-bold text-espresso">Habit Tracker (Semaine)</h2>
                  <p class="text-xs text-taupe">Coche tes habitudes jour après jour.</p>
                </div>
                <span class="px-3 py-1 rounded-full bg-cream border border-sand text-sm font-bold text-brand">${pct}%</span>
              </div>
              <div class="w-full h-2.5 rounded-full bg-cream overflow-hidden">
                <div class="h-full bg-brand rounded-full transition-all" style="width:${pct}%"></div>
              </div>
              <div class="overflow-x-auto">
                <table class="w-full min-w-[420px]">
                  <thead>
                    <tr class="text-xs text-taupe">
                      <th class="text-left pb-2 font-semibold">Habitude</th>
                      ${DAYS.map((d) => `<th class="pb-2 font-semibold text-center">${d}</th>`).join('')}
                      <th class="pb-2"></th>
                    </tr>
                  </thead>
                  <tbody>${habitRows}</tbody>
                </table>
              </div>
              <form id="addHabitForm" class="flex gap-2">
                <input id="newHabitInput" type="text" placeholder="Nouvelle habitude..." class="studio-input flex-1 rounded-xl px-3 py-2 text-sm" required />
                <button type="submit" class="btn-primary px-4 py-2 rounded-xl text-sm font-semibold">Ajouter</button>
              </form>
            </section>

            <section class="mosaic-card rounded-3xl p-5 space-y-4">
              <div>
                <h2 class="text-lg font-bold text-espresso">Religion</h2>
                <p class="text-xs text-taupe">Clique sur une prière quand elle est accomplie.</p>
              </div>
              <div class="grid grid-cols-1 gap-2">${prayerItems}</div>
              <div class="pt-3 border-t border-sand space-y-2">
                <div class="text-xs font-bold text-taupe uppercase">Autres objectifs religieux</div>
                <label class="flex items-center gap-2.5 text-sm font-medium cursor-pointer">
                  <input id="quranToggle" type="checkbox" ${state.religion.quran ? 'checked' : ''} class="w-4 h-4" />
                  Lecture du Coran
                </label>
                <label class="flex items-center gap-2.5 text-sm font-medium cursor-pointer">
                  <input id="relLearnToggle" type="checkbox" ${state.religion.learning ? 'checked' : ''} class="w-4 h-4" />
                  Apprentissage religieux
                </label>
              </div>
              <div class="space-y-2">${customRelItems}</div>
              <form id="addRelForm" class="flex gap-2">
                <input id="newRelInput" type="text" placeholder="Ajouter (ex: Sourate)..." class="studio-input flex-1 rounded-xl px-3 py-2 text-sm" required />
                <button type="submit" class="btn-primary px-3 py-2 rounded-xl text-sm font-semibold">+</button>
              </form>
            </section>

            ${renderWeeklyTodoSection()}

            <section class="mosaic-card rounded-3xl p-5 lg:col-span-3 space-y-4">
              <div>
                <h2 class="text-lg font-bold text-espresso">Blocs de temps</h2>
                <p class="text-xs text-taupe">Verrouille tes cours pour identifier tes créneaux libres.</p>
              </div>
              <div class="grid grid-cols-1 md:grid-cols-2 gap-3">${blockItems}</div>
              <form id="addBlockForm" class="grid grid-cols-1 sm:grid-cols-3 gap-2">
                <input id="blockTimeInput" type="text" placeholder="Ex: 19:00 – 20:00" class="studio-input rounded-xl px-3 py-2 text-sm" required />
                <input id="blockTitleInput" type="text" placeholder="Activité ou cours" class="studio-input rounded-xl px-3 py-2 text-sm" required />
                <button type="submit" class="btn-primary rounded-xl px-4 py-2 text-sm font-semibold">Ajouter un bloc</button>
              </form>
            </section>
          </div>
        `;
      };

      const renderUni = () => {
        const course = state.courses.find((c) => c.id === state.selectedCourseId) || state.courses[0];
        if (course && !course.chapters.some((ch) => ch.id === state.selectedChapterId)) {
          state.selectedChapterId = course.chapters[0].id;
        }
        const chapter = course.chapters.find((ch) => ch.id === state.selectedChapterId) || course.chapters[0];
        const fieldMap = { prof: 'prof', notes: 'notes', exercises: 'exercises', tp: 'tp' };
        const activeKey = fieldMap[state.courseSubtab] || 'notes';

        return `
          <div class="space-y-5">
            <section class="mosaic-card rounded-3xl p-5 space-y-4">
              <div class="flex flex-wrap items-center justify-between gap-2">
                <h2 class="text-lg font-bold text-espresso">Mes cours</h2>
                <form id="addCourseForm" class="flex gap-2">
                  <input id="newCourseInput" type="text" placeholder="Nouveau cours..." class="studio-input rounded-xl px-3 py-1.5 text-sm" required />
                  <button type="submit" class="btn-primary px-3 py-1.5 rounded-xl text-sm font-semibold">+ Ajouter</button>
                </form>
              </div>
              <div class="flex flex-wrap gap-2">
                ${state.courses.map((c) => `
                  <button type="button" data-action="select-course" data-id="${c.id}" class="px-3.5 py-2 rounded-xl text-sm font-semibold transition ${c.id === course.id ? 'btn-primary' : 'btn-secondary'}">
                    ${escapeHtml(c.name)}
                  </button>
                `).join('')}
              </div>

              <div class="pt-3 border-t border-sand flex flex-col sm:flex-row sm:items-center gap-2 justify-between">
                <div class="flex items-center gap-2 flex-1">
                  <span class="text-xs font-semibold text-taupe uppercase">Renommer :</span>
                  <input id="renameCourseInput" type="text" value="${escapeHtml(course.name)}" class="studio-input rounded-xl px-3 py-1.5 text-sm font-medium flex-1 max-w-xs" />
                </div>
                <form id="addChapterForm" class="flex gap-2">
                  <input id="newChapterInput" type="text" placeholder="Ex: Chapitre 3 : ..." class="studio-input rounded-xl px-3 py-1.5 text-sm" required />
                  <button type="submit" class="btn-primary px-3 py-1.5 rounded-xl text-sm font-semibold">+ Ajouter un chapitre</button>
                </form>
              </div>

              <div class="flex flex-wrap gap-2">
                ${course.chapters.map((ch) => `
                  <button type="button" data-action="select-chapter" data-id="${ch.id}" class="px-3 py-1.5 rounded-xl text-xs font-semibold transition ${ch.id === chapter.id ? 'btn-primary' : 'btn-secondary'}">
                    ${escapeHtml(ch.title)}
                  </button>
                `).join('')}
              </div>

              <div class="flex flex-wrap gap-1.5 bg-travertine p-1.5 rounded-2xl border border-sand">
                ${[['prof', 'Cours du prof'], ['notes', 'Mes notes'], ['exercises', 'Exercices'], ['tp', 'TP / Labo']].map(([k, lbl]) => `
                  <button type="button" data-action="select-subtab" data-sub="${k}" class="px-3 py-1.5 rounded-xl text-xs font-semibold transition ${state.courseSubtab === k ? 'btn-primary' : 'text-espresso hover:bg-cream'}">
                    ${lbl}
                  </button>
                `).join('')}
              </div>

              <textarea id="chapterEditor" rows="5" class="studio-input w-full rounded-2xl p-3.5 text-sm leading-relaxed" placeholder="Écris ici… sauvegarde automatique">${escapeHtml(chapter[activeKey])}</textarea>
            </section>

            <div class="grid grid-cols-1 lg:grid-cols-2 gap-5">
              <section class="mosaic-card rounded-3xl p-5 space-y-3">
                <h3 class="text-base font-bold text-espresso">Échéances & Devoirs</h3>
                <div class="space-y-2">
                  ${state.deadlines.map((d) => `
                    <div class="flex items-center justify-between gap-2 p-2.5 rounded-xl bg-travertine border border-sand">
                      <label class="flex items-center gap-2 cursor-pointer text-sm">
                        <input type="checkbox" ${d.done ? 'checked' : ''} data-action="toggle-deadline" data-id="${d.id}" class="w-4 h-4" />
                        <span class="${d.done ? 'line-through text-taupe' : 'text-espresso font-medium'}">${escapeHtml(d.text)}</span>
                      </label>
                      <span class="text-xs text-gold font-semibold">${escapeHtml(d.due)}</span>
                    </div>
                  `).join('')}
                </div>
                <form id="addDeadlineForm" class="flex flex-col sm:flex-row gap-2">
                  <input id="deadlineText" type="text" placeholder="Nouveau devoir..." class="studio-input flex-1 rounded-xl px-3 py-2 text-sm" required />
                  <input id="deadlineDate" type="date" class="studio-input rounded-xl px-3 py-2 text-sm" required />
                  <button type="submit" class="btn-primary px-4 py-2 rounded-xl text-sm font-semibold">+</button>
                </form>
              </section>

              <section class="mosaic-card rounded-3xl p-5 space-y-3">
                <h3 class="text-base font-bold text-espresso">Plan d’étude & Apprentissage</h3>
                <div class="p-3 rounded-2xl bg-cream border border-sand text-xs text-espresso">
                  <span class="font-bold text-gold">Suggestion du jour :</span> fais 1 session Pomodoro de 25 min sur <span class="font-semibold">${escapeHtml(course.name)}</span> puis 3 flashcards.
                </div>
                <div class="space-y-2">
                  ${state.studyPlan.map((sp) => `
                    <label class="flex items-center gap-2 p-2.5 rounded-xl bg-travertine border border-sand cursor-pointer text-sm">
                      <input type="checkbox" ${sp.done ? 'checked' : ''} data-action="toggle-study" data-id="${sp.id}" class="w-4 h-4" />
                      <span class="${sp.done ? 'line-through text-taupe' : 'text-espresso font-medium'}">${escapeHtml(sp.text)}</span>
                    </label>
                  `).join('')}
                </div>
                <form id="addStudyForm" class="flex gap-2">
                  <input id="studyText" type="text" placeholder="Objectif d’étude..." class="studio-input flex-1 rounded-xl px-3 py-2 text-sm" required />
                  <button type="submit" class="btn-primary px-4 py-2 rounded-xl text-sm font-semibold">+</button>
                </form>
              </section>
            </div>

            <section class="mosaic-card rounded-3xl p-5 space-y-2">
              <h3 class="text-base font-bold text-espresso">Calendrier universitaire (.ics)</h3>
              <form id="icsForm" class="flex flex-col sm:flex-row gap-2">
                <input id="icsInput" type="url" value="${escapeHtml(state.icsLink)}" placeholder="Colle le lien .ics de ton horaire universitaire..." class="studio-input flex-1 rounded-xl px-3 py-2 text-sm" />
                <button type="submit" class="btn-primary px-4 py-2 rounded-xl text-sm font-semibold">Enregistrer</button>
              </form>
            </section>
          </div>
        `;
      };

      const getFilteredCardPool = () => {
        const base = state.revisions.filterCourse === 'ALL'
          ? state.cards
          : state.cards.filter((c) => c.courseId === state.revisions.filterCourse);
        const byId = new Map(base.map((c) => [c.id, c]));
        const ordered = [];
        state.revisions.orderIds.forEach((id) => { if (byId.has(id)) ordered.push(byId.get(id)); });
        base.forEach((c) => { if (!ordered.includes(c)) ordered.push(c); });
        return ordered;
      };

      const recordCardResult = (card, isCorrect) => {
        if (isCorrect) {
          card.level = Math.min(4, (card.level || 1) + 1);
          toast('Super ! Intervalle avancé (J+' + [1, 3, 7, 14][card.level - 1] + ').');
        } else {
          card.level = 1;
          card.fails = (card.fails || 0) + 1;
          if (card.fails >= 2) {
            const existing = state.mistakes.find((m) => m.cardId === card.id);
            if (existing) {
              existing.count = card.fails;
            } else {
              state.mistakes.unshift({
                id: uid(), cardId: card.id, courseId: card.courseId,
                question: card.front, count: card.fails, note: 'Ajoutée automatiquement après 2 erreurs.'
              });
            }
            toast('Ajoutée au Carnet de fautes (' + getCourseName(card.courseId) + ') !');
          } else {
            toast('À revoir bientôt (1 erreur sur cette carte).');
          }
        }
        state.revisions.flipped = false;
        state.revisions.selectedQuizOpt = null;
        state.revisions.index += 1;
        save();
        render();
      };

      const renderRevisions = () => {
        const pool = getFilteredCardPool();
        const card = pool.length ? pool[state.revisions.index % pool.length] : null;
        const levelLabels = ['J+1', 'J+3', 'J+7', 'J+14'];

        let body = '';
        if (!card) {
          body = `<div class="p-6 text-center text-sm text-taupe">Aucune carte pour ce filtre.</div>`;
        } else if (state.revisions.mode === 'flashcards') {
          body = `
            <div class="perspective-1000 max-w-xl mx-auto">
              <div id="flashcardEl" class="flip-card ${state.revisions.flipped ? 'flipped' : ''} cursor-pointer">
                <div class="flip-inner min-h-[200px]">
                  <div class="flip-face mosaic-card rounded-3xl p-6 flex flex-col justify-between min-h-[200px]">
                    <div class="flex items-center justify-between text-xs font-semibold">
                      <span class="px-2.5 py-1 rounded-full bg-cream text-brand">${escapeHtml(getCourseName(card.courseId))}</span>
                      <span class="px-2.5 py-1 rounded-full bg-travertine border border-sand text-gold">${levelLabels[(card.level || 1) - 1]}</span>
                    </div>
                    <p class="text-lg font-bold text-center text-espresso my-4">${escapeHtml(card.front)}</p>
                    <p class="text-xs text-center text-taupe">Clique pour retourner</p>
                  </div>
                  <div class="flip-face flip-back mosaic-card rounded-3xl p-6 flex flex-col justify-between min-h-[200px] bg-cream">
                    <span class="text-xs font-semibold text-gold uppercase">Réponse</span>
                    <p class="text-base font-semibold text-center text-espresso my-4">${escapeHtml(card.back)}</p>
                    <p class="text-xs text-center text-taupe">Auto-évalue-toi ci-dessous</p>
                  </div>
                </div>
              </div>
            </div>
            <div class="flex justify-center gap-3 mt-4">
              <button type="button" data-action="rev-wrong" class="btn-secondary px-5 py-2.5 rounded-xl text-sm font-semibold">À revoir</button>
              <button type="button" data-action="rev-right" class="btn-primary px-5 py-2.5 rounded-xl text-sm font-semibold">Je savais ✓</button>
            </div>
          `;
        } else if (state.revisions.mode === 'quiz') {
          body = `
            <div class="max-w-xl mx-auto space-y-4">
              <div class="flex items-center justify-between text-xs font-semibold">
                <span class="px-2.5 py-1 rounded-full bg-cream text-brand">${escapeHtml(getCourseName(card.courseId))}</span>
                <span class="text-gold">${levelLabels[(card.level || 1) - 1]}</span>
              </div>
              <p class="text-lg font-bold text-espresso">${escapeHtml(card.front)}</p>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                ${card.quizOptions.map((opt, idx) => `
                  <button type="button" data-action="quiz-opt" data-idx="${idx}" class="btn-secondary text-left px-4 py-3 rounded-2xl text-sm font-medium">${escapeHtml(opt)}</button>
                `).join('')}
              </div>
            </div>
          `;
        } else {
          body = `
            <div class="max-w-xl mx-auto space-y-4">
              <div class="flex items-center justify-between text-xs font-semibold">
                <span class="px-2.5 py-1 rounded-full bg-cream text-brand">${escapeHtml(getCourseName(card.courseId))}</span>
                <span class="text-gold">${levelLabels[(card.level || 1) - 1]}</span>
              </div>
              <p class="text-base font-bold text-espresso">${escapeHtml(card.openQuestion)}</p>
              <textarea rows="3" class="studio-input w-full rounded-2xl p-3 text-sm" placeholder="Rédige ta réponse avant de cocher les critères..."></textarea>
              <div class="p-3.5 rounded-2xl bg-travertine border border-sand space-y-1.5">
                <div class="text-xs font-bold text-gold uppercase">Critères clés</div>
                ${card.criteria.map((cr) => `<label class="flex items-center gap-2 text-sm cursor-pointer"><input type="checkbox" class="w-4 h-4" /> <span>${escapeHtml(cr)}</span></label>`).join('')}
              </div>
              <div class="flex justify-center gap-3">
                <button type="button" data-action="rev-wrong" class="btn-secondary px-5 py-2.5 rounded-xl text-sm font-semibold">Incomplet</button>
                <button type="button" data-action="rev-right" class="btn-primary px-5 py-2.5 rounded-xl text-sm font-semibold">Bien compris ✓</button>
              </div>
            </div>
          `;
        }

        return `
          <section class="mosaic-card rounded-3xl p-5 space-y-5">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
              <div class="flex flex-wrap items-center gap-2">
                <select id="revFilterSelect" class="studio-input rounded-xl px-3 py-2 text-sm font-semibold">
                  <option value="ALL" ${state.revisions.filterCourse === 'ALL' ? 'selected' : ''}>🌟 Mix Complet (Tous les cours)</option>
                  ${state.courses.map((c) => `<option value="${c.id}" ${state.revisions.filterCourse === c.id ? 'selected' : ''}>${escapeHtml(c.name)}</option>`).join('')}
                </select>
                <button id="shuffleRevBtn" type="button" class="btn-secondary px-3.5 py-2 rounded-xl text-sm font-semibold">Remélanger</button>
              </div>
              <div class="flex gap-1.5 bg-travertine p-1 rounded-2xl border border-sand">
                ${[['flashcards', 'Flashcards'], ['quiz', 'Quiz'], ['open', 'Questions ouvertes']].map(([m, lbl]) => `
                  <button type="button" data-action="rev-mode" data-mode="${m}" class="px-3 py-1.5 rounded-xl text-xs font-semibold transition ${state.revisions.mode === m ? 'btn-primary' : 'text-espresso hover:bg-cream'}">${lbl}</button>
                `).join('')}
              </div>
            </div>
            <div class="flex flex-wrap gap-2 text-xs text-taupe">
              <span>Courbe de l’oubli :</span>
              <span class="px-2 py-0.5 rounded-full bg-cream text-brand font-semibold">J+1</span>
              <span>→</span>
              <span class="px-2 py-0.5 rounded-full bg-cream text-brand font-semibold">J+3</span>
              <span>→</span>
              <span class="px-2 py-0.5 rounded-full bg-cream text-brand font-semibold">J+7</span>
              <span>→</span>
              <span class="px-2 py-0.5 rounded-full bg-cream text-brand font-semibold">J+14</span>
            </div>
            ${body}
          </section>
        `;
      };

      const renderMistakes = () => {
        const list = state.mistakeFilter === 'ALL'
          ? state.mistakes
          : state.mistakes.filter((m) => m.courseId === state.mistakeFilter);

        return `
          <section class="mosaic-card rounded-3xl p-5 space-y-4">
            <div>
              <h2 class="text-lg font-bold text-espresso">Carnet de fautes</h2>
              <p class="text-xs text-taupe">Les concepts ratés 2 fois ou plus apparaissent ici automatiquement, triés par cours.</p>
            </div>
            <div class="flex flex-wrap gap-2">
              <button type="button" data-action="mistake-filter" data-id="ALL" class="px-3 py-1.5 rounded-xl text-xs font-semibold ${state.mistakeFilter === 'ALL' ? 'btn-primary' : 'btn-secondary'}">Tous</button>
              ${state.courses.map((c) => `
                <button type="button" data-action="mistake-filter" data-id="${c.id}" class="px-3 py-1.5 rounded-xl text-xs font-semibold ${state.mistakeFilter === c.id ? 'btn-primary' : 'btn-secondary'}">${escapeHtml(c.name)}</button>
              `).join('')}
            </div>
            <div class="space-y-3">
              ${list.length === 0 ? `<div class="p-6 text-center text-sm text-taupe">Aucune faute enregistrée pour ce filtre. Continue comme ça !</div>` : list.map((m) => `
                <div class="p-4 rounded-2xl bg-travertine border border-sand space-y-2">
                  <div class="flex flex-wrap items-center justify-between gap-2">
                    <span class="text-xs font-bold px-2.5 py-0.5 rounded-full bg-cream text-brand">${escapeHtml(getCourseName(m.courseId))}</span>
                    <span class="text-xs font-semibold text-gold">${m.count} erreurs</span>
                  </div>
                  <p class="text-sm font-bold text-espresso">${escapeHtml(m.question)}</p>
                  <input type="text" value="${escapeHtml(m.note)}" data-action="mistake-note" data-id="${m.id}" class="studio-input w-full rounded-xl px-3 py-1.5 text-xs" placeholder="Pourquoi j’ai fait cette erreur..." />
                  <div class="flex justify-end">
                    <button type="button" data-action="resolve-mistake" data-id="${m.id}" class="btn-primary px-3 py-1.5 rounded-xl text-xs font-semibold">Marquer comme maîtrisé</button>
                  </div>
                </div>
              `).join('')}
            </div>
          </section>
        `;
      };

      const formatMMSS = (sec) => {
        const m = Math.floor(sec / 60);
        const s = sec % 60;
        return String(m).padStart(2, '0') + ':' + String(s).padStart(2, '0');
      };

      const renderPomodoro = () => {
        const circ = 2 * Math.PI * 98;
        const ratio = state.pomodoro.durationSec > 0 ? (state.pomodoro.remainingSec / state.pomodoro.durationSec) : 0;
        const offset = circ * (1 - ratio);
        const phaseLabel = state.pomodoro.phase === 'focus' ? 'Concentration' : 'Pause';

        return `
          <section class="mosaic-card rounded-3xl p-6 max-w-2xl mx-auto space-y-5 text-center">
            <div>
              <h2 class="text-lg font-bold text-espresso">Pomodoro Focus</h2>
              <p class="text-sm font-semibold text-brand mt-1">${state.pomodoro.completedCycles} / ${state.pomodoro.targetCycles} cycles faits</p>
            </div>
            <form id="pomoCycleForm" class="grid grid-cols-3 gap-2.5 text-left bg-travertine p-3.5 rounded-2xl border border-sand">
              <div>
                <label class="block text-[11px] font-semibold text-taupe uppercase">Focus (min)</label>
                <input id="pomoFocusInput" type="number" min="1" max="180" value="${state.pomodoro.focusMin}" class="studio-input w-full rounded-xl px-2.5 py-2 text-sm font-semibold mt-1" />
              </div>
              <div>
                <label class="block text-[11px] font-semibold text-taupe uppercase">Pause (min)</label>
                <input id="pomoBreakInput" type="number" min="1" max="60" value="${state.pomodoro.breakMin}" class="studio-input w-full rounded-xl px-2.5 py-2 text-sm font-semibold mt-1" />
              </div>
              <div>
                <label class="block text-[11px] font-semibold text-taupe uppercase">Cycles</label>
                <input id="pomoTargetInput" type="number" min="1" max="20" value="${state.pomodoro.targetCycles}" class="studio-input w-full rounded-xl px-2.5 py-2 text-sm font-semibold mt-1" />
              </div>
              <button type="submit" class="btn-secondary col-span-3 py-2 rounded-xl text-xs font-semibold">Appliquer mes cycles</button>
            </form>
            <div class="relative w-60 h-60 mx-auto flex items-center justify-center">
              <svg class="w-full h-full -rotate-90" viewBox="0 0 220 220" aria-hidden="true">
                <circle cx="110" cy="110" r="98" fill="none" stroke="#EFE8DC" stroke-width="10" />
                <circle id="pomoRing" cx="110" cy="110" r="98" fill="none" stroke="#B88E28" stroke-width="10" stroke-linecap="round" stroke-dasharray="${circ.toFixed(2)}" stroke-dashoffset="${offset.toFixed(2)}" />
              </svg>
              <div class="absolute inset-0 flex flex-col items-center justify-center">
                <span id="pomoPhaseLabel" class="text-xs font-bold uppercase tracking-wider text-gold mb-1">${phaseLabel}</span>
                <span id="pomoDisplay" class="text-4xl font-bold text-espresso tabular-nums">${formatMMSS(state.pomodoro.remainingSec)}</span>
              </div>
            </div>
            <div class="flex flex-wrap justify-center gap-2">
              <button id="pomoStartBtn" type="button" class="btn-primary px-6 py-2.5 rounded-xl text-sm font-semibold">Start</button>
              <button id="pomoPauseBtn" type="button" class="btn-secondary px-5 py-2.5 rounded-xl text-sm font-semibold">Pause</button>
              <button id="pomoResetBtn" type="button" class="btn-secondary px-5 py-2.5 rounded-xl text-sm font-semibold">Reset</button>
            </div>
            <div class="text-left pt-1">
              <label class="text-xs font-semibold text-taupe">Cours associé</label>
              <select id="pomoCourseSelect" class="studio-input w-full rounded-xl px-3 py-2 text-sm mt-1">
                ${state.courses.map((c) => `<option value="${c.id}" ${state.pomodoro.courseId === c.id ? 'selected' : ''}>${escapeHtml(c.name)}</option>`).join('')}
              </select>
            </div>
          </section>
        `;
      };

      const renderBudget = () => {
        const monthlyBudget = Number(state.monthlyBudget || 0);
        const expense = state.budget.filter((t) => t.type === 'expense').reduce((s, t) => s + Number(t.amount || 0), 0);
        const remaining = monthlyBudget - expense;
        const savings = Number(state.savingsGoal || 0);
        const cats = {};
        state.budget.filter((t) => t.type === 'expense').forEach((t) => {
          cats[t.category] = (cats[t.category] || 0) + Number(t.amount || 0);
        });
        const sortedCats = Object.entries(cats).sort((a, b) => b[1] - a[1]);
        const biggestCat = sortedCats.length ? sortedCats[0] : null;

        return `
          <div class="space-y-5">
            <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4">
              <div class="mosaic-card rounded-3xl p-4 sm:p-5 space-y-1.5">
                <div class="text-[11px] font-semibold text-taupe uppercase">Budget mensuel</div>
                <div class="flex items-center gap-1">
                  <input id="monthlyBudgetInput" type="number" step="10" min="0" value="${monthlyBudget}" class="studio-input w-full rounded-xl px-2.5 py-1.5 text-lg font-bold text-espresso" />
                  <span class="text-sm font-bold text-gold">€</span>
                </div>
              </div>
              <div class="mosaic-card rounded-3xl p-4 sm:p-5">
                <div class="text-[11px] font-semibold text-taupe uppercase">Dépensé ce mois</div>
                <div class="text-2xl font-bold text-espresso mt-2">-${expense.toFixed(2)} €</div>
              </div>
              <div class="mosaic-card rounded-3xl p-4 sm:p-5">
                <div class="text-[11px] font-semibold text-taupe uppercase">Reste à vivre</div>
                <div class="text-2xl font-bold text-gold mt-2">${remaining.toFixed(2)} €</div>
              </div>
              <div class="mosaic-card rounded-3xl p-4 sm:p-5 space-y-1.5">
                <div class="text-[11px] font-semibold text-taupe uppercase">Économies (Savings)</div>
                <div class="flex items-center gap-1">
                  <input id="savingsInput" type="number" step="10" min="0" value="${savings}" class="studio-input w-full rounded-xl px-2.5 py-1.5 text-lg font-bold text-gold" />
                  <span class="text-sm font-bold text-gold">€</span>
                </div>
              </div>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-2 gap-5">
              <section class="mosaic-card rounded-3xl p-5 space-y-3">
                <h3 class="text-base font-bold text-espresso">Est-ce une bonne idée d’acheter ça ?</h3>
                <p class="text-xs text-taupe">Compare ton envie avec ton reste à vivre du mois.</p>
                <form id="buyCheckForm" class="flex flex-col sm:flex-row gap-2">
                  <input id="buyItemInput" type="text" placeholder="Ex: Nouvelle veste" class="studio-input flex-1 rounded-xl px-3 py-2 text-sm" required />
                  <input id="buyPriceInput" type="number" step="0.01" min="0.01" placeholder="Prix €" class="studio-input w-28 rounded-xl px-3 py-2 text-sm" required />
                  <button type="submit" class="btn-primary px-4 py-2 rounded-xl text-sm font-semibold">Vérifier</button>
                </form>
                ${state.buyCheckResult ? `
                  <div class="p-3.5 rounded-2xl bg-brand-soft border border-sand text-sm text-espresso">
                    <strong>${escapeHtml(state.buyCheckResult.name)} (${state.buyCheckResult.price.toFixed(2)} €) :</strong> ${escapeHtml(state.buyCheckResult.verdict)}
                  </div>
                ` : ''}
              </section>

              <section class="mosaic-card rounded-3xl p-5 space-y-3">
                <h3 class="text-base font-bold text-espresso">Liste d’envies (Wishlist)</h3>
                <div class="space-y-2">
                  ${state.wishlist.map((w) => `
                    <div class="flex items-center justify-between gap-2 p-2.5 rounded-xl bg-travertine border border-sand">
                      <div>
                        <div class="text-sm font-semibold text-espresso">${escapeHtml(w.name)}</div>
                        <div class="text-xs text-gold font-bold">${Number(w.price).toFixed(2)} €</div>
                      </div>
                      <div class="flex items-center gap-1.5">
                        <button type="button" data-action="toggle-wish" data-id="${w.id}" class="${w.status === 'saved' ? 'btn-primary' : 'btn-secondary'} px-2.5 py-1 rounded-xl text-xs font-semibold">
                          ${w.status === 'saved' ? 'Économisé ✓' : 'À épargner'}
                        </button>
                        <button type="button" data-action="del-wish" data-id="${w.id}" class="text-xs text-taupe hover:text-brand px-1">✕</button>
                      </div>
                    </div>
                  `).join('')}
                </div>
                <form id="addWishForm" class="flex gap-2">
                  <input id="wishNameInput" type="text" placeholder="Article..." class="studio-input flex-1 rounded-xl px-3 py-2 text-sm" required />
                  <input id="wishPriceInput" type="number" step="0.01" min="0.01" placeholder="€" class="studio-input w-24 rounded-xl px-3 py-2 text-sm" required />
                  <button type="submit" class="btn-primary px-3 py-2 rounded-xl text-sm font-semibold">+</button>
                </form>
              </section>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-2 gap-5">
              <section class="mosaic-card rounded-3xl p-5 space-y-3">
                <h3 class="text-base font-bold text-espresso">Où part mon argent / Gaspillage</h3>
                ${biggestCat ? `
                  <div class="p-3 rounded-2xl bg-brand-soft border border-sand text-xs text-espresso">
                    Plus grosse dépense : <strong class="text-brand-dark">${escapeHtml(biggestCat[0])}</strong> (${biggestCat[1].toFixed(2)} €)
                  </div>
                ` : ''}
                ${sortedCats.length === 0 ? `<p class="text-sm text-taupe">Aucune dépense enregistrée.</p>` : sortedCats.map(([cat, val]) => {
                  const pct = expense > 0 ? Math.round((val / expense) * 100) : 0;
                  return `
                    <div class="space-y-1">
                      <div class="flex justify-between text-xs font-semibold">
                        <span>${escapeHtml(cat)}</span>
                        <span>${val.toFixed(2)} € (${pct}%)</span>
                      </div>
                      <div class="w-full h-2.5 rounded-full bg-cream overflow-hidden">
                        <div class="h-full bg-brand rounded-full" style="width:${pct}%"></div>
                      </div>
                    </div>
                  `;
                }).join('')}
              </section>

              <section class="mosaic-card rounded-3xl p-5 space-y-3">
                <h3 class="text-base font-bold text-espresso">Journal des transactions</h3>
                <form id="addBudgetForm" class="grid grid-cols-2 gap-2">
                  <input id="budLabel" type="text" placeholder="Libellé" class="studio-input rounded-xl px-3 py-2 text-sm col-span-2" required />
                  <input id="budAmount" type="number" step="0.01" min="0.01" placeholder="Montant €" class="studio-input rounded-xl px-3 py-2 text-sm" required />
                  <select id="budType" class="studio-input rounded-xl px-3 py-2 text-sm">
                    <option value="expense">Dépense</option>
                    <option value="income">Revenu</option>
                  </select>
                  <select id="budCat" class="studio-input rounded-xl px-3 py-2 text-sm">
                    <option>Alimentation</option><option>Études</option><option>Sorties</option><option>Transport</option><option>Revenus</option><option>Autre</option>
                  </select>
                  <button type="submit" class="btn-primary rounded-xl px-4 py-2 text-sm font-semibold">Ajouter</button>
                </form>
                <div class="space-y-2 pt-2">
                  ${state.budget.map((t) => `
                    <div class="flex items-center justify-between gap-2 p-2.5 rounded-xl bg-travertine border border-sand">
                      <div>
                        <div class="text-sm font-semibold text-espresso">${escapeHtml(t.label)}</div>
                        <div class="text-xs text-taupe">${escapeHtml(t.category)}</div>
                      </div>
                      <div class="flex items-center gap-3">
                        <span class="text-sm font-bold ${t.type === 'income' ? 'text-gold' : 'text-espresso'}">${t.type === 'income' ? '+' : '-'}${Number(t.amount).toFixed(2)} €</span>
                        <button type="button" data-action="del-budget" data-id="${t.id}" class="text-xs text-taupe hover:text-brand">✕</button>
                      </div>
                    </div>
                  `).join('')}
                </div>
              </section>
            </div>
          </div>
        `;
      };

      const renderPersonal = () => {
        const phases = ['Phase 1', 'Phase 2', 'Phase 3', 'Phase 4', 'Phase 5', 'Phase 6', 'X-Men'];
        const activePhase = state.personal.marvelTab || 'Phase 1';
        const phaseMovies = state.personal.marvelMovies.filter((m) => m.phase === activePhase);
        const watchedCount = phaseMovies.filter((m) => m.watched).length;

        return `
          <div class="space-y-5">
            <section class="mosaic-card rounded-3xl p-5 space-y-4">
              <div class="flex flex-wrap items-center justify-between gap-2">
                <div>
                  <h2 class="text-lg font-bold text-espresso">Marvel Universe</h2>
                  <p class="text-xs text-taupe">Ordered watchlist by phase — track every movie and rewatch anytime.</p>
                </div>
                <button id="resetMarvelBtn" type="button" class="btn-secondary px-3.5 py-2 rounded-xl text-xs font-semibold">Reset Watchlist</button>
              </div>
              <div class="flex flex-wrap gap-2">
                ${phases.map((ph) => {
                  const list = state.personal.marvelMovies.filter((m) => m.phase === ph);
                  const done = list.filter((m) => m.watched).length;
                  return `
                    <button type="button" data-action="marvel-tab" data-phase="${ph}" class="px-3.5 py-2 rounded-xl text-xs font-semibold transition ${ph === activePhase ? 'btn-primary' : 'btn-secondary'}">
                      ${ph} (${done}/${list.length})
                    </button>
                  `;
                }).join('')}
              </div>
              <div class="text-xs font-semibold text-gold">${activePhase} Progress: ${watchedCount} / ${phaseMovies.length} watched</div>
              <div class="grid grid-cols-1 md:grid-cols-2 gap-2.5">
                ${phaseMovies.map((m, idx) => `
                  <button type="button" data-action="mark-watched" data-id="${m.id}" class="prayer-pill ${m.watched ? 'prayed' : ''} text-left px-3.5 py-3 rounded-2xl flex items-center justify-between gap-2 cursor-pointer">
                    <span class="text-sm font-semibold">${idx + 1}. ${escapeHtml(m.title)}</span>
                    <span class="text-xs font-bold shrink-0">${m.watched ? 'Watched ✓' : 'Not watched'}</span>
                  </button>
                `).join('')}
              </div>
              <div class="grid grid-cols-1 lg:grid-cols-2 gap-4 pt-2">
                <div class="space-y-2">
                  <h3 class="text-sm font-bold text-espresso">Favorite Quotes</h3>
                  ${state.personal.marvelQuotes.map((q) => `<div class="p-2.5 rounded-xl bg-brand-soft border border-sand text-xs italic text-espresso">${escapeHtml(q)}</div>`).join('')}
                </div>
                <div class="space-y-2">
                  <h3 class="text-sm font-bold text-espresso">Theories & Notes</h3>
                  <textarea id="marvelNotesArea" rows="4" class="studio-input w-full rounded-2xl p-3 text-sm" placeholder="Write your Marvel theories...">${escapeHtml(state.personal.marvelNotes)}</textarea>
                </div>
              </div>
            </section>

            <div class="grid grid-cols-1 lg:grid-cols-2 gap-5">
              <section class="mosaic-card rounded-3xl p-5 space-y-3">
                <h3 class="text-base font-bold text-espresso">Livres</h3>
                <div class="space-y-2">
                  ${state.personal.books.map((b) => `
                    <div class="flex items-center justify-between p-2.5 rounded-xl bg-travertine border border-sand text-sm">
                      <span><strong>${escapeHtml(b.title)}</strong> — ${escapeHtml(b.author)}</span>
                      <span class="text-xs font-semibold text-gold">${escapeHtml(b.status)}</span>
                    </div>
                  `).join('')}
                </div>
                <form id="addBookForm" class="flex gap-2">
                  <input id="bookTitleInput" type="text" placeholder="Titre du livre" class="studio-input flex-1 rounded-xl px-3 py-2 text-sm" required />
                  <input id="bookAuthorInput" type="text" placeholder="Auteur" class="studio-input w-32 rounded-xl px-3 py-2 text-sm" />
                  <button type="submit" class="btn-primary px-3 py-2 rounded-xl text-sm font-semibold">+</button>
                </form>
              </section>

              <section class="mosaic-card rounded-3xl p-5 space-y-3">
                <h3 class="text-base font-bold text-espresso">Crochet & Loisirs créatifs</h3>
                <div class="space-y-2">
                  ${state.personal.crochet.map((cr) => `
                    <div class="flex items-center justify-between p-2.5 rounded-xl bg-travertine border border-sand text-sm">
                      <span class="font-medium">${escapeHtml(cr.title)}</span>
                      <span class="text-xs font-semibold text-brand">${escapeHtml(cr.progress)}</span>
                    </div>
                  `).join('')}
                </div>
                <form id="addCrochetForm" class="flex gap-2">
                  <input id="crochetInput" type="text" placeholder="Nouveau projet crochet..." class="studio-input flex-1 rounded-xl px-3 py-2 text-sm" required />
                  <button type="submit" class="btn-primary px-3 py-2 rounded-xl text-sm font-semibold">+</button>
                </form>
              </section>
            </div>
          </div>
        `;
      };

      const render = () => {
        ensureWeeklyTodo(state);
        updateNavStyles();
        const main = document.getElementById('appMain');
        if (!main) return;
        const map = {
          today: renderToday, uni: renderUni, revisions: renderRevisions,
          mistakes: renderMistakes, pomodoro: renderPomodoro, budget: renderBudget, personal: renderPersonal
        };
        main.innerHTML = (map[state.activeTab] || renderToday)();
        bindDynamicEvents();
      };

      const bindDynamicEvents = () => {
        const addHabitForm = document.getElementById('addHabitForm');
        if (addHabitForm) {
          addHabitForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const val = document.getElementById('newHabitInput').value.trim();
            if (!val) return;
            state.habits.push({ id: uid(), name: val, days: [false, false, false, false, false, false, false] });
            save(); render();
          });
        }

        const quranToggle = document.getElementById('quranToggle');
        if (quranToggle) quranToggle.addEventListener('change', (e) => { state.religion.quran = e.target.checked; save(); });

        const relLearnToggle = document.getElementById('relLearnToggle');
        if (relLearnToggle) relLearnToggle.addEventListener('change', (e) => { state.religion.learning = e.target.checked; save(); });

        const addRelForm = document.getElementById('addRelForm');
        if (addRelForm) {
          addRelForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const val = document.getElementById('newRelInput').value.trim();
            if (!val) return;
            state.religion.custom.push({ id: uid(), name: val, done: false });
            save(); render();
          });
        }

        const addBlockForm = document.getElementById('addBlockForm');
        if (addBlockForm) {
          addBlockForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const t = document.getElementById('blockTimeInput').value.trim();
            const title = document.getElementById('blockTitleInput').value.trim();
            if (!t || !title) return;
            state.timeBlocks.push({ id: uid(), time: t, title: title, locked: false });
            save(); render();
          });
        }

        const addCourseForm = document.getElementById('addCourseForm');
        if (addCourseForm) {
          addCourseForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const name = document.getElementById('newCourseInput').value.trim();
            if (!name) return;
            const id = uid();
            state.courses.push({ id, name, chapters: [{ id: 'ch1', title: 'Chapitre 1', prof: '', notes: '', exercises: '', tp: '' }] });
            state.selectedCourseId = id;
            state.selectedChapterId = 'ch1';
            save(); render();
          });
        }

        const renameInput = document.getElementById('renameCourseInput');
        if (renameInput) {
          renameInput.addEventListener('input', (e) => {
            const c = state.courses.find((x) => x.id === state.selectedCourseId);
            if (c) { c.name = e.target.value; save(); }
          });
          renameInput.addEventListener('change', () => render());
        }

        const addChapterForm = document.getElementById('addChapterForm');
        if (addChapterForm) {
          addChapterForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const title = document.getElementById('newChapterInput').value.trim();
            const c = state.courses.find((x) => x.id === state.selectedCourseId);
            if (!c || !title) return;
            const chId = uid();
            c.chapters.push({ id: chId, title, prof: '', notes: '', exercises: '', tp: '' });
            state.selectedChapterId = chId;
            save(); render();
          });
        }

        const chapterEditor = document.getElementById('chapterEditor');
        if (chapterEditor) {
          chapterEditor.addEventListener('input', (e) => {
            const c = state.courses.find((x) => x.id === state.selectedCourseId);
            const ch = c && c.chapters.find((x) => x.id === state.selectedChapterId);
            if (ch) { ch[state.courseSubtab] = e.target.value; save(); }
          });
        }

        const addDeadlineForm = document.getElementById('addDeadlineForm');
        if (addDeadlineForm) {
          addDeadlineForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const text = document.getElementById('deadlineText').value.trim();
            const due = document.getElementById('deadlineDate').value;
            if (!text || !due) return;
            state.deadlines.push({ id: uid(), courseId: state.selectedCourseId, text, due, done: false });
            save(); render();
          });
        }

        const addStudyForm = document.getElementById('addStudyForm');
        if (addStudyForm) {
          addStudyForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const text = document.getElementById('studyText').value.trim();
            if (!text) return;
            state.studyPlan.push({ id: uid(), courseId: state.selectedCourseId, text, done: false });
            save(); render();
          });
        }

        const icsForm = document.getElementById('icsForm');
        if (icsForm) {
          icsForm.addEventListener('submit', (e) => {
            e.preventDefault();
            state.icsLink = document.getElementById('icsInput').value.trim();
            save(); toast('Lien .ics enregistré !');
          });
        }

        const revFilter = document.getElementById('revFilterSelect');
        if (revFilter) {
          revFilter.addEventListener('change', (e) => {
            state.revisions.filterCourse = e.target.value;
            state.revisions.index = 0;
            state.revisions.flipped = false;
            save(); render();
          });
        }

        const shuffleBtn = document.getElementById('shuffleRevBtn');
        if (shuffleBtn) {
          shuffleBtn.addEventListener('click', () => {
            state.revisions.orderIds = shuffleArray(state.cards.map((c) => c.id));
            state.revisions.index = 0;
            state.revisions.flipped = false;
            save(); toast('Questions remélangées !'); render();
          });
        }

        const flashcardEl = document.getElementById('flashcardEl');
        if (flashcardEl) {
          flashcardEl.addEventListener('click', () => {
            state.revisions.flipped = !state.revisions.flipped;
            flashcardEl.classList.toggle('flipped', state.revisions.flipped);
          });
        }

        const pomoCycleForm = document.getElementById('pomoCycleForm');
        if (pomoCycleForm) {
          pomoCycleForm.addEventListener('submit', (e) => {
            e.preventDefault();
            clearInterval(pomoInterval); pomoInterval = null;
            const focusMin = Math.max(1, Math.min(180, parseInt(document.getElementById('pomoFocusInput').value, 10) || 25));
            const breakMin = Math.max(1, Math.min(60, parseInt(document.getElementById('pomoBreakInput').value, 10) || 5));
            const targetCycles = Math.max(1, Math.min(20, parseInt(document.getElementById('pomoTargetInput').value, 10) || 4));
            state.pomodoro.focusMin = focusMin;
            state.pomodoro.breakMin = breakMin;
            state.pomodoro.targetCycles = targetCycles;
            state.pomodoro.phase = 'focus';
            state.pomodoro.durationSec = focusMin * 60;
            state.pomodoro.remainingSec = focusMin * 60;
            save(); toast('Cycles Pomodoro mis à jour !'); render();
          });
        }

        const startBtn = document.getElementById('pomoStartBtn');
        if (startBtn) {
          startBtn.addEventListener('click', () => {
            if (pomoInterval) return;
            pomoInterval = setInterval(() => {
              if (state.pomodoro.remainingSec > 0) {
                state.pomodoro.remainingSec -= 1;
                const disp = document.getElementById('pomoDisplay');
                const ring = document.getElementById('pomoRing');
                if (disp) disp.textContent = formatMMSS(state.pomodoro.remainingSec);
                if (ring) {
                  const circ = 2 * Math.PI * 98;
                  const ratio = state.pomodoro.durationSec > 0 ? (state.pomodoro.remainingSec / state.pomodoro.durationSec) : 0;
                  ring.setAttribute('stroke-dashoffset', (circ * (1 - ratio)).toFixed(2));
                }
              } else {
                clearInterval(pomoInterval); pomoInterval = null; playChime();
                if (state.pomodoro.phase === 'focus') {
                  state.pomodoro.completedCycles += 1;
                  state.pomodoro.phase = 'break';
                  state.pomodoro.durationSec = state.pomodoro.breakMin * 60;
                  state.pomodoro.remainingSec = state.pomodoro.breakMin * 60;
                  toast('Cycle terminé ! Place à la pause 🎉');
                } else {
                  state.pomodoro.phase = 'focus';
                  state.pomodoro.durationSec = state.pomodoro.focusMin * 60;
                  state.pomodoro.remainingSec = state.pomodoro.focusMin * 60;
                  toast('Pause finie ! C’est reparti.');
                }
                save(); render();
              }
            }, 1000);
          });
        }

        const pauseBtn = document.getElementById('pomoPauseBtn');
        if (pauseBtn) pauseBtn.addEventListener('click', () => { clearInterval(pomoInterval); pomoInterval = null; save(); });

        const resetBtn = document.getElementById('pomoResetBtn');
        if (resetBtn) {
          resetBtn.addEventListener('click', () => {
            clearInterval(pomoInterval); pomoInterval = null;
            state.pomodoro.phase = 'focus';
            state.pomodoro.durationSec = state.pomodoro.focusMin * 60;
            state.pomodoro.remainingSec = state.pomodoro.focusMin * 60;
            save(); render();
          });
        }

        const pomoCourseSelect = document.getElementById('pomoCourseSelect');
        if (pomoCourseSelect) pomoCourseSelect.addEventListener('change', (e) => { state.pomodoro.courseId = e.target.value; save(); });

        const monthlyBudgetInput = document.getElementById('monthlyBudgetInput');
        if (monthlyBudgetInput) {
          monthlyBudgetInput.addEventListener('change', (e) => {
            state.monthlyBudget = Math.max(0, parseFloat(e.target.value) || 0);
            save(); render();
          });
        }

        const savingsInput = document.getElementById('savingsInput');
        if (savingsInput) savingsInput.addEventListener('change', (e) => { state.savingsGoal = Math.max(0, parseFloat(e.target.value) || 0); save(); });

        const buyCheckForm = document.getElementById('buyCheckForm');
        if (buyCheckForm) {
          buyCheckForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const name = document.getElementById('buyItemInput').value.trim();
            const price = parseFloat(document.getElementById('buyPriceInput').value);
            if (!name || isNaN(price) || price <= 0) return;
            const spent = state.budget.filter((t) => t.type === 'expense').reduce((s, t) => s + Number(t.amount || 0), 0);
            const remaining = Number(state.monthlyBudget || 0) - spent;
            let verdict = price <= remaining * 0.15
              ? 'Oui, ça reste raisonnable pour ton budget ce mois-ci !'
              : price <= remaining
                ? 'Faisable, mais ça entame bien ton reste à vivre. Attends 24h pour être sûre.'
                : 'Mieux vaut attendre : ça dépasse ton reste à vivre actuel.';
            state.buyCheckResult = { name, price, verdict };
            save(); render();
          });
        }

        const addWishForm = document.getElementById('addWishForm');
        if (addWishForm) {
          addWishForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const name = document.getElementById('wishNameInput').value.trim();
            const price = parseFloat(document.getElementById('wishPriceInput').value);
            if (!name || isNaN(price) || price <= 0) return;
            state.wishlist.unshift({ id: uid(), name, price, status: 'pending' });
            save(); render();
          });
        }

        const addBudgetForm = document.getElementById('addBudgetForm');
        if (addBudgetForm) {
          addBudgetForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const label = document.getElementById('budLabel').value.trim();
            const amount = parseFloat(document.getElementById('budAmount').value);
            const type = document.getElementById('budType').value;
            const category = document.getElementById('budCat').value;
            if (!label || isNaN(amount) || amount <= 0) return;
            state.budget.unshift({ id: uid(), label, amount, type, category });
            save(); render();
          });
        }

        const resetMarvelBtn = document.getElementById('resetMarvelBtn');
        if (resetMarvelBtn) {
          resetMarvelBtn.addEventListener('click', () => {
            state.personal.marvelMovies.forEach((m) => { m.watched = false; });
            save(); toast('Watchlist reset! Ready to rewatch in order.'); render();
          });
        }

        const marvelNotesArea = document.getElementById('marvelNotesArea');
        if (marvelNotesArea) marvelNotesArea.addEventListener('input', (e) => { state.personal.marvelNotes = e.target.value; save(); });

        const addBookForm = document.getElementById('addBookForm');
        if (addBookForm) {
          addBookForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const title = document.getElementById('bookTitleInput').value.trim();
            const author = document.getElementById('bookAuthorInput').value.trim() || 'Inconnu';
            if (!title) return;
            state.personal.books.push({ id: uid(), title, author, status: 'À lire' });
            save(); render();
          });
        }

        const addCrochetForm = document.getElementById('addCrochetForm');
        if (addCrochetForm) {
          addCrochetForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const title = document.getElementById('crochetInput').value.trim();
            if (!title) return;
            state.personal.crochet.push({ id: uid(), title, progress: 'En projet' });
            save(); render();
          });
        }
      };

      const bindGlobalEvents = () => {
        document.getElementById('mainNav').addEventListener('click', (e) => {
          const btn = e.target.closest('.nav-tab');
          if (!btn) return;
          state.activeTab = btn.dataset.tab;
          save(); render();
        });

        document.getElementById('newQuoteBtn').addEventListener('click', () => {
          state.quoteIndex = (state.quoteIndex + 1) % MARVEL_QUOTES.length;
          save(); renderHeaderQuote();
        });

        document.getElementById('resetDemoBtn').addEventListener('click', () => {
          clearInterval(pomoInterval); pomoInterval = null;
          state = createDefaultState();
          state.revisions.orderIds = shuffleArray(state.cards.map((c) => c.id));
          save(); renderHeaderQuote(); render();
          toast('Démo réinitialisée !');
        });

        const main = document.getElementById('appMain');

        main.addEventListener('submit', (e) => {
          const form = e.target.closest('form[data-action="add-week-task"]');
          if (!form) return;
          e.preventDefault();
          const day = form.dataset.day;
          const input = form.querySelector('input');
          const text = input ? input.value.trim() : '';
          if (!text || !state.weeklyTodo.days[day]) return;
          state.weeklyTodo.days[day].push({ id: uid(), text, done: false });
          save(); render();
        });

        main.addEventListener('click', (e) => {
          const el = e.target.closest('[data-action]');
          if (!el) return;
          const act = el.dataset.action;
          const id = el.dataset.id;

          if (act === 'toggle-week-task') {
            const day = el.dataset.day;
            const task = (state.weeklyTodo.days[day] || []).find((t) => t.id === id);
            if (task) { task.done = el.checked; save(); render(); }
          } else if (act === 'del-week-task') {
            const day = el.dataset.day;
            state.weeklyTodo.days[day] = (state.weeklyTodo.days[day] || []).filter((t) => t.id !== id);
            save(); render();
          } else if (act === 'toggle-week-history') {
            state.weeklyTodo.showHistory = !state.weeklyTodo.showHistory;
            save(); render();
          } else if (act === 'archive-week-now') {
            const hasTasks = WEEK_DAYS.some((d) => (state.weeklyTodo.days[d] || []).length > 0);
            if (!hasTasks) {
              toast('Aucune tâche à archiver cette semaine.');
              return;
            }
            state.weeklyTodo.history = [
              {
                id: uid(),
                weekKey: state.weeklyTodo.weekKey,
                archivedAt: new Date().toLocaleDateString('fr-BE'),
                days: JSON.parse(JSON.stringify(state.weeklyTodo.days))
              },
              ...(state.weeklyTodo.history || [])
            ].slice(0, 16);
            state.weeklyTodo.days = createEmptyWeekDays();
            save(); render();
            toast('Semaine archivée dans l’historique !');
          } else if (act === 'toggle-prayer') {
            const p = state.religion.prayers.find((x) => x.id === id);
            if (p) { p.done = !p.done; save(); render(); }
          } else if (act === 'del-habit') {
            state.habits = state.habits.filter((h) => h.id !== id);
            save(); render();
          } else if (act === 'del-rel-custom') {
            state.religion.custom = state.religion.custom.filter((x) => x.id !== id);
            save(); render();
          } else if (act === 'toggle-lock') {
            const b = state.timeBlocks.find((x) => x.id === id);
            if (b) { b.locked = !b.locked; save(); render(); }
          } else if (act === 'del-block') {
            state.timeBlocks = state.timeBlocks.filter((x) => x.id !== id);
            save(); render();
          } else if (act === 'select-course') {
            state.selectedCourseId = id;
            const c = state.courses.find((x) => x.id === id);
            if (c && c.chapters.length) state.selectedChapterId = c.chapters[0].id;
            save(); render();
          } else if (act === 'select-chapter') {
            state.selectedChapterId = id;
            save(); render();
          } else if (act === 'select-subtab') {
            state.courseSubtab = el.dataset.sub;
            save(); render();
          } else if (act === 'rev-mode') {
            state.revisions.mode = el.dataset.mode;
            state.revisions.flipped = false;
            save(); render();
          } else if (act === 'rev-right' || act === 'rev-wrong') {
            const pool = getFilteredCardPool();
            const card = pool.length ? pool[state.revisions.index % pool.length] : null;
            if (card) recordCardResult(card, act === 'rev-right');
          } else if (act === 'quiz-opt') {
            const pool = getFilteredCardPool();
            const card = pool.length ? pool[state.revisions.index % pool.length] : null;
            if (card) recordCardResult(card, parseInt(el.dataset.idx, 10) === card.quizAnswer);
          } else if (act === 'mistake-filter') {
            state.mistakeFilter = id;
            save(); render();
          } else if (act === 'resolve-mistake') {
            state.mistakes = state.mistakes.filter((m) => m.id !== id);
            save(); render();
          } else if (act === 'del-budget') {
            state.budget = state.budget.filter((t) => t.id !== id);
            save(); render();
          } else if (act === 'toggle-wish') {
            const w = state.wishlist.find((x) => x.id === id);
            if (w) { w.status = w.status === 'saved' ? 'pending' : 'saved'; save(); render(); }
          } else if (act === 'del-wish') {
            state.wishlist = state.wishlist.filter((x) => x.id !== id);
            save(); render();
          } else if (act === 'marvel-tab') {
            state.personal.marvelTab = el.dataset.phase;
            save(); render();
          } else if (act === 'mark-watched') {
            const m = state.personal.marvelMovies.find((x) => x.id === id);
            if (m) { m.watched = !m.watched; save(); render(); }
          }
        });

        main.addEventListener('change', (e) => {
          const el = e.target;
          const act = el.dataset.action;
          const id = el.dataset.id;
          if (!act) return;

          if (act === 'toggle-habit') {
            const h = state.habits.find((x) => x.id === id);
            if (h) { h.days[parseInt(el.dataset.day, 10)] = el.checked; save(); render(); }
          } else if (act === 'toggle-rel-custom') {
            const x = state.religion.custom.find((i) => i.id === id);
            if (x) { x.done = el.checked; save(); }
          } else if (act === 'toggle-deadline') {
            const d = state.deadlines.find((x) => x.id === id);
            if (d) { d.done = el.checked; save(); render(); }
          } else if (act === 'toggle-study') {
            const s = state.studyPlan.find((x) => x.id === id);
            if (s) { s.done = el.checked; save(); render(); }
          }
        });

        main.addEventListener('input', (e) => {
          const el = e.target;
          if (el.dataset.action === 'mistake-note') {
            const m = state.mistakes.find((x) => x.id === el.dataset.id);
            if (m) { m.note = el.value; save(); }
          }
        });
      };

      const init = () => {
        try {
          renderHeaderQuote();
          updateClock();
          setInterval(updateClock, 1000);
          fetchTemp();
          bindGlobalEvents();
          render();
        } catch (err) {}
      };

      if (document.readyState === 'loading') {
        document.addEventListener('DOMContentLoaded', init);
      } else {
        init();
      }
    })();
  </script>
</body>
</html>
