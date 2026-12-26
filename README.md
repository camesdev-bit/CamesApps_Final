# CamesApps (APK dari GitHub Releases)

## Sekali saja
1. Buat repo GitHub **Public**, mis. `camesapps` (centang "Add a README").
2. Isi `config.json` dengan `username/namarepo` milikmu.
3. ZIP lagi semua file (index.html di paling atas), upload ke Cloudflare Pages > Create deployment.
   Domain: apps.cames.my.id

## Tambah app (tanpa upload ulang web)
1. Repo > Releases > Draft a new release.
2. Tag: unik, mis. `camesai-1.0`
3. Release title: nama app, mis. `CamesAI`
4. Description: deskripsi app.
5. Attach files: 1 file `.apk` dan 1 logo `.png`/`.jpg`.
6. Tunggu upload selesai, lalu **Publish release** (jangan centang pre-release).

## Update app
Release baru dengan **title sama persis**, tag baru (`camesai-1.1`). Web menampilkan yang terbaru.
Lampirkan lagi logonya. Pakai keystore yang sama dan versionCode lebih tinggi.

## Hapus app
Hapus semua release dengan title app itu.
