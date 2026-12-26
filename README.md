# Lula AI Video Renderer V1.0 — Backend Starter

Backend awal untuk menguji alur:
ChatGPT/project package -> FastAPI -> FFmpeg -> MP4.

## Batasan prototipe gratis
- Dirancang untuk uji coba video pendek, bukan rendering produksi panjang.
- Profil default 480p, 24 FPS, H.264/AAC.
- Render dilakukan dalam satu request HTTP; jangan gunakan untuk pekerjaan panjang.
- File kerja bersifat sementara dan dihapus setelah respons selesai.
- Pada Render Free, layanan dapat tidur setelah 15 menit idle dan filesystem bersifat ephemeral.
- Jangan memasukkan API key ke dalam kode atau ZIP proyek.

## Format project ZIP
ZIP harus berisi `project.json` dan folder `images/`.

Contoh:
```json
{
  "title": "Demo Lula",
  "width": 854,
  "height": 480,
  "fps": 24,
  "scenes": [
    {"image": "images/scene_01.jpg", "duration": 3},
    {"image": "images/scene_02.jpg", "duration": 3}
  ],
  "audio": "audio/narration.mp3"
}
```
`audio` opsional. Semua path harus relatif dan tidak boleh keluar dari folder proyek.

## Endpoint
- `GET /health`
- `GET /v1/limits`
- `POST /v1/render` — upload `project_zip` sebagai multipart/form-data; respons berupa MP4.

Jika `LULA_API_TOKEN` disetel, semua endpoint selain `/health` memerlukan:
`Authorization: Bearer <token>`

## Jalankan lokal
```bash
docker build -t lula-renderer .
docker run --rm -p 8000:8000 -e LULA_API_TOKEN=ubah-token lula-renderer
```
Buka `http://localhost:8000/docs`.

## Deploy Render
1. Unggah isi folder ini ke repository GitHub.
2. Buat Web Service baru di Render dari repository tersebut.
3. Pilih Docker.
4. Pilih Free untuk prototipe.
5. Tambahkan environment variable `LULA_API_TOKEN` dengan nilai acak yang kuat.
6. Deploy dan uji `GET /health`.

Catatan: jangan menaruh token di repo, README publik, atau prompt ChatGPT.
