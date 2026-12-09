# Mini Project UTS - REST API Manajemen Buku

**Nama:** Devaldy Dzikri Syach Mas'ud  
**NPM:** 240160221050

---

## 1. Deskripsi

Project ini merupakan aplikasi REST API sederhana untuk mengelola data buku. API dibuat menggunakan Node.js, Express.js, TypeScript, Prisma ORM, dan database SQLite.

Aplikasi menyediakan fitur CRUD (Create, Read, Update, Delete) untuk menambahkan, menampilkan, mengubah, dan menghapus data buku.

## 2. Teknologi yang Digunakan

- Node.js
- Express.js
- TypeScript
- Prisma ORM
- SQLite

## 3. Struktur Folder

```text
DevaldyDS-240160221050-UTS/
├── prisma/
│   ├── migrations/
│   ├── dev.db
│   └── schema.prisma
├── src/
│   ├── controller/
│   │   └── buku.controller.ts
│   ├── routes/
│   │   └── buku.routes.ts
│   └── service/
│       └── buku.service.ts
├── .env
├── .env.example
├── .gitignore
├── app.ts
├── client.ts
├── server.ts
├── prisma.config.ts
├── package.json
├── package-lock.json
├── pengujian-API.png
├── Pengujian 400 & 404.png
├── README.md
└── tsconfig.json
```

## 4. Instalasi dan Menjalankan Aplikasi

Install dependency:

```bash
npm install
```

Salin `.env.example` menjadi `.env`, kemudian sesuaikan konfigurasi database dan port.

Jalankan migrasi database:

```bash
npx prisma migrate dev
```

Generate Prisma Client:

```bash
npx prisma generate
```

Jalankan aplikasi:

```bash
npm run dev
```

Server berjalan pada `http://localhost:3008`.

## 5. Daftar Endpoint API

| Method | Endpoint    | Keterangan               |
| ------ | ----------- | ------------------------ |
| GET    | `/buku`     | Menampilkan seluruh buku |
| POST   | `/buku`     | Menambahkan buku         |
| GET    | `/buku/:id` | Menampilkan detail buku  |
| PATCH  | `/buku/:id` | Memperbarui data buku    |
| DELETE | `/buku/:id` | Menghapus buku           |

## 6. Contoh Request Menggunakan CURL

Pengujian API dapat dilakukan melalui terminal menggunakan CURL.

**1. Menampilkan seluruh buku (GET)**

```bash
curl.exe -i http://localhost:3008/buku
```

**2. Menambahkan buku (POST)**

```bash
curl.exe -i -X POST http://localhost:3008/buku -H "Content-Type: application/json" -d "{\"judul\":\"Belajar Backend\",\"penulis\":\"Devaldy\",\"tahun\":2025,\"stok\":10}"
```

**3. Menampilkan detail buku (GET)**

```bash
curl.exe -i http://localhost:3008/buku/1
```

**4. Memperbarui buku (PATCH)**

```bash
curl.exe -i -X PATCH http://localhost:3008/buku/1 -H "Content-Type: application/json" -d "{\"judul\":\"Belajar Backend Lanjutan\",\"penulis\":\"Devaldy\",\"tahun\":2025,\"stok\":15}"
```

**5. Menghapus buku (DELETE)**

```bash
curl.exe -i -X DELETE http://localhost:3008/buku/1
```

_Catatan: ID buku `1` hanya contoh. Gunakan ID yang tersedia di database._

## 7. Pengujian Validasi API

**1. HTTP 400 (Bad Request)**

Pengujian dilakukan dengan mengirimkan data buku tanpa judul.

```bash
curl.exe -i -X POST http://localhost:3008/buku -H "Content-Type: application/json" -d "{\"penulis\":\"Devaldy\",\"tahun\":2025,\"stok\":10}"
```

Hasil yang diharapkan: HTTP 400 karena judul buku wajib diisi.

**2. HTTP 404 (Not Found)**

Pengujian dilakukan dengan mencari buku menggunakan ID yang tidak tersedia.

```bash
curl.exe -i http://localhost:3008/buku/999999999
```

Hasil yang diharapkan: HTTP 404 karena data buku tidak ditemukan.

## 8. Bukti Pengujian

Dokumentasi pengujian API disertakan dalam folder project:

- `pengujian-API.png` — Bukti pengujian endpoint API.
- `Pengujian 400 & 404.png` — Bukti pengujian validasi HTTP 400 dan HTTP 404.

## 9. Kesimpulan

REST API Manajemen Buku berhasil dikembangkan menggunakan Node.js, Express.js, TypeScript, Prisma ORM, dan SQLite. Aplikasi menyediakan fitur CRUD untuk mengelola data buku serta validasi input dan penanganan error. Pengujian dilakukan menggunakan CURL untuk memastikan endpoint API dapat berjalan sesuai fungsinya.
