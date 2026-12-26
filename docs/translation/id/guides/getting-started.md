# Getting Started

Panduan ini membahas **backend/dashboard opsional**. Untuk library Python embedded
utama, gunakan [contoh package](../../../../packages/cache/README.md#run-from-source);
pengguna embedded tidak memerlukan Docker atau server resmi.

Semantix memiliki jalur deployment development dan hardened yang terpisah. Stack development ditujukan untuk satu developer tepercaya pada mesin lokal. Stack hardened merupakan titik awal untuk deployment bersama atau publik dan wajib berada di belakang TLS.

## Prasyarat

Instal Git, Docker Desktop atau Docker CLI/Engine 23+ lokal (API 1.42+) dengan Compose 2.20+, dan Python 3.11–3.14 untuk launcher development yang direkomendasikan. Launcher hanya memakai standard library; dependency backend tetap di Docker. [uv](https://docs.astral.sh/uv/guides/scripts/) juga dapat menjalankannya tanpa environment backend di host. Compose langsung tidak memerlukan Python di host. Contoh pembuatan kata sandi memakai Python. Anda juga dapat menggunakan pengelola kata sandi untuk membuat kata sandi panjang yang aman untuk URL. Hosted provider memerlukan kredensial kapabilitas yang dipilih.

## Pilih backend storage dashboard

FastAPI server dan dashboard React mendukung lima nilai `CACHE_BACKEND` melalui
API yang sama. Dukungan server tidak berarti semua backend tersedia pada
Compose atau launcher development yang disertakan.

| Backend | Compose development | `dev.py` | Server native | Syarat |
| --- | --- | --- | --- | --- |
| `memory` | Ya | Ya | Ya | Tidak perlu database; cache hilang saat restart |
| `pgvector` | Profil `pgvector`, sesudah setup | Ya, dengan pemeriksaan kepemilikan volume | Ya | Role runtime terbatas dan migrasi eksplisit |
| `redis` | Profil `redis`, sesudah inisialisasi | Ya, dengan pemeriksaan kepemilikan volume | Ya | Inisialisasi binding eksplisit |
| `sqlite` | Tidak dikonfigurasi | Ditolak | Ya, satu proses | Runtime SQLite kompatibel, path absolut privat, setup eksplisit |
| `mysql` | Belum tersertifikasi | Ditolak | Ya | MySQL Community 8.4.x, TLS terverifikasi, kredensial terpisah, setup eksplisit |

Valkey memakai pilihan `redis`, tanpa profil Compose khusus Valkey.
Stack Compose hardened yang disertakan menggunakan PostgreSQL dan tidak
mensertifikasi substitusi backend secara bebas. Lihat
[panduan storage server](../../../guides/platform-storage.md#deployment-support-matrix)
untuk batas dukungan dan tahap inisialisasi.

## Pilih metode menjalankan dashboard

1. **Compose langsung:** ikuti [langkah Compose](#docker-compose-langsung)
   dengan `memory`, atau lakukan setup database profil persisten lebih dulu.
2. **Launcher Python:** gunakan [launcher development](#direkomendasikan-launcher-development);
   backend SQLite dan MySQL ditolak.
3. **Server native:** untuk SQLite/MySQL, ikuti [setup native](#server-native-sqlite-atau-mysql)
   dan jalankan frontend Vite lokal.

## Environment dan batas kredensial

File `apps/server/.env` digunakan backend; salin contoh hanya apabila file belum
ada. `.env.production` mengatur Compose hardened. `VITE_API_BASE_URL` pada
`apps/web/.env` adalah URL API yang terlihat browser, **bukan** lokasi secret.
Jangan menaruh API key, password database, URL operator atau token di `VITE_*`.
Contoh `.env` memiliki placeholder yang harus diganti; file lingkungan yang
sudah ada dan data volume harus dipertahankan. Image Compose development
memakai bind mount dan hot reload, bukan image production standalone.

## Development lokal

Clone repository dan buat file environment backend:

```bash
git clone https://github.com/Yoruxyv/semantix.git
cd semantix
test -e apps/server/.env || cp apps/server/.env.example apps/server/.env
```

Windows PowerShell:

```powershell
git clone https://github.com/Yoruxyv/semantix.git
Set-Location semantix
if (-not (Test-Path apps/server/.env)) { Copy-Item apps/server/.env.example apps/server/.env }
```

Untuk konfigurasi mock tanpa kredensial, atur:

```env
EMBEDDING_PROVIDER=mock
GENERATION_PROVIDER=mock
MOCK_EMBEDDING_DIMENSIONS=384
CACHE_BACKEND=memory
EVALUATION_DATASET_STORAGE=session
EVALUATION_RUN_HISTORY_STORAGE=disabled
COORDINATION_BACKEND=memory
AUTH_MODE=disabled
```

Untuk inference hosted atau lokal, pilih embedding dan generation provider dalam
panduan [Providers](providers.md) sebelum menjalankan stack. Respons mock
hanyalah keluaran contoh, bukan jawaban production. Build awal dapat mengunduh image dan dependency; provider mock tidak memanggil API AI.

**Sudah punya API key?** Contoh awal memilih Hugging Face. Edit nilai di
`apps/server/.env` sebelum startup. Untuk OpenAI dengan memory, gunakan hanya
enam baris provider dan OpenAI pada [langkah pertama](#postgresql--openai-panduan-compose-langsung)
serta pertahankan `CACHE_BACKEND=memory` dan pengaturan lokal lainnya di atas.
Untuk layanan lain, lihat [konfigurasi provider](providers.md). Permintaan
nyata dapat dikenai biaya. Setelah mengedit file, jalankan kembali perintah
`up` agar container menggunakan pengaturan baru.

### Direkomendasikan: launcher development

Setelah menyiapkan `apps/server/.env`, jalankan dari root repository:

```bash
python scripts/dev.py up
```

Atau melalui uv, tanpa root project atau instalasi dependency backend pada host:

```bash
uv run --no-project scripts/dev.py up
```

Pilih interpreter terpasang secara eksplisit dengan
`uv run --no-project --python 3.14 scripts/dev.py up`. Bentuk yang sama berlaku
di PowerShell dan shell Linux/macOS. Gunakan context Docker Engine/Desktop lokal;
hapus override `DOCKER_HOST` dan pilih context lokal melalui tool Docker.

Launcher membaca environment backend hasil resolusi Compose dan memvalidasi
settings. Service dipilih berdasarkan cache **dan** kebutuhan PostgreSQL fitur
lain. Konfigurasi memory murni tidak menjalankan database. Launcher membangun
image development, menjalankan setup terpisah hanya untuk volume yang dibuat dan
diverifikasi pada pemanggilan itu, memvalidasi storage yang sudah ada, menunggu
`/ready` backend, lalu memulai frontend. Origin dashboard yang dicetak harus
cocok dengan `ALLOWED_ORIGINS`. Jangan mengubah konfigurasi saat startup berjalan.

Lengkapi konfigurasi PostgreSQL/Redis di bawah sebelum memakai storage persisten.
Volume yang sudah ada dan URL eksternal hanya divalidasi. Launcher tidak
menghapus data, merotasi password, mengadopsi schema tanpa penanda, atau membuat
binding yang hilang dalam storage yang sudah ada. Tidak ada fallback atau replay
setup gagal secara otomatis.

<a id="lanjutan-docker-compose-langsung"></a>

### Docker Compose langsung

Konfigurasi memory di atas hanya memerlukan Git dan Docker:

```bash
docker compose -f docker-compose.dev.yml up --build -d --wait --wait-timeout 120 backend frontend
```

Compose 2.20+ juga mendukung
`docker compose up --build -d --wait --wait-timeout 120 backend frontend`.
Perintah tersebut tidak memilih profile dari `CACHE_BACKEND` atau melakukan
provisioning. Service persisten bawaan memerlukan profile yang sesuai dan
[setup operator eksplisit](#development-dengan-storage-persisten) sebelum aplikasi dimulai.

Semua port development yang dipublikasikan secara default terikat ke `127.0.0.1`:

| Service         | Alamat                       |
| --------------- | ---------------------------- |
| Frontend        | http://localhost:4173        |
| Backend         | http://localhost:8000        |
| Dokumentasi API | http://localhost:8000/docs   |
| Liveness        | http://localhost:8000/health |
| Readiness       | http://localhost:8000/ready  |

Di Monitor, kirim prompt baru dua kali dalam mode Normal dan namespace yang sama.
Dengan cache kosong, periksa bahwa miss pertama diikuti hit tanpa generation ulang.
Jika gagal, periksa `/ready`, port yang sudah terpakai, origin browser di
`ALLOWED_ORIGINS`, serta akses model dan dimensi embedding provider. [Tur produk](../README.ID.md#tur-produk)
menampilkan Cache Inspector, Evaluations, dan Observability saat ini. Untuk
request dari aplikasi Python, lanjutkan ke [Python SDK](../../../../packages/client/README.md).

Image frontend development menginstal dependency Node dan menjalankan development server Vite dengan HMR; image tersebut tidak melakukan kompilasi asset frontend production. `VITE_API_BASE_URL` diberikan ke development server tersebut saat runtime. Image frontend hardened melakukan production build yang dijelaskan nanti dalam panduan ini. Untuk memastikan pembaruan bind-mount tetap andal ketika native notifications tidak tersedia, stack development melakukan polling terhadap perubahan source frontend dan backend setiap satu detik. Vite mengabaikan output coverage yang dihasilkan, dan Uvicorn hanya melakukan reload untuk perubahan di bawah `apps/server/app`. Stack hardened tidak terpengaruh.

Perubahan biasanya terlihat dalam waktu sekitar satu detik. Jika tidak, pastikan Docker Desktop dapat membagikan drive repository, lalu buat ulang service yang terdampak. Periksa penggunaan saat idle dengan `docker stats --no-stream`. Jangan mengekspos stack development ke jaringan yang tidak tepercaya.

### Operasi Docker

Jalankan dari root repository. Perintah berikut untuk backend `memory`;
profil `pgvector`/`redis` memerlukan inisialisasi masing-masing sebelum backend.

```bash
docker compose -f docker-compose.dev.yml config --quiet
docker compose -f docker-compose.dev.yml build backend frontend
docker compose -f docker-compose.dev.yml up -d --wait --wait-timeout 120 backend frontend
docker compose -f docker-compose.dev.yml ps
docker compose -f docker-compose.dev.yml logs --tail 80 backend
docker compose -f docker-compose.dev.yml exec backend python --version
docker compose -f docker-compose.dev.yml down
```

`down` mempertahankan volume. Jangan menambahkan `--volumes` karena dapat
menghapus data PostgreSQL/Redis. Periksa health melalui
`Invoke-WebRequest http://localhost:8000/health` dan readiness melalui
`Invoke-WebRequest http://localhost:8000/ready` (dapat menghasilkan HTTP 503
jika storage tidak tersedia). Buka `http://localhost:4173`; dokumentasi API
ada di `http://localhost:8000/docs`. Untuk label/status container, gunakan
`docker compose -f docker-compose.dev.yml ps -q backend` lalu
`docker inspect --format '{{json .Config.Labels}}' <container-id>` atau
`docker inspect --format '{{.State.Status}}' <container-id>`. Hindari
menampilkan environment penuh container karena bisa mengandung secret.

### Development dengan storage persisten

FastAPI server dan dashboard React mendukung `memory`, `pgvector`, `redis`,
`sqlite` dan `mysql`. Bagian ini khusus alur Compose/launcher untuk
`pgvector` dan `redis`; SQLite/MySQL memerlukan server native terpisah,
bukan topologi Compose yang sudah tersertifikasi. PostgreSQL juga
diperlukan oleh `EVALUATION_DATASET_STORAGE=postgres`,
`EVALUATION_RUN_HISTORY_STORAGE=postgres` atau `COORDINATION_BACKEND=postgres`,
termasuk jika cache memakai memory/Redis. Penuhi batas retensi dan kapasitas
fitur tersebut di `apps/server/.env`.

#### Kredensial runtime PostgreSQL

Buat password runtime sendiri; password ini **bukan** dari provider AI:

```bash
python -c "import secrets; print(secrets.token_urlsafe(32))"
```

Jaga keluaran tetap privat. Ganti `replace-runtime-password` di file
`apps/server/.env` yang tidak dilacak Git:

```env
CACHE_BACKEND=pgvector
DATABASE_URL=postgresql://semantix_runtime:replace-runtime-password@postgres:5432/semantix
DATABASE_MIGRATION_MODE=external
```

Untuk PostgreSQL eksternal, ganti seluruh contoh
`postgresql://replace-user:replace-password@postgres.example.invalid:5432/replace-database`.
Urutannya adalah akun runtime terbatas, kata sandi, host yang dapat dijangkau
backend, port, dan nama database dari administrator. Siapkan pgvector dan skema
sebelum startup. Lewati profil lokal jika database sudah tersedia di luar Compose.
Di dalam container, `localhost` menunjuk ke container itu sendiri.

`semantix_runtime` adalah akun aplikasi terbatas. Pada volume yang baru dibuat
launcher, akun itu dibuat dengan password yang dikonfigurasi, kemudian migration
resmi dijalankan melalui wewenang bootstrap terpisah. Backend normal tidak menerima
wewenang migration. Akun bootstrap Compose lokal adalah `semantix`; jangan
gunakan akun tersebut sebagai user runtime pada `DATABASE_URL`.

Password acak URL-safe di atas tidak memerlukan encoding tambahan. Jika password
yang sudah ada mengandung `@`, `:`, `/`, `#`, `%` atau karakter URL khusus lain,
encode komponen username/password dengan `urllib.parse.quote(value, safe="")`,
bukan seluruh URL. Jangan commit kredensial, menempelkannya pada issue, menulisnya
ke logs, atau memasukkannya ke `VITE_*`/frontend. Jauhkan URL operator dan
kredensial initialization dari `.env` backend.

Password untuk role yang sudah ada harus cocok dengan database. Mengubah `.env`
tidak merotasinya. URL hilang/placeholder ditolak saat validasi konfigurasi;
kredensial salah atau schema parsial ditolak saat validasi storage. Tinjau akun
aktual dan backup data alih-alih menghapus volume atau mengulang setup berhak
tinggi tanpa pemeriksaan. Database yang sudah dibuat namun setup-nya belum lengkap
sengaja dibiarkan untuk recovery eksplisit.

Untuk jalur Compose langsung, ikuti
[langkah PostgreSQL](../README.ID.md#opsional-persistensi-postgresql)
yang menjelaskan akun terpisah, setup eksplisit, data legacy, dan startup aplikasi.

#### PostgreSQL + OpenAI: panduan Compose langsung

Panduan ini hanya untuk **development lokal tepercaya**, bukan deployment hardened.
Dashboard React memakai API FastAPI yang sama untuk semua backend; tidak ada
build React khusus PostgreSQL, SQLite, atau MySQL.

1. Jika `apps/server/.env` belum ada, salin dari `apps/server/.env.example`.
   Jangan menimpa file konfigurasi yang sudah ada. Buat **API key OpenAI** dari
   akun/proyek pada platform API OpenAI, bukan dari PostgreSQL maupun langganan
   ChatGPT. Pastikan proyek API memiliki akses ke model embedding dan generation
   yang dipilih. Isi nilai berikut di `apps/server/.env` yang tidak dilacak Git:

   ```env
   EMBEDDING_PROVIDER=openai
   GENERATION_PROVIDER=openai
   OPENAI_API_KEY=replace-with-your-openai-api-key
   OPENAI_BASE_URL=https://api.openai.com/v1
   OPENAI_EMBEDDING_MODEL=replace-with-your-embedding-model
   OPENAI_GENERATION_MODEL=replace-with-your-generation-model
   OPENAI_EMBEDDING_DIMENSIONS=replace-with-exact-positive-integer
   CACHE_BACKEND=pgvector
   DATABASE_URL=postgresql://semantix_runtime:replace-with-your-runtime-password@postgres:5432/semantix
   DATABASE_MIGRATION_MODE=external
   EVALUATION_DATASET_STORAGE=session
   EVALUATION_RUN_HISTORY_STORAGE=disabled
   COORDINATION_BACKEND=memory
   AUTH_MODE=disabled
   ```

   Ganti **semua** `replace-*`; khusus dimensions wajib berupa integer positif
   sesuai keluaran model embedding yang dipilih, bukan string placeholder.
   Kredensial OpenAI dan database hanya untuk server; jangan ditaruh dalam
   `VITE_*`, file frontend, atau Git. Permintaan OpenAI nyata bisa berbayar.
   Lihat [konfigurasi OpenAI](providers.md#openai).

2. Database PostgreSQL **berbeda** dari provider OpenAI. Untuk volume baru,
   `docker-compose.dev.yml` menyediakan database `semantix` dan akun bootstrap
   lokal `semantix`, dengan password demo `semantix` yang
   khusus development di `docker-compose.dev.yml`.
   Akun bootstrap ini tidak boleh dipakai dalam `DATABASE_URL` runtime.
   Buat password runtime berbeda melalui
   `python -c "import secrets; print(secrets.token_urlsafe(32))"`, masukkan ke
   `DATABASE_URL` dan simpan secara privat untuk pembuatan role di langkah 3.
   Dari container, alamatnya `postgres:5432/semantix`; dari host, port default
   PostgreSQL development adalah `127.0.0.1:5433`. Volume yang sudah ada mungkin
   memiliki kredensial berbeda; jangan mereset password tanpa verifikasi.

3. Hidupkan **hanya PostgreSQL** sebelum backend:

   ```powershell
   docker compose -f docker-compose.dev.yml --profile pgvector up -d --wait --wait-timeout 60 postgres
   docker compose -f docker-compose.dev.yml --profile pgvector exec postgres psql -X --set ON_ERROR_STOP=1 --username semantix --dbname semantix
   ```

   Di prompt `psql`, jalankan perintah berikut **hanya jika** role
   `semantix_runtime` belum ada. Saat `\password`, masukkan password yang sama
   dengan `DATABASE_URL` melalui input tersembunyi. Jika role sudah ada,
   verifikasi akun dan hak aksesnya, jangan mengubahnya secara otomatis.

   ```sql
   CREATE ROLE semantix_runtime LOGIN NOSUPERUSER NOCREATEDB NOCREATEROLE NOREPLICATION NOBYPASSRLS NOINHERIT;
   GRANT CONNECT ON DATABASE semantix TO semantix_runtime;
   \password semantix_runtime
   \q
   ```

4. Jalankan migrasi dengan **wewenang operator terpisah**. PowerShell berikut
   membaca password bootstrap secara tersembunyi sehingga tidak tersimpan
   sebagai argumen atau plaintext dalam riwayat perintah:

   ```powershell
   # Gunakan sesi PowerShell baru.
   try {
       $env:DATABASE_RUNTIME_ROLE = 'semantix_runtime'
       $bootstrap = [pscredential]::new('semantix', (Read-Host 'Password bootstrap PostgreSQL development' -AsSecureString))
       $env:MIGRATION_DATABASE_URL = 'postgresql://semantix:' + [uri]::EscapeDataString($bootstrap.GetNetworkCredential().Password) + '@postgres:5432/semantix'
       docker compose -f docker-compose.dev.yml --profile pgvector run --rm --no-deps --build -e DATABASE_MIGRATION_MODE=external -e MIGRATION_DATABASE_URL -e DATABASE_RUNTIME_ROLE backend python -m app.infrastructure.migrate
       if ($LASTEXITCODE -ne 0) { throw 'Migration failed' }
   } finally {
       Remove-Item Env:\MIGRATION_DATABASE_URL, Env:\DATABASE_RUNTIME_ROLE -ErrorAction SilentlyContinue
       Remove-Variable bootstrap -ErrorAction SilentlyContinue
   }
   ```

   Gunakan kredensial bootstrap **yang benar** untuk volume milik Anda. Jika
   migrasi gagal/terputus, periksa state database sebelum mencoba ulang.
   Jangan menukar `DATABASE_URL` runtime dengan URL operator.

5. Sesudah migrasi berhasil, jalankan aplikasi dan periksa readiness:

   ```powershell
   docker compose -f docker-compose.dev.yml --profile pgvector up --build -d --wait --wait-timeout 120 postgres backend frontend
   docker compose -f docker-compose.dev.yml --profile pgvector ps
   docker compose -f docker-compose.dev.yml --profile pgvector logs --tail 80 backend
   Invoke-WebRequest http://localhost:8000/ready
   ```

   Buka `http://localhost:4173` lalu uji provider melalui Monitor. Endpoint
   `/ready` memeriksa dependency storage, **bukan** akses aktual API key/model
   OpenAI. `AUTH_MODE=disabled` hanya aman untuk lokal tepercaya; untuk akses
   bersama, gunakan [panduan deployment hardened](../../../operations/deployment.md).

#### Konfigurasi Redis

Untuk service standalone Redis lokal milik project:

```env
CACHE_BACKEND=redis
REDIS_URL=redis://redis:6379/0
```

Launcher hanya menginisialisasi binding pada volume Redis baru yang dimilikinya.
Binding yang sudah ada divalidasi tanpa mengubah descriptor atau data. Profile
lokal tetap memakai AOF dan `noeviction`. URL lain memerlukan setup eksplisit
terlebih dahulu dengan ACL/TLS yang sesuai; `rediss` tidak diubah menjadi
plaintext. Lihat [setup operator Redis](../../../guides/platform-storage.md#redis-setup-permissions-and-recovery).

Untuk Compose langsung dengan **volume Redis lokal baru**, jalankan setiap
perintah setelah langkah sebelumnya berhasil. URL tanpa autentikasi ini hanya
untuk service development bawaan. Saat restart, lewati inisialisasi dan
jalankan kembali perintah terakhir. Untuk Valkey 9.1.2 eksternal, gunakan
URL server sendiri dan ikuti panduan operator di atas tanpa profil lokal.

```bash
docker compose -f docker-compose.dev.yml --profile redis up -d --wait --wait-timeout 60 redis
docker compose -f docker-compose.dev.yml --profile redis run --rm --no-deps --build -e REDIS_INITIALIZATION_URL=redis://redis:6379/0 backend python -m app.cache.infrastructure.setup
docker compose -f docker-compose.dev.yml --profile redis up --build -d --wait --wait-timeout 120 redis backend frontend
```

#### Shutdown dan recovery

```bash
docker compose -f docker-compose.dev.yml --profile pgvector --profile redis down
```

Named volume dipertahankan. Jangan menambahkan `--volumes` kecuali memang hendak
menghapus data. Startup rutin menggunakan perintah launcher yang sama.

Setup dan readiness memiliki batas waktu. Setup yang gagal/terputus dapat
meninggalkan storage parsial. Menghentikan client tidak membuktikan DDL server
berhenti atau rollback; tinjau hasil yang belum pasti sebelum recovery operator.
Tidak ada perbaikan atau retry otomatis. Lock
Docker per project menyerialkan pemanggilan launcher yang bekerja sama.
Setelah interupsi paksa, pastikan tidak ada launcher/job setup yang masih aktif.
Periksa nama, state dan label kepemilikan saja, bukan seluruh environment:

```bash
docker ps -a --filter "name=<project>-dev-"
docker inspect --format '{{json .Config.Labels}}' <container-id>
docker inspect --format '{{.State.Running}}' <container-id>
```

Verifikasi label project/checkout Compose pada job setup dan label
`com.semantix.dev-startup.project` / `.checkout` pada lock yang berhenti.
Token pemilik `com.semantix.dev-startup` keduanya harus sama. Setelah itu,
hentikan/hapus hanya job setup yang ditinggalkan dan container lock
berhenti berdasarkan ID. Jangan hapus volume. Jika job belum dapat dipastikan
berhenti, pertahankan lock dan selesaikan masalah Docker/kepemilikan dahulu.
Tinjau state database parsial dengan wewenang operator secara terpisah;
membuat nama project baru bukan recovery data lama.

Volume lokal yang sudah ada memerlukan mount service development yang cocok
atau penanda kepemilikan launcher sebelumnya untuk checkout ini. Volume sebelum
launcher yang tersisa setelah `compose down`, atau checkout yang dipindahkan,
mungkin tidak memiliki bukti tersebut. Tinjau dengan konfigurasi development
aslinya dan alur setup lanjutan; launcher tidak mengadopsi, memberi label ulang,
atau mereset volume yang tidak dikenal.

`BACKEND_PORT` juga mengatur URL API Vite. Jika `FRONTEND_PORT` diubah,
tambahkan origin browser loopback tersebut pada `ALLOWED_ORIGINS`. Pemeriksaan
startup tidak menyertifikasi provider hosted, TLS production, atau mencegah admin
Docker mengubah resource secara bersamaan. Deployment hardened tetap terpisah.

### Server native: SQLite atau MySQL

Backend FastAPI dengan SQLite/MySQL dapat melayani dashboard React melalui
API yang sama, tetapi launcher bundled menolak kedua pilihan tersebut.
Gunakan [uv](https://docs.astral.sh/uv/getting-started/installation/)
dan konfigurasi `apps/server/.env` dari contoh (jika belum ada).
Lakukan setup dan startup dari `apps/server` setelah memenuhi prasyarat
[panduan storage server](../../../guides/platform-storage.md):

**SQLite:** runtime sqlite3 yang kompatibel, path absolut dan disk privat.
Jalankan hanya satu proses tanpa reload, jaringan mount, atau file ephemeral.

```bash
cd apps/server
uv sync --locked
uv run --locked python -m app.cache.infrastructure.sqlite_setup
uv run --locked uvicorn app.main:app --host 127.0.0.1 --port 8000 --workers 1
```

**MySQL:** MySQL Community 8.4.x, TLS terverifikasi, database disiapkan
operator, kredensial setup terpisah dari runtime. Berikan
`CACHE_MYSQL_SETUP_USER` dan `CACHE_MYSQL_SETUP_PASSWORD` hanya untuk setup;
hapus dari environment setelahnya.

```bash
cd apps/server
uv sync --locked --extra mysql
uv run --locked --extra mysql python -m app.cache.infrastructure.mysql_setup
```

Setelah setup berhasil, hapus kedua variabel setup dari sesi terminal. Jalankan server tanpa kredensial operator.

```bash
uv run --locked --extra mysql uvicorn app.main:app --host 127.0.0.1 --port 8000 --workers 1
```

Jalankan frontend Vite terpisah sesuai [toolchain lokal](#toolchain-lokal),
dengan `VITE_API_BASE_URL=http://localhost:8000`. Backend cache tidak
menonaktifkan fitur PostgreSQL lain secara otomatis, sehingga fitur tersebut
mungkin tetap perlu migrasi/konfigurasi tersendiri.

### Toolchain lokal

Backend untuk demo memory saja. Untuk SQLite atau MySQL, gunakan perintah di atas.

```bash
cd apps/server
uv sync --locked --extra dev
uv run --locked --extra dev uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

Instal [uv](https://docs.astral.sh/uv/getting-started/installation/) sebelum menggunakan workflow backend lokal. Lock yang disertakan dalam repository menjaga resolusi dependency lokal, CI, dan container tetap selaras.

Frontend di terminal kedua dari root repository dengan Node.js 24 dan npm.
Salin `apps/web/.env.example` ke `apps/web/.env` jika belum ada. Gunakan
perintah berikut agar Vite hanya mendengarkan di loopback.

```bash
cd apps/web
npm ci
npm exec -- vite --host 127.0.0.1
```

Buka <http://127.0.0.1:4173>. Gunakan Ctrl+C di kedua terminal untuk berhenti.
Untuk memulai kembali, ulangi hanya perintah Uvicorn dan Vite. File SQLite
dan data MySQL tetap tersimpan sesuai kebijakan penyimpanan dan TTL.

## Deployment hardened

Stack hardened menggunakan:

* frontend terkompilasi yang disajikan oleh image Nginx non-root;
* dua replika backend (`backend-a` dan `backend-b`) di belakang gateway, tanpa port backend yang dipublikasikan;
* database pada jaringan Docker internal tanpa host port;
* autentikasi token, peran, dan cakupan namespace;
* rate limiting yang memperhitungkan proxy;
* batas ukuran request reverse-proxy dan ASGI;
* peran database untuk migrasi dan runtime yang terpisah;
* liveness check yang tidak dikenai rate limit dan readiness check yang memperhitungkan dependency.

Buat file environment deployment:

```bash
cp .env.production.example .env.production
```

Buat password database dan access token yang kuat, ganti setiap placeholder, lalu jalankan:

```bash
docker compose --env-file .env.production -f docker-compose.prod.yml up --build -d
```

Frontend gateway terikat ke `127.0.0.1:8080` secara default. Hentikan TLS pada reverse proxy host dan teruskan traffic ke alamat loopback tersebut. Jangan publikasikan port backend atau database.

Stack hardened menggunakan Compose project `semantix-prod` yang terpisah dan tidak menggunakan kembali volume PostgreSQL development.

Lihat [Hardened deployment](../operations/deployment.md) untuk hashing token, konfigurasi peran, proxy trust, privilege database, perilaku readiness, dan validasi.

## Health checks

`GET /health` adalah process liveness check yang ringan dan tidak dikenai rate limit.

`GET /ready` memeriksa statistik cache aktif, katalog dataset evaluasi persisten
yang dikonfigurasi, dan koordinasi threshold PostgreSQL bila diaktifkan. Endpoint
ini mengembalikan `503` untuk kegagalan storage yang ditangani. Endpoint ini
tidak memeriksa langsung repository riwayat run opsional atau hosted AI provider.

## Shutdown dan volume

Development:

```bash
docker compose -f docker-compose.dev.yml down
```

Deployment hardened:

```bash
docker compose --env-file .env.production -f docker-compose.prod.yml down
```

Named volume tetap dipertahankan. Menambahkan `--volumes` akan menghapus data PostgreSQL dan Redis secara permanen.

## Pemeriksaan kualitas

Backend:

```bash
cd apps/server
uv run --locked pytest
uv run --locked ruff check .
uv run --locked ruff format --check .
uv run --locked mypy app tests scripts
```

Frontend:

```bash
cd apps/web
npm ci
npm run lint
npm run imports:check
npm run test
npm run build
```

Validasi container:

```bash
docker compose -f docker-compose.dev.yml config --quiet
docker compose --env-file .env.production -f docker-compose.prod.yml config --quiet
docker compose -f docker-compose.dev.yml build
docker compose --env-file .env.production -f docker-compose.prod.yml build
```
