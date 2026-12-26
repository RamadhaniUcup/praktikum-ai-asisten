# 🤖 Laporan Praktikum: Build & Develop AI Application
## AI Sebagai Asisten — Dari Persepsi, Konteks, hingga Privasi

> *"AI mengusulkan, manusia memutuskan."*

| Informasi | Detail |
|-----------|--------|
| **Nama** | Yusuf Yudha Ramadhani
| **NIM** | 24090105
| **Program Studi** | D4 Teknik Informatika |
| **Universitas** | Universitas Harkat Negeri |
| **Mata Kuliah** | Machine Learning (3 SKS) |
| **Dosen Pengampu** | Muhammad Fikri Hidayattullah, S.T., M.Kom. |
| **Tanggal Pengumpulan** | 27 Desember 2026 |
| **Repositori Sumber** | [github.com/kucingcoder/AI-Sebagai-Asisten](https://github.com/kucingcoder/AI-Sebagai-Asisten) |

---

## 📑 Daftar Isi

- [Ringkasan Eksekutif](#-ringkasan-eksekutif)
- [Praktikum 1: Fitness AI (MediaPipe)](#-praktikum-1-fitness-ai-mediapipe)
- [Praktikum 2: Rekomendasi Menu (MCP + AI)](#-praktikum-2-rekomendasi-menu-mcp--ai)
- [Praktikum 3: Pill Counting (YOLO / CV Lokal)](#-praktikum-3-pill-counting-yolo--cv-lokal)
- [Kesimpulan & Refleksi](#-kesimpulan--refleksi)
- [Cara Menjalankan](#-cara-menjalankan)
- [Struktur Repositori](#-struktur-repositori)

---

## 🎯 Ringkasan Eksekutif

Laporan ini mendokumentasikan pengerjaan tiga praktikum dari modul **Build & Develop AI Application**, yang mengajarkan filosofi **AI sebagai asisten** melalui lima pilar utama:

| # | Pilar | Pertanyaan Kunci | Dibuktikan Oleh |
|---|-------|------------------|-----------------|
| 1 | **Augmentasi Manusia** | Tugas melelahkan apa yang bisa diambil alih AI? | Fitness AI, Pill Counting |
| 2 | **Peka Konteks** | Apakah saran AI sesuai kondisi nyata pengguna? | Rekomendasi Menu |
| 3 | **Kecerdasan Tepat Guna** | Model sekecil apa yang sudah cukup? | Fitness AI, Pill Counting |
| 4 | **Privasi by Design** | Apakah data pribadi tetap aman? | Fitness AI, Pill Counting |
| 5 | **Manusia Memutuskan** | Siapa yang memegang keputusan akhir? | Keempat aplikasi |

Setiap praktikum dikerjakan dengan tiga tahap: **menjalankan aplikasi → memodifikasi kode → menjawab pertanyaan diskusi**.

---

## 🏋️ Praktikum 1: Fitness AI (MediaPipe)

### 📌 Tujuan
Membangun aplikasi deteksi postur push up menggunakan **MediaPipe Pose Landmarker lite** di browser, lalu memodifikasi aturan deteksi dan menambahkan fitur **squat**.

### 🧪 Langkah Uji
1. Buka aplikasi via Live Server di `http://127.0.0.1:5500/01-fitness-ai-mediapipe/`
2. Izinkan akses kamera, tunggu status *"Webcam Aktif • Siap Deteksi"*
3. Letakkan laptop di lantai dengan kamera menghadap **samping tubuh**
4. Lakukan 5 push up → amati sudut siku, hitungan, warna umpan balik
5. Coba pose salah (badan menekuk, tubuh keluar frame) → catat pesan error

### 🛠️ Latihan 1.1 — Menyetel Aturan

**Perubahan kode di `app.js`:**

```javascript
// 1. Fungsi evaluatePosture — batas ideal diperketat dari <= 100 menjadi <= 90
function evaluatePosture(angle) {
  if (angle < 65) return { state: 'danger', text: 'Terlalu Rendah! Jaga bahu agar tidak cedera.' };
  if (angle <= 90) return { state: 'ok', text: 'Push Up Ideal — Sudut siku pas & tubuh tetap lurus.' }; // UBAHAN
  return { state: 'warn', text: 'Turunkan Dada Lagi — Tekuk siku mendekati 90°.' };
}

// 2. Fungsi updateUI — bobot smoothing diubah dari 0.6/0.4 menjadi 0.8/0.2
function updateUI(rawAngle) {
  smoothedAngle = smoothedAngle === null ? rawAngle 
    : smoothedAngle * 0.8 + rawAngle * 0.2; // UBAHAN
  const angle = Math.round(smoothedAngle);
  angleValue.textContent = `${angle}°`;
  // ... logika state machine push up
}