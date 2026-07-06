---
name: Human Capital & Performance
colors:
  surface: '#f7f9fb'
  surface-dim: '#d8dadc'
  surface-bright: '#f7f9fb'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f4f6'
  surface-container: '#eceef0'
  surface-container-high: '#e6e8ea'
  surface-container-highest: '#e0e3e5'
  on-surface: '#191c1e'
  on-surface-variant: '#42474f'
  inverse-surface: '#2d3133'
  inverse-on-surface: '#eff1f3'
  outline: '#727780'
  outline-variant: '#c2c7d1'
  surface-tint: '#2d6197'
  primary: '#00355f'
  on-primary: '#ffffff'
  primary-container: '#0f4c81'
  on-primary-container: '#8ebdf9'
  inverse-primary: '#a0c9ff'
  secondary: '#505f76'
  on-secondary: '#ffffff'
  secondary-container: '#d0e1fb'
  on-secondary-container: '#54647a'
  tertiary: '#003752'
  on-tertiary: '#ffffff'
  tertiary-container: '#004f73'
  on-tertiary-container: '#64c3ff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d2e4ff'
  primary-fixed-dim: '#a0c9ff'
  on-primary-fixed: '#001c37'
  on-primary-fixed-variant: '#07497d'
  secondary-fixed: '#d3e4fe'
  secondary-fixed-dim: '#b7c8e1'
  on-secondary-fixed: '#0b1c30'
  on-secondary-fixed-variant: '#38485d'
  tertiary-fixed: '#c9e6ff'
  tertiary-fixed-dim: '#89ceff'
  on-tertiary-fixed: '#001e2f'
  on-tertiary-fixed-variant: '#004c6e'
  background: '#f7f9fb'
  on-background: '#191c1e'
  surface-variant: '#e0e3e5'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  title-md:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-md:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 4px
  xs: 8px
  sm: 16px
  md: 24px
  lg: 32px
  xl: 48px
  container-max: 1440px
  gutter: 24px
---

## Brand & Style

Sistem desain ini dirancang untuk platform HRIS profesional yang mengutamakan kepercayaan, efisiensi, dan kejelasan data. Kepribadian brand ini adalah **Andal, Transparan, dan Modern**. Fokus utama adalah memanusiakan data manajemen modal manusia melalui antarmuka yang bersih dan terstruktur secara logis.

Gaya desain yang diadopsi adalah **Corporate / Modern** dengan sentuhan **Minimalisme**. Pendekatan ini memastikan bahwa pengguna (HR Administrator dan Karyawan) dapat memproses informasi yang padat tanpa merasa terbebani. Estetika ini menekankan pada ruang putih yang fungsional, tipografi yang kuat, dan pemisahan konten yang tegas untuk memfasilitasi pengambilan keputusan yang cepat.

## Colors

Palet warna dikurasi untuk memancarkan stabilitas dan otoritas profesional.
- **Primary (Corporate Blue):** Digunakan untuk elemen navigasi utama, tombol aksi primer, dan identitas brand. Warna ini membangun rasa aman dan integritas.
- **Secondary (Slate Gray):** Digunakan untuk teks sekunder, ikonografi, dan elemen dekoratif yang tidak memerlukan perhatian utama.
- **Tertiary (Sky Blue):** Digunakan sebagai aksen untuk grafik, progres bar, dan interaksi hover guna memberikan kesan modern.
- **Neutral (Cloud White/Slate):** Dasar dari seluruh antarmuka, memberikan kontras tinggi bagi teks dan memisahkan area kerja dengan jelas.
- **Semantic Colors:** Warna khusus untuk status (Aktif, Cuti, Resign) mengikuti konvensi industri untuk pengenalan pola yang cepat.

## Typography

Sistem tipografi menggunakan **Inter** secara eksklusif untuk mencapai keterbacaan maksimum pada data numerik dan teks panjang. 
- **Hierarchy:** Gunakan `display-lg` hanya untuk dashboard utama atau angka kunci (seperti jumlah total karyawan). 
- **Data Density:** Gunakan `body-sm` untuk isi tabel agar informasi yang ditampilkan lebih banyak tanpa mengurangi legibilitas.
- **Labels:** Gunakan `label-md` dengan *uppercase* untuk header tabel dan kategori kecil guna memberikan kontras visual yang jelas antara label dan data.

## Layout & Spacing

Sistem ini menggunakan **Fluid Grid** 12-kolom untuk dashboard desktop dan grid tunggal yang fleksibel untuk mobile. 
- **Rhythm:** Menggunakan kelipatan 4px/8px untuk konsistensi vertikal.
- **Data Tables:** Menggunakan *compact padding* (8px vertikal) untuk mengakomodasi baris data yang banyak.
- **Margins:** Margin halaman ditetapkan sebesar 32px pada desktop untuk memberikan "ruang napas" di sekitar konten inti, menyusut menjadi 16px pada perangkat seluler.
- **Breakpoints:** Mobile (<640px), Tablet (640px - 1024px), Desktop (>1024px).

## Elevation & Depth

Sistem desain ini menggunakan **Tonal Layers** dan **Low-contrast Outlines** untuk menciptakan hirarki tanpa mengganggu fokus pengguna.
- **Level 0 (Base):** Latar belakang utama menggunakan warna Neutral (`#F8FAFC`).
- **Level 1 (Cards/Containers):** Latar belakang putih bersih dengan border tipis 1px berwarna Slate-200. Tidak menggunakan shadow untuk kesan yang lebih datar dan profesional.
- **Level 2 (Modals/Dropdowns):** Menggunakan *ambient shadow* yang sangat halus (Blur 15px, Opacity 5%, Color: Primary Blue) untuk menunjukkan elemen yang melayang di atas konten utama.

## Shapes

Bentuk dalam sistem desain ini bersifat **Soft** (Radius 0.25rem hingga 0.75rem). 
- **Buttons & Inputs:** Menggunakan radius 4px (Soft) untuk mempertahankan kesan korporat yang kaku namun modern.
- **Cards & Data Containers:** Menggunakan radius 8px (`rounded-lg`) untuk memberikan pemisahan visual yang jelas antar modul informasi.
- **Status Badges:** Menggunakan radius penuh (pill-shaped) untuk membedakannya secara instan dari tombol aksi.

## Components

### 1. Data Tables
Komponen paling krusial. Harus memiliki header yang tetap (*sticky*), baris yang dapat disorot (*hover state*), dan pagination yang jelas. Gunakan warna teks Slate-900 untuk data utama dan Slate-500 untuk metadata.

### 2. Status Badges
- **Aktif:** Latar belakang hijau muda dengan teks hijau tua.
- **Cuti:** Latar belakang amber muda dengan teks cokelat tua.
- **Resign:** Latar belakang merah muda dengan teks merah tua.
Semua badge menggunakan font `label-md`.

### 3. Interactive Charts
Gunakan grafik garis (*line charts*) untuk tren performa dan grafik batang (*bar charts*) untuk distribusi departemen. Gunakan palet Primary dan Tertiary sebagai warna utama grafik.

### 4. Input Fields
Field harus memiliki label yang jelas di atas input, placeholder yang kontras rendah, dan state "Focus" yang menggunakan border Primary Blue 2px.

### 5. Employee Self-Service (ESS) Cards
Kartu ringkasan untuk sisa cuti, slip gaji terakhir, dan pengumuman internal. Kartu ini harus menonjolkan aksi utama (misal: "Ajukan Cuti") menggunakan tombol primer.

### 6. Lists & Navigation
Sidebar navigasi menggunakan latar belakang Primary Color (Dark Mode style) untuk kontras kuat terhadap area konten utama yang terang. Item menu yang aktif diberi indikator warna Tertiary di sisi kiri.