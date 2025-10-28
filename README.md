# sparkverse-site<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>SparkVerse — Confident Voices. Real Skills.</title>
  <meta name="description" content="SparkVerse builds confident communicators through fun, structured programs like KidSpark. Learn, practice, and shine." />
  <link rel="icon" href="/favicon.ico" />
  <!-- Tailwind via CDN for zero-build static hosting -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            navy: { DEFAULT: '#0b2545' },
            orange: { DEFAULT: '#ff7a00' },
            silver: { DEFAULT: '#e5e7eb' }
          },
          boxShadow: {
            glow: '0 10px 30px rgba(255,122,0,.25)'
          }
        }
      }
    }
  </script>
  <!-- Open Graph -->
  <meta property="og:title" content="SparkVerse — Confident Voices. Real Skills." />
  <meta property="og:description" content="KidSpark & more: practical, playful speaking and leadership programs for kids." />
  <meta property="og:type" content="website" />
  <meta property="og:image" content="/og-image.jpg" />
  <meta property="og:url" content="https://thesparkverse.com/" />
  <!-- Schema.org -->
  <script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "Organization",
    "name": "SparkVerse",
    "url": "https://thesparkverse.com/",
    "logo": "/logo.png",
    "sameAs": [
      "https://www.instagram.com/yourhandle",
      "https://www.facebook.com/yourpage",
      "https://www.linkedin.com/company/yourcompany"
    ]
  }
  </script>
  <style>
    /* fallback for when Tailwind hasn't loaded yet */
    .no-js-hidden{display:none}
  </style>
</head>
<body class="bg-white text-navy selection:bg-orange/20 selection:text-navy">
  <!-- Top Bar -->
  <header class="sticky top-0 z-50 backdrop-blur bg-white/80 border-b border-silver">
    <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
      <a href="#home" class="flex items-center gap-2 font-bold text-lg">
        <span class="inline-block w-8 h-8 rounded-2xl bg-orange"></span>
        <span>SparkVerse</span>
      </a>
      <nav class="hidden md:flex items-center gap-8 font-medium">
        <a href="#programs" class="hover:text-orange">Programs</a>
        <a href="#kidspark" class="hover:text-orange">KidSpark</a>
        <a href="#about" class="hover:text-orange">About</a>
        <a href="#faq" class="hover:text-orange">FAQ</a>
        <a href="#enroll" class="px-4 py-2 rounded-xl bg-orange text-white shadow-glow hover:shadow-none transition">Enroll</a>
      </nav>
      <button id="menuBtn" class="md:hidden p-2 rounded-lg border border-silver" aria-label="Open menu">☰</button>
    </div>
    <div id="mobileMenu" class="md:hidden hidden border-t border-silver">
      <nav class="px-4 py-3 flex flex-col gap-3">
        <a href="#programs" class="hover:text-orange">Programs</a>
        <a href="#kidspark" class="hover:text-orange">KidSpark</a>
        <a href="#about" class="hover:text-orange">About</a>
        <a href="#faq" class="hover:text-orange">FAQ</a>
        <a href="#enroll" class="px-4 py-2 rounded-xl bg-orange text-white text-center">Enroll</a>
      </nav>
    </div>
  </header>

  <!-- Hero -->
  <section id="home" class="relative overflow-hidden">
    <div class="absolute inset-0 -z-10 bg-gradient-to-br from-silver to-white"></div>
    <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 py-20">
      <div class="grid lg:grid-cols-2 gap-10 items-center">
        <div>
          <h1 class="text-4xl sm:text-5xl font-extrabold leading-tight">Confident Voices. <span class="text-orange">Real Skills.</span></h1>
          <p class="mt-5 text-lg text-navy/80">SparkVerse helps kids (7–12) become clear, kind, and courageous communicators. Structured. Playful. Outcome-driven.</p>
          <div class="mt-8 flex flex-wrap gap-3">
            <a href="#enroll" class="px-5 py-3 rounded-xl bg-orange text-white shadow-glow hover:shadow-none transition">Enroll Now</a>
            <a href="#why" class="px-5 py-3 rounded-xl border border-navy/10 hover:border-orange">Why KidSpark?</a>
          </div>
          <ul class="mt-6 grid sm:grid-cols-3 gap-3 text-sm">
            <li class="p-3 rounded-xl bg-white border border-silver">Live classes</li>
            <li class="p-3 rounded-xl bg-white border border-silver">Printable practice</li>
            <li class="p-3 rounded-xl bg-white border border-silver">Friendly feedback</li>
          </ul>
        </div>
        <div class="relative">
          <div class="aspect-video rounded-2xl border border-silver bg-white shadow-sm flex items-center justify-center">
            <span class="text-navy/50">Hero image / video placeholder</span>
          </div>
          <p class="mt-3 text-xs text-navy/60">Tip: replace with a short founder video or class clip.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Programs overview -->
  <section id="programs" class="py-14 bg-white">
    <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
      <h2 class="text-3xl font-bold">Programs</h2>
      <p class="mt-2 text-navy/80 max-w-2xl">Practical communication programs that scale from first words on stage to polished presentations.</p>
      <div class="mt-8 grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
        <article class="p-6 rounded-2xl border border-silver">
          <h3 class="font-semibold text-xl">KidSpark</h3>
          <p class="mt-2 text-navy/80">Weekly online small-group sessions for ages 7–12: public speaking, storytelling, and social confidence.</p>
          <a href="#kidspark" class="mt-4 inline-block text-orange font-semibold">Learn more →</a>
        </article>
        <article class="p-6 rounded-2xl border border-silver">
          <h3 class="font-semibold text-xl">1:1 Coaching</h3>
          <p class="mt-2 text-navy/80">Personalized coaching for kids who want extra reps for competitions, debates, or school events.</p>
        </article>
        <article class="p-6 rounded-2xl border border-silver">
          <h3 class="font-semibold text-xl">Workshops</h3>
          <p class="mt-2 text-navy/80">Pop-up masterclasses (Story Lab, Debate Day, News Anchor Studio) with printed take-home worksheets.</p>
        </article>
      </div>
    </div>
  </section>

  <!-- KidSpark spotlight -->
  <section id="kidspark" class="py-16 bg-gradient-to-b from-white to-silver/40">
    <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
      <div class="grid lg:grid-cols-2 gap-10 items-start">
        <div>
          <h2 class="text-3xl font-bold">KidSpark — Speak Up, Shine Bright</h2>
          <ul class="mt-4 space-y-3 text-navy/90">
            <li>• Cohort size: 10–12 kids</li>
            <li>• Format: Live on Zoom + printable practice packs</li>
            <li>• Price: $99/mo (founder discount available)</li>
            <li>• Start date: Nov 5 (rolling cohorts monthly)</li>
          </ul>
          <div id="why" class="mt-6 p-5 rounded-2xl bg-white border border-silver">
            <h3 class="font-semibold">Why KidSpark works</h3>
            <ol class="mt-2 list-decimal list-inside space-y-1 text-navy/80">
              <li>Small, safe groups → faster confidence growth</li>
              <li>Clear frameworks (e.g., 3S/3P, 3F/3T) → easier practice</li>
              <li>Weekly reps + friendly feedback → lasting skills</li>
            </ol>
          </div>
        </div>
        <div>
          <div class="rounded-2xl border border-silver bg-white p-4">
            <h3 class="font-semibold text-lg">Sample Schedule</h3>
            <table class="mt-3 w-full text-sm">
              <thead>
                <tr class="text-left text-navy/60">
                  <th class="py-2">Week</th>
                  <th class="py-2">Theme</th>
                  <th class="py-2">Output</th>
                </tr>
              </thead>
              <tbody>
                <tr class="border-t border-silver/60">
                  <td class="py-2">1</td>
                  <td class="py-2">Own Your Voice</td>
                  <td class="py-2">30–60s intro talk</td>
                </tr>
                <tr class="border-t border-silver/60">
                  <td class="py-2">2</td>
                  <td class="py-2">Story Basics</td>
                  <td class="py-2">1-min story</td>
                </tr>
                <tr class="border-t border-silver/60">
                  <td class="py-2">3</td>
                  <td class="py-2">Show & Tell Pro</td>
                  <td class="py-2">Props talk</td>
                </tr>
                <tr class="border-t border-silver/60">
                  <td class="py-2">4</td>
                  <td class="py-2">Friendly Debate</td>
                  <td class="py-2">2-min mini-debate</td>
                </tr>
              </tbody>
            </table>
          </div>
          <p class="mt-3 text-xs text-navy/60">Note: adjust themes to match current cohort goals.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Testimonials -->
  <section class="py-16 bg-white">
    <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
      <h2 class="text-3xl font-bold">What parents say</h2>
      <div class="mt-8 grid md:grid-cols-3 gap-6">
        <figure class="p-6 rounded-2xl border border-silver bg-gradient-to-br from-white to-silver/30">
          <blockquote class="text-navy/90">“My daughter can’t wait for class day. She volunteered in school for the first time!”</blockquote>
          <figcaption class="mt-3 text-sm text-navy/60">— A Parent</figcaption>
        </figure>
        <figure class="p-6 rounded-2xl border border-silver bg-gradient-to-br from-white to-silver/30">
          <blockquote class="text-navy/90">“Clear structure + fun activities. Confidence improved in weeks.”</blockquote>
          <figcaption class="mt-3 text-sm text-navy/60">— K. Patel</figcaption>
        </figure>
        <figure class="p-6 rounded-2xl border border-silver bg-gradient-to-br from-white to-silver/30">
          <blockquote class="text-navy/90">“We love the printable packs. Easy to practice at home.”</blockquote>
          <figcaption class="mt-3 text-sm text-navy/60">— R. Sharma</figcaption>
        </figure>
      </div>
    </div>
  </section>

  <!-- Enroll / CTA -->
  <section id="enroll" class="py-16 bg-gradient-to-tr from-silver/50 to-white">
    <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
      <div class="grid lg:grid-cols-2 gap-10 items-start">
        <div>
          <h2 class="text-3xl font-bold">Enroll in KidSpark</h2>
          <p class="mt-2 text-navy/80">Reserve a seat in the next cohort. We’ll confirm by email with your class time and Zoom link.</p>
          <ul class="mt-4 space-y-2 text-navy/80">
            <li>• $99/month (founder discount available)</li>
            <li>• 12 seats per cohort</li>
            <li>• 45–60 minute weekly sessions</li>
          </ul>
          <a href="#form" class="mt-6 inline-block px-5 py-3 rounded-xl bg-orange text-white shadow-glow">Go to form ↓</a>
        </div>
        <div id="form" class="rounded-2xl border border-silver bg-white p-4">
          <!-- Replace the src below with your actual Google Form "embed" link -->
          <div class="aspect-[4/3] w-full border border-silver rounded-xl overflow-hidden">
            <iframe title="KidSpark Enrollment Form" src="https://docs.google.com/forms/d/e/1FAIpQLSf-placeholder/viewform?embedded=true" class="w-full h-full"></iframe>
          </div>
          <p class="mt-2 text-xs text-navy/60">Tip: In Google Forms, use the "+" menu → "Get pre-filled link" or "Send" → "</>" to copy the embed code.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- FAQ -->
  <section id="faq" class="py-16 bg-white">
    <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
      <h2 class="text-3xl font-bold">FAQ</h2>
      <div class="mt-8 grid gap-4">
        <details class="p-4 border border-silver rounded-xl">
          <summary class="font-semibold cursor-pointer">What age range is best?</summary>
          <p class="mt-2 text-navy/80">We currently run for ages 7–12. If your child is outside this range, reach out—we may have a group coming soon.</p>
        </details>
        <details class="p-4 border border-silver rounded-xl">
          <summary class="font-semibold cursor-pointer">How many kids per cohort?</summary>
          <p class="mt-2 text-navy/80">10–12 for optimal practice time and feedback.</p>
        </details>
        <details class="p-4 border border-silver rounded-xl">
          <summary class="font-semibold cursor-pointer">Refunds / rescheduling?</summary>
          <p class="mt-2 text-navy/80">We offer a 100% refund before the first session. After that, we can move you to a future cohort if needed.</p>
        </details>
      </div>
    </div>
  </section>

  <!-- About -->
  <section id="about" class="py-16 bg-gradient-to-t from-silver/40 to-white">
    <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
      <div class="grid lg:grid-cols-2 gap-10 items-center">
        <div>
          <h2 class="text-3xl font-bold">About SparkVerse</h2>
          <p class="mt-3 text-navy/80">Founded by Shashi Regmi, SparkVerse combines enterprise-grade coaching frameworks with kid-friendly fun. We believe confidence starts early—and practice makes permanent.</p>
          <div class="mt-4 text-sm text-navy/60">LLC: Spark Universe LLC · Based in VA</div>
        </div>
        <div class="aspect-video rounded-2xl border border-silver bg-white/80 flex items-center justify-center">
          <span class="text-navy/50">Founder photo / brand collage placeholder</span>
        </div>
      </div>
    </div>
  </section>

  <!-- Footer -->
  <footer class="py-10 border-t border-silver bg-white">
    <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 grid md:grid-cols-3 gap-6 items-start">
      <div>
        <div class="flex items-center gap-2 font-bold text-lg">
          <span class="inline-block w-8 h-8 rounded-2xl bg-orange"></span>
          <span>SparkVerse</span>
        </div>
        <p class="mt-2 text-sm text-navy/70">Confidence begins early. Practical, playful programs for real-world speaking and leadership.</p>
      </div>
      <nav class="text-sm space-y-2">
        <a href="#programs" class="block hover:text-orange">Programs</a>
        <a href="#kidspark" class="block hover:text-orange">KidSpark</a>
        <a href="#faq" class="block hover:text-orange">FAQ</a>
        <a href="#enroll" class="block hover:text-orange">Enroll</a>
      </nav>
      <div class="text-sm">
        <div class="font-semibold">Contact</div>
        <p class="mt-1 text-navy/70">Email: hello@sparkverse.com</p>
        <p class="text-navy/70">WhatsApp: +1 (xxx) xxx-xxxx</p>
        <div class="mt-3 flex gap-3 text-navy/70">
          <a href="#" aria-label="Instagram" class="hover:text-orange">Instagram</a>
          <a href="#" aria-label="Facebook" class="hover:text-orange">Facebook</a>
          <a href="#" aria-label="LinkedIn" class="hover:text-orange">LinkedIn</a>
        </div>
      </div>
    </div>
    <div class="mt-6 text-center text-xs text-navy/50">© <span id="y"></span> SparkVerse. All rights reserved.</div>
  </footer>

  <!-- Minimal JS -->
  <script>
    document.getElementById('menuBtn').addEventListener('click', () => {
      const m = document.getElementById('mobileMenu');
      m.classList.toggle('hidden');
    });
    document.getElementById('y').textContent = new Date().getFullYear();
  </script>

  <!-- Optional: simple privacy-friendly analytics (e.g., Plausible). Replace domain. -->
  <!-- <script defer data-domain="sparkverse.com" src="https://plausible.io/js/script.js"></script> -->
</body>
</html>
