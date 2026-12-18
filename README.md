```html
<!doctype html>
<html lang="th">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
  <meta name="theme-color" content="#174d32">
  <meta name="apple-mobile-web-app-capable" content="yes">
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
  <meta name="apple-mobile-web-app-title" content="FARMER">
  <title>FARMER - ฟามเมอ · ผู้ช่วยจัดการสวนของทอม</title>

  <!-- Inline SVG Favicon & Apple Touch Icon -->
  <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Crect width='100' height='100' rx='24' fill='%23174d32'/%3E%3Cpath d='M50 78V45M50 56c0-18 14-28 28-28 0 18-14 28-28 28zM50 48c0-14-12-22-24-22 0 14 12 22 24 22z' stroke='%23dff0df' stroke-width='6' stroke-linecap='round' stroke-linejoin='round' fill='%234caf50'/%3E%3C/svg%3E">
  <link rel="apple-touch-icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Crect width='100' height='100' rx='24' fill='%23174d32'/%3E%3Cpath d='M50 78V45M50 56c0-18 14-28 28-28 0 18-14 28-28 28zM50 48c0-14-12-22-24-22 0 14 12 22 24 22z' stroke='%23dff0df' stroke-width='6' stroke-linecap='round' stroke-linejoin='round' fill='%234caf50'/%3E%3C/svg%3E">

  <!-- Google Fonts: Noto Sans Thai -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+Thai:wght@400;500;600;700&display=swap" rel="stylesheet">

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            farm: {
              dark: '#123c29',
              green: '#174d32',
              mid: '#287447',
              lime: '#dff0df',
              soft: '#edf6ed',
              bg: '#f3f7f1',
              ink: '#193126',
              muted: '#6b7b70'
            }
          },
          fontFamily: {
            thai: ['"Noto Sans Thai"', 'system-ui', '-apple-system', 'sans-serif']
          }
        }
      }
    }
  </script>

  <style>
    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }
    body {
      margin: 0;
      background-color: #f3f7f1;
      color: #193126;
      font-family: 'Noto Sans Thai', system-ui, -apple-system, sans-serif;
    }
    .hero-bg {
      background: linear-gradient(140deg, #123c29 0%, #174d32 50%, #287447 100%);
    }
    .card-shadow {
      box-shadow: 0 3px 16px rgba(25, 49, 38, 0.06);
    }
    .page-enter {
      animation: fadeSlideUp 0.24s cubic-bezier(0.2, 0.8, 0.2, 1) forwards;
    }
    @keyframes fadeSlideUp {
      from { opacity: 0; transform: translateY(8px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .modal-enter {
      animation: modalFade 0.18s ease-out forwards;
    }
    @keyframes modalFade {
      from { opacity: 0; transform: scale(0.95); }
      to { opacity: 1; transform: scale(1); }
    }
    .safe-bottom {
      padding-bottom: max(10px, env(safe-area-inset-bottom));
    }
    /* Custom scrollbar for filter chips */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>
<body class="bg-farm-bg text-farm-ink antialiased">

  <main class="max-w-[680px] mx-auto min-h-screen pb-28 relative">

    <!-- Header / Hero -->
    <header class="hero-bg text-white px-5 pt-6 pb-7 rounded-b-[26px] shadow-md relative overflow-hidden">
      <div class="absolute -right-6 -top-8 w-36 h-36 rounded-full bg-white/5 pointer-events-none"></div>
      <div class="absolute right-12 -bottom-10 w-24 h-24 rounded-full bg-farm-lime/10 pointer-events-none"></div>
      <div class="relative z-10 flex items-center justify-between gap-3">
        <div>
          <div class="text-[11px] font-semibold tracking-[2.5px] uppercase text-farm-lime/90">SMART FARM MANAGEMENT</div>
          <h1 class="text-[28px] font-bold leading-tight mt-0.5 flex items-center gap-2">
            <span>🌱</span> <span>FARMER</span>
          </h1>
          <p class="text-sm text-white/85 mt-0.5">ฟามเมอ · ผู้ช่วยจัดการสวนของทอม</p>
        </div>
        <div class="bg-white/15 backdrop-blur-sm border border-white/20 rounded-2xl px-3 py-2 text-right shrink-0">
          <div class="text-[10px] text-farm-lime uppercase tracking-wider">วันนี้</div>
          <div id="todayDate" class="text-xs font-semibold mt-0.5">-</div>
        </div>
      </div>
    </header>

    <!-- 1. HOME SECTION -->
    <section id="page-home" class="px-4 pt-5 page-enter">
      <div class="flex items-center justify-between mb-3">
        <h2 class="text-lg font-bold text-farm-ink">ภาพรวมสวน</h2>
        <span id="homePlotBadge" class="text-xs font-medium bg-farm-lime text-farm-green px-2.5 py-1 rounded-full">0 แปลงปลูก</span>
      </div>

      <!-- Stats Grid 2x2 -->
      <div class="grid grid-cols-2 gap-2.5">
        <div class="bg-white rounded-[17px] p-4 card-shadow">
          <div class="text-xs text-farm-muted font-medium">พื้นที่ทั้งหมด</div>
          <div id="statTotalArea" class="text-2xl font-bold text-farm-green mt-1">0 ไร่</div>
          <div id="statPlotCount" class="text-xs text-farm-muted mt-0.5">0 แปลงปลูก</div>
        </div>
        <div class="bg-white rounded-[17px] p-4 card-shadow">
          <div class="text-xs text-farm-muted font-medium">รายการดูแล</div>
          <div id="statTaskCount" class="text-2xl font-bold text-farm-green mt-1">0</div>
          <div class="text-xs text-farm-muted mt-0.5">บันทึกทั้งหมด</div>
        </div>
        <div class="col-span-2 bg-white rounded-[17px] p-4 card-shadow flex items-center justify-between border border-farm-soft">
          <div>
            <div class="text-xs text-farm-muted font-medium">ค่าใช้จ่ายรวมทั้งหมด</div>
            <div id="statTotalCost" class="text-2xl font-bold text-farm-green mt-0.5">0 บาท</div>
          </div>
          <div class="w-12 h-12 rounded-2xl bg-farm-lime flex items-center justify-center text-2xl shrink-0">
            💰
          </div>
        </div>
      </div>

      <!-- My Plots -->
      <div class="flex items-center justify-between mt-6 mb-3">
        <h2 class="text-lg font-bold text-farm-ink">แปลงปลูกของฉัน</h2>
        <button type="button" onclick="switchTab('plots')" class="text-xs font-semibold bg-farm-soft text-farm-green px-3 py-1.5 rounded-xl hover:bg-farm-lime transition">
          ดูทั้งหมด
        </button>
      </div>
      <div id="homePlotList" class="grid gap-2.5"></div>

      <!-- Recent Logs -->
      <div class="flex items-center justify-between mt-6 mb-3">
        <h2 class="text-lg font-bold text-farm-ink">บันทึกล่าสุด</h2>
        <button type="button" onclick="switchTab('history')" class="text-xs font-semibold text-farm-muted hover:text-farm-green transition">
          ดูประวัติทั้งหมด
        </button>
      </div>
      <div id="homeRecentLogs" class="bg-white rounded-[17px] px-4 py-2 card-shadow"></div>

      <!-- Quick Actions -->
      <div class="grid grid-cols-2 gap-2.5 mt-4">
        <button type="button" onclick="openAddLog()" class="bg-farm-green text-white font-semibold text-sm py-3 px-4 rounded-xl shadow-sm hover:bg-farm-dark active:scale-[0.98] transition flex items-center justify-center gap-1.5">
          <span>＋</span> <span>บันทึกการดูแล</span>
        </button>
        <button type="button" onclick="switchTab('plots')" class="bg-farm-lime text-farm-green font-semibold text-sm py-3 px-4 rounded-xl hover:bg-[#d1e8d1] active:scale-[0.98] transition flex items-center justify-center gap-1.5">
          <span>🌿</span> <span>จัดการแปลง</span>
        </button>
      </div>
    </section>

    <!-- 2. PLOTS SECTION -->
    <section id="page-plots" class="px-4 pt-5 hidden page-enter">
      <div class="flex items-center justify-between mb-3">
        <div>
          <h2 class="text-lg font-bold text-farm-ink">แปลงปลูกทั้งหมด</h2>
          <p id="plotsSummarySub" class="text-xs text-farm-muted">0 แปลง · 0 ไร่</p>
        </div>
        <button type="button" onclick="openPlotForm()" class="bg-farm-green text-white font-semibold text-sm py-2.5 px-3.5 rounded-xl shadow-sm hover:bg-farm-dark active:scale-[0.98] transition">
          ＋ เพิ่มแปลง
        </button>
      </div>
      <div id="allPlotsList" class="grid gap-3"></div>
    </section>

    <!-- 2.1 ADD / EDIT PLOT SECTION -->
    <section id="page-plot-form" class="px-4 pt-5 hidden page-enter">
      <div class="flex items-center justify-between mb-3">
        <h2 id="plotFormTitle" class="text-lg font-bold text-farm-ink">เพิ่มแปลงปลูกใหม่</h2>
        <button type="button" onclick="switchTab('plots')" class="text-xs font-semibold bg-farm-soft text-farm-green px-3 py-1.5 rounded-xl">
          ← กลับ
        </button>
      </div>
      <form onsubmit="handleSavePlot(event)" class="bg-white rounded-[17px] p-4 card-shadow space-y-3.5">
        <input type="hidden" id="editPlotId" value="">
        <div>
          <label for="plotName" class="block text-sm font-semibold text-farm-ink mb-1">ชื่อแปลง / ชนิดพืช <span class="text-red-500">*</span></label>
          <input id="plotName" type="text" required placeholder="เช่น ยูคาลิปตัส, มันสำปะหลัง, นาข้าว" class="w-full p-3 border border-[#d8e2d8] rounded-xl text-sm focus:outline-none focus:border-farm-green focus:ring-2 focus:ring-farm-lime">
        </div>
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label for="plotArea" class="block text-sm font-semibold text-farm-ink mb-1">พื้นที่ (ไร่) <span class="text-red-500">*</span></label>
            <input id="plotArea" type="number" step="0.1" min="0.1" required placeholder="1" class="w-full p-3 border border-[#d8e2d8] rounded-xl text-sm focus:outline-none focus:border-farm-green focus:ring-2 focus:ring-farm-lime">
          </div>
          <div>
            <label for="plotDate" class="block text-sm font-semibold text-farm-ink mb-1">วันที่ปลูก</label>
            <input id="plotDate" type="date" class="w-full p-3 border border-[#d8e2d8] rounded-xl text-sm focus:outline-none focus:border-farm-green focus:ring-2 focus:ring-farm-lime">
          </div>
        </div>
        <div>
          <label for="plotExtra" class="block text-sm font-semibold text-farm-ink mb-1">สถานะ / หมายเหตุสั้น</label>
          <input id="plotExtra" type="text" placeholder="เช่น ยังไม่เคยใส่ปุ๋ย, กำลังแตกใบอ่อน" class="w-full p-3 border border-[#d8e2d8] rounded-xl text-sm focus:outline-none focus:border-farm-green focus:ring-2 focus:ring-farm-lime">
        </div>
        <div>
          <label for="plotNote" class="block text-sm font-semibold text-farm-ink mb-1">รายละเอียดเพิ่มเติม</label>
          <textarea id="plotNote" rows="3" placeholder="ลักษณะดิน ระยะปลูก ประวัติการใส่ปุ๋ย ฯลฯ" class="w-full p-3 border border-[#d8e2d8] rounded-xl text-sm focus:outline-none focus:border-farm-green focus:ring-2 focus:ring-farm-lime"></textarea>
        </div>
        <div class="flex gap-2.5 pt-1">
          <button type="submit" id="plotSubmitBtn" class="flex-1 bg-farm-green text-white font-semibold text-sm py-3 rounded-xl shadow-sm hover:bg-farm-dark active:scale-[0.98] transition">
            บันทึกแปลงปลูก
          </button>
          <button type="button" onclick="switchTab('plots')" class="bg-farm-soft text-farm-green font-semibold text-sm py-3 px-4 rounded-xl hover:bg-farm-lime transition">
            ยกเลิก
          </button>
        </div>
      </form>
    </section>

    <!-- 3. ADD / EDIT LOG SECTION -->
    <section id="page-add" class="px-4 pt-5 hidden page-enter">
      <div class="flex items-center justify-between mb-3">
        <h2 id="logFormTitle" class="text-lg font-bold text-farm-ink">บันทึกการดูแลสวน</h2>
        <button type="button" id="cancelEditLogBtn" onclick="resetLogForm(); switchTab('history');" class="hidden text-xs font-semibold bg-farm-soft text-farm-green px-3 py-1.5 rounded-xl">
          ยกเลิกการแก้ไข
        </button>
      </div>
      <form onsubmit="handleSaveLog(event)" class="bg-white rounded-[17px] p-4 card-shadow space-y-3.5">
        <input type="hidden" id="editLogId" value="">
        <div>
          <label for="logPlot" class="block text-sm font-semibold text-farm-ink mb-1">เลือกแปลงปลูก <span class="text-red-500">*</span></label>
          <select id="logPlot" required class="w-full p-3 border border-[#d8e2d8] rounded-xl text-sm bg-white focus:outline-none focus:border-farm-green focus:ring-2 focus:ring-farm-lime"></select>
        </div>
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label for="logType" class="block text-sm font-semibold text-farm-ink mb-1">ประเภทกิจกรรม</label>
            <select id="logType" class="w-full p-3 border border-[#d8e2d8] rounded-xl text-sm bg-white focus:outline-none focus:border-farm-green focus:ring-2 focus:ring-farm-lime">
              <option value="ใส่ปุ๋ย">ใส่ปุ๋ย</option>
              <option value="รดน้ำ">รดน้ำ</option>
              <option value="กำจัดวัชพืช">กำจัดวัชพืช</option>
              <option value="ฉีดพ่น">ฉีดพ่น</option>
              <option value="ตรวจแปลง">ตรวจแปลง</option>
              <option value="เก็บเกี่ยว">เก็บเกี่ยว</option>
              <option value="อื่น ๆ">อื่น ๆ</option>
            </select>
          </div>
          <div>
            <label for="logDate" class="block text-sm font-semibold text-farm-ink mb-1">วันที่ทำกิจกรรม</label>
            <input id="logDate" type="date" required class="w-full p-3 border border-[#d8e2d8] rounded-xl text-sm bg-white focus:outline-none focus:border-farm-green focus:ring-2 focus:ring-farm-lime">
          </div>
        </div>
        <div>
          <label for="logNote" class="block text-sm font-semibold text-farm-ink mb-1">รายละเอียด / ปริมาณ</label>
          <textarea id="logNote" rows="3" placeholder="เช่น ปุ๋ยสูตร 15-15-15 จำนวน 2 กระสอบ หรือรายละเอียดงาน" class="w-full p-3 border border-[#d8e2d8] rounded-xl text-sm focus:outline-none focus:border-farm-green focus:ring-2 focus:ring-farm-lime"></textarea>
        </div>
        <div>
          <label for="logCost" class="block text-sm font-semibold text-farm-ink mb-1">ค่าใช้จ่าย (บาท)</label>
          <input id="logCost" type="number" min="0" step="1" placeholder="0" class="w-full p-3 border border-[#d8e2d8] rounded-xl text-sm focus:outline-none focus:border-farm-green focus:ring-2 focus:ring-farm-lime">
        </div>
        <div class="pt-1">
          <button type="submit" id="logSubmitBtn" class="w-full bg-farm-green text-white font-semibold text-sm py-3 rounded-xl shadow-sm hover:bg-farm-dark active:scale-[0.98] transition">
            บันทึกข้อมูล
          </button>
        </div>
      </form>
    </section>

    <!-- 4. HISTORY SECTION -->
    <section id="page-history" class="px-4 pt-5 hidden page-enter">
      <div class="flex items-center justify-between mb-3">
        <h2 class="text-lg font-bold text-farm-ink">ประวัติการดูแล</h2>
        <button type="button" onclick="openAddLog()" class="text-xs font-semibold bg-farm-green text-white px-3 py-1.5 rounded-xl hover:bg-farm-dark transition">
          ＋ เพิ่มบันทึก
        </button>
      </div>

      <!-- Filter Chips -->
      <div id="historyFilters" class="flex gap-2 overflow-x-auto no-scrollbar pb-2 mb-2"></div>

      <!-- Filtered Summary Bar -->
      <div class="bg-farm-soft border border-farm-lime rounded-2xl px-4 py-3 mb-3 flex items-center justify-between">
        <div>
          <div id="historyFilterLabel" class="text-xs text-farm-muted font-medium">ทั้งหมด</div>
          <div id="historyFilterCount" class="text-sm font-bold text-farm-ink">0 รายการ</div>
        </div>
        <div class="text-right">
          <div class="text-xs text-farm-muted font-medium">ยอดค่าใช้จ่ายรวม</div>
          <div id="historyFilterCost" class="text-lg font-bold text-farm-green">0 บาท</div>
        </div>
      </div>

      <!-- History List -->
      <div id="historyList" class="bg-white rounded-[17px] px-4 py-2 card-shadow"></div>
    </section>

  </main>

  <!-- Bottom Navigation -->
  <nav class="fixed bottom-0 left-1/2 -translate-x-1/2 w-full max-w-[680px] bg-white/95 backdrop-blur-md border-t border-[#e3eae2] flex justify-around pt-2 px-1 safe-bottom z-30 shadow-[0_-4px_20px_rgba(0,0,0,0.03)]">
    <button type="button" data-tab="home" onclick="switchTab('home')" class="nav-btn flex flex-col items-center gap-0.5 py-1.5 px-4 rounded-xl text-xs font-medium transition">
      <span class="text-lg leading-none">🏡</span>
      <span>หน้าหลัก</span>
    </button>
    <button type="button" data-tab="plots" onclick="switchTab('plots')" class="nav-btn flex flex-col items-center gap-0.5 py-1.5 px-4 rounded-xl text-xs font-medium transition">
      <span class="text-lg leading-none">🌿</span>
      <span>แปลงปลูก</span>
    </button>
    <button type="button" data-tab="add" onclick="openAddLog()" class="nav-btn flex flex-col items-center gap-0.5 py-1.5 px-4 rounded-xl text-xs font-medium transition">
      <span class="text-lg leading-none">✍️</span>
      <span>บันทึก</span>
    </button>
    <button type="button" data-tab="history" onclick="switchTab('history')" class="nav-btn flex flex-col items-center gap-0.5 py-1.5 px-4 rounded-xl text-xs font-medium transition">
      <span class="text-lg leading-none">📒</span>
      <span>ประวัติ</span>
    </button>
  </nav>

  <!-- Custom Confirm Modal (No alert/confirm) -->
  <div id="confirmModal" class="hidden fixed inset-0 z-50 flex items-center justify-center bg-black/45 backdrop-blur-[2px] p-4">
    <div class="bg-white rounded-2xl p-5 w-full max-w-[340px] shadow-xl modal-enter">
      <div class="w-12 h-12 rounded-2xl bg-red-50 text-red-600 flex items-center justify-center text-2xl mb-3">
        🗑️
      </div>
      <h3 id="confirmTitle" class="text-base font-bold text-farm-ink">ยืนยันการลบ</h3>
      <p id="confirmMessage" class="text-sm text-farm-muted mt-1 leading-relaxed">คุณต้องการลบรายการนี้ใช่หรือไม่?</p>
      <div class="flex gap-2.5 mt-5">
        <button type="button" onclick="closeConfirmModal()" class="flex-1 bg-farm-soft text-farm-green font-semibold text-sm py-2.5 rounded-xl hover:bg-farm-lime transition">
          ยกเลิก
        </button>
        <button type="button" id="confirmDeleteBtn" class="flex-1 bg-red-600 text-white font-semibold text-sm py-2.5 rounded-xl hover:bg-red-700 transition">
          ลบข้อมูล
        </button>
      </div>
    </div>
  </div>

  <!-- Toast Notification -->
  <div id="toast" class="fixed bottom-24 left-1/2 -translate-x-1/2 bg-[#183d2b] text-white text-sm font-medium px-5 py-2.5 rounded-full shadow-lg z-40 pointer-events-none transition-all duration-200 opacity-0 translate-y-2">
    บันทึกเรียบร้อย
  </div>

  <script>
    // ==============================
    // 1. INITIAL DATA & STORAGE KEYS
    // ==============================
    const STORAGE_PLOTS = 'farmer_plots';
    const STORAGE_LOGS = 'farmer_logs';

    const INITIAL_PLOTS = [
      {
        id: 1,
        name: 'ยูคาลิปตัส',
        area: 2,
        planted: '2026-10-08',
        note: 'ดินทราย · ระยะปลูก 1 × 1 เมตร · สูงประมาณ 50 ซม. ณ วันที่บันทึก',
        extra: 'ยังไม่เคยใส่ปุ๋ย'
      },
      {
        id: 2,
        name: 'มันสำปะหลัง',
        area: 1,
        planted: '2026-07-08',
        note: 'เคยใส่ปุ๋ยขี้ไก่เมื่ออายุประมาณ 4 เดือน',
        extra: 'ติดตามการเจริญเติบโต'
      }
    ];

    let plots = [];
    let logs = [];
    let activeHistoryFilter = 'all';
    let confirmCallback = null;
    let toastTimer = null;

    // Safely load from localStorage
    function loadData() {
      try {
        const savedPlots = localStorage.getItem(STORAGE_PLOTS);
        plots = savedPlots ? JSON.parse(savedPlots) : INITIAL_PLOTS;
        if (!Array.isArray(plots)) plots = INITIAL_PLOTS;
      } catch (e) {
        plots = INITIAL_PLOTS;
      }

      try {
        const savedLogs = localStorage.getItem(STORAGE_LOGS);
        logs = savedLogs ? JSON.parse(savedLogs) : [];
        if (!Array.isArray(logs)) logs = [];
      } catch (e) {
        logs = [];
      }
    }

    function persistData() {
      try {
        localStorage.setItem(STORAGE_PLOTS, JSON.stringify(plots));
        localStorage.setItem(STORAGE_LOGS, JSON.stringify(logs));
      } catch (e) {
        showToast('ไม่สามารถบันทึกข้อมูลลงเครื่องได้');
      }
      renderAll();
    }

    // ==============================
    // 2. HELPERS & FORMATTING
    // ==============================
    const $ = id => document.getElementById(id);

    function esc(str) {
      return String(str ?? '').replace(/[&<>"']/g, c => ({
        '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
      }[c]));
    }

    function formatMoney(num) {
      return (Number(num) || 0).toLocaleString('th-TH');
    }

    function getTodayISO() {
      const now = new Date();
      const y = now.getFullYear();
      const m = String(now.getMonth() + 1).padStart(2, '0');
      const d = String(now.getDate()).padStart(2, '0');
      return `${y}-${m}-${d}`;
    }

    function formatThaiDate(dateStr) {
      if (!dateStr) return 'ไม่ระบุวันที่';
      // Support already formatted Thai date string or YYYY-MM-DD
      if (/^\d{4}-\d{2}-\d{2}$/.test(dateStr)) {
        const d = new Date(dateStr + 'T00:00:00');
        if (!isNaN(d.getTime())) {
          return d.toLocaleDateString('th-TH', { day: 'numeric', month: 'short', year: 'numeric' });
        }
      }
      return dateStr;
    }

    function calcPlantAge(dateStr) {
      if (!dateStr) return 'ยังไม่ระบุวันปลูก';
      const planted = new Date(dateStr + 'T00:00:00');
      if (isNaN(planted.getTime())) return 'ยังไม่ระบุวันปลูก';
      const today = new Date();
      today.setHours(0, 0, 0, 0);
      const diffDays = Math.floor((today - planted) / 86400000);
      if (diffDays < 0) return 'ยังไม่ถึงวันปลูก';
      if (diffDays < 30) return `${diffDays} วัน`;
      const months = Math.floor(diffDays / 30);
      const days = diffDays % 30;
      return days > 0 ? `${months} เดือน ${days} วัน` : `${months} เดือน`;
    }

    function getCropEmoji(name) {
      const n = String(name || '');
      if (n.includes('ยูคา')) return '🌳';
      if (n.includes('มัน')) return '🌱';
      if (n.includes('ข้าว')) return '🌾';
      if (n.includes('ยาง')) return '🪵';
      if (n.includes('อ้อย')) return '🎋';
      if (n.includes('ทุเรียน') || n.includes('มะม่วง') || n.includes('ผลไม้')) return '🥭';
      if (n.includes('ผัก')) return '🥬';
      return '🌿';
    }

    function getActivityEmoji(type) {
      const map = {
        'ใส่ปุ๋ย': '🧪',
        'รดน้ำ': '💧',
        'กำจัดวัชพืช': '🧹',
        'ฉีดพ่น': '🚿',
        'ตรวจแปลง': '🔍',
        'เก็บเกี่ยว': '🧺',
        'อื่น ๆ': '📝'
      };
      return map[type] || '📝';
    }

    function getPlotTotalCost(plotId) {
      return logs
        .filter(l => String(l.plotId) === String(plotId))
        .reduce((sum, l) => sum + (Number(l.cost) || 0), 0);
    }

    function showToast(msg) {
      const toast = $('toast');
      toast.textContent = msg;
      toast.classList.remove('opacity-0', 'translate-y-2');
      toast.classList.add('opacity-100', 'translate-y-0');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        toast.classList.add('opacity-0', 'translate-y-2');
        toast.classList.remove('opacity-100', 'translate-y-0');
      }, 2400);
    }

    // ==============================
    // 3. NAVIGATION & MODALS
    // ==============================
    function switchTab(tabId) {
      const pages = ['home', 'plots', 'plot-form', 'add', 'history'];
      pages.forEach(p => {
        const el = $('page-' + p);
        if (el) el.classList.add('hidden');
      });

      const target = $('page-' + tabId);
      if (target) {
        target.classList.remove('hidden');
        // Restart animation
        target.classList.remove('page-enter');
        void target.offsetWidth;
        target.classList.add('page-enter');
      }

      // Highlight bottom nav button
      const navTab = tabId === 'plot-form' ? 'plots' : tabId;
      document.querySelectorAll('.nav-btn').forEach(btn => {
        const active = btn.dataset.tab === navTab;
        btn.classList.toggle('text-farm-green', active);
        btn.classList.toggle('bg-farm-soft', active);
        btn.classList.toggle('font-semibold', active);
        btn.classList.toggle('text-[#627368]', !active);
      });

      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function openConfirmModal(title, message, onConfirm) {
      $('confirmTitle').textContent = title;
      $('confirmMessage').textContent = message;
      confirmCallback = onConfirm;
      $('confirmModal').classList.remove('hidden');
    }

    function closeConfirmModal() {
      $('confirmModal').classList.add('hidden');
      confirmCallback = null;
    }

    $('confirmDeleteBtn').addEventListener('click', () => {
      if (typeof confirmCallback === 'function') {
        confirmCallback();
      }
      closeConfirmModal();
    });

    // ==============================
    // 4. PLOT CRUD
    // ==============================
    function openPlotForm(plotId = null) {
      if (plotId !== null) {
        const p = plots.find(x => String(x.id) === String(plotId));
        if (!p) return;
        $('plotFormTitle').textContent = 'แก้ไขแปลงปลูก';
        $('plotSubmitBtn').textContent = 'บันทึกการแก้ไข';
        $('editPlotId').value = p.id;
        $('plotName').value = p.name || '';
        $('plotArea').value = p.area || '';
        $('plotDate').value = p.planted || '';
        $('plotExtra').value = p.extra || '';
        $('plotNote').value = p.note || '';
      } else {
        $('plotFormTitle').textContent = 'เพิ่มแปลงปลูกใหม่';
        $('plotSubmitBtn').textContent = 'เพิ่มแปลงปลูก';
        $('editPlotId').value = '';
        $('plotName').value = '';
        $('plotArea').value = '';
        $('plotDate').value = getTodayISO();
        $('plotExtra').value = '';
        $('plotNote').value = '';
      }
      switchTab('plot-form');
    }

    function handleSavePlot(e) {
      e.preventDefault();
      const idVal = $('editPlotId').value;
      const name = $('plotName').value.trim();
      const area = parseFloat($('plotArea').value);
      const planted = $('plotDate').value;
      const extra = $('plotExtra').value.trim();
      const note = $('plotNote').value.trim();

      if (!name || isNaN(area) || area <= 0) {
        showToast('กรุณากรอกชื่อแปลงและพื้นที่ให้ถูกต้อง');
        return;
      }

      if (idVal) {
        const idx = plots.findIndex(x => String(x.id) === String(idVal));
        if (idx !== -1) {
          plots[idx] = { ...plots[idx], name, area, planted, extra, note };
          // Update plotName in existing logs
          logs.forEach(l => {
            if (String(l.plotId) === String(idVal)) l.plotName = name;
          });
          showToast('แก้ไขข้อมูลแปลงเรียบร้อย');
        }
      } else {
        plots.push({
          id: Date.now(),
          name,
          area,
          planted,
          extra,
          note
        });
        showToast('เพิ่มแปลงปลูกใหม่แล้ว');
      }

      persistData();
      switchTab('plots');
    }

    function confirmDeletePlot(plotId) {
      const p = plots.find(x => String(x.id) === String(plotId));
      if (!p) return;
      const relatedCount = logs.filter(l => String(l.plotId) === String(plotId)).length;
      const extraMsg = relatedCount > 0
        ? ` (และจะลบประวัติการดูแลที่เกี่ยวข้อง ${relatedCount} รายการด้วย)`
        : '';

      openConfirmModal(
        `ลบแปลง "${p.name}"?`,
        `คุณต้องการลบแปลงนี้ใช่หรือไม่${extraMsg}`,
        () => {
          plots = plots.filter(x => String(x.id) !== String(plotId));
          logs = logs.filter(l => String(l.plotId) !== String(plotId));
          if (String(activeHistoryFilter) === String(plotId)) {
            activeHistoryFilter = 'all';
          }
          persistData();
          showToast(`ลบแปลง "${p.name}" แล้ว`);
        }
      );
    }

    // ==============================
    // 5. LOG CRUD
    // ==============================
    function resetLogForm() {
      $('editLogId').value = '';
      $('logFormTitle').textContent = 'บันทึกการดูแลสวน';
      $('logSubmitBtn').textContent = 'บันทึกข้อมูล';
      $('cancelEditLogBtn').classList.add('hidden');
      $('logNote').value = '';
      $('logCost').value = '';
      $('logDate').value = getTodayISO();
      $('logType').value = 'ใส่ปุ๋ย';
      if (plots.length > 0) {
        $('logPlot').value = plots[0].id;
      }
    }

    function openAddLog() {
      resetLogForm();
      switchTab('add');
    }

    function openEditLog(logId) {
      const l = logs.find(x => String(x.id) === String(logId));
      if (!l) return;
      $('editLogId').value = l.id;
      $('logFormTitle').textContent = 'แก้ไขบันทึกการดูแล';
      $('logSubmitBtn').textContent = 'บันทึกการแก้ไข';
      $('cancelEditLogBtn').classList.remove('hidden');
      $('logPlot').value = l.plotId;
      $('logType').value = l.type || 'อื่น ๆ';
      $('logNote').value = l.note || '';
      $('logCost').value = l.cost || '';
      // Check if date is ISO format
      if (l.isoDate && /^\d{4}-\d{2}-\d{2}$/.test(l.isoDate)) {
        $('logDate').value = l.isoDate;
      } else if (/^\d{4}-\d{2}-\d{2}$/.test(l.date)) {
        $('logDate').value = l.date;
      } else {
        $('logDate').value = getTodayISO();
      }
      switchTab('add');
    }

    function handleSaveLog(e) {
      e.preventDefault();
      if (plots.length === 0) {
        showToast('กรุณาเพิ่มแปลงปลูกก่อนบันทึก');
        switchTab('plot-form');
        return;
      }

      const idVal = $('editLogId').value;
      const plotId = $('logPlot').value;
      const p = plots.find(x => String(x.id) === String(plotId));
      if (!p) {
        showToast('กรุณาเลือกแปลงปลูก');
        return;
      }

      const type = $('logType').value;
      const isoDate = $('logDate').value || getTodayISO();
      const note = $('logNote').value.trim();
      const cost = Number($('logCost').value) || 0;

      if (idVal) {
        const idx = logs.findIndex(x => String(x.id) === String(idVal));
        if (idx !== -1) {
          logs[idx] = {
            ...logs[idx],
            plotId: p.id,
            plotName: p.name,
            type,
            note,
            cost,
            isoDate,
            date: formatThaiDate(isoDate)
          };
          showToast('แก้ไขบันทึกเรียบร้อย');
        }
      } else {
        logs.push({
          id: Date.now(),
          plotId: p.id,
          plotName: p.name,
          type,
          note,
          cost,
          isoDate,
          date: formatThaiDate(isoDate)
        });
        showToast('บันทึกข้อมูลเรียบร้อย');
      }

      resetLogForm();
      persistData();
      switchTab('history');
    }

    function confirmDeleteLog(logId) {
      const l = logs.find(x => String(x.id) === String(logId));
      if (!l) return;
      openConfirmModal(
        `ลบบันทึก "${l.type}"?`,
        `แปลง ${l.plotName} · ${l.note || '-'} (${formatMoney(l.cost)} บาท)`,
        () => {
          logs = logs.filter(x => String(x.id) !== String(logId));
          persistData();
          showToast('ลบรายการบันทึกแล้ว');
        }
      );
    }

    function setHistoryFilter(filterVal) {
      activeHistoryFilter = filterVal;
      renderHistory();
    }

    // ==============================
    // 6. RENDERING UI
    // ==============================
    function renderAll() {
      const totalArea = Number(plots.reduce((sum, p) => sum + (Number(p.area) || 0), 0).toFixed(2));
      const totalCost = logs.reduce((sum, l) => sum + (Number(l.cost) || 0), 0);

      // Update Home Stats
      $('statTotalArea').textContent = `${totalArea} ไร่`;
      $('statPlotCount').textContent = `${plots.length} แปลงปลูก`;
      $('homePlotBadge').textContent = `${plots.length} แปลงปลูก`;
      $('statTaskCount').textContent = logs.length.toLocaleString('th-TH');
      $('statTotalCost').textContent = `${formatMoney(totalCost)} บาท`;

      // Update Plot Dropdown in Log Form
      const currentSelectedPlot = $('logPlot').value;
      $('logPlot').innerHTML = plots.length
        ? plots.map(p => `<option value="${p.id}">${esc(p.name)} (${p.area} ไร่)</option>`).join('')
        : `<option value="">-- ยังไม่มีแปลงปลูก --</option>`;
      if (currentSelectedPlot && plots.some(p => String(p.id) === String(currentSelectedPlot))) {
        $('logPlot').value = currentSelectedPlot;
      }

      // Render Home Plots
      $('homePlotList').innerHTML = plots.length
        ? plots.map(p => {
            const plotCost = getPlotTotalCost(p.id);
            return `
              <div onclick="switchTab('plots')" class="bg-white rounded-[17px] p-3.5 card-shadow flex items-center gap-3 cursor-pointer hover:bg-farm-soft/40 transition">
                <div class="w-12 h-12 rounded-[14px] bg-farm-lime flex items-center justify-center text-2xl shrink-0">
                  ${getCropEmoji(p.name)}
                </div>
                <div class="min-w-0 flex-1">
                  <div class="flex items-center justify-between gap-2">
                    <h3 class="font-bold text-[15px] text-farm-ink truncate">${esc(p.name)}</h3>
                    <span class="bg-farm-soft text-[#27613d] rounded-full px-2.5 py-0.5 text-[11px] font-semibold shrink-0">กำลังปลูก</span>
                  </div>
                  <p class="text-xs text-farm-muted mt-0.5">${p.area} ไร่ · อายุ ${calcPlantAge(p.planted)}</p>
                  <div class="flex items-center justify-between mt-1 gap-2">
                    <p class="text-xs text-farm-muted truncate">${esc(p.extra || p.note || '-')}</p>
                    <span class="text-xs font-semibold text-farm-green shrink-0">${formatMoney(plotCost)} ฿</span>
                  </div>
                </div>
              </div>
            `;
          }).join('')
        : `<div class="bg-white rounded-[17px] p-5 text-center card-shadow text-sm text-farm-muted">ยังไม่มีแปลงปลูก กดปุ่ม "จัดการแปลง" เพื่อเพิ่มแปลงแรก</div>`;

      // Render Home Recent Logs (latest 3)
      const recentLogs = logs.slice().sort((a, b) => b.id - a.id).slice(0, 3);
      $('homeRecentLogs').innerHTML = recentLogs.length
        ? recentLogs.map((l, idx) => `
            <div class="py-3 ${idx !== recentLogs.length - 1 ? 'border-b border-[#edf1ec]' : ''} flex items-start justify-between gap-3">
              <div class="flex items-start gap-2.5 min-w-0">
                <span class="text-lg leading-none mt-0.5">${getActivityEmoji(l.type)}</span>
                <div class="min-w-0">
                  <div class="text-sm font-semibold text-farm-ink truncate">${esc(l.type)} · ${esc(l.plotName)}</div>
                  <div class="text-xs text-farm-muted mt-0.5 truncate">${esc(l.date)} · ${esc(l.note || '-')}</div>
                </div>
              </div>
              <div class="text-xs font-bold text-farm-green whitespace-nowrap bg-farm-soft px-2.5 py-1 rounded-full shrink-0">
                ${formatMoney(l.cost)} ฿
              </div>
            </div>
          `).join('')
        : `<div class="py-5 text-center text-sm text-farm-muted">ยังไม่มีบันทึก เริ่มเพิ่มรายการดูแลสวนได้เลย</div>`;

      // Render All Plots Page
      $('plotsSummarySub').textContent = `${plots.length} แปลงปลูก · รวม ${totalArea} ไร่`;
      $('allPlotsList').innerHTML = plots.length
        ? plots.map(p => {
            const plotCost = getPlotTotalCost(p.id);
            const plotLogsCount = logs.filter(l => String(l.plotId) === String(p.id)).length;
            return `
              <div class="bg-white rounded-[17px] p-4 card-shadow">
                <div class="flex items-start gap-3">
                  <div class="w-12 h-12 rounded-[14px] bg-farm-lime flex items-center justify-center text-2xl shrink-0">
                    ${getCropEmoji(p.name)}
                  </div>
                  <div class="min-w-0 flex-1">
                    <div class="flex items-start justify-between gap-2">
                      <div>
                        <h3 class="font-bold text-base text-farm-ink">${esc(p.name)}</h3>
                        <p class="text-xs text-farm-muted mt-0.5">${p.area} ไร่ · อายุ ${calcPlantAge(p.planted)}</p>
                      </div>
                      <div class="text-right shrink-0">
                        <div class="text-[10px] text-farm-muted">ต้นทุนสะสม</div>
                        <div class="text-sm font-bold text-farm-green">${formatMoney(plotCost)} บาท</div>
                      </div>
                    </div>
                    ${p.extra ? `<div class="inline-block mt-2 bg-farm-soft text-farm-green text-[11px] font-medium px-2.5 py-0.5 rounded-full">${esc(p.extra)}</div>` : ''}
                    ${p.note ? `<p class="text-xs text-farm-muted mt-2 leading-relaxed">${esc(p.note)}</p>` : ''}
                    <div class="text-[11px] text-farm-muted mt-2">
                      วันที่ปลูก: ${formatThaiDate(p.planted)} · บันทึกดูแล ${plotLogsCount} ครั้ง
                    </div>
                  </div>
                </div>
                <div class="flex gap-2 mt-3.5 pt-3 border-t border-[#edf1ec]">
                  <button type="button" onclick="setHistoryFilter('${p.id}'); switchTab('history');" class="flex-1 text-xs font-semibold bg-farm-soft text-farm-green py-2 rounded-xl hover:bg-farm-lime transition">
                    📒 ประวัติ
                  </button>
                  <button type="button" onclick="openPlotForm('${p.id}')" class="flex-1 text-xs font-semibold bg-[#f4f6f4] text-farm-ink py-2 rounded-xl hover:bg-[#e7ece7] transition">
                    ✏️ แก้ไข
                  </button>
                  <button type="button" onclick="confirmDeletePlot('${p.id}')" class="text-xs font-semibold bg-red-50 text-red-600 px-3.5 py-2 rounded-xl hover:bg-red-100 transition">
                    🗑️ ลบ
                  </button>
                </div>
              </div>
            `;
          }).join('')
        : `<div class="bg-white rounded-[17px] p-8 text-center card-shadow text-sm text-farm-muted">ยังไม่มีแปลงปลูก กดปุ่ม "＋ เพิ่มแปลง" ด้านบนได้เลย</div>`;

      renderHistory();
    }

    function renderHistory() {
      // Filter Chips
      const chips = [
        { id: 'all', label: 'ทั้งหมด' },
        ...plots.map(p => ({ id: String(p.id), label: `${getCropEmoji(p.name)} ${p.name}` }))
      ];

      $('historyFilters').innerHTML = chips.map(c => {
        const isActive = String(activeHistoryFilter) === c.id;
        return `
          <button type="button" onclick="setHistoryFilter('${c.id}')"
            class="px-3.5 py-1.5 rounded-full text-xs font-semibold whitespace-nowrap transition shrink-0 ${
              isActive
                ? 'bg-farm-green text-white shadow-sm'
                : 'bg-white text-farm-muted border border-[#dce4dc] hover:bg-farm-soft'
            }">
            ${esc(c.label)}
          </button>
        `;
      }).join('');

      // Filter Logs
      const filteredLogs = logs
        .filter(l => activeHistoryFilter === 'all' || String(l.plotId) === String(activeHistoryFilter))
        .slice()
        .sort((a, b) => b.id - a.id);

      const filteredCost = filteredLogs.reduce((sum, l) => sum + (Number(l.cost) || 0), 0);
      const activePlot = plots.find(p => String(p.id) === String(activeHistoryFilter));

      $('historyFilterLabel').textContent = activeHistoryFilter === 'all'
        ? 'แสดงทั้งหมด'
        : `แปลง: ${activePlot ? activePlot.name : ''}`;
      $('historyFilterCount').textContent = `${filteredLogs.length} รายการ`;
      $('historyFilterCost').textContent = `${formatMoney(filteredCost)} บาท`;

      $('historyList').innerHTML = filteredLogs.length
        ? filteredLogs.map((l, idx) => `
            <div class="py-3.5 ${idx !== filteredLogs.length - 1 ? 'border-b border-[#edf1ec]' : ''}">
              <div class="flex items-start justify-between gap-3">
                <div class="flex items-start gap-2.5 min-w-0">
                  <div class="w-9 h-9 rounded-xl bg-farm-lime flex items-center justify-center text-lg shrink-0">
                    ${getActivityEmoji(l.type)}
                  </div>
                  <div class="min-w-0">
                    <div class="font-bold text-sm text-farm-ink">${esc(l.type)} · ${esc(l.plotName)}</div>
                    <div class="text-xs text-farm-muted mt-0.5">${esc(l.date)}</div>
                    ${l.note ? `<p class="text-xs text-farm-ink/80 mt-1.5 leading-relaxed">${esc(l.note)}</p>` : ''}
                  </div>
                </div>
                <div class="text-right shrink-0">
                  <div class="text-sm font-bold text-farm-green">${formatMoney(l.cost)} บาท</div>
                </div>
              </div>
              <div class="flex justify-end gap-2 mt-2.5">
                <button type="button" onclick="openEditLog('${l.id}')" class="text-[11px] font-semibold bg-farm-soft text-farm-green px-3 py-1.5 rounded-lg hover:bg-farm-lime transition">
                  ✏️ แก้ไข
                </button>
                <button type="button" onclick="confirmDeleteLog('${l.id}')" class="text-[11px] font-semibold bg-red-50 text-red-600 px-3 py-1.5 rounded-lg hover:bg-red-100 transition">
                  🗑️ ลบ
                </button>
              </div>
            </div>
          `).join('')
        : `<div class="py-8 text-center text-sm text-farm-muted">ยังไม่มีประวัติการดูแลในหมวดนี้</div>`;
    }

    // ==============================
    // 7. INIT APP
    // ==============================
    function init() {
      $('todayDate').textContent = new Date().toLocaleDateString('th-TH', {
        day: 'numeric',
        month: 'short',
        year: 'numeric'
      });
      $('logDate').value = getTodayISO();
      loadData();
      renderAll();
      switchTab('home');

      if ('serviceWorker' in navigator && location.protocol.startsWith('http')) {
        navigator.serviceWorker.register('sw.js').catch(() => {});
      }
    }

    window.addEventListener('DOMContentLoaded', init);
  </script>
</body>
</html>
```
