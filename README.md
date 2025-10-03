# API Bookshelf

API RESTful untuk mengelola koleksi buku menggunakan Node.js dan Express.

## 📋 Daftar Isi

- [Instalasi](#instalasi)
- [Menjalankan Server](#menjalankan-server)
- [Endpoint API](#endpoint-api)
  - [POST /books](#post-books)
  - [GET /books](#get-books)
  - [GET /books/{bookId}](#get-booksbookid)
  - [PUT /books/{bookId}](#put-booksbookid)
  - [DELETE /books/{bookId}](#delete-booksbookid)
- [Struktur Data Buku](#struktur-data-buku)
- [Contoh Penggunaan](#contoh-penggunaan)

## 🚀 Instalasi

```bash
# Clone atau download project
cd /home/ubuntu/Desktop/api-bookshelf

# Install dependencies
npm install
```

## ▶️ Menjalankan Server

```bash
npm start
```

Server akan berjalan pada `http://localhost:9000`

## 📡 Endpoint API

### POST /books

Menambahkan buku baru ke dalam koleksi.

**URL:** `/books`  
**Method:** `POST`  
**Content-Type:** `application/json`

#### Request Body

```json
{
  "name": "string (required)",
  "year": "number",
  "author": "string",
  "summary": "string",
  "publisher": "string",
  "pageCount": "number",
  "readPage": "number",
  "reading": "boolean"
}
```

#### Response

**Success (201 Created)**
```json
{
  "status": "success",
  "message": "Buku berhasil ditambahkan",
  "data": {
    "bookId": "string"
  }
}
```

**Error - Nama Kosong (400 Bad Request)**
```json
{
  "status": "fail",
  "message": "Gagal menambahkan buku. Mohon isi nama buku"
}
```

**Error - readPage > pageCount (400 Bad Request)**
```json
{
  "status": "fail",
  "message": "Gagal menambahkan buku. readPage tidak boleh lebih besar dari pageCount"
}
```

---

### GET /books

Menampilkan semua buku dengan fitur filtering.

**URL:** `/books`  
**Method:** `GET`

#### Query Parameters (Optional)

| Parameter | Type | Description |
|-----------|------|-------------|
| `name` | string | Filter buku berdasarkan nama (case-insensitive, partial match) |
| `reading` | 0 atau 1 | Filter buku yang sedang dibaca (`1`) atau tidak (`0`) |
| `finished` | 0 atau 1 | Filter buku yang sudah selesai dibaca (`1`) atau belum (`0`) |

#### Response

**Success (200 OK)**
```json
{
  "status": "success",
  "data": {
    "books": [
      {
        "id": "string",
        "name": "string",
        "publisher": "string"
      }
    ]
  }
}
```

#### Contoh Query

- `/books` - Semua buku
- `/books?name=dicoding` - Buku dengan nama mengandung "dicoding"
- `/books?reading=1` - Buku yang sedang dibaca
- `/books?finished=0` - Buku yang belum selesai
- `/books?name=belajar&reading=1` - Kombinasi filter

---

### GET /books/{bookId}

Menampilkan detail buku berdasarkan ID.

**URL:** `/books/{bookId}`  
**Method:** `GET`

#### Response

**Success (200 OK)**
```json
{
  "status": "success",
  "data": {
    "book": {
      "id": "string",
      "name": "string",
      "year": "number",
      "author": "string",
      "summary": "string",
      "publisher": "string",
      "pageCount": "number",
      "readPage": "number",
      "finished": "boolean",
      "reading": "boolean",
      "insertedAt": "string (ISO 8601)",
      "updatedAt": "string (ISO 8601)"
    }
  }
}
```

**Error - Buku Tidak Ditemukan (404 Not Found)**
```json
{
  "status": "fail",
  "message": "Buku tidak ditemukan"
}
```

---

### PUT /books/{bookId}

Memperbarui data buku berdasarkan ID.

**URL:** `/books/{bookId}`  
**Method:** `PUT`  
**Content-Type:** `application/json`

#### Request Body

```json
{
  "name": "string (required)",
  "year": "number",
  "author": "string",
  "summary": "string",
  "publisher": "string",
  "pageCount": "number",
  "readPage": "number",
  "reading": "boolean"
}
```

#### Response

**Success (200 OK)**
```json
{
  "status": "success",
  "message": "Buku berhasil diperbarui"
}
```

**Error - Nama Kosong (400 Bad Request)**
```json
{
  "status": "fail",
  "message": "Gagal memperbarui buku. Mohon isi nama buku"
}
```

**Error - readPage > pageCount (400 Bad Request)**
```json
{
  "status": "fail",
  "message": "Gagal memperbarui buku. readPage tidak boleh lebih besar dari pageCount"
}
```

**Error - ID Tidak Ditemukan (404 Not Found)**
```json
{
  "status": "fail",
  "message": "Gagal memperbarui buku. Id tidak ditemukan"
}
```

---

### DELETE /books/{bookId}

Menghapus buku berdasarkan ID.

**URL:** `/books/{bookId}`  
**Method:** `DELETE`

#### Response

**Success (200 OK)**
```json
{
  "status": "success",
  "message": "Buku berhasil dihapus"
}
```

**Error - ID Tidak Ditemukan (404 Not Found)**
```json
{
  "status": "fail",
  "message": "Buku gagal dihapus. Id tidak ditemukan"
}
```

---

## 📚 Struktur Data Buku

### Data yang Dikirim Client

```javascript
{
  name: string,        // Nama buku (required)
  year: number,        // Tahun terbit
  author: string,      // Penulis
  summary: string,     // Ringkasan
  publisher: string,   // Penerbit
  pageCount: number,   // Jumlah halaman
  readPage: number,    // Halaman yang sudah dibaca
  reading: boolean     // Sedang dibaca atau tidak
}
```

### Data yang Disimpan Server

Server akan menambahkan properti berikut:

```javascript
{
  id: string,              // ID unik (nanoid)
  finished: boolean,       // Apakah sudah selesai dibaca (pageCount === readPage)
  insertedAt: string,      // Waktu ditambahkan (ISO 8601)
  updatedAt: string        // Waktu terakhir diperbarui (ISO 8601)
}
```

---

## 🧪 Contoh Penggunaan

### Menambahkan Buku

```bash
curl -X POST http://localhost:9000/books \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Belajar Node.js",
    "year": 2024,
    "author": "John Doe",
    "summary": "Panduan lengkap belajar Node.js",
    "publisher": "Tech Publisher",
    "pageCount": 300,
    "readPage": 150,
    "reading": true
  }'
```

### Mendapatkan Semua Buku

```bash
curl http://localhost:9000/books
```

### Mendapatkan Buku dengan Filter

```bash
# Filter berdasarkan nama
curl http://localhost:9000/books?name=node

# Filter buku yang sedang dibaca
curl http://localhost:9000/books?reading=1

# Filter buku yang sudah selesai
curl http://localhost:9000/books?finished=1

# Kombinasi filter
curl "http://localhost:9000/books?name=belajar&reading=1&finished=0"
```

### Mendapatkan Detail Buku

```bash
curl http://localhost:9000/books/{bookId}
```

### Memperbarui Buku

```bash
curl -X PUT http://localhost:9000/books/{bookId} \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Belajar Node.js - Edisi Revisi",
    "year": 2024,
    "author": "John Doe",
    "summary": "Panduan lengkap belajar Node.js versi terbaru",
    "publisher": "Tech Publisher",
    "pageCount": 300,
    "readPage": 300,
    "reading": false
  }'
```

### Menghapus Buku

```bash
curl -X DELETE http://localhost:9000/books/{bookId}
```

---

## 📁 Struktur Project

