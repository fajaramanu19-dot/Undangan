<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Undangan Khitanan — Muhammad Zuhayr Kamil</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,500;0,600;0,700;1,500&family=Plus+Jakarta+Sans:wght@400;500;600&display=swap" rel="stylesheet" />

  <style>
    :root {
      --bg: #0f1412;
      --surface: #171f1c;
      --paper: #f7f4ee;
      --paper-card: #ffffff;
      --ink: #1e2421;
      --muted: #66706a;
      --gold: #c8a96e;
      --gold-soft: rgba(200, 169, 110, 0.24);
      --line: #e4ddd0;
      --wa: #1d8a4e;
      --wa-dark: #14693a;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: "Plus Jakarta Sans", sans-serif;
      background: var(--bg);
      color: var(--ink);
      line-height: 1.65;
      -webkit-font-smoothing: antialiased;
    }

    body.locked {
      overflow: hidden;
    }

    .serif {
      font-family: "Cormorant Garamond", serif;
    }

    /* Fullscreen Editorial Cover */
    .cover {
      position: fixed;
      inset: 0;
      z-index: 100;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 24px;
      background:
        radial-gradient(circle at 50% 20%, rgba(200, 169, 110, 0.16), transparent 55%),
        linear-gradient(170deg, #0b0f0d 0%, #15221d 55%, #0d1310 100%);
      color: #f6f3ec;
      transition: opacity 0.7s ease, transform 0.7s ease;
    }

    .cover.is-open {
      opacity: 0;
      transform: translateY(-28px);
      pointer-events: none;
    }

    .cover-frame {
      width: 100%;
      max-width: 440px;
      min-height: 82vh;
      max-height: 760px;
      border: 1px solid var(--gold-soft);
      border-radius: 220px 220px 24px 24px;
      padding: 52px 26px 36px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: space-between;
      text-align: center;
      position: relative;
    }

    .cover-frame::before {
      content: "";
      position: absolute;
      inset: 8px;
      border: 1px solid rgba(200, 169, 110, 0.14);
      border-radius: 214px 214px 18px 18px;
      pointer-events: none;
    }

    .cover-kicker {
      font-size: 0.72rem;
      letter-spacing: 0.28em;
      text-transform: uppercase;
      color: var(--gold);
      margin-bottom: 12px;
    }

    .cover-title {
      font-family: "Cormorant Garamond", serif;
      font-size: clamp(2.3rem, 7.5vw, 3.35rem);
      font-weight: 600;
      line-height: 1.08;
      letter-spacing: 0.01em;
    }

    .cover-sub {
      margin-top: 10px;
      font-style: italic;
      font-family: "Cormorant Garamond", serif;
      font-size: 1.25rem;
      color: rgba(246, 243, 236, 0.85);
    }

    .guest-pill {
      width: 100%;
      padding: 14px 18px;
      border-top: 1px solid var(--gold-soft);
      border-bottom: 1px solid var(--gold-soft);
      margin: 22px 0;
    }

    .guest-pill small {
      display: block;
      font-size: 0.72rem;
      letter-spacing: 0.14em;
      text-transform: uppercase;
      color: rgba(246, 243, 236, 0.68);
      margin-bottom: 4px;
    }

    .guest-pill strong {
      font-size: 1.05rem;
      font-weight: 600;
      color: #fff;
    }

    .btn-open {
      background: var(--gold);
      color: #121714;
      border: none;
      border-radius: 999px;
      padding: 13px 30px;
      font-size: 0.86rem;
      font-weight: 600;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      cursor: pointer;
      transition: transform 0.2s ease, background 0.2s ease;
    }

    .btn-open:hover {
      background: #d8bc84;
      transform: translateY(-1px);
    }

    /* Editorial Sheet */
    .shell {
      max-width: 520px;
      margin: 0 auto;
      background: var(--paper);
      min-height: 100vh;
      padding-bottom: 92px;
      box-shadow: 0 24px 80px rgba(0, 0, 0, 0.35);
    }

    .hero-banner {
      background: linear-gradient(165deg, #111b17 0%, #1d3129 100%);
      color: #f6f3ec;
      text-align: center;
      padding: 56px 26px 48px;
      border-bottom-left-radius: 36px;
      border-bottom-right-radius: 36px;
    }

    .hero-banner .kicker {
      font-size: 0.72rem;
      letter-spacing: 0.25em;
      text-transform: uppercase;
      color: var(--gold);
      margin-bottom: 10px;
    }

    .hero-banner h1 {
      font-family: "Cormorant Garamond", serif;
      font-size: clamp(2.2rem, 7vw, 3.1rem);
      font-weight: 600;
      line-height: 1.1;
    }

    .hero-banner .date-line {
      margin-top: 12px;
      font-size: 0.92rem;
      color: rgba(246, 243, 236, 0.82);
    }

    .section {
      padding: 36px 22px 0;
      opacity: 0;
      transform: translateY(18px);
      transition: opacity 0.65s ease, transform 0.65s ease;
    }

    .section.visible {
      opacity: 1;
      transform: translateY(0);
    }

    .card {
      background: var(--paper-card);
      border: 1px solid var(--line);
      border-radius: 24px;
      padding: 30px 22px;
      text-align: center;
    }

    .eyebrow {
      font-size: 0.72rem;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      color: #8b6d3b;
      font-weight: 600;
      margin-bottom: 8px;
    }

    .card h2 {
      font-family: "Cormorant Garamond", serif;
      font-size: 2.05rem;
      font-weight: 600;
      line-height: 1.15;
      margin-bottom: 12px;
    }

    .muted {
      color: var(--muted);
      font-size: 0.93rem;
    }

    .ornament {
      width: 64px;
      height: 1px;
      background: linear-gradient(90deg, transparent, var(--gold), transparent);
      margin: 18px auto;
    }

    /* Countdown */
    .countdown {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 8px;
      margin-top: 22px;
    }

    .cd-box {
      background: var(--paper);
      border: 1px solid var(--line);
      border-radius: 14px;
      padding: 12px 6px;
    }

    .cd-num {
      display: block;
      font-family: "Cormorant Garamond", serif;
      font-size: 1.7rem;
      font-weight: 700;
      line-height: 1;
      color: #16241e;
    }

    .cd-lbl {
      font-size: 0.68rem;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      color: var(--muted);
      margin-top: 4px;
      display: block;
    }

    /* Buttons */
    .stack {
      display: flex;
      flex-direction: column;
      gap: 10px;
      margin-top: 20px;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      width: 100%;
      padding: 13px 18px;
      border-radius: 12px;
      font-family: inherit;
      font-size: 0.9rem;
      font-weight: 600;
      text-decoration: none;
      border: none;
      cursor: pointer;
      transition: background 0.2s ease, transform 0.1s ease;
    }

    .btn:active {
      transform: scale(0.98);
    }

    .btn-dark {
      background: #16241e;
      color: #f6f3ec;
    }

    .btn-dark:hover {
      background: #23382f;
    }

    .btn-outline {
      background: transparent;
      color: var(--ink);
      border: 1px solid var(--line);
    }

    .btn-outline:hover {
      background: var(--paper);
    }

    .btn-wa {
      background: var(--wa);
      color: #fff;
    }

    .btn-wa:hover {
      background: var(--wa-dark);
    }

    /* Form */
    form {
      text-align: left;
      margin-top: 18px;
    }

    .field {
      margin-bottom: 14px;
    }

    label {
      display: block;
      font-size: 0.82rem;
      font-weight: 600;
      margin-bottom: 6px;
    }

    input, select, textarea {
      width: 100%;
      padding: 12px 13px;
      border-radius: 12px;
      border: 1px solid var(--line);
      background: var(--paper);
      color: var(--ink);
      font-family: inherit;
      font-size: 0.93rem;
    }

    input:focus, select:focus, textarea:focus {
      outline: 2px solid rgba(200, 169, 110, 0.35);
      border-color: #8b6d3b;
      background: #fff;
    }

    textarea {
      min-height: 82px;
      resize: vertical;
    }

    /* Gift */
    .gift-box {
      background: var(--paper);
      border: 1px dashed #b9995d;
      border-radius: 16px;
      padding: 18px 14px;
      margin-top: 16px;
    }

    .rek-num {
      font-size: 1.2rem;
      font-weight: 700;
      letter-spacing: 0.06em;
      margin: 6px 0;
      color: #16241e;
    }

    /* Bottom Dock */
    .dock {
      position: fixed;
      left: 50%;
      bottom: 14px;
      transform: translateX(-50%);
      z-index: 50;
      display: flex;
      gap: 4px;
      padding: 6px;
      border-radius: 999px;
      background: rgba(17, 27, 23, 0.92);
      backdrop-filter: blur(10px);
      border: 1px solid rgba(200, 169, 110, 0.25);
    }

    .dock a {
      color: rgba(246, 243, 236, 0.85);
      text-decoration: none;
      font-size: 0.75rem;
      font-weight: 500;
      padding: 7px 12px;
      border-radius: 999px;
    }

    .dock a:hover {
      background: rgba(200, 169, 110, 0.2);
      color: #fff;
    }

    /* Audio button */
    .audio-btn {
      position: fixed;
      right: 16px;
      bottom: 76px;
      z-index: 60;
      width: 44px;
      height: 44px;
      border-radius: 50%;
      border: 1px solid rgba(200, 169, 110, 0.45);
      background: #14201b;
      color: var(--gold);
      font-size: 0.95rem;
      cursor: pointer;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.28);
    }

    .toast {
      position: fixed;
      left: 50%;
      bottom: 130px;
      transform: translateX(-50%) translateY(16px);
      background: #14201b;
      color: #fff;
      padding: 10px 16px;
      border-radius: 10px;
      font-size: 0.84rem;
      opacity: 0;
      pointer-events: none;
      transition: all 0.25s ease;
      z-index: 120;
    }

    .toast.show {
      opacity: 1;
      transform: translateX(-50%) translateY(0);
    }

    footer {
      text-align: center;
      padding: 32px 20px 10px;
      font-size: 0.82rem;
      color: var(--muted);
    }
  </style>
</head>
<body class="locked">

  <!-- Cover -->
  <section class="cover" id="cover">
    <div class="cover-frame">
      <div>
        <p class="cover-kicker">Walimatul Khitan</p>
        <h1 class="cover-title">Muhammad<br />Zuhayr Kamil</h1>
        <p class="cover-sub">Jumat, 25 Desember 2026</p>
      </div>

      <div class="guest-pill">
        <small>Kepada Yth.</small>
        <strong id="coverGuest">Tamu Undangan</strong>
      </div>

      <button class="btn-open" id="openBtn" type="button">Buka Undangan</button>
    </div>
  </section>

  <!-- Main Editorial Sheet -->
  <div class="shell">
    <header class="hero-banner">
      <p class="kicker">Assalamu’alaikum Wr. Wb.</p>
      <h1>Khitanan<br />Muhammad Zuhayr Kamil</h1>
      <p class="date-line">Jumat, 25 Desember 2026 • Jl. Salak Putih 7</p>
    </header>

    <section class="section" id="pembuka">
      <div class="card">
        <p class="eyebrow">Tasyakuran</p>
        <h2>Mohon Doa Restu</h2>
        <p class="muted">
          Dengan memohon rahmat dan ridho Allah SWT, kami mengundang Bapak/Ibu/Saudara/i untuk hadir dalam acara tasyakuran khitanan putra kami.
        </p>
        <div class="ornament"></div>
        <div class="countdown">
          <div class="cd-box"><span class="cd-num" id="dDays">00</span><span class="cd-lbl">Hari</span></div>
          <div class="cd-box"><span class="cd-num" id="dHours">00</span><span class="cd-lbl">Jam</span></div>
          <div class="cd-box"><span class="cd-num" id="dMins">00</span><span class="cd-lbl">Menit</span></div>
          <div class="cd-box"><span class="cd-num" id="dSecs">00</span><span class="cd-lbl">Detik</span></div>
        </div>
      </div>
    </section>

    <section class="section" id="acara">
      <div class="card">
        <p class="eyebrow">Waktu &amp; Lokasi</p>
        <h2>Detail Acara</h2>
        <p class="muted"><strong style="color: var(--ink);">Jumat, 25 Desember 2026</strong><br />Pukul 09.00 WIB – Selesai</p>
        <div class="ornament"></div>
        <p class="muted"><strong style="color: var(--ink);">Kediaman Keluarga</strong><br />Jl. Salak Putih 7</p>

        <div class="stack">
          <a class="btn btn-dark" href="https://maps.app.goo.gl/66E1KSRdEGiv9GyV6" target="_blank" rel="noopener">
            Buka Google Maps
          </a>
          <a class="btn btn-outline" id="calLink" href="#" target="_blank" rel="noopener">
            Simpan ke Google Calendar
          </a>
        </div>
      </div>
    </section>

    <section class="section" id="rsvp">
      <div class="card">
        <p class="eyebrow">Konfirmasi</p>
        <h2>RSVP WhatsApp</h2>
        <p class="muted">Silakan konfirmasi kehadiran Anda.</p>

        <form id="rsvpForm">
          <div class="field">
            <label for="nama">Nama Tamu</label>
            <input type="text" id="nama" required placeholder="Nama lengkap" />
          </div>
          <div class="field">
            <label for="hadir">Kehadiran</label>
            <select id="hadir">
              <option value="Hadir">InsyaAllah Hadir</option>
              <option value="Tidak Hadir">Mohon Maaf Belum Bisa Hadir</option>
            </select>
          </div>
          <div class="field" id="jumlahWrap">
            <label for="jumlah">Jumlah Tamu</label>
            <select id="jumlah">
              <option value="1 orang">1 orang</option>
              <option value="2 orang">2 orang</option>
              <option value="3 orang">3 orang</option>
              <option value="4+ orang">4+ orang</option>
            </select>
          </div>
          <div class="field">
            <label for="doa">Ucapan &amp; Doa</label>
            <textarea id="doa" placeholder="Tulis doa terbaik untuk Muhammad Zuhayr Kamil..."></textarea>
          </div>
          <button type="submit" class="btn btn-wa">Kirim Konfirmasi ke WhatsApp</button>
        </form>
      </div>
    </section>

    <section class="section" id="amplop">
      <div class="card">
        <p class="eyebrow">Tanda Kasih</p>
        <h2>Amplop Digital</h2>
        <p class="muted">Doa dan kehadiran Anda adalah hadiah terbaik bagi kami.</p>

        <div class="gift-box">
          <small class="muted">Bank BNI</small>
          <div class="rek-num" id="rekText">46754465456</div>
          <small class="muted" id="rekOwner">a.n. Keluarga Muhammad Zuhayr Kamil</small>
          <div class="stack" style="margin-top: 12px;">
            <button type="button" class="btn btn-outline" id="copyRekBtn">Salin Nomor Rekening BNI</button>
          </div>
        </div>
      </div>
    </section>

    <footer>
      Wassalamu’alaikum Wr. Wb.
    </footer>
  </div>

  <nav class="dock" aria-label="Navigasi Undangan">
    <a href="#pembuka">Awal</a>
    <a href="#acara">Acara</a>
    <a href="#rsvp">RSVP</a>
    <a href="#amplop">Amplop</a>
  </nav>

  <button type="button" class="audio-btn" id="audioBtn" title="Putar/Jeda Musik">♪</button>
  <audio id="bgm" loop preload="none">
    <!-- Ganti URL mp3 di bawah jika ingin musik latar sendiri -->
    <source src="" type="audio/mpeg" />
  </audio>

  <div class="toast" id="toast">Tersalin</div>

  <script>
    const CONFIG = {
      title: "Khitanan Muhammad Zuhayr Kamil",
      startISO: "2026-12-25T09:00:00+07:00",
      endISO: "2026-12-25T13:00:00+07:00",
      venue: "Jl. Salak Putih 7",
      waNumber: "6281234567890", // Ganti nomor WA penerima RSVP
      rekBNI: "46754465456",
      rekOwner: "a.n. Keluarga Muhammad Zuhayr Kamil"
    };

    // Baca nama tamu dari URL (?to=Bang%20Fajar%20%26%20Istri)
    const params = new URLSearchParams(window.location.search);
    const toParam = params.get("to");
    if (toParam) {
      document.getElementById("coverGuest").textContent = toParam;
      document.getElementById("nama").value = toParam;
    }

    // Google Calendar
    const fmt = (iso) => new Date(iso).toISOString().replace(/[-:]/g, "").replace(/\.\d{3}/, "");
    const gcal = new URL("https://calendar.google.com/calendar/render");
    gcal.searchParams.set("action", "TEMPLATE");
    gcal.searchParams.set("text", CONFIG.title);
    gcal.searchParams.set("dates", `${fmt(CONFIG.startISO)}/${fmt(CONFIG.endISO)}`);
    gcal.searchParams.set("location", CONFIG.venue);
    document.getElementById("calLink").href = gcal.toString();

    // Buka Undangan
    const cover = document.getElementById("cover");
    const bgm = document.getElementById("bgm");
    const audioBtn = document.getElementById("audioBtn");
    let playing = false;

    document.getElementById("openBtn").addEventListener("click", () => {
      cover.classList.add("is-open");
      document.body.classList.remove("locked");
      if (bgm.querySelector("source").src) {
        bgm.play().then(() => { playing = true; audioBtn.textContent = "❚❚"; }).catch(() => {});
      }
    });

    audioBtn.addEventListener("click", () => {
      if (!bgm.querySelector("source").src) {
        showToast("Isi URL audio MP3 di tag <audio> untuk memutar musik");
        return;
      }
      if (playing) {
        bgm.pause();
        playing = false;
        audioBtn.textContent = "♪";
      } else {
        bgm.play();
        playing = true;
        audioBtn.textContent = "❚❚";
      }
    });

    // Scroll reveal
    const io = new IntersectionObserver((entries) => {
      entries.forEach((e) => { if (e.isIntersecting) e.target.classList.add("visible"); });
    }, { threshold: 0.12 });
    document.querySelectorAll(".section").forEach((s) => io.observe(s));

    // Countdown
    const target = new Date(CONFIG.startISO).getTime();
    function tick() {
      const diff = Math.max(0, target - Date.now());
      document.getElementById("dDays").textContent = String(Math.floor(diff / 86400000)).padStart(2, "0");
      document.getElementById("dHours").textContent = String(Math.floor((diff / 3600000) % 24)).padStart(2, "0");
      document.getElementById("dMins").textContent = String(Math.floor((diff / 60000) % 60)).padStart(2, "0");
      document.getElementById("dSecs").textContent = String(Math.floor((diff / 1000) % 60)).padStart(2, "0");
    }
    tick();
    setInterval(tick, 1000);

    // RSVP toggle & submit
    const hadirEl = document.getElementById("hadir");
    const jumlahWrap = document.getElementById("jumlahWrap");
    hadirEl.addEventListener("change", () => {
      jumlahWrap.style.display = hadirEl.value === "Hadir" ? "block" : "none";
    });

    document.getElementById("rsvpForm").addEventListener("submit", (e) => {
      e.preventDefault();
      const nama = document.getElementById("nama").value.trim();
      const hadir = hadirEl.value;
      const jumlah = document.getElementById("jumlah").value;
      const doa = document.getElementById("doa").value.trim();

      let msg = `Assalamu'alaikum, saya *${nama}* mengonfirmasi kehadiran *${CONFIG.title}* (25 Desember 2026).\n• Status: *${hadir}*`;
      if (hadir === "Hadir") msg += `\n• Jumlah: *${jumlah}*`;
      if (doa) msg += `\n• Doa: ${doa}`;

      window.open(`https://wa.me/${CONFIG.waNumber}?text=${encodeURIComponent(msg)}`, "_blank", "noopener");
    });

    // Copy BNI
    document.getElementById("rekText").textContent = CONFIG.rekBNI;
    document.getElementById("rekOwner").textContent = CONFIG.rekOwner;
    document.getElementById("copyRekBtn").addEventListener("click", () => {
      navigator.clipboard.writeText(CONFIG.rekBNI).then(() => showToast("Nomor rekening BNI disalin"));
    });

    function showToast(text) {
      const t = document.getElementById("toast");
      t.textContent = text;
      t.classList.add("show");
      setTimeout(() => t.classList.remove("show"), 2200);
    }
  </script>
</body>
</html>
