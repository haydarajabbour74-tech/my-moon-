<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>شهودااتي | وجه الخير</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@400;500;700;800&family=Amiri:wght@400;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-dark: #14080a;
      --bg-card: rgba(42, 16, 20, 0.82);
      --burgundy: #7a1c28;
      --burgundy-bright: #a32638;
      --rose: #d96b78;
      --gold: #e6c280;
      --text: #fdf6f0;
      --muted: #d8c3ba;
      --border: rgba(230, 194, 128, 0.28);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      width: 100%;
      max-width: 100vw;
      overflow-x: clip;
      touch-action: pan-y;
    }

    body {
      font-family: 'Tajawal', sans-serif;
      background:
        radial-gradient(circle at top right, #3a0f16, var(--bg-dark) 60%),
        radial-gradient(circle at bottom left, #2a0c12, var(--bg-dark) 72%);
      color: var(--text);
      min-height: 100vh;
      line-height: 1.85;
    }

    #stars-canvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 0;
    }

    .app {
      position: relative;
      z-index: 1;
      width: 100%;
      max-width: 540px;
      margin: 0 auto;
      min-height: 100vh;
      padding: 22px 16px 56px;
      display: flex;
      flex-direction: column;
      justify-content: center;
    }

    .progress-wrap {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 14px;
      font-size: 0.85rem;
      color: var(--muted);
    }

    .progress-bar {
      flex: 1;
      height: 6px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.1);
      overflow: hidden;
    }

    .progress-fill {
      height: 100%;
      width: 12%;
      background: linear-gradient(90deg, var(--rose), var(--gold));
      transition: width 0.45s ease;
    }

    .stage-card {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: 26px;
      padding: 28px 20px;
      text-align: center;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.45);
      backdrop-filter: blur(12px);
      animation: fadeStep 0.45s ease;
    }

    @keyframes fadeStep {
      from { opacity: 0; transform: translateY(10px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .tag {
      display: inline-block;
      padding: 5px 14px;
      border-radius: 999px;
      background: rgba(230, 194, 128, 0.13);
      border: 1px solid var(--border);
      color: var(--gold);
      font-size: 0.85rem;
      margin-bottom: 16px;
    }

    .msg {
      font-family: 'Amiri', serif;
      font-size: 1.55rem;
      line-height: 1.9;
      color: var(--text);
      margin-bottom: 26px;
    }

    .letter-box {
      text-align: right;
      font-family: 'Amiri', serif;
      font-size: 1.24rem;
      line-height: 2.05;
      color: var(--text);
      white-space: pre-line;
      background: rgba(20, 8, 10, 0.48);
      border: 1px solid rgba(230, 194, 128, 0.2);
      border-radius: 20px;
      padding: 20px 16px;
      margin-bottom: 22px;
    }

    .btn {
      width: 100%;
      border: 1px solid rgba(230, 194, 128, 0.42);
      border-radius: 999px;
      padding: 15px 22px;
      font-family: 'Tajawal', sans-serif;
      font-size: 1.08rem;
      font-weight: 700;
      color: #fff;
      background: linear-gradient(135deg, var(--burgundy), var(--burgundy-bright));
      cursor: pointer;
      box-shadow: 0 10px 26px rgba(122, 28, 40, 0.45);
      transition: filter 0.25s ease, opacity 0.25s ease;
    }

    .btn:hover {
      filter: brightness(1.08);
    }

    .btn-gold {
      background: linear-gradient(135deg, var(--rose), var(--gold));
      color: #190b0e;
      border-color: rgba(255, 255, 255, 0.45);
    }

    .photo-stage {
      position: relative;
      width: 100%;
      max-width: 350px;
      margin: 0 auto 16px;
      border-radius: 22px;
      overflow: hidden;
      border: 2px solid rgba(230, 194, 128, 0.45);
      box-shadow: 0 16px 36px rgba(0, 0, 0, 0.5);
      background: #1d0c10;
    }

    .photo-stage img {
      width: 100%;
      height: 410px;
      object-fit: cover;
      object-position: center 20%;
      display: block;
    }

    .pointer-arrow {
      position: absolute;
      transform: translate(-50%, -50%);
      background: rgba(20, 8, 10, 0.88);
      border: 1.5px solid var(--gold);
      color: var(--gold);
      border-radius: 999px;
      padding: 4px 10px;
      font-size: 0.82rem;
      font-weight: 700;
      pointer-events: none;
      box-shadow: 0 4px 14px rgba(0, 0, 0, 0.5);
      transition: opacity 0.25s ease;
    }

    .pointer-arrow.active {
      background: var(--gold);
      color: #190b0e;
      box-shadow: 0 0 18px rgba(230, 194, 128, 0.9);
    }

    .pointer-arrow.done {
      opacity: 0.55;
      border-color: rgba(230, 194, 128, 0.35);
    }

    .part-buttons {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
      margin-bottom: 14px;
    }

    .part-btn {
      padding: 11px 6px;
      border-radius: 14px;
      border: 1px solid var(--border);
      background: rgba(255, 255, 255, 0.06);
      color: var(--text);
      font-family: 'Tajawal', sans-serif;
      font-size: 0.92rem;
      font-weight: 700;
      cursor: pointer;
    }

    .part-btn.current {
      border-color: var(--gold);
      box-shadow: 0 0 0 2px rgba(230, 194, 128, 0.35);
    }

    .part-btn.visited {
      background: rgba(217, 107, 120, 0.24);
      border-color: var(--rose);
    }

    .part-reply {
      min-height: 86px;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 14px;
      border-radius: 18px;
      background: rgba(20, 8, 10, 0.55);
      border: 1px solid rgba(230, 194, 128, 0.25);
      font-family: 'Amiri', serif;
      font-size: 1.18rem;
      color: var(--gold);
      margin-bottom: 16px;
    }

    .guide-note {
      font-size: 0.88rem;
      color: var(--muted);
      margin-bottom: 12px;
    }

    .heart {
      position: fixed;
      pointer-events: none;
      animation: riseUp 3.2s ease-out forwards;
      z-index: 999;
    }

    @keyframes riseUp {
      0% { transform: translateY(0); opacity: 1; }
      100% { transform: translateY(-115vh); opacity: 0; }
    }
  </style>
</head>
<body>
  <canvas id="stars-canvas"></canvas>

  <main class="app">
    <div class="progress-wrap">
      <span id="step-label">الخطوة 1 من 8</span>
      <div class="progress-bar">
        <div class="progress-fill" id="progress-fill"></div>
      </div>
    </div>

    <section class="stage-card" id="stage"></section>
  </main>

  <script>
    document.addEventListener('gesturestart', (e) => e.preventDefault(), { passive: false });
    let lastTouchEnd = 0;
    document.addEventListener('touchend', (e) => {
      const now = Date.now();
      if (now - lastTouchEnd <= 300) e.preventDefault();
      lastTouchEnd = now;
    }, { passive: false });

    const TOTAL_STEPS = 8;
    let currentStep = 0;
    let activeArrow = 'eye';
    const visitedParts = { eye: false, ear: false, mouth: false };

    const partData = {
      eye: {
        label: '👁️ عينها',
        nextArrow: 'ear',
        text: 'اكيد اهلك علموكي تشوفي كلشي حلو بس فما بالك اذا انتي كلشي حلو قصدن تشوفيه ❤️❤️❤️'
      },
      ear: {
        label: '👂 دانها',
        nextArrow: 'mouth',
        text: 'ماتعلمتي تسمعي غير الصح دائما بتسمعي الشي الحلو والصح والجوهري انشالله دائما ما بتسمعي غير كلشي حلو بحياتك وانشالله اذا في شي بشع بيتحول ع داني لاسمعو انا وحلو وانتي اتضلي مبسوطة وعم تضحكي ❤️'
      },
      mouth: {
        label: '👄 تمها',
        nextArrow: null,
        text: 'انتي ما تفكري حالك ابدا انو عندك صوت متلو متل اي انسان انتي عندك آلات موسيقية وانتي ما بتحكي متلنا انتي بتعزفي عزف ❤️❤️❤️'
      }
    };

    const letter1 = `ااهلين  يا وجه الخير بعرف انك بتعرفي كل هالحكي اللي شفتيه من شوي ومليتي تعي لقلك كم كلمة واشرحلك شو صار معي
سنة 2026  بالنسبة الي كانت مارقة يوم بيوم متلها متل كل هالسنين بس لما انتي اجيتي عليها ما بس حليتيها انتي حليتي ال 21 سنة اللي عايشون انا انتي اجمل شي بشوفوا بحياتي واجمل شي ممكن يصير معي انتي مو مجرد بنت اجت ع حياة شب انتي معجزة اجيتي ع حياتي وعملتي الا لون ونكهة 
صرت اكتر حدا مبسوط بالعالم مافي حدا بيقدر يزعجني بكلمة بضل عم اضحك كل تفاصيل الحياة عشقتا بسببك بحب كل الفصول صرت بحب الاوقات والثواني واللحظات والدقائق والساعات والايام والاشهر بوجودك 
انا امنيتي انك اتضلي مبسوطة وهدفي انك اتضلي مبسوطة وضل جنبك بكلشي ومعك وما ابعد عنك ولا لحظة يا قمري الغالي 
انتي دوا قلبي ودوا ايامي نورتي ايامي وحولتيها لحياة يا اجمل شي ممكن يصير مع اي بشري لدرجة انو يفكر انو صار بالجنة ...❤️
❤️28/12/2026❤️ صار الي حياة وصرت مبسوط اكتر من اي حدا بالكوكب 
يخليلي ياكي  دائما يا وجه الخير ❤️`;

    const letter2 = `اي تعي لقلك كل عام وانتي الخير كل عام وانتي اجمل شي بحياتي كل عام وانا جنبك ومعك بكلشي وسندك كل عام وانتي بنوتي الصغيرة الحلوة الغنوجة كل عام واتضل البسمة ع شفافك وضل عظ اسمع ضحكتك بادنيي كل عام وانتي ببو قلبي كل عام وانتي الخير يا كوكبي انااا ❤️❤️
انشالله بشوفك دائما فوق كل الناس انجح حدا بالكون وتحققي كلشي ببالك الله يخليلنا عيلتك الحلوة ويطول بعمرن وانشالله اتضلوا مع بعض سند وقوة وشوفكن دائما عم تضحكوا 
عيوني شهوووداااتي اسف طولت عليكيي ❤️❤️❤️`;

    function updateProgress() {
      document.getElementById('step-label').textContent = `الخطوة ${currentStep + 1} من ${TOTAL_STEPS}`;
      document.getElementById('progress-fill').style.width = `${((currentStep + 1) / TOTAL_STEPS) * 100}%`;
    }

    function goTo(step) {
      currentStep = step;
      updateProgress();
      renderStage();
      window.scrollTo({ top: 0, behavior: 'smooth' });
      burstHearts(8);
    }

    function renderStage() {
      const stage = document.getElementById('stage');

      if (currentStep === 0) {
        stage.innerHTML = `
          <div class="tag">✨ البداية</div>
          <p class="msg">شهودااتي بدي عذبك معي بس شوية يعني وقتك ثمين كتير ما مين ما كان بيقدر ياخد من وقت</p>
          <button class="btn" onclick="goTo(1)">اتفضل 🙄</button>
        `;
      } else if (currentStep === 1) {
        stage.innerHTML = `
          <div class="tag">1 / 4</div>
          <p class="msg">بتعرفي انك احلى شي بالعالم ❤️❤️؟</p>
          <button class="btn" onclick="goTo(2)">بعرف ❤️</button>
        `;
      } else if (currentStep === 2) {
        stage.innerHTML = `
          <div class="tag">2 / 4</div>
          <p class="msg">بتعرفي انو انتي ما بس مميزة انتي خلقتي التميز؟</p>
          <button class="btn" onclick="goTo(3)">امم اي بعرف ❤️🙄</button>
        `;
      } else if (currentStep === 3) {
        stage.innerHTML = `
          <div class="tag">3 / 4</div>
          <p class="msg">بتعرفي انو عيونك احلى عيون بالكون❤️❤️؟</p>
          <button class="btn" onclick="goTo(4)">لك اييي بعرف 😏</button>
        `;
      } else if (currentStep === 4) {
        stage.innerHTML = `
          <div class="tag">4 / 4</div>
          <p class="msg">بتعرفي انو انتي قلبي وعمري وملكة جمال الكون❤️❤️؟</p>
          <button class="btn" onclick="goTo(5)">ام ❤️</button>
        `;
      } else if (currentStep === 5) {
        stage.innerHTML = `
          <div class="tag">👑 طبعاً</div>
          <p class="msg">هلا حيدره اخدلي من وقتي كرمال تقلي شغلات بعرفها ولو اكيد بعرف اني اجمل شي بالعالم واحلى شي بالكون ومافي مني وكلشي فيني حلو</p>
          <button class="btn" onclick="goTo(6)">لسا بدك شي ولا بروح؟</button>
        `;
      } else if (currentStep === 6) {
        stage.innerHTML = `
          <div class="tag">💌 من القلب</div>
          <div class="letter-box">${letter1}</div>
          <button class="btn" onclick="goTo(7)">شكراااا بدك شي لسا؟🙄</button>
        `;
      } else if (currentStep === 7) {
        renderPhotoStage(stage);
      }
    }

    function renderPhotoStage(stage) {
      const allDone = visitedParts.eye && visitedParts.ear && visitedParts.mouth;
      const currentPart = partData[activeArrow];

      const arrowClass = (key) => {
        if (activeArrow === key) return 'pointer-arrow active';
        if (visitedParts[key]) return 'pointer-arrow done';
        return 'pointer-arrow';
      };

      const btnClass = (key) => {
        let cls = 'part-btn';
        if (activeArrow === key) cls += ' current';
        if (visitedParts[key]) cls += ' visited';
        return cls;
      };

      const replyText = visitedParts[activeArrow]
        ? partData[activeArrow].text
        : `السهم هلق مأشر على ${currentPart.label} — اضغطي عليه لتقرأي شو مكتوب`;

      stage.innerHTML = `
        <div class="tag">📸 وجه الخير</div>
        <p class="guide-note">
          ${allDone ? 'خلصتي كل الأسهم! اضغطي الكبسة تحت لتكملي 👇' : `اضغطي على السهم المضيء (${currentPart.label}) سهم سهم`}
        </p>

        <div class="photo-stage">
          <img src="IMG_20261230_212156_290.jpg" alt="شهد" onerror="this.style.background='#2a0c12'; this.alt='تأكد من رفع IMG_20261230_212156_290.jpg بجانب index.html';" />
          <div class="${arrowClass('eye')}" style="top: 34%; left: 36%;">← العين 👁️</div>
          <div class="${arrowClass('ear')}" style="top: 38%; left: 80%;">الأذن 👂 →</div>
          <div class="${arrowClass('mouth')}" style="top: 56%; left: 52%;">↑ الفم 👄</div>
        </div>

        <div class="part-buttons">
          <button class="${btnClass('eye')}" onclick="selectPart('eye')">سهم العين 👁️</button>
          <button class="${btnClass('ear')}" onclick="selectPart('ear')">سهم الدان 👂</button>
          <button class="${btnClass('mouth')}" onclick="selectPart('mouth')">سهم التم 👄</button>
        </div>

        <div class="part-reply">${replyText}</div>

        ${allDone ? `<button class="btn btn-gold" onclick="showFinalLetter()">امممم شكرااااا ❤️ بدك شي لسا؟</button>` : ''}
      `;
    }

    function selectPart(key) {
      visitedParts[key] = true;
      activeArrow = partData[key].nextArrow || key;
      burstHearts(6);
      renderStage();
    }

    function showFinalLetter() {
      burstHearts(26);
      const stage = document.getElementById('stage');
      stage.innerHTML = `
        <div class="tag">🤍 الختام</div>
        <div class="letter-box">${letter2}</div>
        <button class="btn btn-gold" onclick="burstHearts(30)">احتفال مرة تانية 🎉❤️</button>
      `;
    }

    function burstHearts(count = 14) {
      const icons = ['❤️', '🤍', '✨', '🌸'];
      for (let i = 0; i < count; i++) {
        setTimeout(() => {
          const el = document.createElement('div');
          el.className = 'heart';
          el.textContent = icons[Math.floor(Math.random() * icons.length)];
          el.style.left = Math.random() * 94 + 'vw';
          el.style.bottom = '-24px';
          el.style.fontSize = (18 + Math.random() * 14) + 'px';
          el.style.animationDuration = (2.6 + Math.random() * 1.6) + 's';
          document.body.appendChild(el);
          setTimeout(() => el.remove(), 4500);
        }, i * 80);
      }
    }

    const canvas = document.getElementById('stars-canvas');
    const ctx = canvas.getContext('2d');
    let stars = [];

    function resizeStars() {
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;
      stars = Array.from({ length: 60 }, () => ({
        x: Math.random() * canvas.width,
        y: Math.random() * canvas.height,
        r: Math.random() * 1.5 + 0.4,
        a: Math.random(),
        s: Math.random() * 0.015 + 0.005
      }));
    }

    function drawStars() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      stars.forEach((st) => {
        st.a += st.s;
        const op = (Math.sin(st.a) + 1) / 2;
        ctx.beginPath();
        ctx.arc(st.x, st.y, st.r, 0, Math.PI * 2);
        ctx.fillStyle = `rgba(230, 194, 128, ${op * 0.6})`;
        ctx.fill();
      });
      requestAnimationFrame(drawStars);
    }

    window.addEventListener('resize', resizeStars);
    resizeStars();
    drawStars();

    updateProgress();
    renderStage();
  </script>
</body>
</html>
