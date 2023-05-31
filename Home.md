Welcome to the Mobile-Development wiki!

# Expected API responses:
Beberapa contoh response API yang diharapkan MD antara lain:

## Jika request berhasil:
Response code: 2xx (cth. `200 OK`, `201 Created`, `202 Accepted`, dll)
Response body:
* `error`: BooleanWajib
* `message`: String (required)
* `data`: <T> (not required jika memang tidak ada )

```json
{
  
}
```