<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title id="page-title">Tugas-UAS-Aplikom-Shalwa-Hanifah-Fitria — Tugas UAS Aplikasi Komputer</title>

  <!-- Load Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Google Fonts: Inter, Newsreader (Academic Serif), and JetBrains Mono -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link
    href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600&family=Newsreader:ital,opsz,wght@0,6..72,500;0,6..72,600;1,6..72,400&display=swap"
    rel="stylesheet"
  />

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', '-apple-system', 'BlinkMacSystemFont', 'sans-serif'],
            serif: ['Newsreader', 'Georgia', 'Cambria', 'serif'],
            mono: ['JetBrains Mono', 'ui-monospace', 'SFMono-Regular', 'monospace'],
          },
          colors: {
            gh: {
              bg: '#ffffff',
              subtle: '#f6f8fa',
              canvas: '#f0f3f6',
              border: '#d0d7de',
              borderSubtle: '#d8dee4',
              text: '#1f2328',
              muted: '#57606a',
              accent: '#0969da',
              accentHover: '#0550ae',
              accentBg: '#ddf4ff',
              success: '#1a7f37',
              successBg: '#dafbe1',
              doneBg: '#eff1f3',
            },
          },
        },
      },
    };
  </script>

  <style>
    /* Subtle academic paper & GitHub Primer styling refinements */
    body {
      background-color: #ffffff;
      color: #1f2328;
      -webkit-font-smoothing: antialiased;
    }

    .gh-card {
      background-color: #ffffff;
      border: 1px solid #d0d7de;
      border-radius: 6px;
    }

    .gh-card-header {
      background-color: #f6f8fa;
      border-bottom: 1px solid #d0d7de;
      border-top-left-radius: 6px;
      border-top-right-radius: 6px;
    }

    .ext-badge {
      font-family: 'JetBrains Mono', monospace;
      font-size: 0.75rem;
      line-height: 1.2;
      padding: 0.15rem 0.45rem;
      border-radius: 9999px;
      border: 1px solid #d0d7de;
      background-color: #f6f8fa;
      color: #1f2328;
      font-weight: 500;
      display: inline-flex;
      align-items: center;
      gap: 0.25rem;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col bg-white text-gh-text font-sans">

  <!-- Toast / Status Notification Banner (replaces alert()) -->
  <div
    id="status-toast"
    role="status"
    aria-live="polite"
    class="fixed bottom-4 right-4 z-50 hidden max-w-sm rounded-md border border-gh-border bg-gh-text text-white px-4 py-3 text-sm shadow-lg flex items-center justify-between gap-3 transition-all"
  >
    <span id="status-toast-text">Pesan status</span>
    <button
      type="button"
      onclick="hideToast()"
      class="text-gray-300 hover:text-white p-1 rounded focus:outline-none"
      aria-label="Tutup notifikasi"
    >
      ✕
    </button>
  </div>

  <!-- 1. Top Navigation / Repository Bar -->
  <header class="sticky top-0 z-30 bg-gh-subtle/95 backdrop-blur border-b border-gh-border">
    <div class="max-w-5xl mx-auto px-4 sm:px-6 py-3 flex flex-wrap items-center justify-between gap-3">
      <!-- Repository Title & Brand Mark -->
      <div class="flex items-center gap-2.5 min-w-0">
        <!-- Book / Repo SVG Icon -->
        <svg class="w-5 h-5 text-gh-muted shrink-0" viewBox="0 0 16 16" fill="currentColor" aria-hidden="true">
          <path d="M2 2.5A2.5 2.5 0 0 1 4.5 0h8.75a.75.75 0 0 1 .75.75v12.5a.75.75 0 0 1-.75.75h-2.5a.75.75 0 0 1 0-1.5h1.75v-2h-8a1 1 0 0 0-.714 1.7.75.75 0 1 1-1.072 1.05A2.495 2.495 0 0 1 2 11.5Zm10.5-1h-8a1 1 0 0 0-1 1v6.708A2.486 2.486 0 0 1 4.5 9h8ZM5 12.25a.25.25 0 0 1 .25-.25h3.5a.25.25 0 0 1 .25.25v3.25a.25.25 0 0 1-.4.2l-1.45-1.087a.249.249 0 0 0-.3 0L5.4 15.7a.25.25 0 0 1-.4-.2Z"></path>
        </svg>
        <span id="nav-repo-title" class="font-mono text-sm sm:text-base font-semibold text-gh-accent truncate">
          Tugas-UAS-Aplikom-Shalwa-Hanifah-Fitria
        </span>
        <span class="hidden sm:inline-flex items-center rounded-full border border-gh-border bg-white px-2 py-0.5 text-xs font-medium text-gh-muted">
          GitHub Pages
        </span>
      </div>

      <!-- Quick Controls: Edit Mode Toggle, Restore Shalwa Data, Export/Copy HTML & Markdown -->
      <div class="flex flex-wrap items-center gap-2">
        <button
          id="toggle-edit-btn"
          type="button"
          onclick="toggleEditMode()"
          class="inline-flex items-center gap-1.5 rounded-md border border-gh-border bg-white hover:bg-gh-canvas text-gh-text px-3 py-1.5 text-xs sm:text-sm font-medium transition cursor-pointer"
        >
          <svg id="edit-icon" class="w-4 h-4 text-gh-muted" viewBox="0 0 16 16" fill="currentColor" aria-hidden="true">
            <path d="M11.013 1.427a1.75 1.75 0 0 1 2.474 0l1.086 1.086a1.75 1.75 0 0 1 0 2.474l-8.61 8.61c-.21.21-.47.364-.756.445l-3.251.93a.75.75 0 0 1-.927-.928l.929-3.25c.081-.286.235-.547.445-.758l8.61-8.61Zm.176 4.823L9.75 4.81l-6.286 6.287a.253.253 0 0 0-.064.108l-.558 1.953 1.953-.558a.253.253 0 0 0 .108-.064Zm1.238-3.763a.25.25 0 0 0-.354 0L10.811 3.75l1.439 1.44 1.263-1.263a.25.25 0 0 0 0-.354Z"></path>
          </svg>
          <span id="toggle-edit-label">Mode Edit</span>
        </button>

        <button
          id="restore-shalwa-btn"
          type="button"
          onclick="restoreShalwaData()"
          class="inline-flex items-center gap-1.5 rounded-md border border-gh-border bg-white hover:bg-gh-canvas text-gh-text px-3 py-1.5 text-xs sm:text-sm font-medium transition cursor-pointer"
          title="Kembalikan identitas Shalwa Hanifah Fitria (NIM 25030630028, Matematika B) dan judul Tugas 2–8"
        >
          <span>Muat Ulang Data Shalwa</span>
        </button>

        <button
          type="button"
          onclick="openExportModal('markdown')"
          class="inline-flex items-center gap-1.5 rounded-md border border-gh-border bg-white hover:bg-gh-canvas text-gh-text px-3 py-1.5 text-xs sm:text-sm font-medium transition cursor-pointer"
          title="Salin atau unduh representasi README.md"
        >
          <svg class="w-4 h-4 text-gh-muted" viewBox="0 0 16 16" fill="currentColor" aria-hidden="true">
            <path d="M14.85 3c.63 0 1.15.52 1.14 1.15v7.7c0 .63-.51 1.15-1.15 1.15H1.15C.52 13 0 12.48 0 11.84V4.15C0 3.52.52 3 1.15 3ZM9 11V5H7L5.5 7 4 5H2v6h2V8l1.5 1.92L7 8v3Zm2.99.5L14.5 8H13V5h-2v3H9.5Z"></path>
          </svg>
          <span class="hidden md:inline">Ekspor</span> MD
        </button>

        <button
          type="button"
          onclick="openExportModal('html')"
          class="inline-flex items-center gap-1.5 rounded-md bg-gh-accent hover:bg-gh-accentHover text-white px-3 py-1.5 text-xs sm:text-sm font-medium transition cursor-pointer"
          title="Salin atau unduh kode HTML lengkap"
        >
          <svg class="w-4 h-4" viewBox="0 0 16 16" fill="currentColor" aria-hidden="true">
            <path d="m11.28 3.22 4.25 4.25a.75.75 0 0 1 0 1.06l-4.25 4.25a.749.749 0 0 1-1.275-.326.749.749 0 0 1 .215-.734L13.94 8l-3.72-3.72a.749.749 0 0 1 .326-1.275.749.749 0 0 1 .734.215Zm-6.56 0a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042L2.06 8l3.72 3.72a.749.749 0 0 1-.326 1.275.749.749 0 0 1-.734-.215L.47 8.53a.75.75 0 0 1 0-1.06Z"></path>
          </svg>
          <span>HTML</span>
        </button>
      </div>
    </div>

    <!-- Active Edit Mode Notice Bar -->
    <div id="edit-mode-banner" class="hidden bg-gh-accentBg border-t border-gh-accent/30">
      <div class="max-w-5xl mx-auto px-4 sm:px-6 py-2 flex flex-wrap items-center justify-between gap-2 text-xs sm:text-sm text-gh-text">
        <div class="flex items-center gap-2">
          <span class="inline-block w-2 h-2 rounded-full bg-gh-accent"></span>
          <span>
            <strong>Mode Edit Aktif:</strong> Perubahan identitas, judul tugas, dan tautan berkas tersimpan otomatis di browser (<code class="font-mono text-xs bg-white/80 px-1 py-0.5 rounded">localStorage</code>).
          </span>
        </div>
        <button
          type="button"
          onclick="resetAllData()"
          class="text-xs font-medium text-red-700 hover:underline px-2 py-1 rounded cursor-pointer"
        >
          Reset ke Data Shalwa
        </button>
      </div>
    </div>
  </header>

  <!-- Main Content Container -->
  <main class="flex-1 max-w-5xl w-full mx-auto px-4 sm:px-6 py-8 sm:py-10 space-y-10">

    <!-- 2. Main Academic Header & Student Identity Block -->
    <section aria-labelledby="main-heading" class="border-b border-gh-border pb-7">
      <div class="flex flex-col gap-4">
        <div class="inline-flex flex-wrap items-center gap-2 text-xs font-mono text-gh-muted">
          <span class="rounded-md bg-gh-subtle border border-gh-border px-2 py-1">
            Komputasi Matematika
          </span>
          <span class="rounded-md bg-gh-subtle border border-gh-border px-2 py-1">
            Euler Math Toolbox (EMT)
          </span>
          <span class="rounded-md bg-gh-successBg border border-gh-success/30 text-gh-success px-2 py-1 font-medium">
            Arsip UAS Praktikum
          </span>
        </div>

        <h1 id="main-heading" class="font-serif text-3xl sm:text-4xl lg:text-[2.65rem] font-semibold tracking-tight text-gh-text leading-tight">
          Tugas UAS Aplikasi Komputer
        </h1>

        <p class="text-sm sm:text-base text-gh-muted max-w-3xl leading-relaxed">
          Kumpulan portofolio praktikum mata kuliah Aplikasi Komputer berbasis <strong class="text-gh-text font-medium">Euler Math Toolbox (EMT)</strong>. Seluruh topik tersusun mulai dari penguasaan lingkungan komputasi, aljabar, visualisasi grafik dua dan tiga dimensi, geometri, kalkulus, hingga pengolahan data statistika melalui skrip notebook (<code class="font-mono text-xs bg-gh-subtle border border-gh-borderSubtle px-1.5 py-0.5 rounded">.en</code>), dokumen laporan (<code class="font-mono text-xs bg-gh-subtle border border-gh-borderSubtle px-1.5 py-0.5 rounded">.pdf</code>), dan tabel data (<code class="font-mono text-xs bg-gh-subtle border border-gh-borderSubtle px-1.5 py-0.5 rounded">.csv</code>).
        </p>

        <!-- Student Identity Card (View & Edit Modes) -->
        <div class="mt-2 gh-card p-4 sm:p-5 bg-gh-subtle/60">
          <!-- View Mode Identity -->
          <div id="identity-view" class="grid grid-cols-1 sm:grid-cols-3 gap-4">
            <div class="border-b sm:border-b-0 sm:border-r border-gh-borderSubtle pb-3 sm:pb-0 sm:pr-4">
              <div class="text-xs uppercase tracking-wider font-semibold text-gh-muted mb-1">Nama Mahasiswa</div>
              <div id="view-nama" class="text-sm sm:text-base font-semibold text-gh-text">Shalwa Hanifah Fitria</div>
            </div>
            <div class="border-b sm:border-b-0 sm:border-r border-gh-borderSubtle pb-3 sm:pb-0 sm:px-4">
              <div class="text-xs uppercase tracking-wider font-semibold text-gh-muted mb-1">NIM</div>
              <div id="view-nim" class="font-mono text-sm sm:text-base font-medium text-gh-text">25030630028</div>
            </div>
            <div class="sm:pl-4">
              <div class="text-xs uppercase tracking-wider font-semibold text-gh-muted mb-1">Kelas</div>
              <div id="view-kelas" class="text-sm sm:text-base font-medium text-gh-text">Matematika B</div>
            </div>
          </div>

          <!-- Edit Mode Identity Form -->
          <div id="identity-edit" class="hidden space-y-4">
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
              <div>
                <label for="input-nama" class="block text-xs font-semibold text-gh-muted uppercase tracking-wider mb-1.5">
                  Nama Mahasiswa
                </label>
                <input
                  id="input-nama"
                  type="text"
                  value="Shalwa Hanifah Fitria"
                  placeholder="Shalwa Hanifah Fitria"
                  oninput="handleIdentityInput()"
                  class="w-full rounded-md border border-gh-border bg-white px-3 py-2 text-sm text-gh-text focus:border-gh-accent focus:outline-none focus:ring-2 focus:ring-gh-accent/20"
                />
              </div>
              <div>
                <label for="input-nim" class="block text-xs font-semibold text-gh-muted uppercase tracking-wider mb-1.5">
                  NIM
                </label>
                <input
                  id="input-nim"
                  type="text"
                  value="25030630028"
                  placeholder="25030630028"
                  oninput="handleIdentityInput()"
                  class="w-full font-mono rounded-md border border-gh-border bg-white px-3 py-2 text-sm text-gh-text focus:border-gh-accent focus:outline-none focus:ring-2 focus:ring-gh-accent/20"
                />
              </div>
              <div>
                <label for="input-kelas" class="block text-xs font-semibold text-gh-muted uppercase tracking-wider mb-1.5">
                  Kelas
                </label>
                <input
                  id="input-kelas"
                  type="text"
                  value="Matematika B"
                  placeholder="Matematika B"
                  oninput="handleIdentityInput()"
                  class="w-full rounded-md border border-gh-border bg-white px-3 py-2 text-sm text-gh-text focus:border-gh-accent focus:outline-none focus:ring-2 focus:ring-gh-accent/20"
                />
              </div>
            </div>

            <div class="pt-2 border-t border-gh-borderSubtle flex flex-col sm:flex-row sm:items-center justify-between gap-3">
              <div class="flex-1">
                <label for="input-base-url" class="block text-xs font-medium text-gh-muted mb-1">
                  URL Dasar Repositori / GitHub Pages (opsional, untuk membantu menyusun tautan)
                </label>
                <input
                  id="input-base-url"
                  type="url"
                  value="https://shalwahanifahfitria.github.io/Tugas-UAS-Aplikom-Shalwa-Hanifah-Fitria/"
                  placeholder="https://shalwahanifahfitria.github.io/Tugas-UAS-Aplikom-Shalwa-Hanifah-Fitria/"
                  oninput="handleBaseUrlInput()"
                  class="w-full font-mono rounded-md border border-gh-border bg-white px-3 py-1.5 text-xs sm:text-sm text-gh-text focus:border-gh-accent focus:outline-none focus:ring-2 focus:ring-gh-accent/20"
                />
              </div>
              <div class="sm:pt-5">
                <button
                  type="button"
                  onclick="autoGenerateLinksFromBase()"
                  class="w-full sm:w-auto inline-flex items-center justify-center gap-1.5 rounded-md border border-gh-border bg-white hover:bg-gh-canvas text-gh-text px-3 py-1.5 text-xs sm:text-sm font-medium transition cursor-pointer"
                >
                  Terapkan Pola URL Otomatis
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 3. Section: Daftar Tugas Praktikum (Tugas 2 - Tugas 8) -->
    <section aria-labelledby="tasks-heading" class="space-y-4">
      <div class="flex flex-col md:flex-row md:items-end justify-between gap-4">
        <div class="space-y-1.5 max-w-2xl">
          <h2 id="tasks-heading" class="font-serif text-2xl sm:text-[1.7rem] font-semibold text-gh-text">
            Daftar Tugas Praktikum (Tugas 2 – Tugas 8)
          </h2>
          <p class="text-sm text-gh-muted leading-relaxed">
            Tiap modul praktikum memuat berkas notebook <strong class="text-gh-text font-medium">Euler Math Toolbox (<span class="font-mono text-xs">.en</span>)</strong> yang dipasangkan dengan <strong class="text-gh-text font-medium">Laporan PDF (<span class="font-mono text-xs">.pdf</span>)</strong> atau <strong class="text-gh-text font-medium">Dataset (<span class="font-mono text-xs">.csv</span>)</strong> pada modul statistika. Gunakan fitur pencarian untuk memfilter topik tertentu atau klik <em class="italic">Mode Edit</em> untuk memperbarui judul maupun tautan berkas.
          </p>
        </div>

        <!-- Search & Filter Bar -->
        <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-2 w-full md:w-auto">
          <div class="relative flex-1 sm:w-64">
            <svg class="w-4 h-4 text-gh-muted absolute left-3 top-1/2 -translate-y-1/2 pointer-events-none" viewBox="0 0 16 16" fill="currentColor" aria-hidden="true">
              <path d="M10.68 11.74a6 6 0 0 1-7.922-8.982 6 6 0 0 1 8.982 7.922l3.04 3.04a.749.749 0 0 1-.326 1.275.749.749 0 0 1-.734-.215ZM11.5 7a4.499 4.499 0 1 0-8.997 0A4.499 4.499 0 0 0 11.5 7Z"></path>
            </svg>
            <input
              id="task-search"
              type="search"
              placeholder="Cari tugas, topik, atau .en/.pdf..."
              oninput="renderTasks()"
              class="w-full rounded-md border border-gh-border bg-white pl-9 pr-3 py-1.5 text-sm text-gh-text placeholder:text-gh-muted/70 focus:border-gh-accent focus:outline-none focus:ring-2 focus:ring-gh-accent/20"
            />
          </div>
          <button
            id="clear-search-btn"
            type="button"
            onclick="clearSearch()"
            class="hidden rounded-md border border-gh-border bg-gh-subtle hover:bg-gh-canvas px-3 py-1.5 text-xs font-medium text-gh-muted cursor-pointer"
          >
            Reset
          </button>
        </div>
      </div>

      <!-- Tasks Container Card -->
      <div class="gh-card overflow-hidden">
        <div class="gh-card-header px-4 py-2.5 flex items-center justify-between text-xs text-gh-muted">
          <span class="font-medium text-gh-text">
            Rekapitulasi Praktikum EMT (<span id="visible-task-count">7</span> dari 7 tugas ditampilkan)
          </span>
          <span class="hidden sm:inline font-mono">Format: .en · .pdf · .csv</span>
        </div>

        <div id="tasks-list" class="divide-y divide-gh-borderSubtle">
          <!-- Hardcoded initial DOM rows for Tugas 2 - Tugas 8 so they are immediately visible -->
          <article class="p-4 sm:p-5 hover:bg-gh-subtle/50 transition">
            <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-4">
              <div class="space-y-1 min-w-0 flex-1">
                <div class="flex flex-wrap items-center gap-2">
                  <span class="font-mono text-xs font-semibold rounded bg-gh-canvas border border-gh-border px-2 py-0.5 text-gh-text">Tugas 2</span>
                  <h3 class="text-base font-semibold text-gh-text">Pengenalan EMT</h3>
                </div>
                <p class="text-xs sm:text-sm text-gh-muted leading-relaxed">Orientasi antarmuka Euler Math Toolbox, aturan penulisan perintah, deklarasi variabel, dan perhitungan numerik dasar.</p>
              </div>
              <div class="flex flex-wrap items-center gap-2 shrink-0">
                <a href="tugas-2/tugas-2.en" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 rounded-md border border-gh-border bg-white hover:bg-gh-canvas text-gh-text px-3 py-1.5 text-xs font-medium transition">
                  <span>File EMT</span><span class="font-mono text-[11px] text-gh-accent font-semibold">(.en)</span>
                </a>
                <a href="tugas-2/laporan-tugas-2.pdf" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 rounded-md border border-gh-border bg-white hover:bg-gh-canvas text-gh-text px-3 py-1.5 text-xs font-medium transition">
                  <span>Laporan PDF</span><span class="font-mono text-[11px] text-gh-muted font-semibold">(.pdf)</span>
                </a>
              </div>
            </div>
          </article>

          <article class="p-4 sm:p-5 hover:bg-gh-subtle/50 transition">
            <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-4">
              <div class="space-y-1 min-w-0 flex-1">
                <div class="flex flex-wrap items-center gap-2">
                  <span class="font-mono text-xs font-semibold rounded bg-gh-canvas border border-gh-border px-2 py-0.5 text-gh-text">Tugas 3</span>
                  <h3 class="text-base font-semibold text-gh-text">EMT Aljabar</h3>
                </div>
                <p class="text-xs sm:text-sm text-gh-muted leading-relaxed">Pengolahan ekspresi aljabar simbolik dan numerik, manipulasi polinomial, operasi matriks, sistem persamaan linear, serta penyelesaian persamaan.</p>
              </div>
              <div class="flex flex-wrap items-center gap-2 shrink-0">
                <a href="tugas-3/tugas-3.en" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 rounded-md border border-gh-border bg-white hover:bg-gh-canvas text-gh-text px-3 py-1.5 text-xs font-medium transition">
                  <span>File EMT</span><span class="font-mono text-[11px] text-gh-accent font-semibold">(.en)</span>
                </a>
                <a href="tugas-3/laporan-tugas-3.pdf" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 rounded-md border border-gh-border bg-white hover:bg-gh-canvas text-gh-text px-3 py-1.5 text-xs font-medium transition">
                  <span>Laporan PDF</span><span class="font-mono text-[11px] text-gh-muted font-semibold">(.pdf)</span>
                </a>
              </div>
            </div>
          </article>

          <article class="p-4 sm:p-5 hover:bg-gh-subtle/50 transition">
            <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-4">
              <div class="space-y-1 min-w-0 flex-1">
                <div class="flex flex-wrap items-center gap-2">
                  <span class="font-mono text-xs font-semibold rounded bg-gh-canvas border border-gh-border px-2 py-0.5 text-gh-text">Tugas 4</span>
                  <h3 class="text-base font-semibold text-gh-text">EMT Plot 2D</h3>
                </div>
                <p class="text-xs sm:text-sm text-gh-muted leading-relaxed">Penggambaran grafik fungsi dua dimensi, kurva parametrik dan koordinat kutub, serta pengaturan gaya garis, label, dan legenda plot.</p>
              </div>
              <div class="flex flex-wrap items-center gap-2 shrink-0">
                <a href="tugas-4/tugas-4.en" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 rounded-md border border-gh-border bg-white hover:bg-gh-canvas text-gh-text px-3 py-1.5 text-xs font-medium transition">
                  <span>File EMT</span><span class="font-mono text-[11px] text-gh-accent font-semibold">(.en)</span>
                </a>
                <a href="tugas-4/laporan-tugas-4.pdf" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 rounded-md border border-gh-border bg-white hover:bg-gh-canvas text-gh-text px-3 py-1.5 text-xs font-medium transition">
                  <span>Laporan PDF</span><span class="font-mono text-[11px] text-gh-muted font-semibold">(.pdf)</span>
                </a>
              </div>
            </div>
          </article>

          <article class="p-4 sm:p-5 hover:bg-gh-subtle/50 transition">
            <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-4">
              <div class="space-y-1 min-w-0 flex-1">
                <div class="flex flex-wrap items-center gap-2">
                  <span class="font-mono text-xs font-semibold rounded bg-gh-canvas border border-gh-border px-2 py-0.5 text-gh-text">Tugas 5</span>
                  <h3 class="text-base font-semibold text-gh-text">EMT Geometri</h3>
                </div>
                <p class="text-xs sm:text-sm text-gh-muted leading-relaxed">Pemodelan geometri Euclidean dan analitik meliputi titik, garis, sudut, segitiga, lingkaran, serta transformasi geometris di EMT.</p>
              </div>
              <div class="flex flex-wrap items-center gap-2 shrink-0">
                <a href="tugas-5/EMT4Geometri.en" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 rounded-md border border-gh-border bg-white hover:bg-gh-canvas text-gh-text px-3 py-1.5 text-xs font-medium transition">
                  <span>File EMT</span><span class="font-mono text-[11px] text-gh-accent font-semibold">(.en)</span>
                </a>
                <a href="tugas-5/laporan-EMT4Geometri.pdf" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 rounded-md border border-gh-border bg-white hover:bg-gh-canvas text-gh-text px-3 py-1.5 text-xs font-medium transition">
                  <span>Laporan PDF</span><span class="font-mono text-[11px] text-gh-muted font-semibold">(.pdf)</span>
                </a>
              </div>
            </div>
          </article>

          <article class="p-4 sm:p-5 hover:bg-gh-subtle/50 transition">
            <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-4">
              <div class="space-y-1 min-w-0 flex-1">
                <div class="flex flex-wrap items-center gap-2">
                  <span class="font-mono text-xs font-semibold rounded bg-gh-canvas border border-gh-border px-2 py-0.5 text-gh-text">Tugas 6</span>
                  <h3 class="text-base font-semibold text-gh-text">EMT Kalkulus</h3>
                </div>
                <p class="text-xs sm:text-sm text-gh-muted leading-relaxed">Eksplorasi limit fungsi, turunan, integral tentu maupun tak tentu, deret, serta penerapan kalkulus diferensial dan integral dalam EMT.</p>
              </div>
              <div class="flex flex-wrap items-center gap-2 shrink-0">
                <a href="tugas-6/EMT4Kalkulus.en" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 rounded-md border border-gh-border bg-white hover:bg-gh-canvas text-gh-text px-3 py-1.5 text-xs font-medium transition">
                  <span>File EMT</span><span class="font-mono text-[11px] text-gh-accent font-semibold">(.en)</span>
                </a>
                <a href="tugas-6/laporan-EMT4Kalkulus.pdf" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 rounded-md border border-gh-border bg-white hover:bg-gh-canvas text-gh-text px-3 py-1.5 text-xs font-medium transition">
                  <span>Laporan PDF</span><span class="font-mono text-[11px] text-gh-muted font-semibold">(.pdf)</span>
                </a>
              </div>
            </div>
          </article>

          <article class="p-4 sm:p-5 hover:bg-gh-subtle/50 transition">
            <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-4">
              <div class="space-y-1 min-w-0 flex-1">
                <div class="flex flex-wrap items-center gap-2">
                  <span class="font-mono text-xs font-semibold rounded bg-gh-canvas border border-gh-border px-2 py-0.5 text-gh-text">Tugas 7</span>
                  <h3 class="text-base font-semibold text-gh-text">EMT Plot 3D</h3>
                </div>
                <p class="text-xs sm:text-sm text-gh-muted leading-relaxed">Visualisasi permukaan tiga dimensi, tampilan wireframe dan shaded, peta kontur/mesh, serta penyesuaian sudut pandang spasial di EMT.</p>
              </div>
              <div class="flex flex-wrap items-center gap-2 shrink-0">
                <a href="tugas-7/EMT4Plot3D.en" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 rounded-md border border-gh-border bg-white hover:bg-gh-canvas text-gh-text px-3 py-1.5 text-xs font-medium transition">
                  <span>File EMT</span><span class="font-mono text-[11px] text-gh-accent font-semibold">(.en)</span>
                </a>
                <a href="tugas-7/laporan-EMT4Plot3D.pdf" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 rounded-md border border-gh-border bg-white hover:bg-gh-canvas text-gh-text px-3 py-1.5 text-xs font-medium transition">
                  <span>Laporan PDF</span><span class="font-mono text-[11px] text-gh-muted font-semibold">(.pdf)</span>
                </a>
              </div>
            </div>
          </article>

          <article class="p-4 sm:p-5 hover:bg-gh-subtle/50 transition">
            <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-4">
              <div class="space-y-1 min-w-0 flex-1">
                <div class="flex flex-wrap items-center gap-2">
                  <span class="font-mono text-xs font-semibold rounded bg-gh-canvas border border-gh-border px-2 py-0.5 text-gh-text">Tugas 8</span>
                  <h3 class="text-base font-semibold text-gh-text">EMT Statistika</h3>
                </div>
                <p class="text-xs sm:text-sm text-gh-muted leading-relaxed">Analisis statistika deskriptif, sebaran peluang, eksplorasi data, regresi dan pengujian hipotesis, dilengkapi berkas dataset pendukung (.csv).</p>
              </div>
              <div class="flex flex-wrap items-center gap-2 shrink-0">
                <a href="tugas-8/tugas-8-statistika.en" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 rounded-md border border-gh-border bg-white hover:bg-gh-canvas text-gh-text px-3 py-1.5 text-xs font-medium transition">
                  <span>File EMT</span><span class="font-mono text-[11px] text-gh-accent font-semibold">(.en)</span>
                </a>
                <a href="tugas-8/dataset-statistika.csv" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 rounded-md border border-gh-border bg-white hover:bg-gh-canvas text-gh-text px-3 py-1.5 text-xs font-medium transition">
                  <span>Dataset</span><span class="font-mono text-[11px] text-gh-muted font-semibold">(.csv)</span>
                </a>
              </div>
            </div>
          </article>
        </div>

        <div id="tasks-empty-state" class="hidden p-8 text-center">
          <p class="text-sm text-gh-muted">Tidak ada tugas praktikum yang cocok dengan kata kunci pencarian.</p>
          <button
            type="button"
            onclick="clearSearch()"
            class="mt-3 inline-flex items-center rounded-md border border-gh-border bg-white hover:bg-gh-subtle px-3 py-1.5 text-xs font-medium text-gh-text cursor-pointer"
          >
            Tampilkan Semua Tugas (Tugas 2 – Tugas 8)
          </button>
        </div>
      </div>
    </section>

    <!-- 4. Section: Berkas Tambahan & Arsip -->
    <section aria-labelledby="support-heading" class="space-y-4">
      <div class="space-y-1">
        <h2 id="support-heading" class="font-serif text-2xl sm:text-[1.7rem] font-semibold text-gh-text">
          Berkas Tambahan &amp; Arsip
        </h2>
        <p class="text-sm text-gh-muted">
          Naskah sumber penyusunan laporan, ringkasan dokumentasi repositori, serta paket arsip gambar hasil visualisasi EMT.
        </p>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
        <!-- Card A: Sumber LaTeX (.tex) & Markdown (.md) -->
        <div class="gh-card p-5 flex flex-col justify-between gap-4">
          <div class="space-y-2.5">
            <div class="flex items-center justify-between gap-2">
              <h3 class="text-base font-semibold text-gh-text">
                Naskah LaTeX (.tex) &amp; Catatan Markdown (.md)
              </h3>
              <div class="flex items-center gap-1.5">
                <span class="ext-badge">.tex</span>
                <span class="ext-badge">.md</span>
              </div>
            </div>
            <p class="text-sm text-gh-muted leading-relaxed">
              Disimpan pada direktori repositori sebagai bahan kompilasi dokumen ilmiah <code class="font-mono text-xs bg-gh-subtle border border-gh-borderSubtle px-1 py-0.5 rounded">.tex</code> dan panduan navigasi proyek pada <code class="font-mono text-xs bg-gh-subtle border border-gh-borderSubtle px-1 py-0.5 rounded">README.md</code>.
            </p>

            <!-- View links -->
            <div id="support-tex-md-view" class="pt-1 flex flex-wrap items-center gap-2">
              <a
                id="link-tex"
                href="#"
                target="_blank"
                rel="noopener noreferrer"
                class="inline-flex items-center gap-1.5 rounded-md border border-gh-border bg-gh-subtle hover:bg-gh-canvas text-gh-text px-3 py-1.5 text-xs font-medium transition"
              >
                <span>Buka Sumber LaTeX</span>
                <span class="font-mono text-[11px] text-gh-muted">(.tex)</span>
              </a>
              <a
                id="link-md"
                href="#"
                target="_blank"
                rel="noopener noreferrer"
                class="inline-flex items-center gap-1.5 rounded-md border border-gh-border bg-gh-subtle hover:bg-gh-canvas text-gh-text px-3 py-1.5 text-xs font-medium transition"
              >
                <span>Buka Markdown</span>
                <span class="font-mono text-[11px] text-gh-muted">(.md)</span>
              </a>
            </div>

            <!-- Edit inputs -->
            <div id="support-tex-md-edit" class="hidden pt-2 space-y-2 border-t border-gh-borderSubtle">
              <div>
                <label for="input-tex-url" class="block text-xs font-medium text-gh-muted mb-1">URL Sumber LaTeX (.tex)</label>
                <input
                  id="input-tex-url"
                  type="text"
                  oninput="updateSupportField('texUrl', this.value)"
                  class="w-full font-mono text-xs rounded-md border border-gh-border bg-white px-2.5 py-1.5 text-gh-text focus:border-gh-accent focus:outline-none"
                />
              </div>
              <div>
                <label for="input-md-url" class="block text-xs font-medium text-gh-muted mb-1">URL Dokumen Markdown (.md)</label>
                <input
                  id="input-md-url"
                  type="text"
                  oninput="updateSupportField('mdUrl', this.value)"
                  class="w-full font-mono text-xs rounded-md border border-gh-border bg-white px-2.5 py-1.5 text-gh-text focus:border-gh-accent focus:outline-none"
                />
              </div>
            </div>
          </div>

          <div class="pt-2 border-t border-gh-borderSubtle flex items-center justify-between text-xs text-gh-muted">
            <span>Repositori Utama</span>
            <button
              type="button"
              onclick="copySupportLinks()"
              class="text-gh-accent hover:underline font-medium cursor-pointer"
            >
              Salin Tautan
            </button>
          </div>
        </div>

        <!-- Card B: Arsip Gambar Plot EMT (.zip) -->
        <div class="gh-card p-5 flex flex-col justify-between gap-4">
          <div class="space-y-2.5">
            <div class="flex items-center justify-between gap-2">
              <h3 class="text-base font-semibold text-gh-text">
                Paket Visualisasi Plot EMT (.zip)
              </h3>
              <span class="ext-badge">.zip</span>
            </div>
            <p class="text-sm text-gh-muted leading-relaxed">
              Arsip terkompresi yang menghimpun hasil ekspor grafik dua dimensi, konstruksi geometris, kurva kalkulus, dan render permukaan tiga dimensi dari sesi praktikum EMT.
            </p>

            <!-- View download button -->
            <div id="support-zip-view" class="pt-1 flex flex-wrap items-center gap-2">
              <a
                id="link-zip"
                href="#"
                target="_blank"
                rel="noopener noreferrer"
                class="inline-flex items-center gap-2 rounded-md bg-gh-text hover:bg-gray-800 text-white px-3.5 py-1.5 text-xs font-medium transition"
              >
                <svg class="w-4 h-4" viewBox="0 0 16 16" fill="currentColor" aria-hidden="true">
                  <path d="M2.75 14A1.75 1.75 0 0 1 1 12.25v-2.5a.75.75 0 0 1 1.5 0v2.5c0 .138.112.25.25.25h10.5a.25.25 0 0 0 .25-.25v-2.5a.75.75 0 0 1 1.5 0v2.5A1.75 1.75 0 0 1 13.25 14Z"></path>
                  <path d="M7.25 7.689V2a.75.75 0 0 1 1.5 0v5.689l1.97-1.969a.749.749 0 1 1 1.06 1.06l-3.25 3.25a.749.749 0 0 1-1.06 0L4.22 6.78a.749.749 0 1 1 1.06-1.06l1.97 1.969Z"></path>
                </svg>
                <span>Unduh Arsip Gambar Plot EMT (.zip)</span>
              </a>
            </div>

            <!-- Edit zip input -->
            <div id="support-zip-edit" class="hidden pt-2 border-t border-gh-borderSubtle">
              <label for="input-zip-url" class="block text-xs font-medium text-gh-muted mb-1">URL Arsip Plot EMT (.zip)</label>
              <input
                id="input-zip-url"
                type="text"
                oninput="updateSupportField('zipUrl', this.value)"
                class="w-full font-mono text-xs rounded-md border border-gh-border bg-white px-2.5 py-1.5 text-gh-text focus:border-gh-accent focus:outline-none"
              />
            </div>
          </div>

          <div class="pt-2 border-t border-gh-borderSubtle flex items-center justify-between text-xs text-gh-muted">
            <span>Paket Visualisasi Plot</span>
            <button
              type="button"
              onclick="copyText(state.support.zipUrl, 'Tautan arsip .zip disalin')"
              class="text-gh-accent hover:underline font-medium cursor-pointer"
            >
              Salin URL .zip
            </button>
          </div>
        </div>
      </div>
    </section>
  </main>

  <!-- Clean Academic Footer -->
  <footer class="border-t border-gh-border bg-gh-subtle mt-12">
    <div class="max-w-5xl mx-auto px-4 sm:px-6 py-6 flex flex-col sm:flex-row items-center justify-between gap-3 text-xs text-gh-muted">
      <div class="flex flex-wrap items-center gap-2">
        <span class="font-semibold text-gh-text">Portofolio UAS Aplikasi Komputer</span>
        <span>·</span>
        <span>Praktikum Euler Math Toolbox (EMT)</span>
      </div>
      <div class="font-mono text-[11px]" id="footer-repo-slug">
        Tugas-UAS-Aplikom-Shalwa-Hanifah-Fitria
      </div>
    </div>
  </footer>

  <!-- Export Modal (HTML / Markdown) -->
  <div
    id="export-modal"
    class="fixed inset-0 z-50 hidden bg-black/40 backdrop-blur-[1px] flex items-center justify-center p-4"
    role="dialog"
    aria-modal="true"
    aria-labelledby="export-modal-title"
  >
    <div class="gh-card w-full max-w-2xl overflow-hidden shadow-xl">
      <div class="gh-card-header px-4 py-3 flex items-center justify-between">
        <h3 id="export-modal-title" class="text-sm font-semibold text-gh-text">
          Ekspor Kode
        </h3>
        <button
          type="button"
          onclick="closeExportModal()"
          class="text-gh-muted hover:text-gh-text p-1 rounded cursor-pointer"
          aria-label="Tutup modal ekspor"
        >
          ✕
        </button>
      </div>
      <div class="p-4 space-y-3">
        <p id="export-modal-desc" class="text-xs text-gh-muted">
          Salin atau unduh berkas yang sudah disesuaikan dengan identitas dan tautan tugas Anda.
        </p>
        <textarea
          id="export-textarea"
          readonly
          rows="12"
          class="w-full font-mono text-xs rounded-md border border-gh-border bg-gh-subtle p-3 text-gh-text focus:outline-none"
        ></textarea>
        <div class="flex flex-wrap items-center justify-end gap-2 pt-1">
          <button
            type="button"
            onclick="downloadExportedFile()"
            class="inline-flex items-center gap-1.5 rounded-md border border-gh-border bg-white hover:bg-gh-canvas text-gh-text px-3 py-1.5 text-xs font-medium cursor-pointer"
          >
            Unduh Berkas
          </button>
          <button
            type="button"
            onclick="copyExportedContent()"
            class="inline-flex items-center gap-1.5 rounded-md bg-gh-accent hover:bg-gh-accentHover text-white px-3.5 py-1.5 text-xs font-medium cursor-pointer"
          >
            Salin ke Clipboard
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- Application Logic -->
  <script>
    const STORAGE_KEY = 'tugas_uas_aplikom_shalwa_25030630028_v3';

    // Default data structure for Shalwa Hanifah Fitria (Tugas 2 - Tugas 8)
    const DEFAULT_STATE = {
      identity: {
        nama: 'Shalwa Hanifah Fitria',
        nim: '25030630028',
        kelas: 'Matematika B',
        baseUrl: 'https://shalwahanifahfitria.github.io/Tugas-UAS-Aplikom-Shalwa-Hanifah-Fitria/'
      },
      tasks: [
        {
          id: 'tugas-2',
          number: 'Tugas 2',
          title: 'Pengenalan EMT',
          description: 'Orientasi antarmuka Euler Math Toolbox, aturan penulisan perintah, deklarasi variabel, dan perhitungan numerik dasar.',
          primaryType: 'pdf', // 'pdf' or 'csv'
          enUrl: 'tugas-2/tugas-2.en',
          secondaryUrl: 'tugas-2/laporan-tugas-2.pdf'
        },
        {
          id: 'tugas-3',
          number: 'Tugas 3',
          title: 'EMT Aljabar',
          description: 'Pengolahan ekspresi aljabar simbolik dan numerik, manipulasi polinomial, operasi matriks, sistem persamaan linear, serta penyelesaian persamaan.',
          primaryType: 'pdf',
          enUrl: 'tugas-3/tugas-3.en',
          secondaryUrl: 'tugas-3/laporan-tugas-3.pdf'
        },
        {
          id: 'tugas-4',
          number: 'Tugas 4',
          title: 'EMT Plot 2D',
          description: 'Penggambaran grafik fungsi dua dimensi, kurva parametrik dan koordinat kutub, serta pengaturan gaya garis, label, dan legenda plot.',
          primaryType: 'pdf',
          enUrl: 'tugas-4/tugas-4.en',
          secondaryUrl: 'tugas-4/laporan-tugas-4.pdf'
        },
        {
          id: 'tugas-5',
          number: 'Tugas 5',
          title: 'EMT Geometri',
          description: 'Pemodelan geometri Euclidean dan analitik meliputi titik, garis, sudut, segitiga, lingkaran, serta transformasi geometris di EMT.',
          primaryType: 'pdf',
          enUrl: 'tugas-5/EMT4Geometri.en',
          secondaryUrl: 'tugas-5/laporan-EMT4Geometri.pdf'
        },
        {
          id: 'tugas-6',
          number: 'Tugas 6',
          title: 'EMT Kalkulus',
          description: 'Eksplorasi limit fungsi, turunan, integral tentu maupun tak tentu, deret, serta penerapan kalkulus diferensial dan integral dalam EMT.',
          primaryType: 'pdf',
          enUrl: 'tugas-6/EMT4Kalkulus.en',
          secondaryUrl: 'tugas-6/laporan-EMT4Kalkulus.pdf'
        },
        {
          id: 'tugas-7',
          number: 'Tugas 7',
          title: 'EMT Plot 3D',
          description: 'Visualisasi permukaan tiga dimensi, tampilan wireframe dan shaded, peta kontur/mesh, serta penyesuaian sudut pandang spasial di EMT.',
          primaryType: 'pdf',
          enUrl: 'tugas-7/EMT4Plot3D.en',
          secondaryUrl: 'tugas-7/laporan-EMT4Plot3D.pdf'
        },
        {
          id: 'tugas-8',
          number: 'Tugas 8',
          title: 'EMT Statistika',
          description: 'Analisis statistika deskriptif, sebaran peluang, eksplorasi data, regresi dan pengujian hipotesis, dilengkapi berkas dataset pendukung (.csv).',
          primaryType: 'csv',
          enUrl: 'tugas-8/tugas-8-statistika.en',
          secondaryUrl: 'tugas-8/dataset-statistika.csv'
        }
      ],
    // Safely load persisted state from localStorage while enforcing Shalwa's defaults if empty/placeholder
    function loadState() {
      const fallback = JSON.parse(JSON.stringify(DEFAULT_STATE));
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return fallback;
        const parsed = JSON.parse(raw);

        const rawIdentity = parsed.identity || {};
        const mergedIdentity = {
          nama: String(rawIdentity.nama || '').trim() && String(rawIdentity.nama || '').trim() !== '[Nama Mahasiswa]'
            ? String(rawIdentity.nama).trim()
            : fallback.identity.nama,
          nim: String(rawIdentity.nim || '').trim() && String(rawIdentity.nim || '').trim() !== '[NIM]'
            ? String(rawIdentity.nim).trim()
            : fallback.identity.nim,
          kelas: String(rawIdentity.kelas || '').trim() && String(rawIdentity.kelas || '').trim() !== '[Kelas]'
            ? String(rawIdentity.kelas).trim()
            : fallback.identity.kelas,
          baseUrl: String(rawIdentity.baseUrl || '').trim() || fallback.identity.baseUrl
        };

        const rawTasks = Array.isArray(parsed.tasks) ? parsed.tasks : [];
        const mergedTasks = fallback.tasks.map((defTask, idx) => {
          const savedTask = rawTasks.find((item) => item && item.id === defTask.id) || rawTasks[idx] || {};
          const cleanTitle = String(savedTask.title || '').trim();
          const cleanDesc = String(savedTask.description || '').trim();
          return {
            ...defTask,
            title: cleanTitle && !/^\[Judul Tugas \d+\]$/.test(cleanTitle) ? cleanTitle : defTask.title,
            description: cleanDesc || defTask.description,
            enUrl: String(savedTask.enUrl || '').trim() || defTask.enUrl,
            secondaryUrl: String(savedTask.secondaryUrl || '').trim() || defTask.secondaryUrl
          };
        });

        const rawSupport = parsed.support || {};
        const mergedSupport = {
          texUrl: String(rawSupport.texUrl || '').trim() || fallback.support.texUrl,
          mdUrl: String(rawSupport.mdUrl || '').trim() || fallback.support.mdUrl,
          zipUrl: String(rawSupport.zipUrl || '').trim() || fallback.support.zipUrl
        };

        return {
          identity: mergedIdentity,
          tasks: mergedTasks,
          support: mergedSupport
        };
      } catch (err) {
        console.warn('Gagal memuat data dari localStorage, menggunakan data Shalwa:', err);
        return fallback;
      }
    }
    // Restore Shalwa's default identity and assignment titles with one click
    function restoreShalwaData() {
      state = JSON.parse(JSON.stringify(DEFAULT_STATE));
      saveState();
      renderIdentity();
      renderTasks();
      renderSupport();
      showToast('Data Shalwa Hanifah Fitria (25030630028) & Tugas 2–8 dimuat ulang');
    }

    // Reset all customizations back to Shalwa's defaults
    function resetAllData() {
      restoreShalwaData();
    }
    }

    // Show non-blocking notification toast
    function showToast(message) {
      const toast = document.getElementById('status-toast');
      const textEl = document.getElementById('status-toast-text');
      textEl.textContent = message;
      toast.classList.remove('hidden');

      if (toastTimeout) clearTimeout(toastTimeout);
      toastTimeout = setTimeout(() => {
        hideToast();
      }, 3000);
    }

    function hideToast() {
      const toast = document.getElementById('status-toast');
      toast.classList.add('hidden');
    }

    // Copy text reliably inside iframes and standard browsers
    function copyText(text, successMsg = 'Tersalin ke clipboard') {
      if (!text) {
        showToast('Tautan masih kosong');
        return;
      }

      if (navigator.clipboard && window.isSecureContext) {
        navigator.clipboard.writeText(text).then(
          () => showToast(successMsg),
          () => fallbackCopy(text, successMsg)
        );
      } else {
        fallbackCopy(text, successMsg);
      }
    }

    function fallbackCopy(text, successMsg) {
      try {
        const helper = document.createElement('textarea');
        helper.value = text;
        helper.setAttribute('readonly', '');
        helper.style.position = 'fixed';
        helper.style.left = '-9999px';
        document.body.appendChild(helper);
        helper.select();
        document.execCommand('copy');
        document.body.removeChild(helper);
        showToast(successMsg);
      } catch (err) {
        showToast('Gagal menyalin teks');
      }
    }

    // Build clean repository title: Tugas-UAS-Aplikom-[Nama]
    function getRepoTitle() {
      const rawNama = (state.identity.nama || '').trim();
      if (!rawNama || rawNama === '[Nama Mahasiswa]') {
        return 'Tugas-UAS-Aplikom-[Nama]';
      }
      // Remove bracket markers if user typed [Budi], sanitize spaces cleanly
      const cleanName = rawNama.replace(/^\[|\]$/g, '').trim().replace(/\s+/g, '-');
      return `Tugas-UAS-Aplikom-${cleanName}`;
    }

    // Toggle Edit Mode
    function toggleEditMode() {
      isEditMode = !isEditMode;
      syncEditModeUI();
      showToast(isEditMode ? 'Mode Edit diaktifkan' : 'Perubahan disimpan');
    }

    function syncEditModeUI() {
      const btn = document.getElementById('toggle-edit-btn');
      const label = document.getElementById('toggle-edit-label');
      const banner = document.getElementById('edit-mode-banner');
      const idView = document.getElementById('identity-view');
      const idEdit = document.getElementById('identity-edit');
      const texMdView = document.getElementById('support-tex-md-view');
      const texMdEdit = document.getElementById('support-tex-md-edit');
      const zipView = document.getElementById('support-zip-view');
      const zipEdit = document.getElementById('support-zip-edit');

      if (isEditMode) {
        btn.classList.add('border-gh-accent', 'bg-gh-accentBg', 'text-gh-accent');
        label.textContent = 'Selesai Edit';
        banner.classList.remove('hidden');
        idView.classList.add('hidden');
        idEdit.classList.remove('hidden');
        texMdView.classList.add('hidden');
        texMdEdit.classList.remove('hidden');
        zipView.classList.add('hidden');
        zipEdit.classList.remove('hidden');
      } else {
        btn.classList.remove('border-gh-accent', 'bg-gh-accentBg', 'text-gh-accent');
        label.textContent = 'Mode Edit';
        banner.classList.add('hidden');
        idView.classList.remove('hidden');
        idEdit.classList.add('hidden');
        texMdView.classList.remove('hidden');
        texMdEdit.classList.add('hidden');
        zipView.classList.remove('hidden');
        zipEdit.classList.add('hidden');
      }

      renderIdentity();
      renderTasks();
      renderSupport();
    }

    // Identity input handlers
    function handleIdentityInput() {
      state.identity.nama = document.getElementById('input-nama').value;
      state.identity.nim = document.getElementById('input-nim').value;
      state.identity.kelas = document.getElementById('input-kelas').value;
      saveState();
      renderIdentity();
    }

    function handleBaseUrlInput() {
      state.identity.baseUrl = document.getElementById('input-base-url').value.trim();
      saveState();
    }

    // Optional helper to apply base URL pattern to tasks & support files
    function autoGenerateLinksFromBase() {
      const rawBase = (state.identity.baseUrl || '').trim();
      if (!rawBase) {
        showToast('Masukkan URL Dasar terlebih dahulu');
        return;
      }
      const base = rawBase.endsWith('/') ? rawBase : `${rawBase}/`;

      state.tasks = state.tasks.map((task, idx) => {
        const slug = task.id; // tugas-2 .. tugas-8
        const ext2 = task.primaryType === 'csv' ? 'csv' : 'pdf';
        const name2 = task.primaryType === 'csv' ? `dataset-${slug}` : `laporan-${slug}`;
        return {
          ...task,
          enUrl: `${base}${slug}/${slug}.en`,
          secondaryUrl: `${base}${slug}/${name2}.${ext2}`
        };
      });

      state.support = {
        texUrl: `${base}sumber/laporan-uas-aplikom.tex`,
        mdUrl: `${base}README.md`,
        zipUrl: `${base}arsip/plot-emt.zip`
      };

      saveState();
      renderTasks();
      renderSupport();
      showToast('Pola tautan diperbarui berdasarkan URL Dasar');
    }

    function renderIdentity() {
      const repoTitle = getRepoTitle();
      document.getElementById('nav-repo-title').textContent = repoTitle;
      document.getElementById('footer-repo-slug').textContent = repoTitle;
      document.getElementById('page-title').textContent = `${repoTitle} — Tugas UAS Aplikasi Komputer`;

      const displayNama = (state.identity.nama || '').trim() || '[Nama Mahasiswa]';
      const displayNim = (state.identity.nim || '').trim() || '[NIM]';
      const displayKelas = (state.identity.kelas || '').trim() || '[Kelas]';

      document.getElementById('view-nama').textContent = displayNama;
      document.getElementById('view-nim').textContent = displayNim;
      document.getElementById('view-kelas').textContent = displayKelas;

      document.getElementById('input-nama').value = state.identity.nama;
      document.getElementById('input-nim').value = state.identity.nim;
      document.getElementById('input-kelas').value = state.identity.kelas;
      document.getElementById('input-base-url').value = state.identity.baseUrl || '';
    }

    // Escape HTML safely for dynamic rendering
    function escapeHtml(str) {
      return String(str ?? '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;');
    }

    // Render Tasks 2 - 8
    function renderTasks() {
      const container = document.getElementById('tasks-list');
      const emptyEl = document.getElementById('tasks-empty-state');
      const countEl = document.getElementById('visible-task-count');
      const clearBtn = document.getElementById('clear-search-btn');
      const query = (document.getElementById('task-search')?.value || '').trim().toLowerCase();

      clearBtn.classList.toggle('hidden', !query);

      const filtered = state.tasks.filter((task) => {
        if (!query) return true;
        const secLabel = task.primaryType === 'csv' ? 'dataset .csv' : 'laporan pdf .pdf';
        const hay = `${task.number} ${task.title} ${task.description} file emt .en ${secLabel}`.toLowerCase();
        return hay.includes(query);
      });

      countEl.textContent = String(filtered.length);

      if (filtered.length === 0) {
        container.innerHTML = '';
        emptyEl.classList.remove('hidden');
        return;
      }

      emptyEl.classList.add('hidden');

      container.innerHTML = filtered.map((task) => {
        const realIndex = state.tasks.findIndex((t) => t.id === task.id);
        const isCsv = task.primaryType === 'csv';
        const secBadgeText = isCsv ? 'Dataset (.csv)' : 'Laporan PDF';
        const secExtCode = isCsv ? '.csv' : '.pdf';

        if (!isEditMode) {
          return `
            <article class="p-4 sm:p-5 hover:bg-gh-subtle/50 transition">
              <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-4">
                <div class="space-y-1 min-w-0 flex-1">
                  <div class="flex flex-wrap items-center gap-2">
                    <span class="font-mono text-xs font-semibold rounded bg-gh-canvas border border-gh-border px-2 py-0.5 text-gh-text">
                      ${escapeHtml(task.number)}
                    </span>
                    <h3 class="text-base font-semibold text-gh-text">
                      ${escapeHtml(task.title)}
                    </h3>
                  </div>
                  <p class="text-xs sm:text-sm text-gh-muted leading-relaxed">
                    ${escapeHtml(task.description)}
                  </p>
                </div>

                <!-- File Action Links & Format Badges -->
                <div class="flex flex-wrap items-center gap-2 shrink-0">
                  <a
                    href="${escapeHtml(task.enUrl || '#')}"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="inline-flex items-center gap-1.5 rounded-md border border-gh-border bg-white hover:bg-gh-canvas text-gh-text px-3 py-1.5 text-xs font-medium transition"
                    title="Buka berkas Euler Math Toolbox (${escapeHtml(task.enUrl)})"
                  >
                    <span>File EMT</span>
                    <span class="font-mono text-[11px] text-gh-accent font-semibold">(.en)</span>
                  </a>

                  <a
                    href="${escapeHtml(task.secondaryUrl || '#')}"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="inline-flex items-center gap-1.5 rounded-md border border-gh-border bg-white hover:bg-gh-canvas text-gh-text px-3 py-1.5 text-xs font-medium transition"
                    title="Buka ${escapeHtml(secBadgeText)} (${escapeHtml(task.secondaryUrl)})"
                  >
                    <span>${escapeHtml(isCsv ? 'Dataset' : 'Laporan PDF')}</span>
                    <span class="font-mono text-[11px] text-gh-muted font-semibold">(${escapeHtml(secExtCode)})</span>
                  </a>

                  <button
                    type="button"
                    onclick="copyTaskBundle(${realIndex})"
                    class="inline-flex items-center justify-center rounded-md border border-transparent hover:border-gh-border hover:bg-gh-canvas text-gh-muted hover:text-gh-text p-1.5 text-xs transition cursor-pointer"
                    title="Salin tautan ${escapeHtml(task.number)}"
                    aria-label="Salin tautan ${escapeHtml(task.number)}"
                  >
                    <svg class="w-4 h-4" viewBox="0 0 16 16" fill="currentColor" aria-hidden="true">
                      <path d="M0 6.75C0 5.784.784 5 1.75 5h1.5a.75.75 0 0 1 0 1.5h-1.5a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-1.5a.75.75 0 0 1 1.5 0v1.5A1.75 1.75 0 0 1 9.25 16h-7.5A1.75 1.75 0 0 1 0 14.25Z"></path>
                      <path d="M5 1.75C5 .784 5.784 0 6.75 0h7.5C15.216 0 16 .784 16 1.75v7.5A1.75 1.75 0 0 1 14.25 11h-7.5A1.75 1.75 0 0 1 5 9.25Zm1.75-.25a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-7.5a.25.25 0 0 0-.25-.25Z"></path>
                    </svg>
                  </button>
                </div>
              </div>
            </article>
          `;
        }

        // Edit Mode Row for each task
        return `
          <article class="p-4 sm:p-5 bg-gh-subtle/40 space-y-3">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <span class="font-mono text-xs font-semibold rounded bg-gh-accentBg border border-gh-accent/30 px-2.5 py-0.5 text-gh-accent">
                ${escapeHtml(task.number)}
              </span>
              <span class="text-xs text-gh-muted font-mono">
                Format kedua: ${escapeHtml(secExtCode)}
              </span>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-medium text-gh-muted mb-1">Judul Tugas</label>
                <input
                  type="text"
                  value="${escapeHtml(task.title)}"
                  oninput="updateTaskField(${realIndex}, 'title', this.value)"
                  class="w-full rounded-md border border-gh-border bg-white px-3 py-1.5 text-sm text-gh-text focus:border-gh-accent focus:outline-none"
                />
              </div>
              <div>
                <label class="block text-xs font-medium text-gh-muted mb-1">Deskripsi Singkat</label>
                <input
                  type="text"
                  value="${escapeHtml(task.description)}"
                  oninput="updateTaskField(${realIndex}, 'description', this.value)"
                  class="w-full rounded-md border border-gh-border bg-white px-3 py-1.5 text-sm text-gh-text focus:border-gh-accent focus:outline-none"
                />
              </div>
              <div>
                <label class="block text-xs font-medium text-gh-muted mb-1">URL File EMT (.en)</label>
                <input
                  type="text"
                  value="${escapeHtml(task.enUrl)}"
                  oninput="updateTaskField(${realIndex}, 'enUrl', this.value)"
                  class="w-full font-mono text-xs rounded-md border border-gh-border bg-white px-3 py-1.5 text-gh-text focus:border-gh-accent focus:outline-none"
                />
              </div>
              <div>
                <label class="block text-xs font-medium text-gh-muted mb-1">URL ${escapeHtml(secBadgeText)}</label>
                <input
                  type="text"
                  value="${escapeHtml(task.secondaryUrl)}"
                  oninput="updateTaskField(${realIndex}, 'secondaryUrl', this.value)"
                  class="w-full font-mono text-xs rounded-md border border-gh-border bg-white px-3 py-1.5 text-gh-text focus:border-gh-accent focus:outline-none"
                />
              </div>
            </div>
          </article>
        `;
      }).join('');
    }

    function updateTaskField(index, field, value) {
      if (!state.tasks[index]) return;
      state.tasks[index][field] = value;
      saveState();
    }

    function copyTaskBundle(index) {
      const task = state.tasks[index];
      if (!task) return;
      const secLabel = task.primaryType === 'csv' ? 'Dataset (.csv)' : 'Laporan PDF (.pdf)';
      const summary = `${task.number} — ${task.title}\nFile EMT (.en): ${task.enUrl}\n${secLabel}: ${task.secondaryUrl}`;
      copyText(summary, `Tautan ${task.number} disalin`);
    }

    function clearSearch() {
      const input = document.getElementById('task-search');
      input.value = '';
      renderTasks();
      input.focus();
    }

    // Supporting files render & handlers
    function renderSupport() {
      document.getElementById('link-tex').href = state.support.texUrl || '#';
      document.getElementById('link-md').href = state.support.mdUrl || '#';
      document.getElementById('link-zip').href = state.support.zipUrl || '#';

      document.getElementById('input-tex-url').value = state.support.texUrl || '';
      document.getElementById('input-md-url').value = state.support.mdUrl || '';
      document.getElementById('input-zip-url').value = state.support.zipUrl || '';
    }

    function updateSupportField(field, value) {
      state.support[field] = value;
      saveState();
      renderSupport();
    }

    function copySupportLinks() {
      const text = `Sumber LaTeX (.tex): ${state.support.texUrl}\nMarkdown (.md): ${state.support.mdUrl}`;
      copyText(text, 'Tautan LaTeX & Markdown disalin');
    }

    // Reset all customizations
    function resetAllData() {
      state = structuredClone(DEFAULT_STATE);
      saveState();
      renderIdentity();
      renderTasks();
      renderSupport();
      showToast('Data dikembalikan ke pengaturan awal');
    }

    // Export Modal (Markdown README or Standalone HTML)
    function openExportModal(format) {
      currentExportFormat = format;
      const modal = document.getElementById('export-modal');
      const titleEl = document.getElementById('export-modal-title');
      const descEl = document.getElementById('export-modal-desc');
      const areaEl = document.getElementById('export-textarea');

      if (format === 'markdown') {
        titleEl.textContent = 'Ekspor Dokumentasi Markdown (README.md)';
        descEl.textContent = 'Salin atau unduh berkas README.md yang memuat identitas dan daftar tugas EMT Anda.';
        areaEl.value = buildMarkdownExport();
      } else {
        titleEl.textContent = 'Ekspor Halaman Web (index.html)';
        descEl.textContent = 'Salin atau unduh kode HTML lengkap dengan data yang sudah Anda sesuaikan.';
        areaEl.value = buildHtmlExport();
      }

      modal.classList.remove('hidden');
    }

    function closeExportModal() {
      document.getElementById('export-modal').classList.add('hidden');
    }

    function buildMarkdownExport() {
      const repoTitle = getRepoTitle();
      const nama = (state.identity.nama || '').trim() || '[Nama Mahasiswa]';
      const nim = (state.identity.nim || '').trim() || '[NIM]';
      const kelas = (state.identity.kelas || '').trim() || '[Kelas]';

      const taskLines = state.tasks.map((t) => {
        const secName = t.primaryType === 'csv' ? 'Dataset (.csv)' : 'Laporan PDF';
        return `- **${t.number} — ${t.title}** ([File EMT (.en)](${t.enUrl}), [${secName}](${t.secondaryUrl}))`;
      }).join('\n');

      return [
        `# ${repoTitle}`,
        '',
        '## Tugas UAS Aplikasi Komputer',
        '',
        `- **Nama:** ${nama}`,
        `- **NIM:** ${nim}`,
        `- **Kelas:** ${kelas}`,
        '',
        '## Daftar Tugas Praktikum (Tugas 2 – Tugas 8)',
        '',
        'Ringkasan modul praktikum Euler Math Toolbox (EMT), laporan PDF, dan dataset pendukung:',
        '',
        taskLines,
        '',
        '## Berkas Tambahan & Arsip',
        '',
        `- **Naskah LaTeX (.tex) & Catatan Markdown (.md):** [Naskah LaTeX](${state.support.texUrl}) | [Catatan Markdown](${state.support.mdUrl})`,
        `- **Paket Visualisasi Plot EMT (.zip):** [Unduh Paket Visualisasi Plot EMT (.zip)](${state.support.zipUrl})`,
        ''
      ].join('\n');
    }

    function buildHtmlExport() {
      const embeddedState = JSON.stringify(state, null, 2).replace(/<\/script>/gi, '<\\/script>');
      let docHtml = '<!DOCTYPE html>\n' + document.documentElement.outerHTML;
      // Inject current state as initial DEFAULT_STATE so exported file opens with user edits intact
      docHtml = docHtml.replace(
        /const DEFAULT_STATE = \{[\s\S]*?\n    \};/,
        `const DEFAULT_STATE = ${embeddedState};`
      );
      return docHtml;
    }

    function copyExportedContent() {
      const val = document.getElementById('export-textarea').value;
      copyText(val, currentExportFormat === 'markdown' ? 'Markdown disalin ke clipboard' : 'Kode HTML disalin ke clipboard');
    }

    function downloadExportedFile() {
      const content = document.getElementById('export-textarea').value;
      const isMd = currentExportFormat === 'markdown';
      const filename = isMd ? 'README.md' : 'index.html';
      const mime = isMd ? 'text/markdown;charset=utf-8' : 'text/html;charset=utf-8';

      const blob = new Blob([content], { type: mime });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = filename;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
      showToast(`Mengunduh ${filename}`);
    }

    // Close modal on Escape key or backdrop click
    document.addEventListener('keydown', (e) => {
      if (e.key === 'Escape') closeExportModal();
    });

    document.getElementById('export-modal').addEventListener('click', (e) => {
      if (e.target.id === 'export-modal') closeExportModal();
    });

    // Initial render on load
    renderIdentity();
    renderTasks();
    renderSupport();
  </script>
</body>
</html>
