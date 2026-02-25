# 🪣 SISPEGIB Bucket API

API de almacenamiento de archivos. Permite subir, listar y descargar archivos desde un servidor Node.js en Hostinger.

## ⚙️ Variables de entorno

| Variable | Descripción | Ejemplo |
|---|---|---|
| `PORT` | Puerto del servidor | `3000` |
| `BUCKET_PATH` | Ruta física donde se guardan los archivos (debe estar en `public_html`) | `/home/u267218153/domains/mediumblue-bear-211634.hostingersite.com/public_html/files/permanencia-file/` |
| `PUBLIC_BASE_URL` | URL pública que apunta a `BUCKET_PATH` | `https://mediumblue-bear-211634.hostingersite.com/files/permanencia-file/` |
| `UPLOAD_KEY` | API Key para autorizar subidas | `sispegib-secret-key-2024` |
| `MAX_FILE_SIZE` | Tamaño máximo en bytes (10MB = `10485760`) | `10485760` |
| `ALLOWED_ORIGINS` | Orígenes CORS permitidos (`*` para todos) | `*` |

> ⚠️ **Importante en Hostinger**: `BUCKET_PATH` debe estar dentro de `public_html` para que los archivos sean accesibles públicamente.

---

## 📡 Endpoints

### `POST /api/upload` — Subir archivo
> 🔒 Requiere `x-api-key` en el header.

**Headers:**
```
x-api-key: sispegib-secret-key-2024
Content-Type: multipart/form-data
```

**Body:** `form-data` con campo `file`.

**Respuesta exitosa:**
```json
{
  "ok": true,
  "filename": "c794b5b8-aca6-4b42-99c0-8b315b0794ab.pdf",
  "url": "https://mediumblue-bear-211634.hostingersite.com/files/permanencia-file/c794b5b8-aca6-4b42-99c0-8b315b0794ab.pdf",
  "mimetype": "application/pdf",
  "size": 1127799
}
```

---

### `GET /api/files` — Listar todos los archivos
> 🔓 Público.

**Respuesta:**
```json
{
  "ok": true,
  "count": 1,
  "files": [
    {
      "filename": "c794b5b8-aca6-4b42-99c0-8b315b0794ab.pdf",
      "url": "https://mediumblue-bear-211634.hostingersite.com/files/permanencia-file/c794b5b8-aca6-4b42-99c0-8b315b0794ab.pdf",
      "size": 1127799,
      "createdAt": "2026-02-24T23:25:19.234Z"
    }
  ]
}
```

---

### `GET /api/files/:filename` — Metadatos de un archivo
> 🔓 Público.

**Ejemplo:** `GET /api/files/c794b5b8-aca6-4b42-99c0-8b315b0794ab.pdf`

**Respuesta:**
```json
{
  "ok": true,
  "data": {
    "filename": "c794b5b8-aca6-4b42-99c0-8b315b0794ab.pdf",
    "url": "https://mediumblue-bear-211634.hostingersite.com/files/permanencia-file/c794b5b8-aca6-4b42-99c0-8b315b0794ab.pdf",
    "size": 1127799,
    "createdAt": "2026-02-24T23:25:19.234Z"
  }
}
```

---

### `GET /api/download/:filename` — Descargar un archivo
> 🔓 Público. Fuerza la descarga con `Content-Disposition: attachment`.

**Ejemplo:** `GET /api/download/c794b5b8-aca6-4b42-99c0-8b315b0794ab.pdf`

El cliente recibirá el archivo directamente como descarga.

---

### `GET /api/debug` — Debug de variables de entorno *(temporal)*
> 🔓 Público. **Eliminar antes de producción final.**

Muestra las variables de entorno activas en runtime. Útil para verificar que `BUCKET_PATH` y `PUBLIC_BASE_URL` están correctamente configuradas en el servidor.

**Respuesta:**
```json
{
  "BUCKET_PATH": "/home/u267218153/domains/mediumblue-bear-211634.hostingersite.com/public_html/files/permanencia-file/",
  "PUBLIC_BASE_URL": "https://mediumblue-bear-211634.hostingersite.com/files/permanencia-file/",
  "bucketExists": true,
  "cwd": "/home/u267218153/..."
}
```

---

## 🧪 Tipos de archivo permitidos

| Tipo | MIME |
|---|---|
| Imágenes | `image/jpeg`, `image/png`, `image/gif` |
| PDF | `application/pdf` |
| Excel | `application/vnd.ms-excel`, `.xlsx` |
| Word | `application/msword`, `.docx` |

---

## 🚀 Uso desde el frontend (JavaScript)

### Subir archivo
```js
const formData = new FormData();
formData.append('file', archivoInput.files[0]);

const res = await fetch('https://mediumblue-bear-211634.hostingersite.com/api/upload', {
  method: 'POST',
  headers: { 'x-api-key': 'sispegib-secret-key-2024' },
  body: formData
});
const data = await res.json();
console.log(data.url); // URL pública del archivo
```

### Descargar archivo
```js
const filename = 'c794b5b8-aca6-4b42-99c0-8b315b0794ab.pdf';
window.open(`https://mediumblue-bear-211634.hostingersite.com/api/download/${filename}`);
```
