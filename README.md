# knowledge-grid

## 📝 Panduan Knowledge-grid

---

### 1. Manajemen Kontainer Docker

Gunakan perintah berikut untuk menghentikan atau menjalankan kembali kontainer database **Primary**.

* **Menghentikan kontainer:**
    ```bash
    docker stop kontainer_primary
    ```
* **Menjalankan kontainer:**
    ```bash
    docker start kontainer_primary
    ```

---

### 2. Cara Masuk ke PostgreSQL CLI (psql)

#### Kontainer Primary
* **Masuk dengan konfirmasi *password* (Admin):**
    ```bash
    docker exec -it kontainer_primary psql -U admin_primary -d perpustakaan_primary_db -W
    ```
* **Masuk langsung (Tanpa *prompt password* manual):**
    ```bash
    docker exec -it kontainer_primary psql -U admin_primary -d perpustakaan_primary_db
    ```

#### Kontainer Secondary
* **Masuk dengan konfirmasi *password* (Admin):**
    ```bash
    docker exec -it kontainer_secondary psql -U admin_secondary -d perpustakaan_secondary_db -W
    ```
* **Masuk langsung (Tanpa *prompt password* manual):**
    ```bash
    docker exec -it kontainer_secondary psql -U admin_secondary -d perpustakaan_secondary_db
    ```

---

### 3. Simulasi Sinkronisasi & Backup Data

Langkah-langkah di bawah ini digunakan untuk mensimulasikan proses penampungan data sementara (*buffering*) saat database utama *offline*, kemudian menyinkronkannya kembali.

#### Langkah A: Input Data ke Buffer Lokal (Backup)
Jalankan perintah ini di database penampung untuk menyimpan data sementara:
```sql
INSERT INTO buffer_buku_lokal (judul, penulis, stok) 
VALUES ('Pemrograman', 'Albe', 1);

