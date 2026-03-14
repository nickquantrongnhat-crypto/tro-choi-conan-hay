<!doctype html>
<html lang="vi" class="h-full">
 <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Conan Quiz</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <link href="https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;700;800;900&amp;display=swap" rel="stylesheet">
  <style>
    * { font-family: 'Nunito', sans-serif; box-sizing: border-box; }
    body, html { height: 100%; margin: 0; padding: 0; }

    .app-bg {
      background: linear-gradient(135deg, #0f0c29 0%, #302b63 50%, #24243e 100%);
      min-height: 100%;
    }

    .stars {
      position: fixed; top: 0; left: 0; width: 100%; height: 100%;
      pointer-events: none; z-index: 0;
      background-image:
        radial-gradient(2px 2px at 20% 30%, #fff 0%, transparent 100%),
        radial-gradient(2px 2px at 60% 70%, #fff 0%, transparent 100%),
        radial-gradient(1px 1px at 80% 20%, #fff 0%, transparent 100%),
        radial-gradient(1px 1px at 10% 80%, #fff 0%, transparent 100%),
        radial-gradient(2px 2px at 45% 50%, #fff 0%, transparent 100%),
        radial-gradient(1px 1px at 90% 60%, #fff 0%, transparent 100%),
        radial-gradient(2px 2px at 35% 85%, #fff 0%, transparent 100%),
        radial-gradient(1px 1px at 70% 10%, #fff 0%, transparent 100%);
    }

    .card {
      background: rgba(255,255,255,0.07);
      backdrop-filter: blur(16px);
      border: 1px solid rgba(255,255,255,0.15);
      border-radius: 24px;
    }

    @keyframes float-ghost {
      0%, 100% { transform: translateY(0px) rotate(-3deg); }
      50% { transform: translateY(-20px) rotate(3deg); }
    }
    @keyframes ghost-appear {
      0% { opacity: 0; transform: scale(0.3) translateY(40px); }
      60% { transform: scale(1.15) translateY(-5px); }
      100% { opacity: 1; transform: scale(1) translateY(0); }
    }
    .ghost-float { animation: float-ghost 2.5s ease-in-out infinite; }
    .ghost-appear { animation: ghost-appear 0.7s cubic-bezier(.34,1.56,.64,1) forwards; }

    @keyframes shake {
      0%, 100% { transform: translateX(0) rotate(0deg); }
      15% { transform: translateX(-8px) rotate(-5deg); }
      30% { transform: translateX(8px) rotate(5deg); }
      45% { transform: translateX(-6px) rotate(-3deg); }
      60% { transform: translateX(6px) rotate(3deg); }
      75% { transform: translateX(-3px) rotate(-2deg); }
    }
    @keyframes music-note {
      0% { opacity: 0; transform: translateY(0) scale(0.5); }
      50% { opacity: 1; transform: translateY(-30px) scale(1); }
      100% { opacity: 0; transform: translateY(-60px) scale(0.7); }
    }
    .sing-shake { animation: shake 0.6s ease-in-out 3; }
    .note-1 { animation: music-note 1.2s ease-out infinite; }
    .note-2 { animation: music-note 1.2s ease-out 0.4s infinite; }
    .note-3 { animation: music-note 1.2s ease-out 0.8s infinite; }

    .progress-fill {
      height: 100%;
      border-radius: 999px;
      background: linear-gradient(90deg, #a78bfa, #60a5fa);
      transition: width 0.5s ease;
    }

    .answer-btn {
      transition: all 0.18s ease;
      cursor: pointer;
      border: 2px solid rgba(255,255,255,0.15);
      background: rgba(255,255,255,0.07);
      color: #e2e8f0;
      border-radius: 14px;
      padding: 14px 18px;
      text-align: left;
      font-size: 15px;
      font-weight: 600;
      width: 100%;
    }
    .answer-btn:hover:not(:disabled) {
      background: rgba(167, 139, 250, 0.25);
      border-color: #a78bfa;
      transform: translateX(4px);
    }
    .answer-btn.correct {
      background: rgba(34, 197, 94, 0.25);
      border-color: #22c55e;
      color: #86efac;
    }
    .answer-btn.wrong {
      background: rgba(239, 68, 68, 0.22);
      border-color: #ef4444;
      color: #fca5a5;
    }

    @keyframes pulse-glow {
      0%, 100% { box-shadow: 0 0 0 0 rgba(167,139,250,0.5); }
      50% { box-shadow: 0 0 20px 8px rgba(167,139,250,0.25); }
    }
    .pulse-glow { animation: pulse-glow 2s ease-in-out infinite; }

    @keyframes bounce-in {
      0% { opacity: 0; transform: scale(0.6); }
      70% { transform: scale(1.08); }
      100% { opacity: 1; transform: scale(1); }
    }
    .bounce-in { animation: bounce-in 0.5s cubic-bezier(.34,1.56,.64,1) forwards; }

    @keyframes slide-up {
      from { opacity: 0; transform: translateY(30px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .slide-up { animation: slide-up 0.5s ease forwards; }

    .screen { display: none; }
    .screen.active { display: flex; }

    @keyframes confetti-fall {
      0% { transform: translateY(-20px) rotate(0deg); opacity: 1; }
      100% { transform: translateY(300px) rotate(720deg); opacity: 0; }
    }
    .confetti-piece {
      position: absolute;
      width: 10px; height: 10px;
      border-radius: 2px;
      animation: confetti-fall linear forwards;
    }
  </style>
 </head>
 <body class="h-full">
  <div class="stars"></div>
  <div class="app-bg w-full h-full flex flex-col items-center justify-center p-4 relative" style="z-index:1; overflow-y:auto;">
    <div id="screen-start" class="screen active flex-col items-center justify-center w-full max-w-lg slide-up">
     <div class="text-6xl mb-4">🔍</div>
     <h1 class="text-3xl font-black text-white text-center mb-2">Quiz Thám Tử Conan</h1>
     <p class="text-purple-300 text-center mb-8 font-semibold">15 câu hỏi hắc búa đang chờ bạn!</p>
     <div class="card p-6 w-full mb-6">
      <div class="flex items-center gap-3 mb-3">
       <span class="text-2xl">👻</span> <span class="text-white font-bold">Trả lời đúng</span> <span class="text-green-400 font-bold ml-auto">→ Gặp ma vui!</span>
      </div>
      <div class="flex items-center gap-3">
       <span class="text-2xl">🎵</span> <span class="text-white font-bold">Trả lời sai</span> <span class="text-pink-400 font-bold ml-auto">→ Hát bài yêu thích!</span>
      </div>
     </div>
     <button onclick="startQuiz()" class="pulse-glow bg-gradient-to-r from-purple-500 to-blue-500 text-white font-black py-4 px-12 rounded-2xl text-xl transition-all duration-200 hover:scale-105 active:scale-95 shadow-xl"> 🚀 Bắt đầu nào! </button>
    </div>

    <div id="screen-question" class="screen flex-col items-center w-full max-w-lg">
     <div class="w-full flex items-center justify-between mb-3">
      <span id="q-counter" class="text-purple-300 font-bold text-sm">Câu 1 / 15</span> <span id="q-score" class="text-yellow-300 font-bold text-sm">⭐ 0 điểm</span>
     </div>
     <div class="w-full rounded-full mb-5" style="height:8px; background:rgba(255,255,255,0.1);">
      <div id="progress-bar" class="progress-fill" style="width:0%;"></div>
     </div>
     <div class="card p-6 w-full mb-4 slide-up">
      <div id="q-category" class="text-xs font-bold text-purple-400 uppercase tracking-widest mb-2"></div>
      <p id="q-text" class="text-white font-bold text-lg leading-relaxed"></p>
     </div>
     <div id="answers-container" class="w-full flex flex-col gap-3"></div>
     <div id="feedback-box" class="hidden w-full mt-4 card p-4 text-center bounce-in">
      <p id="feedback-text" class="text-white font-bold text-base"></p>
     </div>
     <button id="next-btn" onclick="nextQuestion()" class="hidden mt-4 bg-gradient-to-r from-purple-500 to-blue-500 text-white font-black py-3 px-8 rounded-xl transition-all hover:scale-105 active:scale-95"> Câu tiếp theo → </button>
    </div>

    <div id="screen-ghost" class="screen flex-col items-center justify-center w-full max-w-lg text-center gap-4">
     <div id="ghost-emoji" class="text-8xl ghost-float">👻</div>
     <h2 class="text-2xl font-black text-green-400">Xuất sắc! Đúng rồi! 🎉</h2>
     <p id="ghost-msg" class="text-white font-semibold text-lg"></p>
     <div id="ghost-confetti" class="relative w-full h-16 overflow-hidden"></div>
     <button onclick="continueAfterResult()" class="bg-gradient-to-r from-green-400 to-teal-400 text-white font-black py-3 px-8 rounded-xl hover:scale-105 transition-all active:scale-95 text-lg"> Tiếp tục ▶ </button>
    </div>

    <div id="screen-sing" class="screen flex-col items-center justify-center w-full max-w-lg text-center gap-4">
     <div class="relative inline-block">
      <div id="sing-emoji" class="text-8xl">🎤</div>
      <span class="note-1 absolute -top-4 -right-4 text-2xl">🎵</span> 
      <span class="note-2 absolute -top-2 right-6 text-xl">🎶</span> 
      <span class="note-3 absolute top-0 -right-8 text-2xl">🎵</span>
     </div>
     <h2 class="text-2xl font-black text-pink-400">Ối sai rồi! 😅</h2>
     <div class="card p-5 w-full">
      <p class="text-pink-300 font-bold mb-2 text-lg">🎶 Hình phạt: Hát bài này nào! 🎶</p>
      <p class="text-white font-black text-2xl mb-1">Tớ Thích Cậu</p>
      <p class="text-purple-300 font-semibold text-sm">♪ Tớ thích cậu, thích cậu mãi mãi... ♪</p>
      <p class="text-yellow-300 text-xs mt-3 font-bold">Hát to lên nhé! 🎤😄</p>
     </div>
     <p id="sing-correct-ans" class="text-gray-400 text-sm font-semibold"></p>
     <button onclick="continueAfterResult()" class="bg-gradient-to-r from-pink-400 to-purple-400 text-white font-black py-3 px-8 rounded-xl hover:scale-105 transition-all active:scale-95 text-lg"> OK xong rồi! ▶ </button>
    </div>

    <div id="screen-final" class="screen flex-col items-center justify-center w-full max-w-lg text-center gap-4">
     <div id="final-emoji" class="text-7xl bounce-in">🏆</div>
     <h2 id="final-title" class="text-3xl font-black text-white"></h2>
     <div class="card p-6 w-full">
      <p id="final-score" class="text-5xl font-black text-yellow-300 mb-2"></p>
      <p class="text-gray-300 font-semibold">/ 15 câu đúng</p>
      <div class="mt-4 h-2 rounded-full" style="background:rgba(255,255,255,0.1);">
       <div id="final-bar" class="progress-fill" style="width:0%;"></div>
      </div>
     </div>
     <p id="final-msg" class="text-purple-300 font-bold text-lg"></p>
     <button onclick="restartQuiz()" class="bg-gradient-to-r from-purple-500 to-blue-500 text-white font-black py-4 px-10 rounded-2xl hover:scale-105 transition-all active:scale-95 text-xl pulse-glow"> 🔄 Chơi lại! </button>
    </div>
  </div>

  <script>
const questions = [
  { q: "Tên thật của Thám tử Conan (Edogawa Conan) là gì?", a: ["Kogoro Mori", "Shinichi Kudo", "Kaito Kuroba", "Heiji Hattori"], correct: 1, category: "Nhân vật chính" },
  { q: "Conan bị tổ chức Áo Đen cho uống thuốc gì khiến cơ thể bị thu nhỏ?", a: ["SHRINK-X", "APXR 1234", "APTX 4869", "BOTOX 2000"], correct: 2, category: "Cốt truyện" },
  { q: "Cô bé Ran Mori là con gái của ai?", a: ["Yusaku Kudo", "Kogoro Mori", "Juzo Megure", "Shinichi Kudo"], correct: 1, category: "Nhân vật" },
  { q: "Thiết bị bắn thuốc mê dạng đồng hồ của Conan gọi là gì?", a: ["Máy bắn kim", "Đồng hồ laser", "Đồng hồ gây mê", "Súng đồng hồ"], correct: 2, category: "Gadget" },
  { q: "Người hay hỗ trợ thiết bị cho Conan là giáo sư nào?", a: ["Genta Kojima", "Ayumi Yoshida", "Hiroshi Agasa", "Mitsuhiko Tsuburaya"], correct: 2, category: "Nhân vật" },
  { q: "Biệt danh của Heiji Hattori là gì?", a: ["Thám tử bóng tối", "Kỵ sĩ thám tử", "Thám tử của miền Tây", "Thám tử của miền Đông"], correct: 2, category: "Nhân vật" },
  { q: "Màu áo khoác đặc trưng của tổ chức phản diện là gì?", a: ["Màu đỏ", "Màu trắng", "Màu đen", "Màu xanh"], correct: 2, category: "Tổ chức" },
  { q: "Conan dùng thiết bị gì để tăng tốc độ chạy và đá bóng?", a: ["Dây đai siêu tốc", "Đôi giày robot", "Giày phản lực", "Giày trượt điện"], correct: 2, category: "Gadget" },
  { q: "Tên thật của Vermouth trong tổ chức Áo Đen là gì?", a: ["Anita Hailey", "Sharon Vineyard", "Jodie Starling", "Akemi Miyano"], correct: 1, category: "Tổ chức" },
  { q: "Ai là người phát minh ra các thiết bị hỗ trợ cho Conan?", a: ["Bố Shinichi", "Subaru Okiya", "Giáo sư Agasa", "Tiến sĩ Miyano"], correct: 2, category: "Nhân vật" },
  { q: "Nghề nghiệp của bố Shinichi - Yusaku Kudo là gì?", a: ["Thám tử tư", "Nhà khoa học", "Nhà văn trinh thám", "Cảnh sát"], correct: 2, category: "Nhân vật" },
  { q: "Conan thường dùng ai để phá án bằng cách bắn thuốc mê?", a: ["Ran Mori", "Cảnh sát Megure", "Kogoro Mori", "Tiến sĩ Agasa"], correct: 2, category: "Cốt truyện" },
  { q: "Ai là thành viên nữ của băng nhóc thám tử cùng Conan?", a: ["Ran Mori", "Kazuha Toyama", "Ayumi Yoshida", "Sonoko Suzuki"], correct: 2, category: "Nhân vật" },
  { q: "Tên code của trùm tổ chức Áo Đen là gì?", a: ["Shadow Lord", "Phantom Zero", "Anokata / The Boss", "Black King"], correct: 2, category: "Tổ chức" },
  { q: "Manga Thám tử Conan được tác giả nào sáng tác?", a: ["Eiichiro Oda", "Masashi Kishimoto", "Gosho Aoyama", "Akira Toriyama"], correct: 2, category: "Tác giả" }
];

const ghostMessages = [
  "Woooo~ Bạn thật thông minh! 👻✨",
  "Hihihi~ Đáng sợ chưa? Đúng quá đi! 👻",
  "BOO! Đừng hoảng nha, tớ vui lắm! 😄👻",
  "Yayyy! Ma cũng phải khen bạn! 🎉👻",
  "Hiiii~ Bạn giỏi thật, tớ thích bạn! 👻💜",
];

let currentQ = 0;
let score = 0;
let lastAnswerCorrect = false;

function showScreen(id) {
  document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
  document.getElementById(id).classList.add('active');
}

function startQuiz() {
  currentQ = 0;
  score = 0;
  showQuestion();
}

function showQuestion() {
  showScreen('screen-question');
  const q = questions[currentQ];
  document.getElementById('q-counter').textContent = `Câu ${currentQ + 1} / 15`;
  document.getElementById('q-score').textContent = `⭐ ${score} điểm`;
  document.getElementById('progress-bar').style.width = `${(currentQ / 15) * 100}%`;
  document.getElementById('q-category').textContent = q.category;
  document.getElementById('q-text').textContent = q.q;

  const container = document.getElementById('answers-container');
  container.innerHTML = '';
  q.a.forEach((ans, i) => {
    const btn = document.createElement('button');
    btn.className = 'answer-btn';
    btn.textContent = `${['A', 'B', 'C', 'D'][i]}. ${ans}`;
    btn.onclick = () => selectAnswer(i, btn);
    container.appendChild(btn);
  });

  document.getElementById('feedback-box').classList.add('hidden');
  document.getElementById('next-btn').classList.add('hidden');
}

function selectAnswer(idx, btn) {
  const q = questions[currentQ];
  const btns = document.querySelectorAll('.answer-btn');
  btns.forEach(b => b.disabled = true);

  const correct = q.correct === idx;
  lastAnswerCorrect = correct;

  if (correct) {
    btn.classList.add('correct');
    score++;
  } else {
    btn.classList.add('wrong');
    btns[q.correct].classList.add('correct');
  }

  const fb = document.getElementById('feedback-box');
  const ft = document.getElementById('feedback-text');
  fb.classList.remove('hidden');
  if (correct) {
    ft.innerHTML = '✅ Chính xác! Bạn quá giỏi! 🎉';
    ft.className = 'text-green-300 font-bold';
  } else {
    ft.innerHTML = `❌ Sai rồi! Đáp án đúng: <span class="text-yellow-300">${q.a[q.correct]}</span>`;
    ft.className = 'text-red-300 font-bold';
  }

  document.getElementById('next-btn').classList.remove('hidden');
}

function nextQuestion() {
  if (lastAnswerCorrect) showGhost();
  else showSing();
}

function showGhost() {
  showScreen('screen-ghost');
  const msg = ghostMessages[Math.floor(Math.random() * ghostMessages.length)];
  document.getElementById('ghost-msg').textContent = msg;
  spawnConfetti();
}

function spawnConfetti() {
  const container = document.getElementById('ghost-confetti');
  container.innerHTML = '';
  const colors = ['#a78bfa', '#60a5fa', '#34d399', '#fbbf24', '#f472b6'];
  for (let i = 0; i < 18; i++) {
    const piece = document.createElement('div');
    piece.className = 'confetti-piece';
    piece.style.left = `${Math.random() * 100}%`;
    piece.style.background = colors[Math.floor(Math.random() * colors.length)];
    piece.style.animationDuration = `${0.8 + Math.random() * 1}s`;
    container.appendChild(piece);
  }
}

function showSing() {
  showScreen('screen-sing');
  const q = questions[currentQ];
  document.getElementById('sing-correct-ans').textContent = `💡 Đáp án đúng: ${q.a[q.correct]}`;
}

function continueAfterResult() {
  currentQ++;
  if (currentQ >= 15) showFinal();
  else showQuestion();
}

function showFinal() {
  showScreen('screen-final');
  const pct = score / 15;
  let title = 'Cần luyện tập thêm!', msg = 'Thử lại nhé!';
  if (pct >= 0.8) { title = 'Thám tử xuất sắc!'; msg = 'Bạn là fan Conan thực thụ! 🌟'; }
  else if (pct >= 0.5) { title = 'Khá ổn!'; msg = 'Cố gắng thêm một chút nhé! 💪'; }

  document.getElementById('final-title').textContent = title;
  document.getElementById('final-score').textContent = `${score}`;
  document.getElementById('final-msg').textContent = msg;
  setTimeout(() => { document.getElementById('final-bar').style.width = `${pct * 100}%`; }, 300);
}

function restartQuiz() {
  showScreen('screen-start');
}
  </script>
 </body>
</html>
