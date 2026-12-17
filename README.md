#include <iostream>
#include <fstream>
#include <string>
#include <cstdlib>

int main() {
    const std::string htmlContent = R"HTML_EOF(<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>CS121 - أساسيات علوم الحاسب | جامعة جنوب الوادي الأهلية</title>
  <style>
    :root {
      --bg: #f4f7fb;
      --surface: #ffffff;
      --surface-alt: #eef3f9;
      --primary: #0f3d6e;
      --primary-light: #1d5fa7;
      --accent: #0d9488;
      --text: #1e293b;
      --muted: #5b6b82;
      --border: #dbe3ee;
      --success: #15803d;
      --success-bg: #dcfce7;
      --danger: #b91c1c;
      --danger-bg: #fee2e2;
      --shadow: 0 4px 16px rgba(15, 61, 110, 0.08);
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.7;
    }

    /* Registration Modal */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.72);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 1000;
    }
    .modal-backdrop.hidden { display: none; }

    .modal-card {
      background: var(--surface);
      border-radius: 14px;
      max-width: 460px;
      width: 100%;
      padding: 28px;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.25);
      border-top: 5px solid var(--primary);
    }
    .modal-card h2 {
      color: var(--primary);
      font-size: 1.35rem;
      margin-bottom: 6px;
    }
    .modal-card p.sub {
      color: var(--muted);
      font-size: 0.92rem;
      margin-bottom: 20px;
    }
    .form-group { margin-bottom: 16px; }
    .form-group label {
      display: block;
      font-weight: 600;
      margin-bottom: 6px;
      font-size: 0.95rem;
    }
    .form-group input {
      width: 100%;
      padding: 11px 14px;
      border: 1.5px solid var(--border);
      border-radius: 8px;
      font-size: 0.98rem;
      font-family: inherit;
      transition: border-color 0.2s;
    }
    .form-group input:focus {
      outline: none;
      border-color: var(--primary-light);
    }
    .error-msg {
      color: var(--danger);
      font-size: 0.85rem;
      margin-top: 6px;
      min-height: 20px;
    }

    /* Header */
    header {
      background: linear-gradient(135deg, var(--primary), var(--primary-light));
      color: #fff;
      padding: 16px 24px;
      box-shadow: var(--shadow);
      position: sticky;
      top: 0;
      z-index: 100;
    }
    .header-inner {
      max-width: 1280px;
      margin: 0 auto;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 14px;
    }
    .brand h1 { font-size: 1.25rem; font-weight: 700; }
    .brand span { font-size: 0.85rem; opacity: 0.9; display: block; }

    .student-bar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 10px;
      background: rgba(255, 255, 255, 0.14);
      padding: 8px 14px;
      border-radius: 10px;
      font-size: 0.9rem;
    }
    .btn {
      border: none;
      border-radius: 8px;
      padding: 9px 16px;
      font-family: inherit;
      font-size: 0.92rem;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.2s;
    }
    .btn-primary { background: var(--primary); color: #fff; }
    .btn-primary:hover { background: var(--primary-light); }
    .btn-accent { background: var(--accent); color: #fff; }
    .btn-accent:hover { filter: brightness(0.95); }
    .btn-light { background: #fff; color: var(--primary); }
    .btn-light:hover { background: var(--surface-alt); }
    .btn-outline {
      background: transparent;
      color: var(--primary);
      border: 1.5px solid var(--primary);
    }
    .btn-outline:hover { background: var(--surface-alt); }

    /* Layout */
    .container {
      max-width: 1280px;
      margin: 22px auto;
      padding: 0 18px 48px;
      display: grid;
      grid-template-columns: 270px 1fr;
      gap: 22px;
      align-items: start;
    }

    /* Sidebar */
    aside.sidebar {
      background: var(--surface);
      border-radius: 12px;
      padding: 16px;
      box-shadow: var(--shadow);
      position: sticky;
      top: 90px;
    }
    .sidebar-title {
      font-size: 0.95rem;
      font-weight: 700;
      color: var(--primary);
      margin-bottom: 10px;
      padding-bottom: 8px;
      border-bottom: 1px solid var(--border);
    }
    .nav-list { list-style: none; display: flex; flex-direction: column; gap: 6px; }
    .nav-btn {
      width: 100%;
      text-align: right;
      background: transparent;
      border: 1px solid transparent;
      padding: 10px 12px;
      border-radius: 8px;
      font-family: inherit;
      font-size: 0.92rem;
      color: var(--text);
      cursor: pointer;
      display: flex;
      justify-content: space-between;
      align-items: center;
      transition: 0.18s;
    }
    .nav-btn:hover { background: var(--surface-alt); }
    .nav-btn.active {
      background: var(--primary);
      color: #fff;
      font-weight: 600;
    }
    .score-pill {
      font-size: 0.78rem;
      padding: 2px 7px;
      border-radius: 999px;
      background: rgba(13, 148, 136, 0.15);
      color: var(--accent);
      font-weight: 700;
    }
    .nav-btn.active .score-pill {
      background: rgba(255, 255, 255, 0.22);
      color: #fff;
    }

    /* Main Content */
    main.content { display: flex; flex-direction: column; gap: 22px; }

    .card {
      background: var(--surface);
      border-radius: 12px;
      padding: 24px;
      box-shadow: var(--shadow);
    }
    .chapter-header {
      border-bottom: 2px solid var(--surface-alt);
      padding-bottom: 14px;
      margin-bottom: 18px;
    }
    .chapter-tag {
      display: inline-block;
      background: var(--surface-alt);
      color: var(--primary);
      font-weight: 700;
      font-size: 0.82rem;
      padding: 3px 10px;
      border-radius: 6px;
      margin-bottom: 6px;
    }
    .chapter-header h2 { color: var(--primary); font-size: 1.45rem; }

    .section-block { margin-top: 22px; }
    .section-block h3 {
      color: var(--primary-light);
      font-size: 1.15rem;
      margin-bottom: 10px;
      padding-right: 10px;
      border-right: 4px solid var(--accent);
    }

    ul.clean-list { padding-right: 22px; margin: 8px 0 12px; }
    ul.clean-list li { margin-bottom: 6px; }

    .table-wrap { overflow-x: auto; margin: 12px 0 16px; }
    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.92rem;
    }
    th, td {
      border: 1px solid var(--border);
      padding: 9px 12px;
      text-align: right;
    }
    th {
      background: var(--surface-alt);
      color: var(--primary);
      font-weight: 700;
    }
    tr:nth-child(even) td { background: #fafcff; }

    code.inline-code {
      direction: ltr;
      display: inline-block;
      font-family: Consolas, "Courier New", monospace;
      background: #0f172a;
      color: #e2e8f0;
      border-radius: 6px;
      padding: 2px 7px;
      font-size: 0.88rem;
    }

    /* Quiz */
    .quiz-section { border-top: 3px solid var(--accent); margin-top: 28px; }
    .question-card {
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 16px;
      margin-bottom: 14px;
      background: #fcfdff;
    }
    .q-title { font-weight: 700; margin-bottom: 10px; font-size: 0.98rem; }
    .options-list { display: flex; flex-direction: column; gap: 8px; }
    .option-label {
      display: flex;
      align-items: center;
      gap: 10px;
      padding: 9px 12px;
      border: 1px solid var(--border);
      border-radius: 8px;
      cursor: pointer;
      background: #fff;
      transition: 0.15s;
    }
    .option-label:hover { background: var(--surface-alt); }
    .option-label input { accent-color: var(--primary); }

    .feedback {
      margin-top: 10px;
      padding: 10px 12px;
      border-radius: 8px;
      font-size: 0.9rem;
      display: none;
    }
    .feedback.correct { display: block; background: var(--success-bg); color: var(--success); }
    .feedback.wrong { display: block; background: var(--danger-bg); color: var(--danger); }

    .quiz-result {
      margin-top: 18px;
      padding: 18px;
      border-radius: 10px;
      background: var(--surface-alt);
      border: 1.5px solid var(--primary);
      display: none;
    }
    .quiz-result.show { display: block; }

    .summary-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(190px, 1fr));
      gap: 12px;
      margin-top: 12px;
    }
    .summary-item {
      background: var(--surface-alt);
      padding: 12px;
      border-radius: 8px;
      border: 1px solid var(--border);
    }

    @media (max-width: 900px) {
      .container { grid-template-columns: 1fr; }
      aside.sidebar { position: static; }
    }
  </style>
</head>
<body>

  <!-- Student Registration Modal (Full Name Only) -->
  <div id="regModal" class="modal-backdrop">
    <div class="modal-card">
      <h2>تسجيل اسم الطالب</h2>
      <p class="sub">مقرر أساسيات علوم الحاسب (CS121) — أ.د. عماد علي</p>
      <form id="regForm">
        <div class="form-group">
          <label for="fullName">الاسم ثلاثي</label>
          <input type="text" id="fullName" placeholder="مثال: أحمد محمد علي" required />
        </div>
        <div id="regError" class="error-msg"></div>
        <button type="submit" class="btn btn-primary" style="width: 100%;">دخول إلى المنصة</button>
      </form>
    </div>
  </div>

  <!-- Header -->
  <header>
    <div class="header-inner">
      <div class="brand">
        <h1>أساسيات علوم الحاسب (CS121)</h1>
        <span>جامعة جنوب الوادي الأهلية — برنامج الحاسبات والذكاء الاصطناعي | أ.د. عماد علي</span>
      </div>
      <div class="student-bar">
        <span>الطالب: <strong id="hdrName">—</strong></span>
        <button type="button" class="btn btn-light" id="editStudentBtn">تعديل الاسم</button>
        <button type="button" class="btn btn-accent" id="toggleSummaryBtn">ملخص الدرجات</button>
      </div>
    </div>
  </header>

  <!-- Main Layout -->
  <div class="container">
    <aside class="sidebar">
      <div class="sidebar-title">فصول المقرر والامتحانات</div>
      <ul class="nav-list" id="chapterNav"></ul>
    </aside>

    <main class="content">
      <section id="summaryCard" class="card" style="display: none;"></section>
      <section id="chapterView" class="card"></section>
      <section id="quizView" class="card quiz-section"></section>
    </main>
  </div>

  <script>
    const STORAGE_KEY_STUDENT = "cs121_svnu_student_name_v1";
    const STORAGE_KEY_SCORES = "cs121_svnu_scores_v1";

    const COURSE_DATA = [
      {
        id: 1,
        code: "Chapter 1",
        title: "مقدمة في أنظمة الحاسب: المكونات المادية والبرمجية (Hardware and Software)",
        sections: [
          {
            heading: "1.1 ما هو الحاسب؟ (What Is a Computer?)",
            bullets: [
              "<strong>التعريف:</strong> جهاز إلكتروني يقبل البيانات، ويعالجها وفق تعليمات مخزّنة، ويخزّنها، وينتج مخرجات بسرعة ودقة وقابلية للتكرار تفوق القدرة البشرية بكثير.",
              "<strong>التعريف الأكثر رسمية:</strong> آلة قابلة للبرمجة تأخذ مدخلات، وتجري عليها عمليات تحت تحكم برنامج مخزّن، وتنتج مخرجات مع القدرة على تخزين كل من البيانات والتعليمات.",
              "<strong>الوظائف الأساسية الأربع:</strong> الإدخال (Input)، المعالجة (Processing)، التخزين (Storage)، والإخراج (Output) — وبعض الكتب تضيف وظيفة خامسة هي الاتصال (Communication).",
              "<strong>نموذج IPO:</strong> مدخلات (Input) ← معالجة (Process) ← مخرجات (Output) مع التخزين (Storage) — مثل حساب متوسط درجات طالب بإدخال الدرجات، وجمعها وقسمتها، وحفظ النتيجة، وعرض المتوسط.",
              "<strong>ما ليس عليه الحاسب:</strong> الحاسب ليس ذكياً بذاته ولا يفكر أو يفهم، ولا يفعل شيئاً لم يُبرمج لفعله؛ بل ينفّذ التعليمات بدقة وسرعة فائقة، وقوته تأتي من البرمجيات."
            ]
          },
          {
            heading: "1.2 المكونات المادية والبرمجية (Hardware and Software)",
            bullets: [
              "<strong>المكونات المادية (Hardware):</strong> الأجزاء الفيزيائية الملموسة للحاسب التي يمكن رؤيتها ولمسها.",
              "<strong>البرمجيات (Software):</strong> مجموعة منطقية غير ملموسة من التعليمات والبيانات تخبر المكونات المادية بما يجب فعله.",
              "<strong>الاعتماد المتبادل:</strong> المكونات المادية بلا برمجيات كومة غير مفيدة من السيليكون والمعدن، والبرمجيات بلا مكونات مادية فكرة بلا وسيلة للتشغيل (كالبيانو والنوتة الموسيقية)."
            ],
            table: {
              headers: ["الوجه", "المكونات المادية (Hardware)", "البرمجيات (Software)"],
              rows: [
                ["الطبيعة", "فيزيائية (Physical)", "منطقية (Logical)"],
                ["هل يمكن لمسها؟", "نعم", "لا"],
                ["كيفية التعديل", "باستبدال الأجزاء", "بتعديل الكود"],
                ["الاهتراء الفيزيائي", "نعم", "لا (لكن توجد أخطاء برمجية Bugs)"],
                ["المنشئ", "المهندسون (Engineers)", "المبرمجون (Programmers)"],
                ["أمثلة", "CPU، RAM، الشاشة، لوحة المفاتيح", "Windows، Chrome، سكربت Python"],
                ["التشبيه", "الجسم البشري", "العقل البشري"]
              ]
            }
          },
          {
            heading: "1.3 المكونات المادية: المعالج، الذاكرة، الإدخال/الإخراج، والناقل (Bus)",
            bullets: [
              "<strong>المعالج (CPU):</strong> «عقل» الحاسب؛ ينفّذ التعليمات، ويجري العمليات الحسابية والمنطقية، ويتحكم في النظام بالكامل.",
              "<strong>مكونات CPU الرئيسية:</strong> وحدة الحساب والمنطق (ALU) للرياضيات والمنطق والمقارنات، وحدة التحكم (CU) لفك تشفير التعليمات وتوجيه المكونات، المسجلات (Registers) لتخزين مؤقت فائق السرعة داخل CPU، الذاكرة المخبأة (Cache) بين CPU وRAM، والساعة (Clock) لتوليد نبضات التزامن.",
              "<strong>قياس أداء CPU:</strong> سرعة الساعة (Clock speed مثل 3.5 GHz)، الأنوية (Cores)، حجم الكلمة (Word size مثل 32-bit أو 64-bit)، حجم Cache، وIPC (تعليمات لكل دورة). أمثلة: Intel Core i7، Apple M3، AMD Ryzen، ARM Cortex."
            ],
            subBullets: [
              "<strong>الذاكرة الأولية (Primary Memory - متطايرة Volatile):</strong> يصل إليها CPU مباشرة وتفقد محتواها بانقطاع الكهرباء؛ وتشمل <strong>RAM</strong> (ذاكرة عمل للقراءة والكتابة، بنوعيها DRAM وSRAM) و<strong>ROM</strong> (غير متطايرة Non-volatile للقراءة فقط وتخزّن BIOS/UEFI) و<strong>Cache</strong> (مستويات L1 وL2 وL3).",
              "<strong>التخزين الثانوي (Secondary Storage - غير متطاير Non-Volatile):</strong> يحتفظ بالبيانات بعد انقطاع الكهرباء ويُحمّل إلى RAM أولاً؛ مثل HDD وSSD وNVMe SSD والأقراص الضوئية وUSB flash والتخزين السحابي Cloud.",
              "<strong>أجهزة I/O ووحدات التحكم والتعريفات:</strong> إدخال، إخراج، وأجهزة مشتركة، ويدير كل جهاز <strong>Device Controller</strong> و<strong>Device Driver</strong>.",
              "<strong>الناقل (Bus) وبنية فون نيومان (von Neumann):</strong> Data Bus، Address Bus، Control Bus، والـ Bandwidth = العرض × السرعة، ومن قيودها <strong>عنق زجاجة فون نيومان</strong>."
            ]
          },
          {
            heading: "1.4 إلى 1.6 البرمجيات، التعاون بين العتاد والبرمجيات، وعملية الإقلاع (Boot Process)",
            bullets: [
              "<strong>برمجيات النظام والتطبيقات والتوزيع:</strong> System Software (نظام التشغيل، التعريفات، الأدوات المساعدة، Firmware مثل BIOS/UEFI، المترجمات/المفسرات، الصدفات)، Application Software (الإنتاجية، المتصفحات، التواصل، الوسائط، التطوير، الألعاب، التعليم)، والتوزيع (Proprietary، Open Source، Freeware، Shareware).",
              "<strong>مثال الضغط على مفتاح A:</strong> شفرة مسح من الكيبورد عبر USB ← تعريف الكيبورد ← مقاطعة في النواة ← ترجمة الحرف «A» ← محرر النصوص ← نظام الرسوميات وGPU ← عرض الحرف على الشاشة.",
              "<strong>خطوات الإقلاع:</strong> Power On ← POST (فحص العتاد عبر BIOS/UEFI من ROM) ← Bootloader ← تحميل Kernel إلى RAM ← تشغيل الخدمات والتعريفات ← Login ← Desktop."
            ]
          }
        ],
        quiz: [
          {
            q: "أي مما يلي ليس من وظائف الحاسب الأساسية الأربع المذكورة في الكتاب؟",
            options: ["الإدخال (Input)", "المعالجة (Processing)", "التفكير (Thinking)", "الإخراج (Output)"],
            ans: 2,
            exp: "الحاسب لا يفكر بذاته؛ ووظائفه الأساسية الأربع هي الإدخال والمعالجة والتخزين والإخراج."
          },
          {
            q: "أي مكون يُعد «عقل» الحاسب؟",
            options: ["RAM", "CPU", "القرص الصلب", "الشاشة"],
            ans: 1,
            exp: "وحدة المعالجة المركزية (CPU) هي «عقل» الحاسب."
          },
          {
            q: "تُعد ذاكرة RAM ذاكرة:",
            options: ["غير متطايرة (Non-volatile)", "متطايرة (Volatile)", "للقراءة فقط (Read-only)", "دائمة"],
            ans: 1,
            exp: "ذاكرة RAM متطايرة وتفقد محتوياتها عند انقطاع الكهرباء."
          },
          {
            q: "أي مما يلي يُصنّف ضمن برمجيات النظام (System Software)؟",
            options: ["Microsoft Word", "Google Chrome", "Linux", "Photoshop"],
            ans: 2,
            exp: "Linux نظام تشغيل وهو من برمجيات النظام."
          },
          {
            q: "الناقل الذي يحمل عنوان موقع الذاكرة يُسمى:",
            options: ["Data bus", "Address bus", "Control bus", "Power bus"],
            ans: 1,
            exp: "ناقل العناوين (Address bus) يحدد موقع القراءة أو الكتابة."
          },
          {
            q: "أي ذاكرة تُعد الأسرع؟",
            options: ["RAM", "SSD", "Register", "HDD"],
            ans: 2,
            exp: "المسجلات (Registers) تخزين مؤقت فائق السرعة داخل CPU."
          },
          {
            q: "تُخزَّن برمجيات BIOS/UEFI في:",
            options: ["RAM", "ROM", "القرص الصلب الخارجي", "GPU"],
            ans: 1,
            exp: "تخزّن ROM التعليمات الدائمة ومنها BIOS/UEFI."
          },
          {
            q: "إذا فشل اختبار POST عند تشغيل الجهاز، فهذا يدل غالباً على:",
            options: ["مشكلة في المكونات المادية (Hardware)", "انتهاء صلاحية المتصفح", "حذف ملف تعريف المستخدم", "امتلاء سلة المحذوفات"],
            ans: 0,
            exp: "يفحص POST المكونات المادية عند بدء التشغيل."
          }
        ]
      },
      {
        id: 2,
        code: "Chapter 2",
        title: "تمثيل البيانات على مستوى الآلة (Data Representation at the Machine Level)",
        sections: [
          {
            heading: "2.1 إلى 2.3 الثنائية، وحدات البيانات، وأنظمة العد والتحويل",
            bullets: [
              "تعمل الدوائر الإلكترونية بحالتين موثوقتين: <strong>0</strong> (Off/Low مثل 0 V) و<strong>1</strong> (On/High مثل 5 V أو 3.3 V).",
              "<strong>الوحدات:</strong> Bit (0 أو 1)، Nibble (4 بت)، Byte (8 بت)، Word (16 أو 32 أو 64 بت)، ثم KB = 1,024 بايت وMB وGB وTB وPB.",
              "<strong>التحويلات:</strong> ثنائي ← عشري بجمع قوى 2، عشري ← ثنائي بالقسمة المتكررة على 2، ثنائي ↔ ثماني بتجميع/توسيع 3 بت، ثنائي ↔ ست عشري بتجميع/توسيع 4 بت، وعشري ← ثماني/ست عشري بالقسمة على 8 أو 16."
            ]
          },
          {
            heading: "2.4 إلى 2.7 الحساب، المكمل الثنائي، العمليات على البتات، والبيانات غير الرقمية",
            bullets: [
              "<strong>المكمل الثنائي (Two's Complement):</strong> قلب البتات ثم إضافة 1؛ صفر واحد فقط، وتوحيد الجمع والطرح، والمدى <code class='inline-code'>-2^(n-1)</code> إلى <code class='inline-code'>2^(n-1)-1</code>، ويحدث <strong>Overflow</strong> عند جمع موجبين فينتج سالب أو جمع سالبين فينتج موجب.",
              "<strong>العمليات على البتات:</strong> AND (&)، OR (|)، XOR (^)، NOT (~)، والإزاحة <code class='inline-code'>&lt;&lt;</code> (ضرب في 2) و<code class='inline-code'>&gt;&gt;</code> (قسمة على 2).",
              "<strong>غير الرقمية:</strong> المحارف (ASCII 7 بت وUnicode: UTF-8، UTF-16، UTF-32)، الصور (Bitmap/Raster مثل 24-bit RGB وVector مثل SVG)، الصوت (Sampling مثل 44,100 Hz وQuantization مثل 16 بت)، والفيديو (إطارات fps ودقة وعمق لوني وضغط)."
            ]
          }
        ],
        quiz: [
          {
            q: "كم عدد البتات (Bits) في البايت (Byte) الواحد؟",
            options: ["4", "8", "16", "32"],
            ans: 1,
            exp: "البايت يساوي 8 بت."
          },
          {
            q: "ما قيمة العدد الثنائي 1010₂ في النظام العشري؟",
            options: ["8", "10", "12", "14"],
            ans: 1,
            exp: "1×8 + 0×4 + 1×2 + 0×1 = 10."
          },
          {
            q: "ما قيمة العدد الست عشري FF₁₆ في النظام العشري؟",
            options: ["15", "240", "255", "256"],
            ans: 2,
            exp: "15×16 + 15 = 255."
          },
          {
            q: "في تمثيل المكمل الثنائي لـ 8 بت، ماذا يساوي 1111 1111؟",
            options: ["255", "-1", "-127", "0"],
            ans: 1,
            exp: "يساوي -1 في المكمل الثنائي."
          },
          {
            q: "ناتج العملية 1100 XOR 1010 هو:",
            options: ["1000", "1110", "0110", "0100"],
            ans: 2,
            exp: "XOR يعطي 1 عند اختلاف البتين: 0110."
          },
          {
            q: "ناتج الإزاحة لليسار 0011 << 1 هو:",
            options: ["0001", "0110", "1001", "0010"],
            ans: 1,
            exp: "الضرب في 2 يحوّل 3 إلى 6 أي 0110."
          },
          {
            q: "أي ترميز يدعم العربية والصينية والرموز التعبيرية (Emoji)؟",
            options: ["ASCII", "EBCDIC", "Unicode", "Morse"],
            ans: 2,
            exp: "يدعم Unicode لغات ورموز العالم."
          },
          {
            q: "في نموذج RGB، اللون الأخضر النقي يُمثّل بـ:",
            options: ["(255, 0, 0)", "(0, 255, 0)", "(0, 0, 255)", "(255, 255, 255)"],
            ans: 1,
            exp: "اللون الأخضر النقي في (R,G,B) هو (0, 255, 0)."
          }
        ]
      },
      {
        id: 3,
        code: "Chapter 3",
        title: "الشبكات والإنترنت (Networks & Internet)",
        sections: [
          {
            heading: "3.1 إلى 3.5 الشبكات، أنواعها، المصطلحات، والتبديل والطوبولوجيا",
            bullets: [
              "<strong>الشبكة والأدوار:</strong> حاسبان أو أكثر متصلان سلكياً أو لاسلكياً لمشاركة البيانات والموارد؛ الخادم (Server) يقدم خدمات، والعميل (Client) متصل بالخادم، والحاسب المستقل (Standalone) غير متصل بأي شبكة.",
              "<strong>الأنواع:</strong> LAN، WLAN، WAN (الإنترنت أكبر WAN)، MAN، PAN، وSAN (تخزين على مستوى الكتل).",
              "<strong>المصطلحات والتبديل:</strong> عنوان IP، العقدة (Node)، Router (بين الشبكات)، Switch (داخل شبكة واحدة)، المنافذ (Ports)، وكابلات twisted pair وcoaxial وfiber optic؛ وأنواع التبديل: Circuit، Packet، وMessage.",
              "<strong>الطوبولوجيا:</strong> Bus (كابل رئيسي ونهايات terminators)، Star (جهاز مركزي hub/switch)، Ring (مسار دائري أحادي الاتجاه)، وMesh (اتصال شامل عالي الموثوقية والتكلفة)."
            ]
          },
          {
            heading: "3.6 و3.7 الإنترنت، الويب، والبريد الإلكتروني",
            bullets: [
              "<strong>الإنترنت والويب:</strong> الإنترنت شبكة عالمية، والويب مجموعة مواقع ويب مرتبطة بروابط تشعبية أنشأه Tim Berners-Lee عام 1989 وتعتمد على HTML (مع CSS وJavaScript). يتكون URL من معرف البروتوكول واسم المورد، وتنتهي النطاقات بـ gTLD مثل .com و.org و.edu و.gov و.mil و.int.",
              "<strong>البريد الإلكتروني:</strong> أرسله Ray Tomlinson أول مرة عام 1971. العنوان مثل <code class='inline-code'>support@computerhope.com</code> يتكون من alias ثم <code class='inline-code'>@</code> ثم domain/TLD. Webmail مثل Gmail وYahoo Mail وOutlook.com، وE-mail client مثل Mozilla Thunderbird وMicrosoft Outlook وeM Client."
            ]
          }
        ],
        quiz: [
          {
            q: "الحاسب غير المتصل بأي شبكة يُسمى:",
            options: ["Client", "Server", "Standalone computer", "Node"],
            ans: 2,
            exp: "يُسمى الحاسب غير المتصل بأي شبكة Standalone computer."
          },
          {
            q: "أكبر مثال على شبكة WAN هو:",
            options: ["LAN", "الإنترنت (Internet)", "PAN", "SAN"],
            ans: 1,
            exp: "الإنترنت أكبر مثال على WAN."
          },
          {
            q: "أي جهاز يرسل البيانات بين الشبكات المختلفة؟",
            options: ["Switch", "Hub", "Router", "Repeater"],
            ans: 2,
            exp: "يرسل Router المعلومات بين الشبكات."
          },
          {
            q: "نوع التبديل الذي يقسّم البيانات إلى حزم صغيرة مستقلة هو:",
            options: ["Circuit switching", "Message switching", "Packet switching", "Analog switching"],
            ans: 2,
            exp: "Packet switching يقسّم البيانات إلى حزم صغيرة مستقلة."
          },
          {
            q: "في طوبولوجيا النجمة (Star)، إذا تعطل الجهاز المركزي فإن:",
            options: ["جهازاً واحداً فقط يتوقف", "الشبكة بأكملها تتوقف", "لا يحدث شيء", "تتحول تلقائياً إلى حلقة"],
            ans: 1,
            exp: "تعطل الجهاز المركزي في النجمة يوقف الشبكة كاملة."
          },
          {
            q: "من أنشأ شبكة الويب العالمية (WWW) وفي أي عام؟",
            options: ["Ray Tomlinson عام 1971", "Tim Berners-Lee عام 1989", "Alan Turing عام 1989", "Bill Gates عام 1996"],
            ans: 1,
            exp: "أنشأ Tim Berners-Lee الويب عام 1989."
          },
          {
            q: "في العنوان support@computerhope.com، يُعد الجزء «support»:",
            options: ["Domain", "TLD", "Alias / user", "Protocol"],
            ans: 2,
            exp: "الجزء قبل @ هو alias/user."
          },
          {
            q: "أي مما يلي يُعد من عملاء البريد الإلكتروني (E-mail client)؟",
            options: ["Gmail", "Yahoo Mail", "Outlook.com", "Mozilla Thunderbird"],
            ans: 3,
            exp: "Mozilla Thunderbird برنامج عميل بريد إلكتروني."
          }
        ]
      },
      {
        id: 4,
        code: "Chapter 4",
        title: "الذكاء الاصطناعي (Artificial Intelligence)",
        sections: [
          {
            heading: "4.1 تعريف الذكاء الاصطناعي، اختبار تورينج، ولغات البرمجة",
            bullets: [
              "<strong>التعريف:</strong> فرع من العلم يساعد الآلات على حل مشكلات معقدة بأسلوب شبيه بالبشر عبر خوارزميات مستعارة من خصائص الذكاء البشري، ويمكن تناوله من منظور الذكاء والأعمال والبرمجة (الرمزية وحل المشكلات والبحث).",
              "<strong>اختبار تورينج:</strong> عدم القدرة على تمييز استجابات الحاسب عن البشر؛ ويحتاج الذكاء إلى معرفة (Knowledge).",
              "<strong>اللغات:</strong> LISP (خمسينيات القرن العشرين - List Processor - مع CLOS)، PROLOG (سبعينيات القرن العشرين - منطق الرتبة الأولى وتصريحية - مع L&O)، واللغات كائنية التوجه مثل Smalltalk وObjective C وC++."
            ]
          },
          {
            heading: "4.2 و4.3 أهمية الذكاء الاصطناعي وتطبيقاته",
            bullets: [
              "يقلل الجهد البشري بالأتمتة ويسرّع المهام بدقة في مجالات متعددة: الرعاية الصحية (NLP، MRI مع الرؤية الحاسوبية وCNNs، جراحة روبوتية، مراقبة صحية)، التجارة الإلكترونية (توصيات، روبوتات دردشة بـ NLP، كشف الاحتيال)، الروبوتات (رؤية حاسوبية وتعلّم آلي، Erica وSophia)، المالية، التعرف على الوجه (بصمة وجه وتعلّم عميق)، التسويق (Smart Compose)، ووسائل التواصل الاجتماعي (Instagram Explore، Facebook Deep Text، Twitter)."
            ]
          }
        ],
        quiz: [
          {
            q: "عدم القدرة على تمييز استجابات الحاسب عن استجابات البشر يُسمى:",
            options: ["The Halting Problem", "The Turing Test", "The AI Winter", "The Chinese Room"],
            ans: 1,
            exp: "يُسمى اختبار تورينج (The Turing Test)."
          },
          {
            q: "طُوّرت لغة LISP في:",
            options: ["الأربعينيات", "الخمسينيات", "السبعينيات", "التسعينيات"],
            ans: 1,
            exp: "طُوّرت LISP في خمسينيات القرن العشرين."
          },
          {
            q: "تعتمد لغة PROLOG على:",
            options: ["المنطق الكائني فقط", "منطق الرتبة الأولى (First-order logic)", "الجبر البولي فقط", "المنطق الضبابي فقط"],
            ans: 1,
            exp: "تعتمد PROLOG على منطق الرتبة الأولى."
          },
          {
            q: "يُعد CLOS امتداداً كائني التوجه للغة:",
            options: ["PROLOG", "LISP", "C++", "Java"],
            ans: 1,
            exp: "CLOS امتداد كائني التوجه لـ LISP."
          },
          {
            q: "في الرعاية الصحية، يُستخدم NLP لـ:",
            options: ["إجراء الجراحة", "تفريغ وتنظيم الملاحظات الطبية", "تصميم الروبوتات", "كشف الاحتيال المالي"],
            ans: 1,
            exp: "يُستخدم NLP لتفريغ الملاحظات الطبية."
          },
          {
            q: "تُفسّر صور الرنين المغناطيسي (MRI) عبر:",
            options: ["NLP فقط", "الرؤية الحاسوبية والشبكات العصبية الالتفافية (CNNs)", "SQL وHTML", "LISP وPROLOG فقط"],
            ans: 1,
            exp: "عبر الرؤية الحاسوبية وCNNs."
          },
          {
            q: "الروبوتان البشريان المذكوران في الفصل هما:",
            options: ["Erica وSophia", "Alexa وSiri", "Watson وDeep Blue", "Alpha وBeta"],
            ans: 0,
            exp: "Erica وSophia."
          },
          {
            q: "تستخدم Facebook تقنية تُسمى Deep Text لـ:",
            options: ["تشغيل الألعاب فقط", "فهم المناقشات والترجمة التلقائية للمنشورات", "تصنيع المعالجات", "إدارة الكابلات"],
            ans: 1,
            exp: "لفهم المناقشات والترجمة التلقائية."
          }
        ]
      },
      {
        id: 5,
        code: "Chapter 5",
        title: "فيروسات الحاسب (Computer Viruses)",
        sections: [
          {
            heading: "5.1 إلى 5.9 عمل الفيروس، انتشاره، أعراضه، الوقاية، أنواعه وفئاته، وإزالته",
            bullets: [
              "<strong>الفيروس:</strong> برنامج خبيث يتكاثر ذاتياً بنسخ نفسه إلى برامج أو ملفات تنفيذية أو مستندات؛ إما يبدأ فوراً أو يبقى كامناً حتى مُحفّز، وقد يغيّر شيفرته دينامياً (Polymorphic). ينتشر عبر المرفقات والتحميل والروابط والتطبيقات المشبوهة وUSB، ومن أعراضه النوافذ المنبثقة وتغير الصفحة الرئيسية والرسائل الجماعية والأعطال والبطء وتغير كلمات المرور.",
              "<strong>الأنواع والفئات:</strong> Boot sector virus، Web scripting virus، Browser hijacker، Resident/Memory resident virus، Direct action virus، Polymorphic virus، File infector virus، Multipartite virus، Macro virus (Word/Excel)، Trojan Horse (لا يتكاثر ذاتياً)، Worm (يتكاثر ذاتياً)، وRootkit virus.",
              "<strong>الإزالة:</strong> يدوياً أو ببرنامج مكافحة فيروسات (مثل خطة Norton الثلاثية: Norton Security Scan، Norton Power Eraser، وتحديث الحماية)."
            ]
          },
          {
            heading: "5.10 برامج مكافحة الفيروسات (Antivirus)",
            bullets: [
              "تكتشف وتمنع وتزيل البرمجيات الخبيثة عبر Specific وGeneric وHeuristic detection وتعزل أو تحذف الملفات المصابة، وقد تعتمد على تعريفات محلية أو سحابية (مثل Webroot). وتختلف الحلول المجانية عن المدفوعة، ومن أشهر 5 برامج مذكورة: Bitdefender، Norton، Panda، McAfee LiveSafe، وBullGuard."
            ]
          }
        ],
        quiz: [
          {
            q: "فيروس الحاسب هو برنامج خبيث يتميز بأنه:",
            options: ["مكون مادي", "يتكاثر ذاتياً بنسخ نفسه", "يحسّن أداء الجهاز", "يحمي الملفات تلقائياً"],
            ans: 1,
            exp: "يتكاثر ذاتياً بنسخ نفسه إلى برامج أو ملفات أو مستندات أخرى."
          },
          {
            q: "النوع الثاني من تشغيل الفيروس المذكور في الكتاب هو الفيروس الذي:",
            options: ["يتكاثر فوراً دون توقف", "يبقى كامناً حتى ينشّطه مُحفّز (trigger)", "يصلح أخطاء النظام", "يعمل في ROM فقط"],
            ans: 1,
            exp: "يبقى كامناً حتى ينشّطه مُحفّز عند تشغيل البرنامج المصاب."
          },
          {
            q: "أي مما يلي يُعد من علامات الإصابة بفيروس الحاسب؟",
            options: ["نوافذ منبثقة متكررة", "تغير الصفحة الرئيسية", "بطء غير معتاد في الأداء", "جميع ما سبق"],
            ans: 3,
            exp: "جميعها من علامات الإصابة المذكورة في الكتاب."
          },
          {
            q: "فيروس قطاع الإقلاع (Boot sector virus) يمكنه السيطرة عند:",
            options: ["فتح مستند نصي", "بدء تشغيل الحاسب (boot)", "إرسال بريد إلكتروني", "تغيير خلفية الشاشة"],
            ans: 1,
            exp: "يسيطر عند بدء تشغيل الحاسب إذا كان القرص أو الوسيط المصاب نشطاً أثناء الإقلاع."
          },
          {
            q: "ما الفرق الأساسي بين Trojan Horse وWorm؟",
            options: ["حصان طروادة يبدو مفيداً ولا يتكاثر ذاتياً بينما الدودة تتكاثر ذاتياً وتنتشر عبر الشبكات", "الدودة لا تنتشر أبداً", "حصان طروادة برنامج حماية", "لا يوجد فرق بينهما"],
            ans: 0,
            exp: "حصان طروادة يخفي ضرراً ولا يتكاثر ذاتياً، بينما تنتشر الدودة وتتكاثر ذاتياً."
          },
          {
            q: "أي طريقة كشف تبحث عن الفيروسات المجهولة عبر هياكل ملفات أو أنماط مشبوهة؟",
            options: ["Heuristic detection", "إعادة تسمية الملفات", "إطفاء الشاشة", "حذف المتصفح"],
            ans: 0,
            exp: "Heuristic detection تكتشف البرمجيات الخبيثة غير المعروفة عبر أنماط وهياكل مشبوهة."
          },
          {
            q: "من أشهر 5 برامج مكافحة فيروسات المذكورة في الفصل:",
            options: ["Bitdefender وNorton وPanda وMcAfee LiveSafe وBullGuard", "Word وExcel وPowerPoint وPaint وCalc", "HTML وCSS وJS وSQL وC++", "Router وSwitch وHub وModem وBridge"],
            ans: 0,
            exp: "هذه هي الخمسة برامج المذكورة في قسم Antivirus."
          },
          {
            q: "فيروس الماكرو (Macro virus) يستهدف غالباً:",
            options: ["برامج مثل Word وExcel التي تدعم الماكرو", "كابلات الشبكة فقط", "البطارية فقط", "لوحة المفاتيح فقط"],
            ans: 0,
            exp: "تستهدف فيروسات الماكرو المستندات والملفات التي تستخدم وحدات الماكرو."
          }
        ]
      }
    ];

    let currentChapterId = 1;
    let studentName = localStorage.getItem(STORAGE_KEY_STUDENT) || "";
    let scores = JSON.parse(localStorage.getItem(STORAGE_KEY_SCORES) || "{}");

    const regModal = document.getElementById("regModal");
    const regForm = document.getElementById("regForm");
    const fullNameInput = document.getElementById("fullName");
    const regError = document.getElementById("regError");
    const hdrName = document.getElementById("hdrName");
    const chapterNav = document.getElementById("chapterNav");
    const chapterView = document.getElementById("chapterView");
    const quizView = document.getElementById("quizView");
    const summaryCard = document.getElementById("summaryCard");

    function updateHeaderName() {
      hdrName.textContent = studentName || "—";
    }

    function openRegistration(prefill = "") {
      fullNameInput.value = prefill;
      regError.textContent = "";
      regModal.classList.remove("hidden");
      fullNameInput.focus();
    }

    function closeRegistration() {
      regModal.classList.add("hidden");
    }

    regForm.addEventListener("submit", (e) => {
      e.preventDefault();
      const val = fullNameInput.value.trim().replace(/\s+/g, " ");
      const parts = val.split(" ").filter(Boolean);
      if (parts.length < 2) {
        regError.textContent = "يرجى إدخال الاسم بشكل صحيح (الاسم ثلاثي أو ثنائي واضح).";
        return;
      }
      studentName = val;
      localStorage.setItem(STORAGE_KEY_STUDENT, studentName);
      updateHeaderName();
      closeRegistration();
      renderSummary();
    });

    document.getElementById("editStudentBtn").addEventListener("click", () => {
      openRegistration(studentName);
    });

    document.getElementById("toggleSummaryBtn").addEventListener("click", () => {
      const isHidden = summaryCard.style.display === "none";
      summaryCard.style.display = isHidden ? "block" : "none";
      if (isHidden) {
        renderSummary();
      }
    });

    function renderSummary() {
      let totalEarned = 0;
      let totalMax = 0;
      const itemsHtml = COURSE_DATA.map((ch) => {
        const maxQ = ch.quiz.length;
        totalMax += maxQ;
        const sc = scores[ch.id];
        if (typeof sc === "number") {
          totalEarned += sc;
        }
        return `
          <div class="summary-item">
            <strong>${ch.code}</strong>
            <div>${typeof sc === "number" ? `الدرجة: ${sc} / ${maxQ}` : `لم يُختبر بعد (${maxQ} أسئلة)`}</div>
          </div>
        `;
      }).join("");

      summaryCard.innerHTML = `
        <div class="chapter-header">
          <span class="chapter-tag">ملخص الأداء</span>
          <h2>ملخص درجات الطالب: ${studentName || "طالب"}</h2>
        </div>
        <p><strong>المجموع الكلي للدرجات المسجلة:</strong> ${totalEarned} من ${totalMax}</p>
        <div class="summary-grid">${itemsHtml}</div>
      `;
    }

    function renderNav() {
      chapterNav.innerHTML = COURSE_DATA.map((ch) => {
        const activeClass = ch.id === currentChapterId ? "active" : "";
        const sc = scores[ch.id];
        const pillText = typeof sc === "number" ? `${sc}/${ch.quiz.length}` : `${ch.quiz.length}Q`;
        return `
          <li>
            <button type="button" class="nav-btn ${activeClass}" data-id="${ch.id}">
              <span>${ch.code}</span>
              <span class="score-pill">${pillText}</span>
            </button>
          </li>
        `;
      }).join("");

      chapterNav.querySelectorAll(".nav-btn").forEach((btn) => {
        btn.addEventListener("click", () => {
          currentChapterId = Number(btn.dataset.id);
          renderChapterAndQuiz();
          renderNav();
        });
      });
    }

    function renderChapterAndQuiz() {
      const ch = COURSE_DATA.find((c) => c.id === currentChapterId) || COURSE_DATA[0];

      const sectionsHtml = ch.sections.map((sec) => {
        const bulletsHtml = sec.bullets
          ? `<ul class="clean-list">${sec.bullets.map((b) => `<li>${b}</li>`).join("")}</ul>`
          : "";

        const subBulletsHtml = sec.subBullets
          ? `<ul class="clean-list">${sec.subBullets.map((sb) => `<li>${sb}</li>`).join("")}</ul>`
          : "";

        let tableHtml = "";
        if (sec.table) {
          const ths = sec.table.headers.map((h) => `<th>${h}</th>`).join("");
          const trs = sec.table.rows
            .map((row) => `<tr>${row.map((cell) => `<td>${cell}</td>`).join("")}</tr>`)
            .join("");
          tableHtml = `
            <div class="table-wrap">
              <table>
                <thead><tr>${ths}</tr></thead>
                <tbody>${trs}</tbody>
              </table>
            </div>
          `;
        }

        return `
          <div class="section-block">
            <h3>${sec.heading}</h3>
            ${bulletsHtml}
            ${subBulletsHtml}
            ${tableHtml}
          </div>
        `;
      }).join("");

      chapterView.innerHTML = `
        <div class="chapter-header">
          <span class="chapter-tag">${ch.code}</span>
          <h2>${ch.title}</h2>
        </div>
        ${sectionsHtml}
      `;

      const prevScore = scores[ch.id];
      const questionsHtml = ch.quiz.map((q, idx) => {
        const optsHtml = q.options
          .map(
            (opt, oIdx) => `
              <label class="option-label">
                <input type="radio" name="q_${ch.id}_${idx}" value="${oIdx}" />
                <span>${opt}</span>
              </label>
            `
          )
          .join("");

        return `
          <div class="question-card">
            <div class="q-title">${idx + 1}. ${q.q}</div>
            <div class="options-list">${optsHtml}</div>
            <div class="feedback" id="fb_${ch.id}_${idx}"></div>
          </div>
        `;
      }).join("");

      quizView.innerHTML = `
        <div class="chapter-header">
          <span class="chapter-tag">اختبار الفصل</span>
          <h2>اختبار ${ch.code} (${ch.quiz.length} أسئلة)</h2>
        </div>
        <form id="quizForm_${ch.id}">
          ${questionsHtml}
          <div style="display: flex; flex-wrap: wrap; gap: 10px; margin-top: 12px;">
            <button type="submit" class="btn btn-primary">تصحيح الاختبار وحفظ النتيجة</button>
            <button type="button" class="btn btn-outline" id="resetQuizBtn_${ch.id}">إعادة تعيين الإجابات</button>
          </div>
        </form>
        <div class="quiz-result ${typeof prevScore === "number" ? "show" : ""}" id="quizResult_${ch.id}">
          ${
            typeof prevScore === "number"
              ? `<strong>النتيجة المحفوظة:</strong> ${prevScore} من ${ch.quiz.length}`
              : ""
          }
        </div>
      `;

      document.getElementById(`quizForm_${ch.id}`).addEventListener("submit", (e) => {
        e.preventDefault();
        let earned = 0;

        ch.quiz.forEach((q, idx) => {
          const checked = document.querySelector(`input[name="q_${ch.id}_${idx}"]:checked`);
          const fb = document.getElementById(`fb_${ch.id}_${idx}`);
          const chosen = checked ? Number(checked.value) : -1;

          if (chosen === q.ans) {
            earned++;
            fb.className = "feedback correct";
            fb.textContent = `إجابة صحيحة — ${q.exp}`;
          } else {
            fb.className = "feedback wrong";
            fb.textContent = `إجابة غير صحيحة. الإجابة الصحيحة هي (${q.options[q.ans]}) — ${q.exp}`;
          }
        });

        scores[ch.id] = earned;
        localStorage.setItem(STORAGE_KEY_SCORES, JSON.stringify(scores));

        const resBox = document.getElementById(`quizResult_${ch.id}`);
        resBox.className = "quiz-result show";
        resBox.innerHTML = `
          <strong>النتيجة:</strong> ${earned} من ${ch.quiz.length}
          (${Math.round((earned / ch.quiz.length) * 100)}%) — للطالب: ${studentName || "طالب"}
        `;

        renderNav();
        if (summaryCard.style.display !== "none") {
          renderSummary();
        }
      });

      document.getElementById(`resetQuizBtn_${ch.id}`).addEventListener("click", () => {
        renderChapterAndQuiz();
      });
    }

    updateHeaderName();
    if (!studentName) {
      openRegistration("");
    } else {
      closeRegistration();
    }
    renderNav();
    renderChapterAndQuiz();
  </script>
</body>
</html>
)HTML_EOF";

    const std::string fileName = "cs121_svnu_platform.html";
    std::ofstream out(fileName, std::ios::out | std::ios::binary);
    if (!out.is_open()) {
        std::cerr << "Error: Cannot create " << fileName << "\n";
        return 1;
    }

    // كتابة UTF-8 BOM لضمان ظهور الحروف العربية بشكل سليم في المتصفحات على Windows
    const unsigned char bom[3] = { 0xEF, 0xBB, 0xBF };
    out.write(reinterpret_cast<const char*>(bom), 3);
    out.write(htmlContent.data(), static_cast<std::streamsize>(htmlContent.size()));
    out.close();

    if (!out.good()) {
        std::cerr << "Error: Failed writing " << fileName << "\n";
        return 1;
    }

    std::cout << "Created " << fileName << " successfully.\n";

#ifdef _WIN32
    std::system("start \"\" cs121_svnu_platform.html");
#elif __APPLE__
    std::system("open cs121_svnu_platform.html");
#else
    std::system("xdg-open cs121_svnu_platform.html");
#endif

    return 0;
}
