<div align="center">

<a href="https://assetflow-parli.vercel.app"><img src="docs/images/banner.png" width="100%" alt="AssetFlow: aset kantor tercatat, dari serah terima sampai kembali"></a>

<br>

Aplikasi web untuk mencatat aset kantor: siapa yang memegang, bagaimana kondisinya, dan kapan harus kembali.

<a href="https://assetflow-parli.vercel.app"><img src="docs/images/tombol-demo.png" height="54" alt="Buka demo AssetFlow"></a>

[assetflow-parli.vercel.app](https://assetflow-parli.vercel.app)

![Next.js 16](https://img.shields.io/badge/Next.js-16-111827?logo=nextdotjs&logoColor=white) ![React 19](https://img.shields.io/badge/React-19-3467f6?logo=react&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6?logo=typescript&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3ecf8e?logo=supabase&logoColor=white)

[Fitur](#fitur) · [Coba mode demo](#coba-mode-demo) · [Pasang dengan Supabase](#pasang-dengan-supabase) · [Dokumentasi](#dokumentasi)

</div>

## Tampilan

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/detail-aset.jpg" alt="Halaman detail aset dengan pemegang, garansi, dan label QR">
      <p><b>Detail aset</b><br>Pemegang, lokasi, garansi, dokumen, dan label QR dalam satu halaman.</p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/serah-terima.jpg" alt="Halaman serah terima aset">
      <p><b>Serah terima</b><br>Serahkan, tarik, atau pindahkan aset antar karyawan, lalu cetak BAST.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/permintaan.jpg" alt="Daftar permintaan aset dengan status dan prioritas">
      <p><b>Permintaan aset</b><br>Karyawan mengajukan, admin menyetujui dan memenuhinya.</p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/perbaikan.jpg" alt="Tiket perbaikan aset">
      <p><b>Perbaikan</b><br>Tiket servis dengan prioritas, vendor, dan perkiraan biaya.</p>
    </td>
  </tr>
</table>

<img src="docs/images/hp.png" width="100%" alt="AssetFlow di layar HP, dalam mode terang dan gelap">

## Fitur

| Untuk IT Admin | Yang bisa dilakukan |
| --- | --- |
| **Aset kantor** | Nomor aset otomatis atau manual, foto, label QR, import dan export CSV |
| **Serah terima** | Penyerahan, pengembalian, transfer, dan cetak BAST |
| **Permintaan dan perbaikan** | Persetujuan permintaan, tiket servis, dan laporan kerusakan |
| **Stock opname** | Pemeriksaan fisik dengan asset tag, lengkap dengan temuan selisih |
| **Stok perlengkapan** | Barang habis pakai dengan peringatan stok minimum |
| **Offboarding** | Memastikan semua aset kembali sebelum karyawan keluar |
| **Laporan dan audit** | Ringkasan aset dan riwayat setiap perubahan |

**Untuk karyawan:** melihat aset yang dipegang, mengajukan permintaan, dan melaporkan kerusakan.

**Akses data** dibatasi di database dengan Row Level Security, bukan hanya disembunyikan dari menu. Foto dan dokumen disimpan di storage privat.

## Coba mode demo

Buka **[assetflow-parli.vercel.app](https://assetflow-parli.vercel.app)**, lalu tekan **Sign in**. Akun demonya sudah terisi:

| Email | Password |
| --- | --- |
| `admin@assetflow.local` | `Demo123!` |

Isinya data perusahaan fiktif, dan perubahan tidak disimpan.

### Menjalankannya di komputer sendiri

Tidak perlu database, cukup [Node.js](https://nodejs.org) 20.9 atau lebih baru.

```bash
git clone https://github.com/parliyanto/asset.git
cd asset
npm install
```

Buat file `.env.local` berisi:

```dotenv
ASSETFLOW_DEMO_MODE=true
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

Jalankan `npm run dev`, lalu buka `http://localhost:3000`.

## Pasang dengan Supabase

1. Buat project baru di [Supabase](https://supabase.com).
2. Di **SQL Editor**, jalankan semua file di [`supabase/migrations`](supabase/migrations) berurutan dari `001` sampai `007`.
3. Salin `.env.example` menjadi `.env.local`, lalu isi alamat dan kunci Supabase. Biarkan `ASSETFLOW_DEMO_MODE=false`.
4. Untuk akun pertama, ubah sementara `ASSETFLOW_ALLOW_SELF_SIGNUP=true`, jalankan aplikasinya, lalu daftar di `/signup`. Pembuat organisasi otomatis menjadi Super Admin.
5. Kembalikan ke `false` supaya orang lain tidak bisa mendaftar sendiri.

> [!WARNING]
> `SUPABASE_SERVICE_ROLE_KEY` hanya untuk server. Jangan beri awalan `NEXT_PUBLIC_`, dan jangan unggah `.env.local` ke GitHub.

## Dokumentasi

| Dokumen | Isinya |
| --- | --- |
| [Arsitektur](docs/ARCHITECTURE.md) | Susunan aplikasi dan batas akses data |
| [Navigasi dan hak akses](docs/NAVIGATION_RBAC.md) | Menu untuk tiap peran |
| [Data demo](docs/DEMO_DATA.md) | Isi data contoh dan urutan presentasi |
| [Uji penerimaan](docs/ACCEPTANCE_TESTS.md) | Daftar periksa sebelum dipakai |
| [Catatan versi](docs/CATATAN_VERSI.md) | Panduan upgrade dari versi sebelumnya |
| [Changelog](CHANGELOG.md) | Perubahan di setiap versi |

## Status

Versi 3.6. Jalankan [uji penerimaan](docs/ACCEPTANCE_TESTS.md) di lingkunganmu sendiri sebelum memakainya untuk data kantor.
