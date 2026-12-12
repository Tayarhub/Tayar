<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>غرفة العمليات الحية — tayar Live 3PL RBAC</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800;900&family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Cairo', 'Inter', 'sans-serif'],
          },
        },
      },
    };
  </script>
  <style>
    :root {
      --bg-page: #f4f4f5;
      --bg-card: #ffffff;
      --bg-subtle: #fafafa;
      --bg-muted: #f4f4f5;
      --border-hairline: #e4e4e7;
      --text-main: #09090b;
      --text-sub: #71717a;
      --brand-bg: #09090b;
      --brand-fg: #ffffff;
    }

    html.dark {
      --bg-page: #09090b;
      --bg-card: #111114;
      --bg-subtle: #18181b;
      --bg-muted: #27272a;
      --border-hairline: #27272a;
      --text-main: #fafafa;
      --text-sub: #a1a1aa;
      --brand-bg: #fafafa;
      --brand-fg: #09090b;
    }

    body {
      background-color: var(--bg-page);
      color: var(--text-main);
      font-family: 'Cairo', 'Inter', sans-serif;
      font-size: 15px;
      overflow-x: hidden;
    }

    .t-card {
      background-color: var(--bg-card);
      border: 1px solid var(--border-hairline);
    }

    .t-panel {
      background-color: var(--bg-subtle);
      border: 1px solid var(--border-hairline);
    }

    .t-muted {
      background-color: var(--bg-muted);
    }

    .t-border {
      border-color: var(--border-hairline);
    }

    .t-sub {
      color: var(--text-sub);
    }

    .btn-brand {
      background-color: var(--brand-bg);
      color: var(--brand-fg);
    }

    .ltr-num {
      direction: ltr;
      unicode-bidi: isolate;
      font-variant-numeric: tabular-nums;
    }

    .custom-scroll::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    .custom-scroll::-webkit-scrollbar-track {
      background: transparent;
    }
    .custom-scroll::-webkit-scrollbar-thumb {
      background: rgba(113, 113, 122, 0.35);
      border-radius: 9999px;
    }
  </style>
</head>
<body class="antialiased selection:bg-zinc-900 selection:text-white dark:selection:bg-white dark:selection:text-zinc-900">

  <!-- Toast Notification -->
  <div id="toast-container" class="fixed bottom-4 left-4 z-50 flex flex-col gap-2 max-w-sm"></div>

  <!-- ===================================================================== -->
  <!-- 1. AUTHENTICATION LOGIN GATE SCREEN                                   -->
  <!-- ===================================================================== -->
  <div id="login-screen" class="min-h-screen flex items-center justify-center p-4 relative">
    <div class="fixed top-4 left-4 right-4 max-w-6xl mx-auto flex items-center justify-end gap-2 z-10 flex-wrap">
      <button id="login-theme-btn" type="button" class="px-3.5 py-2 rounded-xl t-card text-xs font-bold hover:opacity-85 transition cursor-pointer flex items-center gap-1.5 shadow-sm">
        <span id="login-theme-icon">🌙</span>
        <span id="login-theme-label">تبديل المظهر</span>
      </button>
    </div>

    <div class="w-full max-w-md t-card rounded-3xl p-6 sm:p-8 shadow-xl space-y-6">
      <div class="text-center space-y-2">
        <div class="inline-flex items-center justify-center px-6 py-2.5 rounded-2xl btn-brand font-black text-3xl sm:text-4xl tracking-tight shadow-sm">
          tayar
        </div>
        <h1 class="text-xl sm:text-2xl font-black tracking-tight">  Live 3PL</h1>
        <p class="text-xs sm:text-sm t-sub">سجّل الدخول بحسابك</p>
      </div>

      <div id="login-error-box" class="hidden p-3.5 rounded-2xl bg-red-500/10 border border-red-500/30 text-red-600 dark:text-red-400 text-xs font-bold text-center"></div>

      <form id="login-form" class="space-y-4">
        <div class="space-y-1.5">
          <label for="login-user-input" class="block text-xs font-extrabold">اسم المستخدم أو الاسم (User / Name)</label>
          <input
            id="login-user-input"
            type="text"
            required
            autocomplete="username"
            placeholder="  اسم المستخدم  "
            class="w-full px-4 py-3 rounded-xl t-panel text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-zinc-500"
          />
        </div>

        <div class="space-y-1.5">
          <label for="login-pin-input" class="block text-xs font-extrabold">كلمة المرور / PIN</label>
          <div class="relative">
            <input
              id="login-pin-input"
              type="password"
              required
              autocomplete="current-password"
              placeholder="أدخل كلمة المرور"
              class="w-full px-4 py-3 rounded-xl t-panel text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-zinc-500"
            />
            <button
              id="toggle-pin-visibility"
              type="button"
              class="absolute left-3 top-1/2 -translate-y-1/2 text-xs font-bold t-sub hover:opacity-80 cursor-pointer"
            >
              إظهار
            </button>
          </div>
        </div>

        <div class="flex items-center justify-between text-xs gap-2 flex-wrap">
          <label class="inline-flex items-center gap-2 cursor-pointer select-none">
            <input id="login-remember-checkbox" type="checkbox" checked class="w-4 h-4 accent-zinc-900 dark:accent-white rounded cursor-pointer" />
            <span class="t-sub font-semibold">تذكر دخولي على هذا الجهاز</span>
          </label>
          <span class="text-[11px] t-sub">التحقق من <span class="ltr-num">Users</span></span>
        </div>

        <button id="login-submit-btn" type="submit" class="w-full py-3.5 rounded-xl btn-brand text-sm font-black shadow-md hover:opacity-90 transition cursor-pointer flex items-center justify-center gap-2">
          <span id="login-submit-text">تسجيل الدخول والمزامنة</span>
        </button>
      </form>

      <!-- Hidden by default in Production; enabled only when toggled in Source Modal -->
      <div id="login-demo-box" class="hidden pt-4 border-t t-border space-y-2">
        <div class="text-[11px] font-extrabold t-sub">معاينة صلاحيات تجريبية (وضع الاختبار):</div>
        <div class="grid grid-cols-2 gap-2">
          <button type="button" data-quick-role="Admin" class="role-switch-btn px-3 py-2 rounded-xl text-xs font-bold t-panel cursor-pointer">👑 إدمن عام</button>
          <button type="button" data-quick-role="Monitoring_Supervisor" class="role-switch-btn px-3 py-2 rounded-xl text-xs font-bold t-panel cursor-pointer">👁️ مشرف متابعة</button>
          <button type="button" data-quick-role="Area_Manager" class="role-switch-btn px-3 py-2 rounded-xl text-xs font-bold t-panel cursor-pointer">🏢 مدير منطقة</button>
          <button type="button" data-quick-role="Supervisor" class="role-switch-btn px-3 py-2 rounded-xl text-xs font-bold t-panel cursor-pointer">🛵 مشرف تشغيل</button>
        </div>
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- 2. MAIN AUTHENTICATED DASHBOARD SHELL                                 -->
  <!-- ===================================================================== -->
  <div id="app-shell" class="hidden min-h-screen flex flex-col lg:flex-row">

    <!-- Sidebar -->
    <aside class="w-full lg:w-60 shrink-0 t-card border-b lg:border-b-0 lg:border-l p-3.5 sm:p-4 flex flex-col justify-between gap-4">
      <div class="space-y-4">
        <!-- Brand & User Identity -->
        <div class="flex items-center justify-between gap-2">
          <div class="flex items-center gap-2.5">
            <div class="px-3 py-1.5 rounded-xl btn-brand font-black text-base">tayar</div>
            <div>
              <div class="text-sm font-black">Live 3PL</div>
              <div class="text-[11px] t-sub">غرفة العمليات</div>
            </div>
          </div>
          <span id="role-badge" class="px-2.5 py-1 rounded-full text-[11px] font-extrabold bg-zinc-900 text-white dark:bg-white dark:text-zinc-900">
            صلاحية
          </span>
        </div>

        <div class="p-3.5 rounded-2xl t-panel space-y-1">
          <div id="current-user-name" class="text-sm font-extrabold truncate">--</div>
          <div id="current-user-meta" class="text-[11px] t-sub truncate">--</div>
        </div>

        <!-- Navigation Tabs -->
        <nav class="space-y-1.5">
          <button type="button" data-nav-tab="live" class="nav-tab-btn w-full flex items-center justify-between px-3.5 py-2.5 rounded-xl text-xs font-extrabold transition cursor-pointer btn-brand">
            <span>📡 المتابعة الحية للمناديب</span>
            <span id="nav-count-live" class="ltr-num px-2 py-0.5 rounded-lg text-[11px] bg-white/15 dark:bg-black/15">0</span>
          </button>

          <button type="button" id="nav-tab-supervisors" data-nav-tab="supervisors" class="nav-tab-btn w-full flex items-center justify-between px-3.5 py-2.5 rounded-xl text-xs font-bold t-panel hover:opacity-85 transition cursor-pointer">
            <span>👥 أداء المشرفين والفرق</span>
            <span id="nav-count-sups" class="ltr-num px-2 py-0.5 rounded-lg text-[11px] t-muted">0</span>
          </button>

          <button type="button" id="nav-tab-shifts" data-nav-tab="shifts" class="nav-tab-btn w-full flex items-center justify-between px-3.5 py-2.5 rounded-xl text-xs font-bold t-panel hover:opacity-85 transition cursor-pointer">
            <span>📅 اختيار الشفتات</span>
            <span id="nav-count-shifts" class="ltr-num px-2 py-0.5 rounded-lg text-[11px] t-muted" title="لم يختاروا">0</span>
          </button>

          <button type="button" id="nav-tab-headcount" data-nav-tab="headcount" class="nav-tab-btn w-full flex items-center justify-between px-3.5 py-2.5 rounded-xl text-xs font-bold t-panel hover:opacity-85 transition cursor-pointer">
            <span>🧮 الهيدكاونت</span>
            <span id="nav-count-headcount" class="ltr-num px-2 py-0.5 rounded-lg text-[11px] t-muted">0</span>
          </button>

          <button type="button" id="nav-tab-followups" data-nav-tab="followups" class="nav-tab-btn w-full flex items-center justify-between px-3.5 py-2.5 rounded-xl text-xs font-bold t-panel hover:opacity-85 transition cursor-pointer">
            <span>📝 سجل المتابعات والملاحظات</span>
            <span id="nav-count-followups" class="ltr-num px-2 py-0.5 rounded-lg text-[11px] t-muted">0</span>
          </button>
        </nav>

        <!-- Sync Info & Actions -->
        <div class="p-3.5 rounded-2xl t-panel space-y-2.5 text-xs">
          <div class="flex items-center justify-between">
            <span class="t-sub font-semibold">آخر مزامنة</span>
            <span id="last-sync-time" class="ltr-num font-bold">--:--:--</span>
          </div>
          <div class="flex items-center justify-between">
            <span class="t-sub font-semibold">التحديث التلقائي</span>
            <span class="font-bold text-emerald-600 dark:text-emerald-400">كل 60 ثانية</span>
          </div>
          <div class="pt-1 flex gap-2">
            <button id="manual-sync-btn" type="button" class="flex-1 py-2 rounded-xl btn-brand text-xs font-extrabold hover:opacity-90 transition cursor-pointer">
              🔄 مزامنة الآن
            </button>
            <button id="sound-toggle-btn" type="button" class="px-3 py-2 rounded-xl t-card text-xs font-bold hover:opacity-85 transition cursor-pointer" title="تنبيه صوتي">
              🔊
            </button>
          </div>
          <div class="pt-2 border-t t-border grid grid-cols-2 gap-2">
            <button id="app-theme-btn" type="button" class="py-2 px-3 rounded-xl t-card text-xs font-bold hover:opacity-85 transition cursor-pointer">
              <span id="app-theme-icon">🌙</span>
              <span id="app-theme-label">المظهر</span>
            </button>
            <button id="logout-btn" type="button" class="py-2 px-3 rounded-xl bg-red-500/10 text-red-600 dark:text-red-400 border border-red-500/20 text-xs font-extrabold hover:bg-red-500/20 transition cursor-pointer">
              خروج
            </button>
          </div>
        </div>
      </div>

      <!-- Admin-only Source Settings -->
      <div id="admin-source-controls" class="hidden space-y-2 pt-3 border-t t-border">
        <button id="open-source-btn" type="button" class="w-full py-2.5 px-3.5 rounded-xl t-panel text-xs font-bold hover:opacity-85 transition cursor-pointer flex items-center justify-between">
          <span>⚙️ إعدادات المصدر والربط</span>
          <span class="text-[11px] t-sub">Sheet</span>
        </button>
      </div>
    </aside>

    <!-- Main Content Area -->
    <main class="flex-1 min-w-0 p-3 sm:p-4 space-y-3 custom-scroll">

      <!-- Optional Quick Role Preview Bar (Hidden unless enabled in Source Modal) -->
      <div id="quick-role-preview-bar" class="hidden t-card rounded-2xl p-3 flex items-center justify-between gap-2 flex-wrap">
        <span class="text-xs font-extrabold t-sub">وضع معاينة الصلاحيات:</span>
        <div class="flex items-center gap-1.5 flex-wrap">
          <button type="button" data-quick-role="Admin" class="role-switch-btn px-3 py-1.5 rounded-xl text-xs font-bold t-panel cursor-pointer">إدمن عام</button>
          <button type="button" data-quick-role="Monitoring_Supervisor" class="role-switch-btn px-3 py-1.5 rounded-xl text-xs font-bold t-panel cursor-pointer">مشرف متابعة</button>
          <button type="button" data-quick-role="Area_Manager" class="role-switch-btn px-3 py-1.5 rounded-xl text-xs font-bold t-panel cursor-pointer">مدير منطقة</button>
          <button type="button" data-quick-role="Supervisor" class="role-switch-btn px-3 py-1.5 rounded-xl text-xs font-bold t-panel cursor-pointer">مشرف تشغيل</button>
        </div>
      </div>

      <!-- KPI Summary (compact) - اللايف بس -->
      <section id="kpi-strip" class="grid grid-cols-3 sm:grid-cols-4 lg:grid-cols-6 xl:grid-cols-[repeat(13,minmax(0,1fr))] gap-1.5">
        <div class="t-card rounded-xl px-2.5 py-1.5 ">
          <div class="text-[10px] font-bold leading-tight t-sub">إجمالي المناديب</div>
          <div id="kpi-total" class="ltr-num text-base font-black leading-tight ">0</div>
        </div>
        <div class="t-card rounded-xl px-2.5 py-1.5 ">
          <div class="text-[10px] font-bold leading-tight text-emerald-600 dark:text-emerald-400">نسبة اللايف</div>
          <div id="kpi-live-rate" class="ltr-num text-base font-black leading-tight text-emerald-600 dark:text-emerald-400">0</div>
          <div id="kpi-live-rate-note" class="text-[9px] t-sub leading-tight"></div>
        </div>
        <div class="t-card rounded-xl px-2.5 py-1.5 ">
          <div class="text-[10px] font-bold leading-tight text-emerald-600 dark:text-emerald-400">يعمل</div>
          <div id="kpi-working" class="ltr-num text-base font-black leading-tight text-emerald-600 dark:text-emerald-400">0</div>
        </div>
        <div class="t-card rounded-xl px-2.5 py-1.5 ">
          <div class="text-[10px] font-bold leading-tight text-amber-600 dark:text-amber-400">متأخر</div>
          <div id="kpi-late" class="ltr-num text-base font-black leading-tight text-amber-600 dark:text-amber-400">0</div>
        </div>
        <div class="t-card rounded-xl px-2.5 py-1.5 ">
          <div class="text-[10px] font-bold leading-tight text-sky-600 dark:text-sky-400">راحة</div>
          <div id="kpi-break" class="ltr-num text-base font-black leading-tight text-sky-600 dark:text-sky-400">0</div>
        </div>
        <div class="t-card rounded-xl px-2.5 py-1.5 ">
          <div class="text-[10px] font-bold leading-tight text-rose-600 dark:text-rose-400">مشكلة / بلاغ</div>
          <div id="kpi-issue" class="ltr-num text-base font-black leading-tight text-rose-600 dark:text-rose-400">0</div>
        </div>
        <div class="t-card rounded-xl px-2.5 py-1.5 ">
          <div class="text-[10px] font-bold leading-tight t-sub">متابعات</div>
          <div id="kpi-followups" class="ltr-num text-base font-black leading-tight ">0</div>
        </div>
        <div class="t-card rounded-xl px-2.5 py-1.5 ">
          <div class="text-[10px] font-bold leading-tight text-amber-600 dark:text-amber-400">شفت &lt; 8 س</div>
          <div id="kpi-short-shift" class="ltr-num text-base font-black leading-tight text-amber-600 dark:text-amber-400">0</div>
        </div>
        <div class="t-card rounded-xl px-2.5 py-1.5 ">
          <div class="text-[10px] font-bold leading-tight text-rose-600 dark:text-rose-400">بريك &gt; 30 د</div>
          <div id="kpi-long-break" class="ltr-num text-base font-black leading-tight text-rose-600 dark:text-rose-400">0</div>
        </div>
        <div class="t-card rounded-xl px-2.5 py-1.5 ">
          <div class="text-[10px] font-bold leading-tight text-rose-600 dark:text-rose-400">محفظة 2000+</div>
          <div id="kpi-wallet-high" class="ltr-num text-base font-black leading-tight text-rose-600 dark:text-rose-400">0</div>
        </div>
        <div class="t-card rounded-xl px-2.5 py-1.5 ">
          <div class="text-[10px] font-bold leading-tight text-sky-600 dark:text-sky-400">معاهم أوردر</div>
          <div id="kpi-orders" class="ltr-num text-base font-black leading-tight text-sky-600 dark:text-sky-400">0</div>
        </div>
        <div class="t-card rounded-xl px-2.5 py-1.5 col-span-2">
          <div class="text-[10px] font-bold leading-tight t-sub">ساعات: مجدول / فعلي</div>
          <div id="kpi-hours" class="ltr-num text-base font-black leading-tight ">0</div>
        </div>
      </section>

      <section id="view-live" class="space-y-4">
        <!-- Filters Toolbar -->
        <div class="t-card rounded-2xl p-4 space-y-3">
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-6 gap-2">
            <input
              id="filter-search"
              type="text"
              placeholder="بحث بالكود، الاسم، أو الهاتف..."
              class="px-2.5 py-1.5 rounded-xl t-panel text-xs font-semibold focus:outline-none focus:ring-2 focus:ring-zinc-500"
            />

            <select id="filter-status" class="px-2.5 py-1.5 rounded-xl t-panel text-xs font-bold focus:outline-none">
              <option value="">كل الحالات (Status)</option>
              <option value="working">يعمل (Working)</option>
              <option value="late">متأخر (Late)</option>
              <option value="break">راحة (Break)</option>
              <option value="issue">مشكلة / تنبيه</option>
              <option value="other">أخرى</option>
            </select>

            <select id="filter-zone" class="px-2.5 py-1.5 rounded-xl t-panel text-xs font-bold focus:outline-none">
              <option value="">كل المناطق (Zone)</option>
            </select>

            <select id="filter-manager" class="px-2.5 py-1.5 rounded-xl t-panel text-xs font-bold focus:outline-none">
              <option value="">كل مديري المناطق</option>
            </select>

            <select id="filter-supervisor" class="px-2.5 py-1.5 rounded-xl t-panel text-xs font-bold focus:outline-none">
              <option value="">كل المشرفين</option>
            </select>
            <select id="filter-flag" class="px-2.5 py-1.5 rounded-xl t-panel text-xs font-bold focus:outline-none">
              <option value="">كل المناديب</option>
              <option value="short">شفت أقل من 8 ساعات</option>
              <option value="longbreak">بريكات فوق 30 دقيقة</option>
              <option value="wallethigh">محفظة مرتفعة (2000+)</option>
              <option value="walletamber">محفظة 1000 إلى 2000</option>
              <option value="walletneg">محفظة سالبة</option>
              <option value="hasorder">معاه أوردر</option>
            </select>
          </div>

          <div class="flex items-center justify-between gap-2 flex-wrap pt-1">
            <div class="flex items-center gap-2 flex-wrap">
              <button id="reset-filters-btn" type="button" class="px-3 py-1.5 rounded-xl t-panel text-xs font-bold hover:opacity-85 transition cursor-pointer">
                إعادة ضبط الفلاتر
              </button>
              <span id="visible-rows-counter" class="text-xs font-bold t-sub">عرض 0 من 0</span>
            </div>

            <button id="export-csv-btn" type="button" class="px-3.5 py-1.5 rounded-xl btn-brand text-xs font-extrabold hover:opacity-90 transition cursor-pointer">
              ⬇️ تصدير CSV
            </button>
          </div>
        </div>

        <!-- Summary (zone / supervisor / manager) -->
        <details class="t-card rounded-2xl p-4">
          <summary class="cursor-pointer text-xs font-black">📊 ملخص الساعات والأرقام (زون / مشرف / مدير منطقة)</summary>
          <div id="summary-tables" class="space-y-5 mt-4"></div>
        </details>

        <!-- Riders Table -->
        <div class="t-card rounded-2xl overflow-hidden">
          <div class="overflow-x-auto custom-scroll">
            <table class="w-full min-w-[980px] text-right border-collapse">
              <thead>
                <tr class="t-panel border-b t-border text-[11px] font-black t-sub">
                  <th class="py-2 px-2.5 whitespace-nowrap">المندوب</th>
                  <th class="py-2 px-2.5 whitespace-nowrap">الحالة / السبب</th>
                  <th class="py-2 px-2.5 whitespace-nowrap">الأوردر</th>
                  <th class="py-2 px-2.5 whitespace-nowrap">الزون</th>
                  <th class="py-2 px-2.5 whitespace-nowrap">UTR</th>
                  <th class="py-2 px-2.5 whitespace-nowrap">الشفت</th>
                  <th class="py-2 px-2.5 whitespace-nowrap">المدة (مجدول / فعلي)</th>
                  <th class="py-2 px-2.5 whitespace-nowrap">البريكات</th>
                  <th class="py-2 px-2.5 whitespace-nowrap">المحفظة</th>
                  <th class="py-2 px-2.5 whitespace-nowrap">المتابعة</th>
                </tr>
              </thead>
              <tbody id="riders-tbody" class="divide-y t-border text-xs"></tbody>
            </table>
          </div>
        </div>
      </section>

      <!-- ================================================================= -->
      <!-- VIEW 2: SUPERVISORS & AREA MANAGERS PERFORMANCE                   -->
      <!-- ================================================================= -->
      <section id="view-supervisors" class="hidden space-y-4">
        <div class="t-card rounded-2xl p-4 flex items-center justify-between gap-2 flex-wrap">
          <div>
            <h2 class="text-base font-black">ملخص أداء المشرفين والفرق</h2>
            <p class="text-xs t-sub">توزيع حالات المناديب حسب كل مشرف ومدير المنطقة التابع له</p>
          </div>
          <span id="sup-cards-count" class="ltr-num text-xs font-extrabold px-3 py-1 rounded-xl t-panel">0 مشرف</span>
        </div>

        <div id="supervisors-grid" class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-3 gap-4"></div>
      </section>

      <!-- ================================================================= -->
      <!-- VIEW 3: FOLLOWUPS LOG                                             -->
      <!-- ================================================================= -->
      <section id="view-shifts" class="hidden space-y-2">
        <div class="t-card rounded-2xl px-3 py-2 flex items-center justify-between gap-2 flex-wrap">
          <div class="flex items-baseline gap-2 flex-wrap">
            <h2 class="text-sm font-black">📅 اختيار الشفتات</h2>
            <span id="ss-range-text" class="text-[11px] t-sub"></span>
          </div>
          <div class="flex items-center gap-2 flex-wrap">
            <span id="ss-loaded-at" class="ltr-num text-[11px] t-sub"></span>
            <button id="ss-refresh-btn" type="button" class="px-2.5 py-1 rounded-xl t-panel text-[11px] font-bold hover:opacity-85 transition cursor-pointer">🔄 تحديث</button>
            <button id="ss-export-btn" type="button" class="px-2.5 py-1 rounded-xl btn-brand text-[11px] font-extrabold hover:opacity-90 transition cursor-pointer">⬇️ CSV</button>
          </div>
        </div>

        <section class="grid grid-cols-3 sm:grid-cols-5 gap-1.5">
          <div class="t-card rounded-xl px-2.5 py-1"><div class="text-[10px] font-bold t-sub leading-tight">المناديب</div><div id="ss-kpi-total" class="ltr-num text-base font-black leading-tight">0</div></div>
          <div class="t-card rounded-xl px-2.5 py-1"><div class="text-[10px] font-bold text-emerald-600 dark:text-emerald-400 leading-tight">اختاروا</div><div id="ss-kpi-selected" class="ltr-num text-base font-black leading-tight text-emerald-600 dark:text-emerald-400">0</div></div>
          <div class="t-card rounded-xl px-2.5 py-1"><div class="text-[10px] font-bold text-rose-600 dark:text-rose-400 leading-tight">لم يختاروا</div><div id="ss-kpi-none" class="ltr-num text-base font-black leading-tight text-rose-600 dark:text-rose-400">0</div></div>
          <div class="t-card rounded-xl px-2.5 py-1"><div id="ss-kpi-avg-label" class="text-[10px] font-bold t-sub leading-tight">متوسط الأيام</div><div id="ss-kpi-avg" class="ltr-num text-base font-black leading-tight">0</div></div>
          <div class="t-card rounded-xl px-2.5 py-1"><div class="text-[10px] font-bold t-sub leading-tight">إجمالي الساعات</div><div id="ss-kpi-hours" class="ltr-num text-base font-black leading-tight">0</div></div>
        </section>

        <div class="t-card rounded-2xl p-2.5">
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 xl:grid-cols-7 gap-2">
            <input id="ss-search" type="text" placeholder="بحث بكود الطيار أو الاسم..." class="px-2.5 py-1.5 rounded-xl t-panel text-xs font-semibold focus:outline-none focus:ring-2 focus:ring-zinc-500" />
            <select id="ss-filter-selection" class="px-2.5 py-1.5 rounded-xl t-panel text-xs font-bold focus:outline-none">
              <option value="">كل المناديب</option>
              <option value="none">لم يختاروا شفتات</option>
              <option value="some">اختاروا (يوم أو أكتر)</option>
              <option value="1-2">اختاروا 1 إلى 2 يوم</option>
              <option value="3-4">اختاروا 3 إلى 4 أيام</option>
              <option value="5+">اختاروا 5 أيام أو أكتر</option>
            </select>
            <select id="ss-filter-zone" class="px-2.5 py-1.5 rounded-xl t-panel text-xs font-bold focus:outline-none"><option value="">كل الزونات</option></select>
            <select id="ss-filter-supervisor" class="px-2.5 py-1.5 rounded-xl t-panel text-xs font-bold focus:outline-none"><option value="">كل المشرفين</option></select>
            <select id="ss-filter-manager" class="px-2.5 py-1.5 rounded-xl t-panel text-xs font-bold focus:outline-none"><option value="">كل مديري المناطق</option></select>
            <select id="ss-filter-day" class="px-2.5 py-1.5 rounded-xl t-panel text-xs font-bold focus:outline-none"><option value="">كل الأيام</option></select>
            <select id="ss-filter-daymode" class="px-2.5 py-1.5 rounded-xl t-panel text-xs font-bold focus:outline-none">
              <option value="yes">اختاروا اليوم ده</option>
              <option value="no">لم يختاروا اليوم ده</option>
            </select>
          </div>
        </div>

        <details class="t-card rounded-2xl px-3 py-2">
          <summary class="cursor-pointer text-xs font-black">📊 الأرقام حسب الزون / المشرف / مدير المنطقة</summary>
          <div id="ss-summary-tables" class="space-y-4 mt-3"></div>
        </details>

        <div class="t-card rounded-2xl overflow-hidden">
          <div class="overflow-x-auto custom-scroll">
            <table class="w-full min-w-[1200px] text-right border-collapse">
              <thead id="ss-thead"></thead>
              <tbody id="ss-tbody" class="divide-y t-border text-xs"></tbody>
            </table>
          </div>
        </div>
      </section>

      <section id="view-headcount" class="hidden space-y-2">
        <div class="t-card rounded-2xl px-3 py-2 flex items-center justify-between gap-2 flex-wrap">
          <h2 class="text-sm font-black">🧮 الهيدكاونت</h2>
          <div class="flex items-center gap-2 flex-wrap">
            <span id="hc-loaded-at" class="ltr-num text-[11px] t-sub"></span>
            <button id="hc-refresh-btn" type="button" class="px-2.5 py-1 rounded-xl t-panel text-[11px] font-bold hover:opacity-85 transition cursor-pointer">🔄 تحديث</button>
            <button id="hc-export-btn" type="button" class="px-2.5 py-1 rounded-xl btn-brand text-[11px] font-extrabold hover:opacity-90 transition cursor-pointer">⬇️ CSV</button>
          </div>
        </div>

        <section class="grid grid-cols-3 gap-1.5">
          <div class="t-card rounded-xl px-2.5 py-1"><div class="text-[10px] font-bold t-sub leading-tight">المعروض</div><div id="hc-kpi-shown" class="ltr-num text-base font-black leading-tight">0</div></div>
          <div class="t-card rounded-xl px-2.5 py-1"><div class="text-[10px] font-bold text-emerald-600 dark:text-emerald-400 leading-tight">عقد مفتوح</div><div id="hc-kpi-open" class="ltr-num text-base font-black leading-tight text-emerald-600 dark:text-emerald-400">0</div></div>
          <div class="t-card rounded-xl px-2.5 py-1"><div class="text-[10px] font-bold text-rose-600 dark:text-rose-400 leading-tight">عقد مقفول</div><div id="hc-kpi-closed" class="ltr-num text-base font-black leading-tight text-rose-600 dark:text-rose-400">0</div></div>
        </section>

        <div class="t-card rounded-2xl p-2.5">
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-6 gap-2">
            <input id="hc-search" type="text" placeholder="بحث بكود الطيار أو الاسم..." class="px-2.5 py-1.5 rounded-xl t-panel text-xs font-semibold focus:outline-none focus:ring-2 focus:ring-zinc-500" />
            <select id="hc-filter-state" class="px-2.5 py-1.5 rounded-xl t-panel text-xs font-bold focus:outline-none">
              <option value="open" selected>عقد مفتوح</option>
              <option value="closed">عقد مقفول</option>
              <option value="">كل الحالات</option>
            </select>
            <select id="hc-filter-zone" class="px-2.5 py-1.5 rounded-xl t-panel text-xs font-bold focus:outline-none"><option value="">كل الزونات</option></select>
            <select id="hc-filter-supervisor" class="px-2.5 py-1.5 rounded-xl t-panel text-xs font-bold focus:outline-none"><option value="">كل المشرفين</option></select>
            <select id="hc-filter-manager" class="px-2.5 py-1.5 rounded-xl t-panel text-xs font-bold focus:outline-none"><option value="">كل مديري المناطق</option></select>
            <select id="hc-filter-vehicle" class="px-2.5 py-1.5 rounded-xl t-panel text-xs font-bold focus:outline-none"><option value="">كل المركبات</option></select>
          </div>
        </div>

        <details class="t-card rounded-2xl px-3 py-2">
          <summary class="cursor-pointer text-xs font-black">📊 الأعداد حسب الزون / المشرف / مدير المنطقة</summary>
          <div id="hc-summary-tables" class="space-y-4 mt-3"></div>
        </details>

        <div class="t-card rounded-2xl overflow-hidden">
          <div class="overflow-x-auto custom-scroll">
            <table class="w-full min-w-[950px] text-right border-collapse">
              <thead>
                <tr class="t-panel border-b t-border text-[11px] font-black t-sub">
                  <th class="py-2 px-2.5 whitespace-nowrap">الطيار / المشرف</th>
                  <th class="py-2 px-2.5 whitespace-nowrap">التليفون</th>
                  <th class="py-2 px-2.5 whitespace-nowrap">رقم البطاقة</th>
                  <th class="py-2 px-2.5 whitespace-nowrap">الزون</th>
                  <th class="py-2 px-2.5 whitespace-nowrap">المركبة</th>
                  <th class="py-2 px-2.5 whitespace-nowrap">نقاط الفتح</th>
                  <th class="py-2 px-2.5 whitespace-nowrap">نهاية العقد</th>
                  <th class="py-2 px-2.5 whitespace-nowrap">الحالة</th>
                </tr>
              </thead>
              <tbody id="hc-tbody" class="divide-y t-border text-xs"></tbody>
            </table>
          </div>
        </div>
      </section>

      <section id="view-followups" class="hidden space-y-4">
        <div class="t-card rounded-2xl p-4 flex items-center justify-between gap-2 flex-wrap">
          <div>
            <h2 class="text-base font-black">سجل المتابعات والملاحظات</h2>
            <p class="text-xs t-sub">جميع المتابعات المحفوظة في تبويب Followups ضمن نطاق صلاحيتك</p>
          </div>
          <span id="followups-log-count" class="ltr-num text-xs font-extrabold px-3 py-1 rounded-xl t-panel">0 متابعة</span>
        </div>

        <div class="t-card rounded-2xl overflow-hidden">
          <div class="overflow-x-auto custom-scroll">
            <table class="w-full text-right border-collapse">
              <thead>
                <tr class="t-panel border-b t-border text-[11px] font-black t-sub">
                  <th class="py-3 px-3.5 whitespace-nowrap">كود المندوب</th>
                  <th class="py-3 px-3.5 whitespace-nowrap">اسم المندوب</th>
                  <th class="py-3 px-3.5 whitespace-nowrap">حالة المتابعة</th>
                  <th class="py-3 px-3.5 whitespace-nowrap">الملاحظة</th>
                  <th class="py-3 px-3.5 whitespace-nowrap">بواسطة</th>
                  <th class="py-3 px-3.5 whitespace-nowrap">التوقيت</th>
                </tr>
              </thead>
              <tbody id="followups-tbody" class="divide-y t-border text-xs"></tbody>
            </table>
          </div>
        </div>
      </section>

    </main>
  </div>

  <!-- ===================================================================== -->
  <!-- 3. RIDER INSPECTOR & FOLLOWUP MODAL                                  -->
  <!-- ===================================================================== -->
  <div id="inspector-modal" class="hidden fixed inset-0 z-40 bg-black/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="w-full max-w-lg t-card rounded-3xl p-6 space-y-5 shadow-2xl max-h-[90vh] overflow-y-auto custom-scroll">
      <div class="flex items-start justify-between gap-3">
        <div>
          <div id="insp-rider-id" class="ltr-num text-xs font-extrabold t-sub">--</div>
          <h3 id="insp-rider-name" class="text-lg font-black">--</h3>
        </div>
        <button id="close-inspector-btn" type="button" class="px-3 py-1.5 rounded-xl t-panel text-xs font-extrabold cursor-pointer">✕ إغلاق</button>
      </div>

      <div class="grid grid-cols-2 gap-2.5 text-xs">
        <div class="p-3 rounded-2xl t-panel">
          <div class="text-[11px] t-sub">الحالة الحالية</div>
          <div id="insp-status" class="font-extrabold mt-0.5">--</div>
        </div>
        <div class="p-3 rounded-2xl t-panel">
          <div class="text-[11px] t-sub">سبب الحالة</div>
          <div id="insp-reason" class="font-extrabold mt-0.5">--</div>
        </div>
        <div class="p-3 rounded-2xl t-panel">
          <div class="text-[11px] t-sub">المنطقة / نقطة البداية</div>
          <div id="insp-zone" class="font-extrabold mt-0.5">--</div>
        </div>
        <div class="p-3 rounded-2xl t-panel">
          <div class="text-[11px] t-sub">الهاتف / المركبة</div>
          <div id="insp-phone-vehicle" class="ltr-num font-extrabold mt-0.5">--</div>
        </div>
        <div class="p-3 rounded-2xl t-panel">
          <div class="text-[11px] t-sub">المشرف</div>
          <div id="insp-sup" class="font-extrabold mt-0.5">--</div>
        </div>
        <div class="p-3 rounded-2xl t-panel">
          <div class="text-[11px] t-sub">مدير المنطقة</div>
          <div id="insp-mgr" class="font-extrabold mt-0.5">--</div>
        </div>
      </div>

      <form id="followup-form" class="space-y-3 pt-2 border-t t-border">
        <div class="text-xs font-black">تسجيل / تحديث متابعة الطيار</div>

        <div class="space-y-1">
          <label for="fu-status-select" class="block text-[11px] font-bold t-sub">حالة المتابعة</label>
          <select id="fu-status-select" class="w-full px-2.5 py-1.5 rounded-xl t-panel text-xs font-bold focus:outline-none">
            <option value="">بدون متابعة / مسح</option>
            <option value="تم التواصل">تم التواصل</option>
            <option value="في الطريق">في الطريق</option>
            <option value="تأخر مبرر">تأخر مبرر</option>
            <option value="مشكلة مركبة / تطبيق">مشكلة مركبة / تطبيق</option>
            <option value="يحتاج تدخل فوري">يحتاج تدخل فوري</option>
          </select>
        </div>

        <div class="space-y-1">
          <label for="fu-note-input" class="block text-[11px] font-bold t-sub">ملاحظة المتابعة</label>
          <textarea
            id="fu-note-input"
            rows="3"
            placeholder="اكتب تفاصيل المتابعة أو الإجراء المتخذ..."
            class="w-full px-2.5 py-1.5 rounded-xl t-panel text-xs font-semibold focus:outline-none focus:ring-2 focus:ring-zinc-500"
          ></textarea>
        </div>

        <div id="fu-last-meta" class="text-[11px] t-sub"></div>

        <button id="save-followup-btn" type="submit" class="w-full py-3 rounded-xl btn-brand text-xs font-black hover:opacity-90 transition cursor-pointer">
          حفظ المتابعة
        </button>
      </form>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- 4. SOURCE / WEB APP SETTINGS MODAL                                    -->
  <!-- ===================================================================== -->
  <div id="source-modal" class="hidden fixed inset-0 z-50 bg-black/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="w-full max-w-lg t-card rounded-3xl p-6 space-y-4 shadow-2xl">
      <div class="flex items-center justify-between">
        <h3 class="text-base font-black">إعدادات رابط الشيت (Google Apps Script Web App)</h3>
        <button id="close-source-btn" type="button" class="px-3 py-1.5 rounded-xl t-panel text-xs font-extrabold cursor-pointer">✕</button>
      </div>

      <div class="space-y-3 text-xs">
        <div class="space-y-1">
          <label for="cfg-webapp-url" class="block font-bold">رابط Web App (<span class="ltr-num">/exec</span>)</label>
          <input
            id="cfg-webapp-url"
            type="url"
            placeholder="https://script.google.com/macros/s/.../exec"
            class="w-full ltr-num px-3.5 py-2.5 rounded-xl t-panel font-semibold focus:outline-none"
          />
        </div>

        <div class="space-y-1">
          <label for="cfg-sheet-name" class="block font-bold">اسم تبويب البيانات الحية</label>
          <input
            id="cfg-sheet-name"
            type="text"
            placeholder="Live_3PL"
            class="w-full px-3.5 py-2.5 rounded-xl t-panel font-semibold focus:outline-none"
          />
        </div>

        <label class="flex items-center justify-between p-3 rounded-2xl t-panel cursor-pointer">
          <span class="font-bold">إظهار أزرار المعاينة التجريبية (للاختبار فقط)</span>
          <input id="cfg-show-demo-bar" type="checkbox" class="w-4 h-4 accent-zinc-900 dark:accent-white cursor-pointer" />
        </label>
      </div>

      <div class="flex items-center justify-end gap-2 pt-2">
        <button id="reset-source-btn" type="button" class="px-4 py-2.5 rounded-xl t-panel text-xs font-bold cursor-pointer">استعادة الافتراضي</button>
        <button id="save-source-btn" type="button" class="px-5 py-2.5 rounded-xl btn-brand text-xs font-black cursor-pointer">حفظ الإعدادات</button>
      </div>
    </div>
  </div>

  <script>
    /**
     * ======================================================================
     * tayar Live 3PL RBAC Frontend Controller
     * ======================================================================
     */
    const DEFAULT_WEB_APP_URL = "https://script.google.com/macros/s/AKfycbxPs2N6NBPIQkwGHtd1SOBygEVs48o3Sm4GX7S5RrlOOzFvYAZnpvQgdQNSLekH-rMB/exec";
    const DEFAULT_SHEET_NAME = "Live_3PL";

    const KEYS = {
      theme: "tayar_live_3pl_theme_v1",
      url: "tayar_live_3pl_webapp_url_v1",
      sheet: "tayar_live_3pl_sheet_name_v1",
      showDemoBar: "tayar_live_3pl_show_demo_bar_v1",
      sound: "tayar_live_3pl_sound_v1",
      savedCreds: "tayar_live_3pl_saved_creds_v1",
    };

    const ROLE_LABELS = {
      Admin: "إدمن عام",
      Monitoring_Supervisor: "مشرف متابعة",
      Area_Manager: "مدير منطقة",
      Supervisor: "مشرف تشغيل",
    };

    const LEGACY_WEB_APP_URLS = new Set([
      "https://script.google.com/macros/s/AKfycbwcJwkDFbi8GdfthsBjQfgSz1PkEAkmrztzdHRCg5Gtv9Q5_wSfswU3_v3yVNC_eqVr/exec",
      "https://script.google.com/macros/s/AKfycbzXbCwKSUDEPvBUiQHEaOiftdKNoyHW2q44J3ZhUyi5vyOERXarkka5zRs4Ey029j-a/exec",
    ]);

    const storedUrl = localStorage.getItem(KEYS.url);
    const resolvedWebAppUrl =
      storedUrl && !LEGACY_WEB_APP_URLS.has(storedUrl.trim())
        ? storedUrl.trim()
        : DEFAULT_WEB_APP_URL;
    if (storedUrl !== resolvedWebAppUrl) {
      localStorage.setItem(KEYS.url, resolvedWebAppUrl);
    }

    const state = {
      isAuthenticated: false,
      isDemoMode: false,
      authCreds: { user: "", pin: "" },
      currentUser: null,
      team: { managers: [], supervisors: [] },
      assignments: {},
      followups: {},
      rows: [],
      filteredRows: [],
      activeTab: "live",
      inspectedRiderId: null,
      headcount: { rows: [], loadedAt: 0, loading: false, error: "", limit: 200 },
      company: null,
      shiftSel: { rows: [], days: [], from: "", to: "", syncedAt: "", loadedAt: 0, loading: false, error: "", limit: 200 },
      syncTimer: null,
      webAppUrl: resolvedWebAppUrl,
      sheetName: localStorage.getItem(KEYS.sheet) || DEFAULT_SHEET_NAME,
      showDemoBar: localStorage.getItem(KEYS.showDemoBar) === "true",
      soundEnabled: localStorage.getItem(KEYS.sound) !== "false",
    };

    function showToast(message, type = "info") {
      const container = document.getElementById("toast-container");
      if (!container) return;
      const el = document.createElement("div");
      const tone =
        type === "success"
          ? "bg-emerald-600 text-white"
          : type === "error"
          ? "bg-rose-600 text-white"
          : "btn-brand";
      el.className = `px-4 py-3 rounded-2xl text-xs font-extrabold shadow-lg transition ${tone}`;
      el.textContent = message;
      container.appendChild(el);
      setTimeout(() => {
        el.style.opacity = "0";
        setTimeout(() => el.remove(), 250);
      }, 3200);
    }

    function playAlertBeep() {
      if (!state.soundEnabled) return;
      try {
        const AudioCtx = window.AudioContext || window.webkitAudioContext;
        if (!AudioCtx) return;
        const ctx = new AudioCtx();
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = "sine";
        osc.frequency.setValueAtTime(740, ctx.currentTime);
        gain.gain.setValueAtTime(0.05, ctx.currentTime);
        osc.connect(gain);
        gain.connect(ctx.destination);
        osc.start();
        osc.stop(ctx.currentTime + 0.14);
      } catch (e) {}
    }

    function getTheme() {
      const saved = localStorage.getItem(KEYS.theme);
      if (saved === "dark" || saved === "light") return saved;
      return window.matchMedia && window.matchMedia("(prefers-color-scheme: dark)").matches ? "dark" : "light";
    }

    function applyTheme() {
      const isDark = getTheme() === "dark";
      document.documentElement.classList.toggle("dark", isDark);
      const icon = isDark ? "☀️" : "🌙";
      const label = isDark ? "وضع نهاري" : "وضع ليلي";
      ["login-theme-icon", "app-theme-icon"].forEach((id) => {
        const node = document.getElementById(id);
        if (node) node.textContent = icon;
      });
      ["login-theme-label", "app-theme-label"].forEach((id) => {
        const node = document.getElementById(id);
        if (node) node.textContent = label;
      });
    }

    function updateSoundButtonUI() {
      const btn = document.getElementById("sound-toggle-btn");
      if (btn) {
        btn.textContent = state.soundEnabled ? "🔊" : "🔇";
      }
    }

    function updateQuickRolePreviewBarUI() {
      const bar = document.getElementById("quick-role-preview-bar");
      const loginDemoBox = document.getElementById("login-demo-box");
      if (bar) bar.classList.toggle("hidden", !state.showDemoBar);
      if (loginDemoBox) loginDemoBox.classList.toggle("hidden", !state.showDemoBar);

      const curRole = state.currentUser?.role || "";
      document.querySelectorAll(".role-switch-btn").forEach((btn) => {
        const btnRole = btn.getAttribute("data-quick-role");
        const isActive = state.isDemoMode && btnRole === curRole;
        btn.className = isActive
          ? "role-switch-btn px-3 py-1.5 rounded-xl text-xs font-extrabold btn-brand shadow-sm transition cursor-pointer"
          : "role-switch-btn px-3 py-1.5 rounded-xl text-xs font-bold t-panel hover:opacity-85 transition cursor-pointer";
      });
    }

    const THRESHOLDS = { walletRed: 2000, walletAmber: 1000, shiftMinHours: 8, breakMaxMin: 30 };
    const HC_OPEN = "عقد مفتوح";
    const HC_CLOSED = "عقد مقفول";

    function downloadTable(baseName, headers, rows) {
      const stamp = new Date().toISOString().slice(0, 10);
      const clean = rows.map((r) => r.map((v) => (v === undefined || v === null ? "" : v)));
      // 1) ملف Excel حقيقي (الأعمدة بتتقسم صح مهما كانت إعدادات الجهاز)
      if (typeof window !== "undefined" && window.XLSX && window.XLSX.utils && window.XLSX.writeFile) {
        try {
          const ws = window.XLSX.utils.aoa_to_sheet([headers].concat(clean));
          ws["!cols"] = headers.map((h, i) => {
            let w = String(h).length + 2;
            clean.slice(0, 200).forEach((r) => { w = Math.max(w, String(r[i]).length + 2); });
            return { wch: Math.min(40, w) };
          });
          const wb = window.XLSX.utils.book_new();
          window.XLSX.utils.book_append_sheet(wb, ws, "Sheet1");
          window.XLSX.writeFile(wb, `${baseName}_${stamp}.xlsx`);
          return "xlsx";
        } catch (e) {
          console.error("XLSX export failed, falling back to CSV", e);
        }
      }
      // 2) احتياطي CSV: السطر الأول sep=, بيقول للإكسل يقسم بالفاصلة حتى لو إعدادات الجهاز عربية
      const esc = (v) => `"${String(v).replace(/"/g, '""')}"`;
      const lines = ["sep=,", headers.map(esc).join(",")].concat(clean.map((r) => r.map(esc).join(",")));
      const blob = new Blob(["\uFEFF" + lines.join("\r\n")], { type: "text/csv;charset=utf-8;" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = `${baseName}_${stamp}.csv`;
      a.click();
      URL.revokeObjectURL(url);
      return "csv";
    }

    function escHtml(v) {
      return String(v === undefined || v === null ? "" : v)
        .replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;").replace(/"/g, "&quot;");
    }

    function toNumber(v) {
      const n = parseFloat(String(v === undefined || v === null ? "" : v).replace(/,/g, ""));
      return Number.isFinite(n) ? n : null;
    }

    function parseClockMinutes(s) {
      const m = String(s || "").match(/(\d{1,2}):(\d{2})/);
      return m ? parseInt(m[1], 10) * 60 + parseInt(m[2], 10) : null;
    }

    function shiftHoursBetween(startStr, endStr) {
      const a = parseClockMinutes(startStr);
      const b = parseClockMinutes(endStr);
      if (a === null || b === null) return null;
      let d = b - a;
      if (d <= 0) d += 1440;
      return d / 60;
    }

    function hmsToMinutes(s) {
      const str = String(s || "").trim();
      let m = str.match(/^(\d+):(\d{2}):(\d{2})$/);
      if (m) return parseInt(m[1], 10) * 60 + parseInt(m[2], 10) + parseInt(m[3], 10) / 60;
      m = str.match(/^(\d+):(\d{2})$/);
      if (m) return parseInt(m[1], 10) * 60 + parseInt(m[2], 10);
      return null;
    }

    function fmtHM(hours) {
      if (hours === null || hours === undefined || !Number.isFinite(hours)) return "--";
      const total = Math.round(hours * 60);
      return Math.floor(total / 60) + ":" + String(total % 60).padStart(2, "0");
    }

    function fmtMoney(n) {
      if (n === null || n === undefined) return "--";
      return n.toLocaleString("en-US", { minimumFractionDigits: 2, maximumFractionDigits: 2 });
    }

    function riderMetrics(row) {
      const sched = shiftHoursBetween(row[7], row[8]);
      const workedMin = hmsToMinutes(row[15]);
      const worked = workedMin === null ? null : workedMin / 60;
      const brkMin = hmsToMinutes(row[19]);
      const brkCount = toNumber(row[18]);
      const wallet = toNumber(row[20]);
      let walletLevel = "";
      if (wallet !== null) {
        if (wallet >= THRESHOLDS.walletRed) walletLevel = "red";
        else if (wallet >= THRESHOLDS.walletAmber) walletLevel = "amber";
        else if (wallet < 0) walletLevel = "neg";
      }
      return {
        sched, worked, brkMin, brkCount, wallet, walletLevel,
        shortShift: sched !== null && sched < THRESHOLDS.shiftMinHours,
        longBreak: brkMin !== null && brkMin > THRESHOLDS.breakMaxMin,
      };
    }

    function walletBadgeClass(level) {
      if (level === "red") return "bg-rose-500/15 text-rose-600 dark:text-rose-400 border border-rose-500/30";
      if (level === "amber") return "bg-amber-500/15 text-amber-600 dark:text-amber-400 border border-amber-500/30";
      if (level === "neg") return "bg-sky-500/15 text-sky-600 dark:text-sky-400 border border-sky-500/30";
      return "t-panel";
    }

    function displayName(name) {
      return String(name || "").replace(/\s*_?\s*COURIER FOR DELIVERY(_BC)?\s*$/i, "").trim() || String(name || "");
    }

    function orderCellHtml(row) {
      const codes = String(row[26] || "").split(", ").map((x) => x.trim()).filter(Boolean);
      if (!codes.length) return `<span class="t-sub">--</span>`;
      const statuses = String(row[27] || "").split(", ").map((x) => x.trim());
      const times = String(row[28] || "").split(", ").map((x) => x.trim());
      return codes.map((code, i) => {
        const st = (statuses[i] || "").replace(/_/g, " ");
        const tm = (times[i] || "").match(/(\d{1,2}:\d{2})(?::\d{2})?\s*$/);
        return `
          <div class="leading-tight mb-0.5">
            <div class="ltr-num font-bold text-[11px] whitespace-nowrap">${escHtml(code)}</div>
            <div class="text-[11px] whitespace-nowrap">
              <span class="inline-block px-1.5 py-0.5 rounded-md font-extrabold bg-sky-500/15 text-sky-600 dark:text-sky-400 border border-sky-500/30">${escHtml(st) || "--"}</span>
              <span class="ltr-num t-sub">${tm ? tm[1] : escHtml(times[i] || "")}</span>
            </div>
          </div>`;
      }).join("");
    }

    function aggregateRiderRows(rows, keyFn) {
      const map = {};
      rows.forEach((row) => {
        const key = keyFn(row) || "--";
        if (!map[key]) {
          map[key] = { key, total: 0, working: 0, late: 0, brk: 0, issue: 0, sched: 0, worked: 0, short: 0, longBreak: 0, walletTotal: 0, walletHigh: 0 };
        }
        const g = map[key];
        const st = classifyStatus(String(row[9] || "").trim(), String(row[10] || "").trim());
        const mt = riderMetrics(row);
        g.total += 1;
        if (st.key === "working") g.working += 1;
        else if (st.key === "late") g.late += 1;
        else if (st.key === "break") g.brk += 1;
        else if (st.key === "issue") g.issue += 1;
        if (mt.sched !== null) g.sched += mt.sched;
        if (mt.worked !== null) g.worked += mt.worked;
        if (mt.shortShift) g.short += 1;
        if (mt.longBreak) g.longBreak += 1;
        if (mt.wallet !== null) g.walletTotal += mt.wallet;
        if (mt.walletLevel === "red") g.walletHigh += 1;
      });
      return Object.values(map).sort((a, b) => b.total - a.total);
    }

    function summaryTableHtml(title, groups) {
      if (!groups.length) return "";
      const sum = groups.reduce((acc, g) => {
        Object.keys(g).forEach((k) => { if (k !== "key") acc[k] = (acc[k] || 0) + g[k]; });
        return acc;
      }, {});
      const rowHtml = (g, isTotal) => `
        <tr class="${isTotal ? "t-panel font-black" : "hover:bg-zinc-500/5"}">
          <td class="py-2 px-3 font-extrabold whitespace-nowrap">${isTotal ? "الإجمالي" : escHtml(g.key)}</td>
          <td class="py-2 px-3 ltr-num font-bold">${g.total}</td>
          <td class="py-2 px-3 ltr-num text-emerald-600 dark:text-emerald-400">${g.working}</td>
          <td class="py-2 px-3 ltr-num text-amber-600 dark:text-amber-400">${g.late}</td>
          <td class="py-2 px-3 ltr-num text-sky-600 dark:text-sky-400">${g.brk}</td>
          <td class="py-2 px-3 ltr-num font-bold">${fmtHM(g.sched)}</td>
          <td class="py-2 px-3 ltr-num font-bold">${fmtHM(g.worked)}</td>
          <td class="py-2 px-3 ltr-num ${g.short ? "text-amber-600 dark:text-amber-400 font-black" : "t-sub"}">${g.short}</td>
          <td class="py-2 px-3 ltr-num ${g.longBreak ? "text-rose-600 dark:text-rose-400 font-black" : "t-sub"}">${g.longBreak}</td>
          <td class="py-2 px-3 ltr-num font-bold">${fmtMoney(g.walletTotal)}</td>
          <td class="py-2 px-3 ltr-num ${g.walletHigh ? "text-rose-600 dark:text-rose-400 font-black" : "t-sub"}">${g.walletHigh}</td>
        </tr>`;
      return `
        <div class="space-y-2">
          <div class="text-xs font-black">${title}</div>
          <div class="overflow-x-auto custom-scroll">
            <table class="w-full min-w-[820px] text-right border-collapse text-xs">
              <thead>
                <tr class="t-panel border-b t-border text-[11px] font-black t-sub">
                  <th class="py-2 px-3">الاسم</th><th class="py-2 px-3">طيارين</th><th class="py-2 px-3">يعمل</th>
                  <th class="py-2 px-3">متأخر</th><th class="py-2 px-3">راحة</th>
                  <th class="py-2 px-3">ساعات مجدول</th><th class="py-2 px-3">ساعات فعلي</th>
                  <th class="py-2 px-3">شفت &lt; 8س</th><th class="py-2 px-3">بريك &gt; 30د</th>
                  <th class="py-2 px-3">محفظة (إجمالي)</th><th class="py-2 px-3">محفظة 2000+</th>
                </tr>
              </thead>
              <tbody class="divide-y t-border">
                ${groups.map((g) => rowHtml(g, false)).join("")}
                ${groups.length > 1 ? rowHtml(sum, true) : ""}
              </tbody>
            </table>
          </div>
        </div>`;
    }

    function renderSummaryTables() {
      const host = document.getElementById("summary-tables");
      if (!host) return;
      const role = state.currentUser?.role || "";
      const assignOf = (row) => state.assignments[String(row[0] || "").trim()] || {};
      const parts = [];
      parts.push(summaryTableHtml("حسب الزون", aggregateRiderRows(state.rows, (r) => String(r[4] || "").trim() || "بدون زون")));
      if (role !== "Supervisor") {
        parts.push(summaryTableHtml("حسب المشرف", aggregateRiderRows(state.rows, (r) => assignOf(r).supName || "غير مسكن")));
      }
      if (role === "Admin" || role === "Monitoring_Supervisor") {
        parts.push(summaryTableHtml("حسب مدير المنطقة", aggregateRiderRows(state.rows, (r) => assignOf(r).mgrName || "--")));
      }
      host.innerHTML = parts.join("") || `<div class="text-xs t-sub font-bold">لا توجد بيانات</div>`;
    }

    /* ---------------- Headcount ---------------- */
    function demoHeadcountRows() {
      const all = [
        { id: "788099", name: "Said Ragab Said Youssef", nid: "29901011234567", phone: "+201158883850", zone: "Tagammoa", supName: "ابو عمار", mgrName: "Golden_Elbahrawy", vehicle: "Bike", startingPoints: "Tagamoa 1 sp", endDate: "2027-03-01", contractState: HC_OPEN, riderStatus: "نشط" },
        { id: "1346321", name: "Mohammed Ahmed Mohamed", nid: "30001011234567", phone: "+201112931301", zone: "Heliopolis", supName: "امجد رضا", mgrName: "F16", vehicle: "Bicycle", startingPoints: "Heliopolis nesting sp", endDate: "2027-01-15", contractState: HC_OPEN, riderStatus: "نشط" },
        { id: "1382240", name: "Rabea Naser Abdelbaset", nid: "29801011234567", phone: "+201110486833", zone: "Tagammoa", supName: "ابو عمار", mgrName: "Golden_Elbahrawy", vehicle: "E-Bike", startingPoints: "Hybrid fleet tagmmoa auc, Tagamoa 1 sp", endDate: "2026-12-31", contractState: HC_CLOSED, riderStatus: "موقوف" },
        { id: "1563857", name: "Mohamed Ahmed Abdulfattah", nid: "30101011234567", phone: "+201096487160", zone: "Tagammoa", supName: "محمد شطه", mgrName: "Tayar_shata", vehicle: "Bike", startingPoints: "Tagammoa 1 sp", endDate: "2027-06-30", contractState: HC_OPEN, riderStatus: "نشط" },
      ];
      const role = state.currentUser?.role;
      const withPhones = (arr) => arr.map((r) => Object.assign({ supPhone: "01001234567", mgrPhone: "01007654321" }, r));
      if (role === "Area_Manager") return withPhones(all.filter((r) => r.mgrName === "Golden_Elbahrawy"));
      if (role === "Supervisor") return withPhones(all.filter((r) => r.supName === "ابو عمار"));
      return withPhones(all);
    }

    async function loadHeadcount(force) {
      const hc = state.headcount;
      if (hc.loading) return;
      if (state.isDemoMode) {
        if (!hc.rows.length) { hc.rows = demoHeadcountRows(); hc.loadedAt = Date.now(); }
        renderHeadcount();
        return;
      }
      if (!force && hc.rows.length && Date.now() - hc.loadedAt < 5 * 60 * 1000) {
        renderHeadcount();
        return;
      }
      hc.loading = true;
      hc.error = "";
      renderHeadcount();
      try {
        const data = await callAppsScriptJsonp(state.webAppUrl, {
          action: "headcount",
          user: state.authCreds.user,
          pin: state.authCreds.pin,
        });
        if (!data || data.status !== "ok") {
          throw new Error((data && data.message) || "تعذر تحميل الهيدكاونت");
        }
        if (data.kind !== "headcount") {
          throw new Error("الباك إند قديم: الصق Code.gs الجديد واعمل New version من Manage deployments");
        }
        hc.rows = Array.isArray(data.rows) ? data.rows : [];
        hc.loadedAt = Date.now();
      } catch (err) {
        hc.error = err.message || String(err);
        showToast(hc.error, "error");
      } finally {
        hc.loading = false;
        renderHeadcount();
      }
    }

    function hcFilteredRows(ignoreState) {
      const val = (id) => document.getElementById(id)?.value || "";
      const q = val("hc-search").trim().toLowerCase();
      const stF = ignoreState ? "" : val("hc-filter-state");
      const zoneF = val("hc-filter-zone");
      const supF = val("hc-filter-supervisor");
      const mgrF = val("hc-filter-manager");
      const vehF = val("hc-filter-vehicle");
      return state.headcount.rows.filter((r) => {
        if (stF === "open" && r.contractState !== HC_OPEN) return false;
        if (stF === "closed" && r.contractState !== HC_CLOSED) return false;
        if (zoneF && (r.zone || "") !== zoneF) return false;
        if (supF && (r.supName || "") !== supF) return false;
        if (mgrF && (r.mgrName || "") !== mgrF) return false;
        if (vehF && (r.vehicle || "") !== vehF) return false;
        if (q) {
          const hay = `${r.id} ${r.name}`.toLowerCase();
          if (!hay.includes(q)) return false;
        }
        return true;
      });
    }

    function populateHeadcountFilters() {
      const rows = state.headcount.rows;
      const fill = (id, allLabel, values) => {
        const el = document.getElementById(id);
        if (!el) return;
        const prev = el.value;
        const list = Array.from(new Set(values.filter(Boolean))).sort((a, b) => a.localeCompare(b, "ar"));
        el.innerHTML = `<option value="">${allLabel}</option>` + list.map((v) => `<option value="${escHtml(v)}">${escHtml(v)}</option>`).join("");
        el.value = list.includes(prev) ? prev : "";
      };
      fill("hc-filter-zone", "كل الزونات", rows.map((r) => r.zone));
      fill("hc-filter-supervisor", "كل المشرفين", rows.map((r) => r.supName));
      fill("hc-filter-manager", "كل مديري المناطق", rows.map((r) => r.mgrName));
      fill("hc-filter-vehicle", "كل المركبات", rows.map((r) => r.vehicle));
    }

    function hcCountTableHtml(title, rows, keyFn) {
      const map = {};
      rows.forEach((r) => {
        const k = keyFn(r) || "--";
        if (!map[k]) map[k] = { key: k, open: 0, closed: 0, total: 0 };
        map[k].total += 1;
        if (r.contractState === HC_OPEN) map[k].open += 1;
        else if (r.contractState === HC_CLOSED) map[k].closed += 1;
      });
      const list = Object.values(map).sort((a, b) => b.total - a.total);
      if (!list.length) return "";
      const tot = list.reduce((a, g) => ({ open: a.open + g.open, closed: a.closed + g.closed, total: a.total + g.total }), { open: 0, closed: 0, total: 0 });
      const rowHtml = (g, isTotal) => `
        <tr class="${isTotal ? "t-panel font-black" : "hover:bg-zinc-500/5"}">
          <td class="py-2 px-3 font-extrabold whitespace-nowrap">${isTotal ? "الإجمالي" : escHtml(g.key)}</td>
          <td class="py-2 px-3 ltr-num text-emerald-600 dark:text-emerald-400 font-bold">${g.open}</td>
          <td class="py-2 px-3 ltr-num text-rose-600 dark:text-rose-400 font-bold">${g.closed}</td>
          <td class="py-2 px-3 ltr-num font-black">${g.total}</td>
        </tr>`;
      return `
        <div class="space-y-2">
          <div class="text-xs font-black">${title}</div>
          <div class="overflow-x-auto custom-scroll">
            <table class="w-full min-w-[320px] text-right border-collapse text-xs">
              <thead><tr class="t-panel border-b t-border text-[11px] font-black t-sub">
                <th class="py-2 px-3">الاسم</th><th class="py-2 px-3">مفتوح</th><th class="py-2 px-3">مقفول</th><th class="py-2 px-3">الإجمالي</th>
              </tr></thead>
              <tbody class="divide-y t-border">
                ${list.map((g) => rowHtml(g, false)).join("")}
                ${list.length > 1 ? rowHtml(tot, true) : ""}
              </tbody>
            </table>
          </div>
        </div>`;
    }

    function renderHeadcount() {
      const hc = state.headcount;
      const tbody = document.getElementById("hc-tbody");
      if (!tbody) return;
      const role = state.currentUser?.role || "";

      const loadedEl = document.getElementById("hc-loaded-at");
      if (loadedEl) loadedEl.textContent = hc.loadedAt ? "آخر تحميل: " + new Date(hc.loadedAt).toLocaleTimeString("en-GB", { hour: "2-digit", minute: "2-digit" }) : "";

      populateHeadcountFilters();

      const noState = hcFilteredRows(true);
      const shown = hcFilteredRows(false);
      const openCount = noState.filter((r) => r.contractState === HC_OPEN).length;
      const closedCount = noState.filter((r) => r.contractState === HC_CLOSED).length;

      document.getElementById("hc-kpi-shown").textContent = shown.length;
      document.getElementById("hc-kpi-open").textContent = openCount;
      document.getElementById("hc-kpi-closed").textContent = closedCount;
      const navCount = document.getElementById("nav-count-headcount");
      if (navCount) navCount.textContent = hc.rows.filter((r) => r.contractState === HC_OPEN).length;

      const sumHost = document.getElementById("hc-summary-tables");
      if (sumHost) {
        const parts = [hcCountTableHtml("حسب الزون", noState, (r) => r.zone)];
        if (role !== "Supervisor") parts.push(hcCountTableHtml("حسب المشرف", noState, (r) => r.supName || "غير مسكن"));
        if (role === "Admin" || role === "Monitoring_Supervisor") parts.push(hcCountTableHtml("حسب مدير المنطقة", noState, (r) => r.mgrName));
        sumHost.innerHTML = parts.join("") || `<div class="text-xs t-sub font-bold">لا توجد بيانات</div>`;
      }

      if (hc.loading && !hc.rows.length) {
        tbody.innerHTML = `<tr><td colspan="8" class="py-10 text-center t-sub font-bold">جاري تحميل الهيدكاونت...</td></tr>`;
        return;
      }
      if (hc.error && !hc.rows.length) {
        tbody.innerHTML = `<tr><td colspan="8" class="py-10 text-center text-rose-600 dark:text-rose-400 font-bold">${escHtml(hc.error)}</td></tr>`;
        return;
      }
      if (!shown.length) {
        tbody.innerHTML = `<tr><td colspan="8" class="py-10 text-center t-sub font-bold">لا توجد نتائج مطابقة</td></tr>`;
        return;
      }

      const visible = shown.slice(0, hc.limit);
      tbody.innerHTML = visible.map((r) => {
        const stBadge = r.contractState === HC_OPEN
          ? `<span class="px-2 py-0.5 rounded-full text-[11px] font-extrabold bg-emerald-500/15 text-emerald-600 dark:text-emerald-400 border border-emerald-500/30">${HC_OPEN}</span>`
          : r.contractState === HC_CLOSED
          ? `<span class="px-2 py-0.5 rounded-full text-[11px] font-extrabold bg-rose-500/15 text-rose-600 dark:text-rose-400 border border-rose-500/30">${HC_CLOSED}</span>`
          : `<span class="t-sub">--</span>`;
        return `
          <tr class="hover:bg-zinc-500/5 transition align-top">
            <td class="py-1.5 px-2.5 leading-tight">
              <div class="whitespace-nowrap"><span class="font-extrabold" title="${escHtml(r.name)}">${escHtml(displayName(r.name)) || "--"}</span> <span class="ltr-num text-[11px] t-sub font-bold">#${escHtml(r.id)}</span></div>
              <div class="text-[11px] t-sub flex items-center flex-wrap gap-x-3 gap-y-0.5">
                <span class="inline-flex items-center gap-1.5 whitespace-nowrap">🛵 <span class="font-bold">${escHtml(r.supName) || "غير مسكن"}</span>${contactIconsHtml(r.supPhone)}</span>
                <span class="whitespace-nowrap">🏢 ${escHtml(r.mgrName) || "--"}</span>
              </div>
            </td>
            <td class="py-1.5 px-2.5 whitespace-nowrap">${contactIconsHtml(r.phone) || "--"}</td>
            <td class="py-1.5 px-2.5 ltr-num whitespace-nowrap">${escHtml(r.nid) || "--"}</td>
            <td class="py-1.5 px-2.5 whitespace-nowrap">${escHtml(r.zone) || "--"}</td>
            <td class="py-1.5 px-2.5 whitespace-nowrap">${escHtml(r.vehicle) || "--"}</td>
            <td class="py-1.5 px-2.5 whitespace-normal max-w-[220px] leading-tight">${escHtml(r.startingPoints) || "--"}</td>
            <td class="py-1.5 px-2.5 ltr-num whitespace-nowrap">${escHtml(r.endDate) || "--"}</td>
            <td class="py-1.5 px-2.5 whitespace-nowrap">${stBadge}${r.riderStatus ? `<div class="t-sub text-[10px] leading-tight">${escHtml(r.riderStatus)}</div>` : ""}</td>
          </tr>`;
      }).join("");

      if (shown.length > visible.length) {
        tbody.innerHTML += `<tr><td colspan="8" class="py-4 text-center"><button id="hc-more-btn" type="button" class="px-4 py-2 rounded-xl t-panel text-xs font-extrabold cursor-pointer">عرض المزيد (${visible.length} من ${shown.length})</button></td></tr>`;
        document.getElementById("hc-more-btn")?.addEventListener("click", () => {
          hc.limit += 200;
          renderHeadcount();
        });
      }
    }

    function exportHeadcountCsv() {
      const rows = hcFilteredRows(false);
      if (!rows.length) { showToast("لا توجد صفوف للتصدير", "error"); return; }
      const headers = ["Name", "Rider_ID", "Phone", "National_ID", "Zone", "Supervisor", "Supervisor_Phone", "Area_Manager", "Vehicle", "Starting_Points", "Contract_End", "Contract_State", "Rider_Status", "Mapping_Match"];
      const matchLabel = (m) => (m === "nid" ? "بالرقم القومي" : m === "code" ? "بالكود" : "غير مسكن");
      const data = rows.map((r) => [r.name, r.id, r.phone, r.nid, r.zone, r.supName, r.supPhone, r.mgrName, r.vehicle, r.startingPoints, r.endDate, r.contractState, r.riderStatus, matchLabel(r.matchedBy)]);
      const kind = downloadTable("tayar_headcount", headers, data);
      showToast(kind === "xlsx" ? "تم تصدير الهيدكاونت (Excel)" : "تم تصدير الهيدكاونت (CSV)", "success");
    }

    function newShiftSelState() {
      return { rows: [], days: [], from: "", to: "", syncedAt: "", loadedAt: 0, loading: false, error: "", limit: 200 };
    }

    const AR_WEEKDAYS = ["الأحد", "الاثنين", "الثلاثاء", "الأربعاء", "الخميس", "الجمعة", "السبت"];
    function dayLabel(iso) {
      const m = String(iso || "").match(/^(\d{4})-(\d{2})-(\d{2})$/);
      if (!m) return String(iso || "");
      const wd = AR_WEEKDAYS[new Date(parseInt(m[1], 10), parseInt(m[2], 10) - 1, parseInt(m[3], 10)).getDay()];
      return `${wd} ${m[3]}/${m[2]}`;
    }
    function dayParts(iso) {
      const m = String(iso || "").match(/^(\d{4})-(\d{2})-(\d{2})$/);
      if (!m) return { wd: String(iso || ""), dm: "" };
      const wd = AR_WEEKDAYS[new Date(parseInt(m[1], 10), parseInt(m[2], 10) - 1, parseInt(m[3], 10)).getDay()];
      return { wd, dm: `${m[3]}/${m[2]}` };
    }
    function contactIconsHtml(rawPhone) {
      const phone = String(rawPhone || "").trim();
      const digits = phone.replace(/[^\d]/g, "");
      if (!digits) return "";
      const wa = digits.startsWith("0") && digits.length === 11 ? "2" + digits : digits;
      return `<span class="inline-flex items-center gap-1 align-middle"><span class="ltr-num font-bold">${escHtml(phone)}</span><a href="tel:${digits}" title="اتصال" class="inline-flex items-center justify-center w-5 h-5 rounded-md t-panel hover:opacity-80 transition text-[11px]">📞</a><a href="https://wa.me/${wa}" target="_blank" rel="noopener noreferrer" title="واتساب" class="inline-flex items-center justify-center w-5 h-5 rounded-md bg-emerald-500/15 text-emerald-600 dark:text-emerald-400 hover:bg-emerald-500/25 transition text-[11px] font-bold">💬</a></span>`;
    }
    function fmtH(h) {
      const v = Math.round((Number(h) || 0) * 10) / 10;
      return `${v}س`;
    }

    function demoShiftSelection() {
      const days = ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"];
      const sh = (d, s, e, h) => ({ d, s, e, h, t: "Application" });
      const all = [
        { id: "788099", name: "Said Ragab Said Youssef", zone: "Tagammoa", supName: "ابو عمار", mgrName: "Golden_Elbahrawy", days: 3, hours: 22, shifts: [sh(days[0], "08:00", "16:00", 8), sh(days[1], "08:00", "15:00", 7), sh(days[3], "14:00", "21:00", 7)] },
        { id: "1346321", name: "Mohammed Ahmed Mohamed", zone: "Heliopolis", supName: "امجد رضا", mgrName: "F16", days: 0, hours: 0, shifts: [] },
        { id: "1382240", name: "Rabea Naser Abdelbaset", zone: "Tagammoa", supName: "ابو عمار", mgrName: "Golden_Elbahrawy", days: 0, hours: 0, shifts: [] },
        { id: "1563857", name: "Mohamed Ahmed Abdulfattah", zone: "Tagammoa", supName: "محمد شطه", mgrName: "Tayar_shata", days: 5, hours: 40, shifts: days.slice(0, 5).map((d) => sh(d, "10:00", "18:00", 8)) },
      ];
      const role = state.currentUser?.role;
      const withPhones = (arr) => arr.map((r) => Object.assign({ phone: "01012345678" }, r));
      if (role === "Area_Manager") return withPhones(all.filter((r) => r.mgrName === "Golden_Elbahrawy"));
      if (role === "Supervisor") return withPhones(all.filter((r) => r.supName === "ابو عمار"));
      return withPhones(all);
    }

    async function loadShiftSelection(force) {
      const ss = state.shiftSel;
      if (ss.loading) return;
      if (state.isDemoMode) {
        if (!ss.rows.length) {
          ss.rows = demoShiftSelection();
          ss.days = ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"];
          ss.from = ss.days[0];
          ss.to = ss.days[ss.days.length - 1];
          ss.loadedAt = Date.now();
        }
        renderShiftSelection();
        return;
      }
      if (!force && ss.rows.length && Date.now() - ss.loadedAt < 5 * 60 * 1000) {
        renderShiftSelection();
        return;
      }
      ss.loading = true;
      ss.error = "";
      renderShiftSelection();
      try {
        const data = await callAppsScriptJsonp(state.webAppUrl, {
          action: "shift_selection",
          user: state.authCreds.user,
          pin: state.authCreds.pin,
        });
        if (!data || data.status !== "ok") {
          throw new Error((data && data.message) || "تعذر تحميل اختيار الشفتات");
        }
        if (data.kind !== "shift_selection") {
          throw new Error("الباك إند قديم: الصق Code.gs الجديد واعمل New version من Manage deployments");
        }
        ss.rows = Array.isArray(data.rows) ? data.rows : [];
        ss.days = Array.isArray(data.days) ? data.days : [];
        ss.from = data.from || "";
        ss.to = data.to || "";
        ss.syncedAt = data.syncedAt || "";
        ss.loadedAt = Date.now();
      } catch (err) {
        ss.error = err.message || String(err);
        showToast(ss.error, "error");
      } finally {
        ss.loading = false;
        renderShiftSelection();
      }
    }

    function ssDayRow(r, day) {
      const list = r.shifts.filter((x) => x.d === day);
      return Object.assign({}, r, { days: list.length ? 1 : 0, hours: list.reduce((t, x) => t + x.h, 0) });
    }

    function ssFilteredRows(ignoreSelection) {
      const val = (id) => document.getElementById(id)?.value || "";
      const q = val("ss-search").trim().toLowerCase();
      const selF = ignoreSelection ? "" : val("ss-filter-selection");
      const dayF = ignoreSelection ? "" : val("ss-filter-day");
      const modeF = val("ss-filter-daymode") || "yes";
      const zoneF = val("ss-filter-zone");
      const supF = val("ss-filter-supervisor");
      const mgrF = val("ss-filter-manager");
      return state.shiftSel.rows.filter((r) => {
        if (selF === "none" && r.days !== 0) return false;
        if (selF === "some" && r.days < 1) return false;
        if (selF === "1-2" && !(r.days >= 1 && r.days <= 2)) return false;
        if (selF === "3-4" && !(r.days >= 3 && r.days <= 4)) return false;
        if (selF === "5+" && r.days < 5) return false;
        if (dayF) {
          const has = r.shifts.some((x) => x.d === dayF);
          if (modeF === "yes" && !has) return false;
          if (modeF === "no" && has) return false;
        }
        if (zoneF && (r.zone || "") !== zoneF) return false;
        if (supF && (r.supName || "") !== supF) return false;
        if (mgrF && (r.mgrName || "") !== mgrF) return false;
        if (q && !`${r.id} ${r.name}`.toLowerCase().includes(q)) return false;
        return true;
      });
    }

    function populateShiftSelFilters() {
      const rows = state.shiftSel.rows;
      const fill = (id, allLabel, values) => {
        const el = document.getElementById(id);
        if (!el) return;
        const prev = el.value;
        const list = Array.from(new Set(values.filter(Boolean))).sort((a, b) => a.localeCompare(b, "ar"));
        el.innerHTML = `<option value="">${allLabel}</option>` + list.map((v) => `<option value="${escHtml(v)}">${escHtml(v)}</option>`).join("");
        el.value = list.includes(prev) ? prev : "";
      };
      fill("ss-filter-zone", "كل الزونات", rows.map((r) => r.zone));
      fill("ss-filter-supervisor", "كل المشرفين", rows.map((r) => r.supName));
      fill("ss-filter-manager", "كل مديري المناطق", rows.map((r) => r.mgrName));

      const dayEl = document.getElementById("ss-filter-day");
      if (dayEl) {
        const prev = dayEl.value;
        const days = state.shiftSel.days || [];
        dayEl.innerHTML = `<option value="">كل الأيام</option>` + days.map((d) => {
          const p = dayParts(d);
          return `<option value="${escHtml(d)}">${escHtml(p.wd)} ${escHtml(p.dm)}</option>`;
        }).join("");
        dayEl.value = days.includes(prev) ? prev : "";
      }
    }

    function ssGroupTableHtml(title, rows, keyFn) {
      const map = {};
      rows.forEach((r) => {
        const k = keyFn(r) || "--";
        if (!map[k]) map[k] = { key: k, total: 0, selected: 0, none: 0, days: 0, hours: 0 };
        const g = map[k];
        g.total += 1;
        if (r.days > 0) g.selected += 1; else g.none += 1;
        g.days += r.days;
        g.hours += r.hours;
      });
      const list = Object.values(map).sort((a, b) => b.none - a.none || b.total - a.total);
      if (!list.length) return "";
      const tot = list.reduce((a, g) => ({ total: a.total + g.total, selected: a.selected + g.selected, none: a.none + g.none, days: a.days + g.days, hours: a.hours + g.hours }), { total: 0, selected: 0, none: 0, days: 0, hours: 0 });
      const rowHtml = (g, isTotal) => `
        <tr class="${isTotal ? "t-panel font-black" : "hover:bg-zinc-500/5"}">
          <td class="py-1.5 px-2.5 font-extrabold whitespace-nowrap">${isTotal ? "الإجمالي" : escHtml(g.key)}</td>
          <td class="py-1.5 px-2.5 ltr-num font-bold">${g.total}</td>
          <td class="py-1.5 px-2.5 ltr-num text-emerald-600 dark:text-emerald-400 font-bold">${g.selected}</td>
          <td class="py-1.5 px-2.5 ltr-num ${g.none ? "text-rose-600 dark:text-rose-400 font-black" : "t-sub"}">${g.none}</td>
          <td class="py-1.5 px-2.5 ltr-num">${g.total ? (g.selected / g.total * 100).toFixed(0) : 0}%</td>
          <td class="py-1.5 px-2.5 ltr-num">${g.total ? (g.days / g.total).toFixed(1) : "0.0"}</td>
          <td class="py-1.5 px-2.5 ltr-num font-bold">${Math.round(g.hours)}</td>
        </tr>`;
      return `
        <div class="space-y-1.5">
          <div class="text-xs font-black">${title}</div>
          <div class="overflow-x-auto custom-scroll">
            <table class="w-full min-w-[560px] text-right border-collapse text-xs">
              <thead><tr class="t-panel border-b t-border text-[11px] font-black t-sub">
                <th class="py-1.5 px-2.5">الاسم</th><th class="py-1.5 px-2.5">مناديب</th><th class="py-1.5 px-2.5">اختاروا</th>
                <th class="py-1.5 px-2.5">لم يختاروا</th><th class="py-1.5 px-2.5">نسبة الاختيار</th>
                <th class="py-1.5 px-2.5">متوسط الأيام</th><th class="py-1.5 px-2.5">إجمالي الساعات</th>
              </tr></thead>
              <tbody class="divide-y t-border">
                ${list.map((g) => rowHtml(g, false)).join("")}
                ${list.length > 1 ? rowHtml(tot, true) : ""}
              </tbody>
            </table>
          </div>
        </div>`;
    }

    function renderShiftSelection() {
      const ss = state.shiftSel;
      const tbody = document.getElementById("ss-tbody");
      const thead = document.getElementById("ss-thead");
      if (!tbody || !thead) return;
      const role = state.currentUser?.role || "";

      const loadedEl = document.getElementById("ss-loaded-at");
      if (loadedEl) {
        const sync = ss.syncedAt ? `مزامنة الشفتات: ${String(ss.syncedAt).slice(11, 16)}` : "";
        const load = ss.loadedAt ? `تحميل: ${new Date(ss.loadedAt).toLocaleTimeString("en-GB", { hour: "2-digit", minute: "2-digit" })}` : "";
        loadedEl.textContent = [sync, load].filter(Boolean).join(" · ");
      }
      const rangeEl = document.getElementById("ss-range-text");
      if (rangeEl && ss.from && ss.to) {
        rangeEl.textContent = `${dayLabel(ss.from)} ← ${dayLabel(ss.to)} (${ss.days.length} أيام)`;
      }

      populateShiftSelFilters();

      const dayF = document.getElementById("ss-filter-day")?.value || "";
      const modeEl = document.getElementById("ss-filter-daymode");
      if (modeEl) modeEl.disabled = !dayF;

      const noSel = ssFilteredRows(true);
      const shown = ssFilteredRows(false);
      // لو اخترت يوم: الأرقام بتبقى عن اليوم ده بس
      const basis = dayF ? noSel.map((r) => ssDayRow(r, dayF)) : noSel;
      const selected = basis.filter((r) => r.days > 0).length;
      const none = basis.length - selected;
      const sumDays = basis.reduce((t, r) => t + r.days, 0);
      const sumHours = basis.reduce((t, r) => t + r.hours, 0);
      document.getElementById("ss-kpi-total").textContent = basis.length;
      document.getElementById("ss-kpi-selected").textContent = selected;
      document.getElementById("ss-kpi-none").textContent = none;
      const avgLabel = document.getElementById("ss-kpi-avg-label");
      if (avgLabel) avgLabel.textContent = dayF ? "نسبة الاختيار" : "متوسط الأيام";
      document.getElementById("ss-kpi-avg").textContent = dayF
        ? (basis.length ? Math.round((selected / basis.length) * 100) + "%" : "0%")
        : (basis.length ? (sumDays / basis.length).toFixed(1) : "0.0");
      document.getElementById("ss-kpi-hours").textContent = Math.round(sumHours);
      const navCount = document.getElementById("nav-count-shifts");
      if (navCount) navCount.textContent = ss.rows.filter((r) => r.days === 0).length;

      const sumHost = document.getElementById("ss-summary-tables");
      if (sumHost) {
        const parts = [ssGroupTableHtml("حسب الزون", basis, (r) => r.zone || "بدون زون")];
        if (role !== "Supervisor") parts.push(ssGroupTableHtml("حسب المشرف", basis, (r) => r.supName || "غير مسكن"));
        if (role === "Admin" || role === "Monitoring_Supervisor") parts.push(ssGroupTableHtml("حسب مدير المنطقة", basis, (r) => r.mgrName));
        sumHost.innerHTML = parts.join("") || `<div class="text-xs t-sub font-bold">لا توجد بيانات</div>`;
      }

      // أيام النطاق: عمود لكل يوم عشان نعرف هو اختار أنهي أيام
      const dayList = ss.days.length
        ? ss.days
        : Array.from(new Set(ss.rows.flatMap((r) => r.shifts.map((s) => s.d)))).sort();
      const colSpan = 4 + dayList.length;
      thead.innerHTML = `
        <tr class="t-panel border-b t-border text-[11px] font-black t-sub">
          <th class="py-1.5 px-2.5 whitespace-nowrap">الطيار</th>
          <th class="py-1.5 px-2.5 whitespace-nowrap">الزون</th>
          <th class="py-1.5 px-2.5 whitespace-nowrap">المشرف / المدير</th>
          <th class="py-1.5 px-2.5 whitespace-nowrap">الأيام / الساعات</th>
          ${dayList.map((d) => {
            const p = dayParts(d);
            const sel = d === dayF ? "bg-sky-500/15 text-sky-600 dark:text-sky-400" : "";
            return `<th class="py-1.5 px-2 text-center whitespace-nowrap leading-tight ${sel}"><div>${escHtml(p.wd)}</div><div class="ltr-num font-semibold">${escHtml(p.dm)}</div></th>`;
          }).join("")}
        </tr>`;

      if (ss.loading && !ss.rows.length) {
        tbody.innerHTML = `<tr><td colspan="${colSpan}" class="py-8 text-center t-sub font-bold">جاري تحميل اختيار الشفتات...</td></tr>`;
        return;
      }
      if (ss.error && !ss.rows.length) {
        tbody.innerHTML = `<tr><td colspan="${colSpan}" class="py-8 text-center text-rose-600 dark:text-rose-400 font-bold">${escHtml(ss.error)}</td></tr>`;
        return;
      }
      if (!shown.length) {
        tbody.innerHTML = `<tr><td colspan="${colSpan}" class="py-8 text-center t-sub font-bold">لا توجد نتائج مطابقة</td></tr>`;
        return;
      }

      const sorted = shown.slice().sort((a, b) => a.days - b.days || String(a.name).localeCompare(String(b.name)));
      const visible = sorted.slice(0, ss.limit);
      const total = dayList.length || 7;
      tbody.innerHTML = visible.map((r) => {
        const daysCls = r.days === 0
          ? "bg-rose-500/15 text-rose-600 dark:text-rose-400 border border-rose-500/30"
          : r.days < 3
          ? "bg-amber-500/15 text-amber-600 dark:text-amber-400 border border-amber-500/30"
          : "bg-emerald-500/15 text-emerald-600 dark:text-emerald-400 border border-emerald-500/30";
        const byDate = {};
        r.shifts.forEach((x) => { (byDate[x.d] = byDate[x.d] || []).push(x); });
        const dayCells = dayList.map((d) => {
          const list = byDate[d];
          if (!list || !list.length) return `<td class="py-1 px-2 text-center t-sub text-[11px]">—</td>`;
          const anyShort = list.some((x) => x.h < THRESHOLDS.shiftMinHours);
          const bg = anyShort ? "bg-amber-500/15" : "bg-emerald-500/10";
          return `<td class="py-1 px-2 text-center whitespace-nowrap ${bg}">${list.map((x) => `<div class="ltr-num text-[11px] leading-tight font-bold ${x.h < THRESHOLDS.shiftMinHours ? "text-amber-600 dark:text-amber-400" : ""}" title="${escHtml(x.t || "")}">${escHtml(x.s)}-${escHtml(x.e)} <span class="text-[10px] t-sub font-semibold">${fmtH(x.h)}</span></div>`).join("")}</td>`;
        }).join("");
        return `
          <tr class="hover:bg-zinc-500/5 transition">
            <td class="py-1 px-2.5 leading-tight">
              <div class="font-extrabold whitespace-nowrap" title="${escHtml(r.name)}">${escHtml(displayName(r.name)) || "--"}</div>
              <div class="flex items-center gap-x-1.5 whitespace-nowrap text-[11px] t-sub"><span class="ltr-num font-bold">${escHtml(r.id)}</span>${contactIconsHtml(r.phone)}</div>
            </td>
            <td class="py-1 px-2.5 whitespace-nowrap">${escHtml(r.zone) || "--"}</td>
            <td class="py-1 px-2.5 leading-tight whitespace-nowrap">
              <div class="font-bold">🛵 ${escHtml(r.supName) || "غير مسكن"}</div>
              ${role === "Supervisor" ? "" : `<div class="text-[11px] t-sub">🏢 ${escHtml(r.mgrName) || "--"}</div>`}
            </td>
            <td class="py-1 px-2.5 whitespace-nowrap leading-tight">
              <span class="ltr-num inline-block px-2 py-0 rounded-full text-[11px] font-extrabold ${daysCls}">${r.days} / ${total}</span>
              <div class="ltr-num text-[11px] t-sub font-bold">${fmtH(r.hours)}</div>
            </td>
            ${dayCells}
          </tr>`;
      }).join("");

      if (sorted.length > visible.length) {
        tbody.innerHTML += `<tr><td colspan="${colSpan}" class="py-3 text-center"><button id="ss-more-btn" type="button" class="px-4 py-2 rounded-xl t-panel text-xs font-extrabold cursor-pointer">عرض المزيد (${visible.length} من ${sorted.length})</button></td></tr>`;
        document.getElementById("ss-more-btn")?.addEventListener("click", () => {
          ss.limit += 200;
          renderShiftSelection();
        });
      }
    }

    function exportShiftSelectionCsv() {
      const rows = ssFilteredRows(false);
      if (!rows.length) { showToast("لا توجد صفوف للتصدير", "error"); return; }
      const dayList = state.shiftSel.days || [];
      const headers = ["Rider_ID", "Name", "Phone", "Zone", "Supervisor", "Area_Manager", "Days_Selected", "Total_Hours"].concat(dayList);
      const data = rows.map((r) => {
        const perDay = dayList.map((d) => r.shifts.filter((x) => x.d === d).map((x) => `${x.s}-${x.e} (${x.h}h)`).join(" + "));
        return [r.id, r.name, r.phone, r.zone, r.supName, r.mgrName, r.days, r.hours].concat(perDay);
      });
      const kind = downloadTable("tayar_shift_selection", headers, data);
      showToast(kind === "xlsx" ? "تم تصدير اختيار الشفتات (Excel)" : "تم تصدير اختيار الشفتات (CSV)", "success");
    }

    function classifyStatus(rawStatus, rawReason) {
      const s = String(rawStatus || "").trim().toLowerCase();
      const r = String(rawReason || "").trim().toLowerCase();
      if (r.includes("accident") || r.includes("issue") || s.includes("issue") || s.includes("error")) {
        return { key: "issue", label: rawStatus || "مشكلة", badgeClass: "bg-rose-500/15 text-rose-600 dark:text-rose-400 border border-rose-500/30" };
      }
      if (s.includes("late")) {
        return { key: "late", label: rawStatus || "late", badgeClass: "bg-amber-500/15 text-amber-600 dark:text-amber-400 border border-amber-500/30" };
      }
      if (s.includes("break")) {
        return { key: "break", label: rawStatus || "break", badgeClass: "bg-sky-500/15 text-sky-600 dark:text-sky-400 border border-sky-500/30" };
      }
      if (s.includes("work")) {
        return { key: "working", label: rawStatus || "working", badgeClass: "bg-emerald-500/15 text-emerald-600 dark:text-emerald-400 border border-emerald-500/30" };
      }
      return { key: "other", label: rawStatus || "--", badgeClass: "t-panel t-sub" };
    }

    /**
     * Request helper to call Google Apps Script Web App via JSONP
     */
    function callAppsScriptJsonp(url, paramsObj) {
      return new Promise((resolve, reject) => {
        if (!url || !url.startsWith("https://script.google.com/")) {
          reject(new Error("يرجى ضبط رابط Google Apps Script Web App الصحيح أولاً"));
          return;
        }

        const cbName = "tayarCb_" + Date.now() + "_" + Math.floor(Math.random() * 100000);
        const script = document.createElement("script");
        let settled = false;

        const timeoutId = setTimeout(() => {
          if (settled) return;
          settled = true;
          cleanup();
          reject(
            new Error(
              "انتهت مهلة الاتصال بـ Web App — تأكد من نشر Deployment كـ Anyone وأن الكود محفوظ في Code.gs"
            )
          );
        }, 15000);

        function cleanup() {
          clearTimeout(timeoutId);
          try {
            delete window[cbName];
          } catch (e) {
            window[cbName] = undefined;
          }
          if (script && script.parentNode) {
            script.parentNode.removeChild(script);
          }
        }

        window[cbName] = (payload) => {
          if (settled) return;
          settled = true;
          cleanup();
          resolve(payload);
        };

        const sep = url.includes("?") ? "&" : "?";
        const query = new URLSearchParams(Object.assign({}, paramsObj || {}, { callback: cbName }));
        script.async = true;
        script.src = url + sep + query.toString();

        script.onerror = () => {
          if (settled) return;
          settled = true;
          cleanup();
          reject(
            new Error(
              "تعذر تحميل استجابة Web App — تأكد من أن Who has access مضبوط على Anyone وأنك اخترت New version عند Deploy"
            )
          );
        };

        (document.head || document.body || document.documentElement).appendChild(script);
      });
    }

    function ingestAuthorizedPayload(data) {
      state.isAuthenticated = true;
      state.currentUser = data.currentUser || { name: "مستخدم", role: "Supervisor" };
      state.team = data.team || { managers: [], supervisors: [] };
      state.assignments = data.assignments || {};
      state.followups = data.followups || {};
      state.rows = Array.isArray(data.rows) ? data.rows : [];
      state.company = data.company || null;

      const role = state.currentUser.role;
      const badge = document.getElementById("role-badge");
      if (badge) badge.textContent = ROLE_LABELS[role] || role;

      // Restrict Source & Connection Settings strictly to Admin
      const isAdmin = role === "Admin";
      const adminSourceControls = document.getElementById("admin-source-controls");
      if (adminSourceControls) adminSourceControls.classList.toggle("hidden", !isAdmin);
      if (!isAdmin && state.showDemoBar) {
        state.showDemoBar = false;
        localStorage.setItem(KEYS.showDemoBar, "false");
      }

      const userNameEl = document.getElementById("current-user-name");
      const userMetaEl = document.getElementById("current-user-meta");
      if (userNameEl) userNameEl.textContent = state.currentUser.name || state.currentUser.code;
      if (userMetaEl) {
        const mgrPart = state.currentUser.managerName ? ` • ${state.currentUser.managerName}` : "";
        userMetaEl.textContent = `${state.currentUser.code || ""}${mgrPart}`;
      }

      const lastSyncEl = document.getElementById("last-sync-time");
      if (lastSyncEl) {
        lastSyncEl.textContent = data.snapshotAt ? String(data.snapshotAt).split(" ").pop().slice(0, 5) : new Date().toLocaleTimeString("en-GB", { hour: "2-digit", minute: "2-digit" });
      }

      // Role-based UI visibility
      const isSupervisorOnly = role === "Supervisor";
      const isMonitoring = role === "Monitoring_Supervisor";
      const hideSupTab = isSupervisorOnly || isMonitoring;
      const supTabBtn = document.getElementById("nav-tab-supervisors");
      if (supTabBtn) supTabBtn.classList.toggle("hidden", hideSupTab);
      const fuTabBtn = document.getElementById("nav-tab-followups");
      if (fuTabBtn) fuTabBtn.classList.toggle("hidden", isMonitoring);
      const shTabBtn = document.getElementById("nav-tab-shifts");
      if (shTabBtn) shTabBtn.classList.toggle("hidden", isMonitoring);
      if ((hideSupTab && state.activeTab === "supervisors") || (isMonitoring && (state.activeTab === "followups" || state.activeTab === "shifts"))) {
        switchTab("live");
      }

      const mgrFilter = document.getElementById("filter-manager");
      const supFilter = document.getElementById("filter-supervisor");

      if (mgrFilter) mgrFilter.classList.toggle("hidden", isSupervisorOnly || role === "Area_Manager");
      if (supFilter) supFilter.classList.toggle("hidden", isSupervisorOnly);

      populateFilterOptions();
      applyFiltersAndRender();
      updateQuickRolePreviewBarUI();
    }

    function populateFilterOptions() {
      const zoneSelect = document.getElementById("filter-zone");
      const mgrSelect = document.getElementById("filter-manager");
      const supSelect = document.getElementById("filter-supervisor");

      const prevZone = zoneSelect?.value || "";
      const prevMgr = mgrSelect?.value || "";
      const prevSup = supSelect?.value || "";

      const zones = new Set();
      const managers = new Set();
      const supervisors = new Set();

      state.rows.forEach((row) => {
        const rId = String(row[0] || "").trim();
        const zone = String(row[4] || "").trim();
        const assign = state.assignments[rId] || {};
        if (zone) zones.add(zone);
        if (assign.mgrName && assign.mgrName !== "--") managers.add(assign.mgrName);
        if (assign.supName && assign.supName !== "غير مسكن") supervisors.add(assign.supName);
      });

      (state.team.managers || []).forEach((m) => m.name && managers.add(m.name));
      (state.team.supervisors || []).forEach((s) => s.name && supervisors.add(s.name));

      if (zoneSelect) {
        zoneSelect.innerHTML = `<option value="">كل المناطق (Zone)</option>` +
          Array.from(zones).sort((a, b) => a.localeCompare(b, "ar")).map((z) => `<option value="${z}">${z}</option>`).join("");
        zoneSelect.value = zones.has(prevZone) ? prevZone : "";
      }

      if (mgrSelect) {
        mgrSelect.innerHTML = `<option value="">كل مديري المناطق</option>` +
          Array.from(managers).sort((a, b) => a.localeCompare(b, "ar")).map((m) => `<option value="${m}">${m}</option>`).join("");
        mgrSelect.value = managers.has(prevMgr) ? prevMgr : "";
      }

      if (supSelect) {
        supSelect.innerHTML = `<option value="">كل المشرفين</option>` +
          Array.from(supervisors).sort((a, b) => a.localeCompare(b, "ar")).map((s) => `<option value="${s}">${s}</option>`).join("");
        supSelect.value = supervisors.has(prevSup) ? prevSup : "";
      }
    }

    function applyFiltersAndRender() {
      const q = (document.getElementById("filter-search")?.value || "").trim().toLowerCase();
      const statusFilter = document.getElementById("filter-status")?.value || "";
      const zoneFilter = document.getElementById("filter-zone")?.value || "";
      const mgrFilter = document.getElementById("filter-manager")?.value || "";
      const supFilter = document.getElementById("filter-supervisor")?.value || "";
      const flagFilter = document.getElementById("filter-flag")?.value || "";

      let cTotal = 0;
      let cWorking = 0;
      let cLate = 0;
      let cBreak = 0;
      let cIssue = 0;
      let cShort = 0;
      let cLongBreak = 0;
      let cWalletHigh = 0;
      let cOrders = 0;
      let hSched = 0;
      let hWorked = 0;

      const matched = [];
      state.rows.forEach((row) => {
        const rId = String(row[0] || "").trim();
        const rName = String(row[1] || "").trim();
        const rPhone = String(row[2] || "").trim();
        const rStatus = String(row[9] || "").trim();
        const rReason = String(row[10] || "").trim();
        const rZone = String(row[4] || "").trim();
        const assign = state.assignments[rId] || {};
        const supName = assign.supName || "غير مسكن";
        const mgrName = assign.mgrName || "--";

        const stObj = classifyStatus(rStatus, rReason);
        cTotal += 1;
        const mtx = riderMetrics(row);
        if (mtx.shortShift) cShort += 1;
        if (mtx.longBreak) cLongBreak += 1;
        if (mtx.walletLevel === "red") cWalletHigh += 1;
        if (String(row[26] || "").trim()) cOrders += 1;
        if (mtx.sched !== null) hSched += mtx.sched;
        if (mtx.worked !== null) hWorked += mtx.worked;
        if (stObj.key === "working") cWorking += 1;
        else if (stObj.key === "late") cLate += 1;
        else if (stObj.key === "break") cBreak += 1;
        else if (stObj.key === "issue") cIssue += 1;

        if (statusFilter && stObj.key !== statusFilter) return;
        if (zoneFilter && rZone !== zoneFilter) return;
        if (mgrFilter && mgrName !== mgrFilter) return;
        if (supFilter && supName !== supFilter) return;
        if (flagFilter === "short" && !mtx.shortShift) return;
        if (flagFilter === "longbreak" && !mtx.longBreak) return;
        if (flagFilter === "wallethigh" && mtx.walletLevel !== "red") return;
        if (flagFilter === "walletamber" && mtx.walletLevel !== "amber") return;
        if (flagFilter === "walletneg" && mtx.walletLevel !== "neg") return;
        if (flagFilter === "hasorder" && !String(row[26] || "").trim()) return;

        if (q) {
          const hay = `${rId} ${rName} ${rPhone} ${rZone} ${supName} ${mgrName}`.toLowerCase();
          if (!hay.includes(q)) return;
        }

        matched.push(row);
      });

      state.filteredRows = matched;

      const fuCount = Object.keys(state.followups || {}).length;
      const activeLiveCount = cWorking + cLate + cBreak;
      const liveRatePct = cTotal > 0 ? ((activeLiveCount / cTotal) * 100).toFixed(1) : "0.0";

      document.getElementById("kpi-total").textContent = cTotal;
      const liveRole = state.currentUser?.role || "";
      const companyPct = state.company ? toNumber(state.company["Active Workers %"]) : null;
      const rateEl = document.getElementById("kpi-live-rate");
      const rateNote = document.getElementById("kpi-live-rate-note");
      if ((liveRole === "Admin" || liveRole === "Monitoring_Supervisor") && companyPct !== null) {
        rateEl.textContent = `${companyPct}%`;
        const snap = String(state.company["Snapshot At"] || "").slice(11, 16);
        const act = state.company["Active Workers"];
        const tot = state.company["Total Workers"];
        if (rateNote) rateNote.textContent = `Companies_Live${act && tot ? ` ${act}/${tot}` : ""}${snap ? ` · ${snap}` : ""}`;
      } else {
        rateEl.textContent = `${liveRatePct}%`;
        if (rateNote) rateNote.textContent = liveRole === "Admin" || liveRole === "Monitoring_Supervisor" ? "محسوبة (مفيش Companies_Live)" : "فريقك";
      }
      document.getElementById("kpi-working").textContent = cWorking;
      document.getElementById("kpi-late").textContent = cLate;
      document.getElementById("kpi-break").textContent = cBreak;
      document.getElementById("kpi-issue").textContent = cIssue;
      document.getElementById("kpi-followups").textContent = fuCount;
      document.getElementById("kpi-short-shift").textContent = cShort;
      document.getElementById("kpi-long-break").textContent = cLongBreak;
      document.getElementById("kpi-wallet-high").textContent = cWalletHigh;
      document.getElementById("kpi-orders").textContent = cOrders;
      document.getElementById("kpi-hours").textContent = `${fmtHM(hSched)} / ${fmtHM(hWorked)}`;

      document.getElementById("nav-count-live").textContent = matched.length;
      document.getElementById("nav-count-sups").textContent = (state.team.supervisors || []).length;
      document.getElementById("nav-count-followups").textContent = fuCount;
      document.getElementById("visible-rows-counter").textContent = `عرض ${matched.length} من ${cTotal}`;

      renderRidersTable(matched);
      renderSummaryTables();
      renderSupervisorsGrid();
      renderFollowupsTable();
    }

    function renderRidersTable(rows) {
      const tbody = document.getElementById("riders-tbody");
      if (!tbody) return;
      const role = state.currentUser?.role || "";
      const isSupervisorOnly = role === "Supervisor";

      if (!rows.length) {
        tbody.innerHTML = `
          <tr>
            <td colspan="10" class="py-10 text-center t-sub font-bold text-sm">
              لا توجد بيانات مطابقة للفلاتر أو الصلاحية الحالية
            </td>
          </tr>
        `;
        return;
      }

      tbody.innerHTML = rows.map((row) => {
        const rId = String(row[0] || "").trim() || "--";
        const rName = String(row[1] || "").trim() || "--";
        const rPhone = String(row[2] || "").trim() || "--";
        const rZone = String(row[4] || "").trim() || "--";
        const rUtr = String(row[12] || "").trim() || "--";
        const rShiftStart = String(row[7] || "").trim() || "--";
        const rShiftEnd = String(row[8] || "").trim() || "--";
        const rStatus = String(row[9] || "").trim();
        const rReason = String(row[10] || "").trim() || "--";

        const stObj = classifyStatus(rStatus, rReason);
        const assign = state.assignments[rId] || {};
        const supName = assign.supName || "غير مسكن";
        const mgrName = assign.mgrName || "--";
        const fu = state.followups[rId];
        const mt = riderMetrics(row);
        const shiftCell = `
          <div>
            <span class="ltr-num inline-block px-1.5 py-0.5 rounded-lg text-[11px] font-extrabold ${mt.shortShift ? "bg-amber-500/15 text-amber-600 dark:text-amber-400 border border-amber-500/30" : ""}">${fmtHM(mt.sched)}${mt.shortShift ? " ⚠️" : ""}</span>
          </div>
          <div class="ltr-num text-[10px] t-sub font-semibold leading-tight">فعلي: ${fmtHM(mt.worked)}</div>`;
        const breakCell = mt.brkMin === null
          ? `<span class="t-sub">--</span>`
          : `<span class="ltr-num inline-block px-2 py-0.5 rounded-lg text-xs font-extrabold ${mt.longBreak ? "bg-rose-500/15 text-rose-600 dark:text-rose-400 border border-rose-500/30" : ""}">${Math.round(mt.brkMin)} د${mt.longBreak ? " ⚠️" : ""}</span>
             <div class="ltr-num text-[11px] t-sub font-semibold">عدد: ${mt.brkCount === null ? "--" : mt.brkCount}</div>`;
        const walletCell = `<span class="ltr-num inline-block px-2 py-0.5 rounded-lg text-xs font-extrabold ${walletBadgeClass(mt.walletLevel)}">${fmtMoney(mt.wallet)}</span>`;

        const fuBadge = fu && (fu.status || fu.note)
          ? `<span class="inline-block px-2.5 py-1 rounded-lg text-xs font-extrabold bg-zinc-900 text-white dark:bg-white dark:text-zinc-900">${fu.status || "متابعة"}</span>`
          : `<span class="text-xs t-sub font-semibold">متابعة</span>`;

        const digitsOnly = rPhone.replace(/[^\d]/g, "");
        const waDigits = digitsOnly.startsWith("0") && digitsOnly.length === 11
          ? "2" + digitsOnly
          : digitsOnly;

        const buildPhoneLinksHtml = (rawPhone, labelPrefix) => {
          const cleanPhone = String(rawPhone || "").trim();
          const numOnly = cleanPhone.replace(/[^\d]/g, "");
          if (!numOnly) return "";
          const waNum = numOnly.startsWith("0") && numOnly.length === 11 ? "2" + numOnly : numOnly;
          return `
            <span class="inline-flex items-center gap-1 align-middle">
              <span class="ltr-num font-bold">${cleanPhone}</span>
              <a
                href="tel:${numOnly}"
                title="اتصال بـ ${labelPrefix}"
                class="inline-flex items-center justify-center w-5 h-5 rounded-md t-panel hover:opacity-80 transition text-[11px]"
              >📞</a>
              <a
                href="https://wa.me/${waNum}"
                target="_blank"
                rel="noopener noreferrer"
                title="واتساب ${labelPrefix}"
                class="inline-flex items-center justify-center w-5 h-5 rounded-md bg-emerald-500/15 text-emerald-600 dark:text-emerald-400 hover:bg-emerald-500/25 transition text-[11px] font-bold"
              >💬</a>
            </span>
          `;
        };

        const contactActionsHtml = digitsOnly
          ? `
            <span class="inline-flex items-center gap-1 mr-1.5 align-middle">
              <a
                href="tel:${digitsOnly}"
                title="اتصال مباشر"
                class="inline-flex items-center justify-center w-6 h-6 rounded-lg t-panel hover:opacity-80 transition text-xs"
              >📞</a>
              <a
                href="https://wa.me/${waDigits}"
                target="_blank"
                rel="noopener noreferrer"
                title="إرسال رسالة واتساب"
                class="inline-flex items-center justify-center w-6 h-6 rounded-lg bg-emerald-500/15 text-emerald-600 dark:text-emerald-400 hover:bg-emerald-500/25 transition text-xs font-bold"
              >💬</a>
            </span>
          `
          : "";

        const supPhoneHtml = buildPhoneLinksHtml(assign.supPhone, `المشرف ${supName}`);
        const mgrPhoneHtml = buildPhoneLinksHtml(assign.mgrPhone, `مدير المنطقة ${mgrName}`);

        return `
          <tr class="hover:bg-zinc-500/5 transition align-top">
            <td class="py-1.5 px-2.5">
              <div class="font-extrabold text-xs leading-tight whitespace-nowrap" title="${escHtml(rName)}">${escHtml(displayName(rName))}</div>
              <div class="text-[11px] t-sub flex items-center flex-wrap gap-x-2 gap-y-0.5 leading-tight">
                <span class="ltr-num font-bold">#${rId}</span>
                <span class="ltr-num">${rPhone}</span>
                ${contactActionsHtml}
              </div>
              ${isSupervisorOnly ? "" : `
                <div class="text-[11px] t-sub flex flex-wrap gap-x-3 gap-y-0.5 leading-tight">
                  <span class="inline-flex items-center gap-1">🛵 ${escHtml(supName)} ${supPhoneHtml}</span>
                  <span class="inline-flex items-center gap-1">🏢 ${escHtml(mgrName)} ${mgrPhoneHtml}</span>
                </div>
              `}
            </td>
            <td class="py-1.5 px-2.5">
              <span class="inline-block px-2 py-0.5 rounded-full text-[11px] font-extrabold ${stObj.badgeClass}">${stObj.label}</span>
              ${rReason && rReason !== "--" ? `<div class="text-[11px] t-sub leading-tight break-words max-w-[150px] mt-0.5" title="${escHtml(rReason)}">${escHtml(rReason)}</div>` : ""}
            </td>
            <td class="py-1.5 px-2.5">${orderCellHtml(row)}</td>
            <td class="py-1.5 px-2.5 font-semibold whitespace-nowrap">${rZone}</td>
            <td class="py-1.5 px-2.5 ltr-num font-bold whitespace-nowrap">${rUtr}</td>
            <td class="py-1.5 px-2.5 ltr-num whitespace-nowrap">${rShiftStart} → ${rShiftEnd}</td>
            <td class="py-1.5 px-2.5 whitespace-nowrap">${shiftCell}</td>
            <td class="py-1.5 px-2.5 whitespace-nowrap">${breakCell}</td>
            <td class="py-1.5 px-2.5 whitespace-nowrap">${walletCell}</td>
            <td class="py-1.5 px-2.5 whitespace-nowrap">
              <button type="button" data-inspect-rider="${rId}" class="inspect-rider-btn px-2.5 py-1 rounded-xl t-panel text-[11px] font-extrabold hover:opacity-85 transition cursor-pointer">
                ${fuBadge}
              </button>
            </td>
          </tr>
        `;
      }).join("");

      tbody.querySelectorAll(".inspect-rider-btn").forEach((btn) => {
        btn.addEventListener("click", () => {
          openInspector(btn.getAttribute("data-inspect-rider"));
        });
      });
    }

    function renderSupervisorsGrid() {
      const grid = document.getElementById("supervisors-grid");
      const countEl = document.getElementById("sup-cards-count");
      if (!grid) return;

      const statsMap = {};
      state.rows.forEach((row) => {
        const rId = String(row[0] || "").trim();
        const rStatus = String(row[9] || "").trim();
        const rReason = String(row[10] || "").trim();
        const assign = state.assignments[rId] || {};
        const supName = assign.supName || "غير مسكن";
        const mgrName = assign.mgrName || "--";

        if (!statsMap[supName]) {
          statsMap[supName] = { supName, mgrName, total: 0, working: 0, late: 0, breakCount: 0, issue: 0, sched: 0, worked: 0, short: 0, longBreak: 0, walletTotal: 0, walletHigh: 0 };
        }
        const st = classifyStatus(rStatus, rReason);
        statsMap[supName].total += 1;
        const smt = riderMetrics(row);
        if (smt.sched !== null) statsMap[supName].sched += smt.sched;
        if (smt.worked !== null) statsMap[supName].worked += smt.worked;
        if (smt.shortShift) statsMap[supName].short += 1;
        if (smt.longBreak) statsMap[supName].longBreak += 1;
        if (smt.wallet !== null) statsMap[supName].walletTotal += smt.wallet;
        if (smt.walletLevel === "red") statsMap[supName].walletHigh += 1;
        if (st.key === "working") statsMap[supName].working += 1;
        else if (st.key === "late") statsMap[supName].late += 1;
        else if (st.key === "break") statsMap[supName].breakCount += 1;
        else if (st.key === "issue") statsMap[supName].issue += 1;
      });

      const list = Object.values(statsMap).sort((a, b) => b.total - a.total);
      if (countEl) countEl.textContent = `${list.length} مشرف`;

      if (!list.length) {
        grid.innerHTML = `<div class="col-span-full t-card rounded-2xl p-8 text-center text-xs font-bold t-sub">لا توجد بيانات مشرفين حالياً</div>`;
        return;
      }

      grid.innerHTML = list.map((item) => `
        <div class="t-card rounded-2xl p-4 space-y-3">
          <div class="flex items-start justify-between gap-2">
            <div>
              <div class="text-sm font-black">${item.supName}</div>
              <div class="text-[11px] t-sub">مدير المنطقة: ${item.mgrName}</div>
            </div>
            <div class="text-left space-y-1">
              <span class="ltr-num inline-block px-2.5 py-1 rounded-xl btn-brand text-xs font-black">${item.total} طيار</span>
              <div class="ltr-num text-[11px] font-extrabold text-emerald-600 dark:text-emerald-400">نسبة اللايف: ${item.total > 0 ? (((item.working + item.late + item.breakCount) / item.total) * 100).toFixed(1) : "0.0"}%</div>
            </div>
          </div>
          <div class="grid grid-cols-4 gap-2 text-center text-[11px]">
            <div class="p-2 rounded-xl t-panel">
              <div class="font-black text-emerald-600 dark:text-emerald-400 ltr-num">${item.working}</div>
              <div class="t-sub">يعمل</div>
            </div>
            <div class="p-2 rounded-xl t-panel">
              <div class="font-black text-amber-600 dark:text-amber-400 ltr-num">${item.late}</div>
              <div class="t-sub">متأخر</div>
            </div>
            <div class="p-2 rounded-xl t-panel">
              <div class="font-black text-sky-600 dark:text-sky-400 ltr-num">${item.breakCount}</div>
              <div class="t-sub">راحة</div>
            </div>
            <div class="p-2 rounded-xl t-panel">
              <div class="font-black text-rose-600 dark:text-rose-400 ltr-num">${item.issue}</div>
              <div class="t-sub">مشكلة</div>
            </div>
          </div>
        
          <div class="grid grid-cols-3 gap-2 text-center text-[11px]">
            <div class="p-2 rounded-xl t-panel">
              <div class="font-black ltr-num">${fmtHM(item.sched)}</div>
              <div class="t-sub">ساعات مجدول</div>
            </div>
            <div class="p-2 rounded-xl t-panel">
              <div class="font-black ltr-num">${fmtHM(item.worked)}</div>
              <div class="t-sub">ساعات فعلي</div>
            </div>
            <div class="p-2 rounded-xl t-panel">
              <div class="font-black ltr-num">${fmtMoney(item.walletTotal)}</div>
              <div class="t-sub">إجمالي المحفظة</div>
            </div>
            <div class="p-2 rounded-xl t-panel">
              <div class="font-black ltr-num ${item.short ? "text-amber-600 dark:text-amber-400" : ""}">${item.short}</div>
              <div class="t-sub">شفت &lt; 8س</div>
            </div>
            <div class="p-2 rounded-xl t-panel">
              <div class="font-black ltr-num ${item.longBreak ? "text-rose-600 dark:text-rose-400" : ""}">${item.longBreak}</div>
              <div class="t-sub">بريك &gt; 30د</div>
            </div>
            <div class="p-2 rounded-xl t-panel">
              <div class="font-black ltr-num ${item.walletHigh ? "text-rose-600 dark:text-rose-400" : ""}">${item.walletHigh}</div>
              <div class="t-sub">محفظة 2000+</div>
            </div>
          </div>
</div>
      `).join("");
    }

    function renderFollowupsTable() {
      const tbody = document.getElementById("followups-tbody");
      const countEl = document.getElementById("followups-log-count");
      if (!tbody) return;

      const nameLookup = {};
      state.rows.forEach((r) => {
        const id = String(r[0] || "").trim();
        if (id) nameLookup[id] = String(r[1] || "").trim();
      });

      const entries = Object.entries(state.followups || {});
      if (countEl) countEl.textContent = `${entries.length} متابعة`;

      if (!entries.length) {
        tbody.innerHTML = `<tr><td colspan="6" class="py-10 text-center t-sub font-bold">لا توجد متابعات مسجلة بعد</td></tr>`;
        return;
      }

      tbody.innerHTML = entries.map(([rId, fu]) => `
        <tr class="hover:bg-zinc-500/5 transition">
          <td class="py-3 px-3.5 ltr-num font-extrabold whitespace-nowrap">${rId}</td>
          <td class="py-3 px-3.5 font-bold whitespace-nowrap">${nameLookup[rId] || "--"}</td>
          <td class="py-3 px-3.5 font-extrabold whitespace-nowrap">${fu.status || "--"}</td>
          <td class="py-3 px-3.5">${fu.note || "--"}</td>
          <td class="py-3 px-3.5 t-sub whitespace-nowrap">${fu.updatedByName || fu.updatedByCode || "--"}</td>
          <td class="py-3 px-3.5 ltr-num t-sub whitespace-nowrap">${fu.updatedAt || "--"}</td>
        </tr>
      `).join("");
    }

    function openInspector(riderId) {
      const row = state.rows.find((r) => String(r[0] || "").trim() === String(riderId || "").trim());
      if (!row) return;

      const rId = String(row[0] || "").trim();
      const assign = state.assignments[rId] || {};
      const fu = state.followups[rId] || {};

      state.inspectedRiderId = rId;
      document.getElementById("insp-rider-id").textContent = `كود: ${rId}`;
      document.getElementById("insp-rider-name").textContent = String(row[1] || "").trim() || "--";
      document.getElementById("insp-status").textContent = String(row[9] || "").trim() || "--";
      document.getElementById("insp-reason").textContent = String(row[10] || "").trim() || "--";
      document.getElementById("insp-zone").textContent = `${String(row[4] || "").trim() || "--"} • ${String(row[5] || "").trim() || "--"}`;
      document.getElementById("insp-phone-vehicle").textContent = `${String(row[2] || "").trim() || "--"} | ${String(row[6] || "").trim() || "--"}`;
      document.getElementById("insp-sup").textContent = assign.supName || "غير مسكن";
      document.getElementById("insp-mgr").textContent = assign.mgrName || "--";

      document.getElementById("fu-status-select").value = fu.status || "";
      document.getElementById("fu-note-input").value = fu.note || "";
      document.getElementById("fu-last-meta").textContent = fu.updatedAt
        ? `آخر تحديث بواسطة ${fu.updatedByName || fu.updatedByCode || "--"} في ${fu.updatedAt}`
        : "لم يتم تسجيل متابعة سابقة لهذا الطيار";

      document.getElementById("inspector-modal").classList.remove("hidden");
    }

    function closeInspector() {
      state.inspectedRiderId = null;
      document.getElementById("inspector-modal").classList.add("hidden");
    }

    function openSourceModal() {
      document.getElementById("cfg-webapp-url").value = state.webAppUrl;
      document.getElementById("cfg-sheet-name").value = state.sheetName;
      document.getElementById("cfg-show-demo-bar").checked = state.showDemoBar;
      document.getElementById("source-modal").classList.remove("hidden");
    }

    function closeSourceModal() {
      document.getElementById("source-modal").classList.add("hidden");
    }

    function applyRoleTabVisibility() {
      const role = state.currentUser?.role || "";
      const isSup = role === "Supervisor";
      const isMon = role === "Monitoring_Supervisor";
      const setHidden = (id, hide) => document.getElementById(id)?.classList.toggle("hidden", hide);
      setHidden("nav-tab-supervisors", isSup || isMon);
      setHidden("nav-tab-followups", isMon);
      setHidden("nav-tab-shifts", isMon);
    }

    function switchTab(tabName) {
      state.activeTab = tabName;
      if (tabName === "headcount") setTimeout(() => loadHeadcount(false), 0);
      if (tabName === "shifts") setTimeout(() => loadShiftSelection(false), 0);
      ["live", "supervisors", "shifts", "headcount", "followups"].forEach((t) => {
        const view = document.getElementById(`view-${t}`);
        if (view) view.classList.toggle("hidden", t !== tabName);
      });

      document.querySelectorAll(".nav-tab-btn").forEach((btn) => {
        const isCurrent = btn.getAttribute("data-nav-tab") === tabName;
        btn.className = isCurrent
          ? "nav-tab-btn w-full flex items-center justify-between px-3.5 py-2.5 rounded-xl text-xs font-extrabold transition cursor-pointer btn-brand"
          : "nav-tab-btn w-full flex items-center justify-between px-3.5 py-2.5 rounded-xl text-xs font-bold t-panel hover:opacity-85 transition cursor-pointer";
      });
      const kpiStrip = document.getElementById("kpi-strip");
      if (kpiStrip) kpiStrip.style.display = tabName === "live" ? "" : "none";
      applyRoleTabVisibility();
    }

    async function performLogin(user, pin, remember = true) {
      const errBox = document.getElementById("login-error-box");
      const submitBtn = document.getElementById("login-submit-btn");
      const submitTxt = document.getElementById("login-submit-text");

      errBox.classList.add("hidden");
      submitBtn.disabled = true;
      submitTxt.textContent = "جاري التحقق والمزامنة...";

      try {
        const data = await callAppsScriptJsonp(state.webAppUrl, {
          action: "sync",
          user: user,
          pin: pin,
          sheet: state.sheetName,
        });

        if (!data || data.status !== "ok") {
          throw new Error((data && data.message) || "فشل تسجيل الدخول — راجع اسم المستخدم أو كلمة المرور");
        }

        state.isDemoMode = false;
        state.headcount = { rows: [], loadedAt: 0, loading: false, error: "", limit: 200 };
      state.shiftSel = newShiftSelState();
        state.authCreds = { user, pin };

        if (remember) {
          localStorage.setItem(KEYS.savedCreds, JSON.stringify({ user, pin }));
        } else {
          localStorage.removeItem(KEYS.savedCreds);
        }

        document.getElementById("login-screen").classList.add("hidden");
        document.getElementById("app-shell").classList.remove("hidden");

        ingestAuthorizedPayload(data);
        restartAutoRefresh();
        showToast(`مرحباً ${state.currentUser.name}`, "success");
      } catch (err) {
        errBox.textContent = err.message || String(err);
        errBox.classList.remove("hidden");
      } finally {
        submitBtn.disabled = false;
        submitTxt.textContent = "تسجيل الدخول والمزامنة";
      }
    }

    async function syncLiveData(silent = false) {
      if (!state.isAuthenticated || state.isDemoMode) return;
      try {
        const data = await callAppsScriptJsonp(state.webAppUrl, {
          action: "sync",
          user: state.authCreds.user,
          pin: state.authCreds.pin,
          sheet: state.sheetName,
        });

        if (data && data.status === "ok") {
          ingestAuthorizedPayload(data);
          if (state.activeTab === "headcount") loadHeadcount(false);
          if (state.activeTab === "shifts") loadShiftSelection(false);
          if (!silent) showToast("تمت مزامنة البيانات الحية", "success");
        } else if (!silent) {
          showToast((data && data.message) || "تعذر تحديث البيانات", "error");
        }
      } catch (err) {
        if (!silent) showToast(err.message || "خطأ أثناء المزامنة", "error");
      }
    }

    function restartAutoRefresh() {
      if (state.syncTimer) {
        clearInterval(state.syncTimer);
        state.syncTimer = null;
      }
      if (state.isAuthenticated && !state.isDemoMode) {
        state.syncTimer = setInterval(() => {
          syncLiveData(true);
        }, 60000);
      }
    }

    function logoutToLoginScreen() {
      if (state.syncTimer) {
        clearInterval(state.syncTimer);
        state.syncTimer = null;
      }
      state.isAuthenticated = false;
      state.isDemoMode = false;
      state.currentUser = null;
      state.rows = [];
      state.filteredRows = [];
      state.headcount = { rows: [], loadedAt: 0, loading: false, error: "", limit: 200 };
      state.shiftSel = newShiftSelState();
      document.getElementById("app-shell").classList.add("hidden");
      document.getElementById("login-screen").classList.remove("hidden");
    }

    function exportFilteredCsv() {
      if (!state.filteredRows.length) {
        showToast("لا توجد صفوف للتصدير", "error");
        return;
      }
      const headers = ["Rider_ID", "Name", "Phone", "Zone", "UTR", "Shift_Start", "Shift_End", "Status", "Status_Reason", "Supervisor", "Area_Manager"];
      const rows = state.filteredRows.map((row) => {
        const rId = String(row[0] || "").trim();
        const assign = state.assignments[rId] || {};
        return [
          rId,
          String(row[1] || "").trim(),
          String(row[2] || "").trim(),
          String(row[4] || "").trim(),
          String(row[12] || "").trim(),
          String(row[7] || "").trim(),
          String(row[8] || "").trim(),
          String(row[9] || "").trim(),
          String(row[10] || "").trim(),
          assign.supName || "غير مسكن",
          assign.mgrName || "--",
        ];
      });
      const kind = downloadTable("tayar_live_3pl", headers, rows);
      showToast(kind === "xlsx" ? "تم تصدير ملف Excel" : "تم تصدير ملف CSV", "success");
    }

    function enterDemoRolePreview(roleKey) {
      const sampleRows = [
        ["788099", "Said Ragab Said Youssef _COURIER FOR DELIVERY", "+201158883850", "", "Tagammoa golden square", "Hybrid fleet rock vera", "Bike", "8:00", "20:00", "late", ""],
        ["1346321", "Mohammed Ahmed Mohamed _COURIER FOR DELIVERY_BC", "+201112931301", "", "Heliopolis", "Heliopolis nesting sp", "Bicycle", "13:45", "22:00", "break", "Break Request"],
        ["1382240", "Rabea Naser Abdelbaset _COURIER FOR DELIVERY", "+201110486833", "", "Tagammoa north", "Hybrid fleet tagmmoa auc", "Bike", "8:00", "20:00", "working", ""],
        ["1563857", "Mohamed Ahmed Mohamed Abdulfattah _COURIER FOR DELIVERY", "+201096487160", "", "Tagammoa north", "Tagammoa 1 sp", "Bike", "8:00", "21:00", "working", ""],
      ];

      const sampleAssignments = {
        "788099": { supCode: "abou.ammar", supName: "ابو عمار", mgrCode: "golden_elbahrawy", mgrName: "Golden_Elbahrawy" },
        "1346321": { supCode: "amgad.reda", supName: "امجد رضا", mgrCode: "f16", mgrName: "F16" },
        "1382240": { supCode: "abou.ammar", supName: "ابو عمار", mgrCode: "golden_elbahrawy", mgrName: "Golden_Elbahrawy" },
        "1563857": { supCode: "tayar.shata", supName: "محمد شطه", mgrCode: "tayar_shata", mgrName: "Tayar_shata" },
      };

      let filteredSample = sampleRows;
      if (roleKey === "Area_Manager") {
        filteredSample = sampleRows.filter((r) => sampleAssignments[r[0]].mgrCode === "golden_elbahrawy");
      } else if (roleKey === "Supervisor") {
        filteredSample = sampleRows.filter((r) => sampleAssignments[r[0]].supCode === "abou.ammar");
      }

      state.isDemoMode = true;
      state.headcount = { rows: [], loadedAt: 0, loading: false, error: "", limit: 200 };
      state.shiftSel = newShiftSelState();
      document.getElementById("login-screen").classList.add("hidden");
      document.getElementById("app-shell").classList.remove("hidden");

      ingestAuthorizedPayload({
        status: "ok",
        snapshotAt: new Date().toISOString().replace("T", " ").slice(0, 19),
        currentUser: {
          code: roleKey.toLowerCase(),
          name: `معاينة (${ROLE_LABELS[roleKey] || roleKey})`,
          role: roleKey,
          managerName: roleKey === "Supervisor" ? "Golden_Elbahrawy" : "",
        },
        team: {
          managers: [{ code: "golden_elbahrawy", name: "Golden_Elbahrawy" }, { code: "tayar_shata", name: "Tayar_shata" }],
          supervisors: [{ code: "abou.ammar", name: "ابو عمار" }, { code: "amgad.reda", name: "امجد رضا" }, { code: "tayar.shata", name: "محمد شطه" }],
        },
        assignments: sampleAssignments,
        followups: {},
        rows: filteredSample,
      });
    }

    document.addEventListener("DOMContentLoaded", () => {
      applyTheme();
      updateSoundButtonUI();
      updateQuickRolePreviewBarUI();

      const toggleTheme = () => {
        const next = getTheme() === "dark" ? "light" : "dark";
        localStorage.setItem(KEYS.theme, next);
        applyTheme();
      };

      document.getElementById("login-theme-btn")?.addEventListener("click", toggleTheme);
      document.getElementById("app-theme-btn")?.addEventListener("click", toggleTheme);

      document.getElementById("toggle-pin-visibility")?.addEventListener("click", (e) => {
        const inp = document.getElementById("login-pin-input");
        if (!inp) return;
        const isPass = inp.type === "password";
        inp.type = isPass ? "text" : "password";
        e.currentTarget.textContent = isPass ? "إخفاء" : "إظهار";
      });

      document.getElementById("login-form")?.addEventListener("submit", (e) => {
        e.preventDefault();
        const user = document.getElementById("login-user-input")?.value.trim() || "";
        const pin = document.getElementById("login-pin-input")?.value.trim() || "";
        const remember = !!document.getElementById("login-remember-checkbox")?.checked;
        performLogin(user, pin, remember);
      });

      document.querySelectorAll(".role-switch-btn").forEach((btn) => {
        btn.addEventListener("click", () => {
          enterDemoRolePreview(btn.getAttribute("data-quick-role"));
        });
      });

      document.querySelectorAll(".nav-tab-btn").forEach((btn) => {
        btn.addEventListener("click", () => {
          switchTab(btn.getAttribute("data-nav-tab"));
        });
      });

      document.getElementById("manual-sync-btn")?.addEventListener("click", () => {
        syncLiveData(false);
      });

      document.getElementById("sound-toggle-btn")?.addEventListener("click", () => {
        state.soundEnabled = !state.soundEnabled;
        localStorage.setItem(KEYS.sound, String(state.soundEnabled));
        updateSoundButtonUI();
        if (state.soundEnabled) playAlertBeep();
      });

      document.getElementById("logout-btn")?.addEventListener("click", logoutToLoginScreen);

      ["filter-search", "filter-status", "filter-zone", "filter-manager", "filter-supervisor", "filter-flag"].forEach((id) => {
        document.getElementById(id)?.addEventListener("input", applyFiltersAndRender);
        document.getElementById(id)?.addEventListener("change", applyFiltersAndRender);
      });

      document.getElementById("reset-filters-btn")?.addEventListener("click", () => {
        ["filter-search", "filter-status", "filter-zone", "filter-manager", "filter-supervisor", "filter-flag"].forEach((id) => {
          const el = document.getElementById(id);
          if (el) el.value = "";
        });
        applyFiltersAndRender();
      });

      document.getElementById("export-csv-btn")?.addEventListener("click", exportFilteredCsv);

      ["hc-search", "hc-filter-state", "hc-filter-zone", "hc-filter-supervisor", "hc-filter-manager", "hc-filter-vehicle"].forEach((id) => {
        const handler = () => { state.headcount.limit = 200; renderHeadcount(); };
        document.getElementById(id)?.addEventListener("input", handler);
        document.getElementById(id)?.addEventListener("change", handler);
      });
      document.getElementById("hc-refresh-btn")?.addEventListener("click", () => loadHeadcount(true));
      ["ss-search", "ss-filter-selection", "ss-filter-day", "ss-filter-daymode", "ss-filter-zone", "ss-filter-supervisor", "ss-filter-manager"].forEach((id) => {
        const handler = () => { state.shiftSel.limit = 200; renderShiftSelection(); };
        document.getElementById(id)?.addEventListener("input", handler);
        document.getElementById(id)?.addEventListener("change", handler);
      });
      document.getElementById("ss-refresh-btn")?.addEventListener("click", () => loadShiftSelection(true));
      document.getElementById("ss-export-btn")?.addEventListener("click", exportShiftSelectionCsv);
      document.getElementById("hc-export-btn")?.addEventListener("click", exportHeadcountCsv);

      document.getElementById("close-inspector-btn")?.addEventListener("click", closeInspector);
      document.getElementById("inspector-modal")?.addEventListener("click", (e) => {
        if (e.target.id === "inspector-modal") closeInspector();
      });

      document.getElementById("followup-form")?.addEventListener("submit", async (e) => {
        e.preventDefault();
        const rId = state.inspectedRiderId;
        if (!rId) return;

        const fuStatus = document.getElementById("fu-status-select")?.value || "";
        const fuNote = document.getElementById("fu-note-input")?.value.trim() || "";

        if (state.isDemoMode) {
          if (!fuStatus && !fuNote) {
            delete state.followups[rId];
          } else {
            state.followups[rId] = {
              status: fuStatus,
              note: fuNote,
              updatedByName: state.currentUser?.name || "معاينة",
              updatedAt: new Date().toLocaleString("en-GB"),
            };
          }
          applyFiltersAndRender();
          closeInspector();
          showToast("تم حفظ المتابعة محلياً في وضع المعاينة", "success");
          return;
        }

        const saveBtn = document.getElementById("save-followup-btn");
        saveBtn.disabled = true;
        saveBtn.textContent = "جاري الحفظ...";

        try {
          const res = await callAppsScriptJsonp(state.webAppUrl, {
            action: "save_followup",
            user: state.authCreds.user,
            pin: state.authCreds.pin,
            riderId: rId,
            fuStatus: fuStatus,
            fuNote: fuNote,
          });

          if (!res || res.status !== "ok") {
            throw new Error((res && res.message) || "تعذر حفظ المتابعة");
          }

          if (res.deleted || (!fuStatus && !fuNote)) {
            delete state.followups[rId];
          } else if (res.followup) {
            state.followups[rId] = res.followup;
          }

          applyFiltersAndRender();
          closeInspector();
          showToast("تم حفظ المتابعة في الشيت بنجاح", "success");
        } catch (err) {
          showToast(err.message || "خطأ أثناء حفظ المتابعة", "error");
        } finally {
          saveBtn.disabled = false;
          saveBtn.textContent = "حفظ المتابعة";
        }
      });

      document.getElementById("login-source-btn")?.addEventListener("click", openSourceModal);
      document.getElementById("open-source-btn")?.addEventListener("click", openSourceModal);
      document.getElementById("close-source-btn")?.addEventListener("click", closeSourceModal);
      document.getElementById("source-modal")?.addEventListener("click", (e) => {
        if (e.target.id === "source-modal") closeSourceModal();
      });

      document.getElementById("reset-source-btn")?.addEventListener("click", () => {
        document.getElementById("cfg-webapp-url").value = DEFAULT_WEB_APP_URL;
        document.getElementById("cfg-sheet-name").value = DEFAULT_SHEET_NAME;
        document.getElementById("cfg-show-demo-bar").checked = false;
      });

      document.getElementById("save-source-btn")?.addEventListener("click", () => {
        if (state.isAuthenticated && !state.isDemoMode && state.currentUser?.role !== "Admin") {
          showToast("إعدادات المصدر والربط متاحة للإدمن فقط", "error");
          return;
        }
        const nextUrl = (document.getElementById("cfg-webapp-url")?.value || "").trim() || DEFAULT_WEB_APP_URL;
        const nextSheet = (document.getElementById("cfg-sheet-name")?.value || "").trim() || DEFAULT_SHEET_NAME;
        const nextDemo = !!document.getElementById("cfg-show-demo-bar")?.checked;

        state.webAppUrl = nextUrl;
        state.sheetName = nextSheet;
        state.showDemoBar = nextDemo;

        localStorage.setItem(KEYS.url, nextUrl);
        localStorage.setItem(KEYS.sheet, nextSheet);
        localStorage.setItem(KEYS.showDemoBar, String(nextDemo));

        updateQuickRolePreviewBarUI();
        closeSourceModal();
        showToast("تم حفظ إعدادات الرابط والتبويب", "success");
      });

      document.addEventListener("keydown", (e) => {
        if (e.key === "Escape") {
          closeInspector();
          closeSourceModal();
        }
      });

      try {
        const savedRaw = localStorage.getItem(KEYS.savedCreds);
        if (savedRaw) {
          const saved = JSON.parse(savedRaw);
          if (saved && saved.user && saved.pin) {
            document.getElementById("login-user-input").value = saved.user;
            document.getElementById("login-pin-input").value = saved.pin;
          }
        }
      } catch (e) {}
    });
  </script>
</body>
</html>
