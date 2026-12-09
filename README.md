# Mini Product Service

API produk sederhana menggunakan Bun dan TypeScript.

## Jalankan secara lokal

```bash
bun install
bun run index.ts
```

Buka `http://localhost:3000/` atau `http://localhost:3000/products`.

## Jalankan dengan Docker

```bash
docker build -t mini-product-service .
docker run -d --name mini-product -p 3000:3000 mini-product-service
```

Periksa status dan log container:

```bash
docker ps
docker ps -a
docker logs mini-product
```

Endpoint yang tersedia:

- `/`: pesan layanan
- `/products`: daftar produk dalam format JSON

## Perintah pengembangan

```bash
bun run typecheck
```
