<!doctype html>
<html lang="en"><head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Bitcoin Pizza Day</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <script src="https://cdn.jsdelivr.net/npm/lucide@0.263.0/dist/umd/lucide.min.js"></script>
  <link href="https://fonts.googleapis.com/css2?family=Fraunces:wght@400;700;900&amp;family=DM+Sans:wght@400;500;700&amp;display=swap" rel="stylesheet">
  <style>
        :root { --vh: 1vh; }
        body { font-family: 'DM Sans', sans-serif; }
        .font-display { font-family: 'Fraunces', serif; }
        
        @keyframes fadeUp {
            from { opacity: 0; transform: translateY(40px); }
            to { opacity: 1; transform: translateY(0); }
        }
        @keyframes pulse-glow {
            0%, 100% { box-shadow: 0 0 20px rgba(247, 147, 26, 0.3); }
            50% { box-shadow: 0 0 40px rgba(247, 147, 26, 0.6); }
        }
        @keyframes float {
            0%, 100% { transform: translateY(0px) rotate(0deg); }
            50% { transform: translateY(-10px) rotate(2deg); }
        }
        .animate-in { animation: fadeUp 0.8s ease forwards; opacity: 0; }
        .delay-1 { animation-delay: 0.2s; }
        .delay-2 { animation-delay: 0.4s; }
        .delay-3 { animation-delay: 0.6s; }
        .delay-4 { animation-delay: 0.8s; }
        .glow { animation: pulse-glow 2s infinite; }
        .float { animation: float 4s ease-in-out infinite; }
        
        .hidden-section { opacity: 0; transform: translateY(50px); transition: all 0.8s cubic-bezier(0.16, 1, 0.3, 1); }
        .visible-section { opacity: 1; transform: translateY(0); }
        
        .hero-gradient { background: radial-gradient(ellipse at center bottom, rgba(247,147,26,0.15) 0%, transparent 60%); }
        .counter-text { font-variant-numeric: tabular-nums; }
    </style>
  <script src="/_sdk/data_sdk.js" type="text/javascript"></script>
  <script src="/_sdk/resizing_sdk.js" type="text/javascript"></script>
 </head>
 <body data-template-id="__page-root" class="w-full min-h-screen overflow-x-hidden" style="background: rgb(13, 13, 13);"><!-- Hero -->
  <section class="relative flex flex-col items-center justify-center text-center px-6" style="min-height: calc(100 * min(var(--vh, 1vh), 1vh))">
   <div class="hero-gradient absolute inset-0"></div>
   <div class="relative z-10 max-w-4xl mx-auto">
    <p data-template-id="hero-date" class="canva-text animate-in text-sm uppercase tracking-widest mb-4" style="color: rgb(247, 147, 26); font-weight: 700; font-style: normal; font-size: 16px;">May 22, 2010</p>
    <h1 data-template-id="hero-title" class="canva-text font-display animate-in delay-1" style="color: rgb(255, 255, 255); font-weight: 900; font-style: normal; font-size: 48px;">The Day Someone Paid 10,000 Bitcoin for Two Pizzas</h1>
    <p data-template-id="hero-subtitle" class="canva-text animate-in delay-2 mt-6 text-lg max-w-2xl mx-auto leading-relaxed" style="color: rgb(163, 163, 163); font-weight: 400; font-style: normal; font-size: 16px;">It was the first real-world transaction using Bitcoin — and it changed everything.</p>
    <div class="animate-in delay-3 mt-10 float"><img data-template-id="hero-pizza-img" class="canva-image w-64 h-64 rounded-full object-cover mx-auto glow" loading="lazy" src="https://images.pexels.com/photos/315755/pexels-photo-315755.jpeg?auto=compress&amp;cs=tinysrgb&amp;w=1280" alt="High-angle view of pizza topped with olives, arugula, and cheese">
    </div>
    <div class="animate-in delay-4 mt-8"><button onclick="document.getElementById('story').scrollIntoView({behavior:'smooth'})" class="inline-flex items-center gap-2 px-6 py-3 rounded-full bg-orange-500 text-white font-semibold hover:bg-orange-600 transition"> <span>Read the Story</span> <i data-lucide="chevron-down" style="width:18px;height:18px;"></i> </button>
    </div>
   </div>
  </section><!-- Story Sections -->
  <main id="story" class="max-w-4xl mx-auto px-6 py-20 space-y-32"><!-- Section 1: The Post -->
   <section class="hidden-section grid md:grid-cols-2 gap-10 items-center">
    <div><img data-template-id="forum-img" class="canva-image w-full h-64 object-cover rounded-2xl" loading="lazy" src="https://images.pexels.com/photos/5380603/pexels-photo-5380603.jpeg?auto=compress&amp;cs=tinysrgb&amp;w=800" alt="Dark room setup with code displayed on PC monitors">
    </div>
    <div>
     <h2 data-template-id="section1-title" class="canva-text font-display mb-4" style="color: rgb(247, 147, 26); font-weight: 700; font-style: normal; font-size: 28px;">The Forum Post</h2>
     <p data-template-id="section1-text" class="canva-text leading-relaxed" style="color: rgb(212, 212, 212); font-weight: 400; font-style: normal; font-size: 16px;">On May 18, 2010, programmer Laszlo Hanyecz posted on BitcoinTalk: "I'll pay 10,000 bitcoins for a couple of pizzas... maybe two large ones so I have some left over for the next day." At the time, 10,000 BTC was worth about $41.</p>
    </div>
   </section><!-- Section 2: The Deal -->
   <section class="hidden-section grid md:grid-cols-2 gap-10 items-center">
    <div class="order-2 md:order-1">
     <h2 data-template-id="section2-title" class="canva-text font-display mb-4" style="color: rgb(247, 147, 26); font-weight: 700; font-style: normal; font-size: 28px;">The Deal Is Done</h2>
     <p data-template-id="section2-text" class="canva-text leading-relaxed" style="color: rgb(212, 212, 212); font-weight: 400; font-style: normal; font-size: 16px;">Four days later, a British man named Jeremy Sturdivant (jercos) took Laszlo up on his offer. He ordered two Papa John's pizzas delivered to Laszlo's home in Jacksonville, Florida — and received 10,000 BTC in return.</p>
    </div>
    <div class="order-1 md:order-2"><img data-template-id="delivery-img" class="canva-image w-full h-64 object-cover rounded-2xl" loading="lazy" src="https://images.pexels.com/photos/5848256/pexels-photo-5848256.jpeg?auto=compress&amp;cs=tinysrgb&amp;w=800" alt="A delicious gourmet pizza with toppings in an open box, shot from above">
    </div>
   </section><!-- Section 3: The Value -->
   <section class="hidden-section text-center">
    <h2 data-template-id="section3-title" class="canva-text font-display mb-4" style="color: rgb(255, 255, 255); font-weight: 900; font-style: normal; font-size: 32px;">Then vs Now</h2>
    <p data-template-id="section3-text" class="canva-text leading-relaxed max-w-2xl mx-auto mb-10" style="color: rgb(163, 163, 163); font-weight: 400; font-style: normal; font-size: 16px;">Those two pizzas cost about $41 in 2010. Today, 10,000 BTC would be worth over a billion dollars — making them the most expensive pizzas in human history.</p>
    <div class="grid sm:grid-cols-2 gap-6 max-w-xl mx-auto">
     <div data-template-id="card-then" class="canva-card p-6 rounded-2xl" style="background: rgb(26, 26, 26);">
      <p data-template-id="card-then-label" class="canva-text text-sm uppercase tracking-wide mb-2" style="color: rgb(115, 115, 115); font-weight: 400; font-style: normal; font-size: 16px;">Value in 2010</p>
      <p data-template-id="card-then-value" class="canva-text font-display text-3xl font-bold" style="color: rgb(255, 255, 255); font-weight: 400; font-style: normal; font-size: 16px;">$41</p>
     </div>
     <div data-template-id="card-now" class="canva-card p-6 rounded-2xl glow" style="background: rgb(26, 26, 26);">
      <p data-template-id="card-now-label" class="canva-text text-sm uppercase tracking-wide mb-2" style="color: rgb(247, 147, 26); font-weight: 400; font-style: normal; font-size: 16px;">Value Today (approx.)</p>
      <p id="btc-counter" class="canva-text font-display text-3xl font-bold counter-text" data-template-id="card-now-value" style="color: rgb(247, 147, 26);"></p>
     </div>
    </div>
   </section><!-- Section 4: Legacy -->
   <section class="hidden-section text-center"><img data-template-id="bitcoin-img" class="canva-image w-48 h-48 rounded-full object-cover mx-auto mb-8 glow" loading="lazy" src="https://images.pexels.com/photos/844124/pexels-photo-844124.jpeg?auto=compress&amp;cs=tinysrgb&amp;w=800" alt="Bitcoin, Ethereum, and Ripple coins illustrating modern digital currency">
    <h2 data-template-id="section4-title" class="canva-text font-display mb-4" style="color: rgb(255, 255, 255); font-weight: 900; font-style: normal; font-size: 32px;">A Legacy Carved in Pepperoni</h2>
    <p data-template-id="section4-text" class="canva-text leading-relaxed max-w-2xl mx-auto" style="color: rgb(212, 212, 212); font-weight: 400; font-style: normal; font-size: 16px;">Every May 22nd, the crypto community celebrates Bitcoin Pizza Day. It's a reminder of how far Bitcoin has come — and that sometimes, the best investments are the ones you enjoy eating.</p>
   </section>
  </main><!-- Footer -->
  <footer class="text-center py-12 px-6">
   <p data-template-id="footer-text" class="canva-text text-sm opacity-60" style="color: rgb(115, 115, 115); font-weight: 400; font-style: normal; font-size: 16px;">Bitcoin Pizza Day • May 22, 2010 — the transaction that started it all.</p>
  </footer>
  <script src="/_sdk/editing_sdk.js"></script>
  <script>
        lucide.createIcons();

        // Scroll reveal
        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('visible-section');
                }
            });
        }, { threshold: 0.15 });
        document.querySelectorAll('.hidden-section').forEach(el => observer.observe(el));

        // Animated counter
        const counterEl = document.getElementById('btc-counter');
        let counted = false;
        const counterObserver = new IntersectionObserver((entries) => {
            if (entries[0].isIntersecting && !counted) {
                counted = true;
                animateCounter(0, 1070000000, 2000);
            }
        }, { threshold: 0.5 });
        counterObserver.observe(counterEl);

        function animateCounter(start, end, duration) {
            const startTime = performance.now();
            function update(now) {
                const elapsed = now - startTime;
                const progress = Math.min(elapsed / duration, 1);
                const eased = 1 - Math.pow(1 - progress, 3);
                const value = Math.floor(start + (end - start) * eased);
                counterEl.textContent = '$' + value.toLocaleString();
                if (progress < 1) requestAnimationFrame(update);
            }
            requestAnimationFrame(update);
        }
    </script>
 <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9fe8fe8bd2591fb1',t:'MTc3OTI1NTQ5Ny4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script>
</body></html>