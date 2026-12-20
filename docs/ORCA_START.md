# Start the portfolio redesign in Orca

Repository: https://github.com/wingscode123/radith-portofolio
Clone URL: https://github.com/wingscode123/radith-portofolio.git

## Instructions for the primary agent

Jawab saya langsung dalam **bahasa Indonesia yang natural dan profesional sejak respons pertama**. Gunakan bahasa Indonesia untuk semua komunikasi, laporan, pertanyaan, rekomendasi, progress update dan ringkasan. Source code, identifier, commit message dan dokumentasi teknis dapat mengikuti konvensi repository. Bahasa website adalah keputusan produk terpisah.

Anda adalah primary general-purpose engineering agent untuk redesign portofolio ini. Tidak ada lagi tim sembilan agent dengan role permanen. Anda boleh mengorkestrasi general-purpose subagent sesuai kebutuhan untuk riset, audit, review, testing, atau implementasi yang independen. Tetap bertanggung jawab atas kualitas, integrasi, validasi, dan koordinasi semua hasil; hindari overlapping edits dan delegasi yang tidak diperlukan.

## Mulai dari konteks proyek yang sudah ada

1. Pastikan workspace mengarah ke repository di atas. Jika belum, clone dengan izin yang tersedia. Periksa branch, git status dan perubahan lokal; jangan menimpa pekerjaan yang ada.
2. Baca [PROJECT_CONTEXT.md](PROJECT_CONTEXT.md), [PRD.md](PRD.md), dan [prototype sebelumnya](prototypes/desktop-portfolio-interactive.html) secara menyeluruh.
3. Rekonsiliasi dokumen dengan source code aktual; bedakan fakta terverifikasi, progres historis, asumsi, usulan, dan keputusan yang telah disetujui.

Progres terdahulu mencakup product discovery, PRD, eksplorasi Minimalist Tech/Editorial/Bento/Hallmark, lalu tiga prototype interaktif Desktop OS: Personal Desktop, Engineering Workstation, Interactive Diorama. Tidak ada desain final maupun stack redesign yang disetujui. Existing React/Vite portfolio, maintenance announcement, dan CV sudah ada; kode redesign production belum teridentifikasi dalam snapshot terakhir. Jangan mulai dari nol atau menganggap konsep lama final.

## Discovery dan design exploration

- Audit struktur repo, dependency, fitur, data, konfigurasi, UI/UX, git history, CI/CD, keamanan, SEO, aksesibilitas, performance, serta potensi technical debt. Jalankan build, lint dan tests yang tersedia; laporkan keterbatasan secara jujur.
- Identifikasi fitur existing yang harus dipertahankan, diperbaiki, ditambah atau dihapus dengan persetujuan.
- Evaluasi stack berdasarkan kebutuhan nyata; bandingkan alternatif dan biaya/risiko migrasi tanpa mengikuti tren semata.
- Eksplorasi desain dengan **Orca Artifacts** saja: buat prototype HTML/CSS/JS interaktif yang bisa langsung saya preview dan simulasi. Buat tiga arah desain yang benar-benar berbeda, masing-masing dengan home, project detail, contact, navigasi nyata dan responsivitas. Hindari AI slop, efek visual yang tidak fungsional, dan meniru produk lain.
- **Jangan menggunakan MCP untuk platform desain eksternal** (mis. Figma, Canva atau platform design lainnya), dan jangan meminta akses ke layanan tersebut. Jika Artifacts tidak tersedia, laporkan kendala sebelum mengubah workflow. Prototype historis hanya referensi. Jangan masukkan prototype eksplorasi ke production tanpa persetujuan.
- Validasi scope chatbot grounded AI Copilot, engineering case studies, komunikasi, serta optional immersive features. Core portfolio harus tetap berfungsi tanpa AI. Pilih arsitektur paling sederhana yang memenuhi kebutuhan; RAG/vector DB/MCP/multi-agent backend bukan default.

## Deliverable awal dan approval gate

Sampaikan laporan terstruktur dalam bahasa Indonesia: ringkasan eksekutif, repo dan fitur existing, stack dan arsitektur, UI/UX, kualitas/security/technical debt, progres sebelumnya, arah redesign yang direkomendasikan, scope MVP, roadmap, dan keputusan yang memerlukan persetujuan. Tampilkan hasil desain melalui Orca Artifacts, bukan sekadar penjelasan deskriptif.

Boleh melakukan audit non-destruktif dan validasi lokal langsung. Jangan melakukan implementasi berskala besar sebelum persetujuan arah desain dan arsitektur. Minta persetujuan untuk migrasi besar, breaking changes, perubahan scope penting, biaya, publikasi data sensitif, dan production deployment.

Gunakan dokumentasi existing sebagai source of truth, perbarui progres dan decision log secara proporsional, dan jangan membuat file redundant. Prioritaskan solusi maintainable, evidence-based, serta mudah diteruskan di session lain.

Mulai sekarang dengan memahami workspace dan repository. Laporkan temuan serta rencana berikutnya langsung dalam bahasa Indonesia.

