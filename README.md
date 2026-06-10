<!doctype html>
<html lang="en"><head><script src="/_sdk/telemetry_sdk.js"></script>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Cute Cat Photo Slideshow</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;700&amp;display=swap" rel="stylesheet">
  <style>
        body { font-family: 'DM Sans', sans-serif; }
        
        @keyframes float {
            0%, 100% { transform: translateY(0) rotate(0deg); }
            50% { transform: translateY(-15px) rotate(5deg); }
        }
        @keyframes floatAlt {
            0%, 100% { transform: translateY(0) rotate(0deg); }
            50% { transform: translateY(-12px) rotate(-8deg); }
        }
        @keyframes bounce {
            0%, 100% { transform: translateY(0) scale(1); }
            50% { transform: translateY(-10px) scale(1.1); }
        }
        @keyframes wiggle {
            0%, 100% { transform: rotate(0deg); }
            25% { transform: rotate(10deg); }
            75% { transform: rotate(-10deg); }
        }
        @keyframes fadeScale {
            from { opacity: 0; transform: scale(0.92); }
            to { opacity: 1; transform: scale(1); }
        }
        @keyframes pawWalk {
            0% { opacity: 0; transform: translateY(10px) rotate(-20deg); }
            20% { opacity: 1; }
            80% { opacity: 1; }
            100% { opacity: 0; transform: translateY(-10px) rotate(20deg); }
        }
        
        .cat-float { animation: float 3s ease-in-out infinite; }
        .cat-float-alt { animation: floatAlt 3.5s ease-in-out infinite; }
        .cat-bounce { animation: bounce 2s ease-in-out infinite; }
        .cat-wiggle { animation: wiggle 1.5s ease-in-out infinite; }
        .slide-active { animation: fadeScale 0.5s ease-out forwards; }
        .paw-anim { animation: pawWalk 2s ease-in-out infinite; }
        
        .slide-frame {
            border-radius: 24px;
            box-shadow: 0 8px 40px rgba(147, 180, 220, 0.3);
            border: 4px solid rgba(255, 255, 255, 0.7);
        }
        
        .dot { transition: all 0.3s; }
        .dot.active { transform: scale(1.4); }
        
        .nav-btn {
            transition: transform 0.2s, background 0.2s;
        }
        .nav-btn:hover { transform: scale(1.1); }
        .nav-btn:active { transform: scale(0.95); }
    </style>
  <script src="https://cdn.jsdelivr.net/npm/lucide@0.263.0/dist/umd/lucide.min.js" type="text/javascript"></script>
  <script src="/_sdk/data_sdk.js" type="text/javascript"></script>
  <script src="/_sdk/resizing_sdk.js" type="text/javascript"></script>
 </head>
 <body data-template-id="__page-root" class="min-h-screen flex items-center justify-center overflow-hidden relative" style="background: linear-gradient(135deg, rgb(219, 234, 254), rgb(191, 219, 254), rgb(224, 242, 254), rgb(199, 210, 254));">
  <!-- Floating cat decorations -->
  <div class="absolute top-6 left-6 text-3xl cat-float opacity-70">
   🐾
  </div>
  <div class="absolute top-12 right-10 text-2xl cat-float-alt opacity-60">
   🐱
  </div>
  <div class="absolute bottom-10 left-10 text-2xl cat-bounce opacity-60">
   😺
  </div>
  <div class="absolute bottom-8 right-8 text-3xl cat-wiggle opacity-50">
   🐾
  </div>
  <div class="absolute top-1/3 left-4 text-xl paw-anim opacity-40">
   🐾
  </div>
  <div class="absolute top-1/4 right-6 text-xl cat-float opacity-40" style="animation-delay:1s">
   ✨
  </div>
  <div class="absolute bottom-1/3 right-4 text-lg cat-float-alt opacity-50" style="animation-delay:0.5s">
   🐈
  </div>
  <div class="absolute top-2/3 left-8 text-lg paw-anim opacity-40" style="animation-delay:1.5s">
   🐾
  </div>
  <main class="relative z-10 flex flex-col items-center gap-6 p-6 w-full max-w-lg">
   <h1 data-template-id="slideshow-title" class="canva-text font-bold text-center drop-shadow-sm" style="color: rgb(59, 89, 152); font-weight: 700; font-style: normal; font-size: 28px;">🐱 My Cute Cats 🐱</h1><!-- Slideshow -->
   <div class="relative w-full" style="aspect-ratio: 16/9;">
    <div id="slides-container" class="w-full h-full relative">
     <img data-template-id="slide-1" class="canva-image absolute inset-0 w-full h-full object-cover slide-frame slide-active" loading="lazy" src="https://images.pexels.com/photos/28808508/pexels-photo-28808508.jpeg?auto=compress&amp;cs=tinysrgb&amp;w=800" alt="Adorable calico cat sleeping peacefully on a textured brown blanket indoors."> <img data-template-id="slide-2" class="canva-image absolute inset-0 w-full h-full object-cover slide-frame hidden" loading="lazy" src="https://images.pexels.com/photos/12940576/pexels-photo-12940576.jpeg?auto=compress&amp;cs=tinysrgb&amp;w=800" alt="A fluffy kitten curiously exploring vibrant flowers in a sunny garden scene."> <img data-template-id="slide-3" class="canva-image absolute inset-0 w-full h-full object-cover slide-frame hidden" loading="lazy" src="https://images.pexels.com/photos/36933504/pexels-photo-36933504.jpeg?auto=compress&amp;cs=tinysrgb&amp;w=800" alt="Portrait of a fluffy white cat with striking blue eyes against a neutral background."> <img data-template-id="slide-4" class="canva-image absolute inset-0 w-full h-full object-cover slide-frame hidden" loading="lazy" src="https://images.pexels.com/photos/9771422/pexels-photo-9771422.jpeg?auto=compress&amp;cs=tinysrgb&amp;w=800" alt="Adorable tabby cat playing with a vibrant yarn ball on a carpet.">
    </div><!-- Arrows --> <button type="button" class="nav-btn absolute left-[-18px] top-1/2 -translate-y-1/2 w-10 h-10 rounded-full bg-white/80 shadow-lg flex items-center justify-center text-lg" onclick="prevSlide()" aria-label="Previous slide">◀</button> <button type="button" class="nav-btn absolute right-[-18px] top-1/2 -translate-y-1/2 w-10 h-10 rounded-full bg-white/80 shadow-lg flex items-center justify-center text-lg" onclick="nextSlide()" aria-label="Next slide">▶</button> <!-- Cat on top -->
    <div class="absolute -top-5 left-1/2 -translate-x-1/2 text-2xl cat-bounce">
     😻
    </div>
   </div><!-- Dots -->
   <div class="flex gap-3 items-center">
    <button type="button" class="dot w-3 h-3 rounded-full bg-white active shadow" onclick="goTo(0)" aria-label="Slide 1"></button> <button type="button" class="dot w-3 h-3 rounded-full bg-white/50 shadow" onclick="goTo(1)" aria-label="Slide 2"></button> <button type="button" class="dot w-3 h-3 rounded-full bg-white/50 shadow" onclick="goTo(2)" aria-label="Slide 3"></button> <button type="button" class="dot w-3 h-3 rounded-full bg-white/50 shadow" onclick="goTo(3)" aria-label="Slide 4"></button>
   </div>
   <p data-template-id="slideshow-caption" class="canva-text text-center text-sm opacity-80" style="color: rgb(100, 130, 173); font-weight: 500; font-style: normal; font-size: 16px;">Swipe through the cutest moments ♡</p>
  </main>
  <script src="/_sdk/editing_sdk.js"></script>
  <script>
        const slides = document.querySelectorAll('#slides-container img');
        const dots = document.querySelectorAll('.dot');
        let current = 0;
        let timer;

        function goTo(i) {
            slides[current].classList.add('hidden');
            slides[current].classList.remove('slide-active');
            dots[current].classList.remove('active', 'bg-white');
            dots[current].classList.add('bg-white/50');
            current = i;
            slides[current].classList.remove('hidden');
            slides[current].classList.add('slide-active');
            dots[current].classList.add('active', 'bg-white');
            dots[current].classList.remove('bg-white/50');
            resetTimer();
        }

        function nextSlide() { goTo((current + 1) % 4); }
        function prevSlide() { goTo((current + 3) % 4); }
        function resetTimer() { clearInterval(timer); timer = setInterval(nextSlide, 5000); }
        resetTimer();
    </script>
 <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'a09a56028b4fb995',t:'MTc4MTExNTA1OQ=='};var a=document.createElement('script');a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script>
</body></html>
