Welcome to the Mobile-Development wiki!

# Expected API responses:
Beberapa contoh response API yang diharapkan MD antara lain:

## Jika request berhasil:
Response code: 2xx (cth. `200 OK`, `201 Created`, `202 Accepted`, dll)

Response body:
- `error`: Boolean
  - Tidak wajib
- `message`: String
  - Wajib diisi
  - Apa yang dikirim oleh server ke client
- `data`: <T>
  - Tidak wajib jika memang tidak ada data yang dikirim
  - Semua data harus dimasukkan ke variabel ini.

***

**Contoh valid:** `HTTP 1.1/200 OK`
```json
{
  "error": false,
  "message": "Berhasil mendapatkan semua data instruktur.",
  "data": [
    {
      "id": 1,
      "nama": "Tono"
    }
  ]
}
```

***

**Contoh valid:** `HTTP 1.1/201 Created`
```json
{
  "message": "Berhasil mendaftarkan user.",
  "data": [
    {
      "id": 1,
      "nama": "Tono"
    }
  ]
}
```

***

**Contoh valid:** `HTTP 1.1/200 OK`
```json
{
  "message": "Berhasil melakukan log out"
}
```

***

**Contoh invalid:** `HTTP 1.1/201 Created`
```json
{
  "error": false,
  "message": "Berhasil mendaftarkan user.",
  "user": [
    {
      "id": 1,
      "nama": "Tono"
    }
  ]
}
```
Data user yang register harus dimasukkan ke dalam variabel `data`, bukan `user`.

***

**Contoh invalid:** `HTTP 1.1/200 OK`
```json
{
  "error": false,
  "data": [
    {
      "id": 1,
      "nama": "Tono"
    }
  ]
}
```
Ambigu: tidak diketahui ini request untuk apa karena tidak ada `message`.

***

**Contoh invalid:** `HTTP 1.1/200 OK`
```json
{
  "error": false,
  "message": "Berhasil melakukan login",
  "data": {
    "id": 1,
    "nama": "Tono"
  },
  "token": "QWErh981294jfan9"
}
```
Variabel `token` tidak akan diketahui oleh sistem. Seharusnya diletakkan bersamaan di dalam `data`. Contoh yang benar:
```json
{
  "error": false,
  "message": "Berhasil melakukan login",
  "data": {
    "user": {
      "id": 1,
      "nama": "Tono"
    },
    "token": "QWErh981294jfan9"
  }
}
```

### Jika request gagal (client error)
Response code: 4xx (cth. `400 Bad Request`, `401 Unauthorized`, `402 Payment Required`, `422 Unprocessable Entity`, dll)

Response body:
- `message`: String
  - Wajib
  - Pesan error utama yang kemungkinan besar akan ditampilkan kepada user
  - Karena akan ditampilkan, pesan error ini harus dibuat sejelas mungkin
- `errors`: KeyValue<String: Array<String>>
  - Tidak wajib
  - Mengikuti default dari Laravel
  - Menggunakan `$validation->errors()` akan memberi output yang sesuai
  - Contoh: `"email": ["The email has already been taken."]`

**Contoh valid:** `HTTP 1.1/422 Unprocessable Entity`
```json
{
  "message": "Registrasi gagal. Silakan periksa semua bagian yang ditandai.",
  "errors": {
    "email": [
      "Email bukan merupakan email yang valid."
    ]
  }
}
```

***

**Contoh valid:** `HTTP 1.1/422 Unprocessable Entity`
```json
{
  "message": "Registrasi gagal. Silakan periksa semua bagian yang ditandai.",
  "errors": {
    "email": [
      "Alamat email sudah pernah digunakan."
    ],
    "password": [
      "Password harus berisikan minimal 6 karakter."
    ]
  }
}
```

***

**Contoh invalid:** `HTTP 1.1/400 Bad Request`
```json
{
  "message": "Unknown error.",
  "errors": {
    "email": [
      "Alamat email sudah pernah digunakan."
    ],
    "password": [
      "Password harus berisikan minimal 6 karakter."
    ]
  }
}
```
Message tidak jelas.

***

**Contoh valid:** `HTTP 1.1/200 OK`
```json
{
  "message": "Registrasi gagal. Silakan periksa semua bagian yang ditandai.",
  "errors": {
    "email": [
      "Alamat email sudah pernah digunakan."
    ],
    "password": [
      "Password harus berisikan minimal 6 karakter."
    ]
  }
}
```
Response code salah (`200 OK`).

### Jika request gagal (server error)
Response code: 5xx (contoh `500 Internal Server Error`, `503 Service Unavailable`)

Biasanya terjadi di luar kendali kita, jadi ini tidak perlu dihandle CC.