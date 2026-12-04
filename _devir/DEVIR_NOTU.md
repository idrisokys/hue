# MyLauncher denetim/düzeltme — DEVİR NOTU (yeni oturum için)

> Yeni oturumda yalnızca bu zip'i yükle ve "DEVIR_NOTU.md'yi oku, kaldığın yerden devam et" de.
> `_devir/` klasörü derlemeye girmez; iş bitince silinebilir.

## 1. Çalışma biçimi (kullanıcı tercihleri)
- Dil: **Türkçe**. İş **aşama aşama** yürür; her aşama sonunda: güncel `MyLauncher-main.zip` + yalnızca o aşamanın `.diff`'i + "AŞAMA N RAPORU" metni.
  Rapor, `_devir/ilerleme_tam_gecmis.txt` sonuna eklenir (kullanıcı token bitince başka oturuma aktarıyor).
- Her aşama kısa kapanır: ne bulundu, ne değişti, ne test edildi (hangisi ÇALIŞTIRILMADI), neler açık, sıradaki aşama.
- Cevap sonunda dosyalar `present_files` ile verilir; ek açıklama kısa tutulur.
- Ortam değişkendir: aşama 34'te **cargo VARDI** (kotlinc/gradle yok, ağ kapalı): `cd qshare_core && cargo test --offline` çalıştı (22+16 test geçti). `native/` crate'leri çevrimdışı yok -> derlenemedi; Kotlin hiç derlenmedi. Önce `which cargo` ile bak.
- Yeni oturumda ilk iş: zip'te son aşamaların değişikliklerinin var olduğunu doğrula
  (örn. `grep read_capped native/src/util.rs`, `grep too_many_pixels native/src/imaging.rs`, `grep touch native/src/thumbcache.rs`).
- Diff üretirken taban: bir önceki aşamanın zip'i (`diff -ruN eski yeni`), aksi halde önceki aşamalar da diff'e karışır.

## 2. Proje haritası
- `app/` Kotlin (launcher; `qs/` Hızlı Paylaş + Notlar eşitlemesi, `files/FilesActivity`, `gallery/GalleryActivity`, `common/Shared.kt`, `Store.kt`, `Native.kt` JNI sarmalı)
- `native/` Rust cdylib `mylnative` (JNI: archive, imaging, thumbcache, scan, tree, search, share_jni, util, meta, lib). `panic = "unwind"` ŞART (guard/catch_unwind). Yalnızca arm64-v8a.
- `qshare_core/` Rust, bağımlılıksız ortak çekirdek (Plan/macOS ile ortak): `share/{proto,server,client,sync,bundle,mod}.rs`, `mdns.rs`, `unicode*.rs`, `tests/share_loopback.rs`
- `basic-editor/` (Fossify düzenleyici, kapsam dışı)
- Ayna kuralları (BİRLİKTE değiştir):
  - Rust `proto::is_spoof_char` <-> Kotlin `Shared.kt SPOOF`
  - `proto::MAX_NOTE_BYTES` (2 MiB) <-> `native util::MAX_TEXT_READ`
  - JNI imzaları `native/src/lib.rs` + `share_jni.rs` <-> `Native.kt` (paket `github.idrisokys.myl`)

## 3. Yapılanlar (kod düzeyinde uygulandı; HİÇBİRİ derlenmedi)
| Aşama | Kapanan | Özet |
|---|---|---|
| (önceki liste) | #1-#8, #10-#20 | önceki oturumlardan uygulanmış; FilesActivity:222 düzeltmesi |
| 1-24 | okuma | native/, qshare_core/, qs/ okundu (bulgular tam geçmişte) |
| 25 | L1, N2 | Link'e tek dosya gönderiminde X-Sub; Link konumu değişince alıcı yeniden başlatma (`ReceiverService.restartIfOn`) |
| 26 | V14, V1/TS2 (Download), KT1 | Download eşitlemesi KALDIRILDI (`dlRoot=null`); Kotlin yedek sunucu yalnızca POST /u |
| 27 | PR1, MS6 | bidi/görünmez karakter temizliği (Rust clean_name/resolve/is_sync_name + Kotlin cleanFileName/cleanLabel) |
| 28 | Y2, Y6 | sync.rs: Content-Length zorunlu, manifesto <= 8 MiB, pull'da boyut doğrulaması |
| 29 | B1, SR1, T2 | Link notu <= 2 MiB, akış <= 256 MiB / 4096 kayıt, okuma tarafı 2 MiB kesme (`read_capped`) |
| 30 | I1, I2 | imaging.rs: JPEG <= 100 MP, diğer biçimler <= 64 MP; aşılırsa None -> Kotlin BitmapFactory yedeği |
| 31 | A1, T1, C1 | zip bombası (16 GiB / 100k giriş + giriş başına take + Kotlin boş alan denetimi), sembolik bağ döngüsü (canonical atalar + 200k sınır), scan catch_unwind |
| 32 | CL1, CL2, K2, K3 | client.rs yavaş peer (başlık 30 sn, gövde >= 30 KiB/30 sn) + EINTR yeniden deneme; thumbcache LRU touch + 30 gün/.part yaş budaması + galeride 300 yazımda bir trim |
| 33 | Y3, Y4 | sync.rs: yerel tarama okunamazsa eşitleme durur (local_checked); dolu yabancı klasör cihaz klasörü yapılmaz (ensure_dev_dir) |
| 34 | Y11, U1, A4, MD1, S2, M1 | Link'te >2 MiB dosya gönderim listesinden çıkarıldı (kırık bulk testleri düzeldi); to_jstr_array null eleman; zip large_file; belge düzeltmeleri; M1 belgelendi |

## 4. KULLANICI KARARLARI (yeniden sorma)
- **N1**: eşitleme yalnızca **Link** klasöründe; Download eşitlemesi kasten kaldırıldı (aşama 26).
- **V1/V2/TS2/R1/R2** (kimliksiz LAN erişimi, açılışta otomatik başlatma, yabancı cihazdan onay yok): tam geçmişte (satır ~1802)
  "**kabul edilen risk**" olarak kapatıldı.
  DİKKAT: 26-32. aşama raporlarında bunlar hâlâ "eşleştirme kararına bağlı/açık" diye geçiyor; bu ESKİ ifadedir.
  Kullanıcı isterse yeniden açılır; kendiliğinden yeniden önerme.
- **Y1**: KARAR = HAYIR (aşama 35). Karşı cihazın silmeleri bize YANSIMAZ (`rm_local` bilinçli boş); yalnızca kendi silmelerimiz karşıdaki kopyaya gider. Bizdeki kopya yedek gibi kalır. Yeniden sorma.
- #9 "bilinçli tasarım" kapsamı (S1 pano, düz TCP / TLS yok) kullanıcı tasarımı; değişiklik yalnızca istenirse.

## 5. Açık kalemler (hepsi DÜŞÜK/BİLGİ; kullanıcı isterse)
- U1 `to_jstr_array` null eleman (yalnızca OOM'da), M1 UTF-8 olmayan dosya adları listeden düşüyor, M2
- A2 aynı adlı zip girişleri, A3 `zip_paths` sembolik bağı izler, A4 >4 GiB tek dosya zip'lenemez (`large_file(true)` yok)
- MS1/MS2 (mDNS gönderen denetimi yok, sınırsız insts/hosts) — kabul edilen risk ailesiyle ilgili
- V3 (Rust sunucuda eşzamanlı bağlantı sınırı yok, sunucu tarafı slowloris), V5 (`::` çift yığın, tüm arayüzler), V6/S1 (pano hız sınırı) — kabul edilen risk ailesi
- Y3 (walk() boş okuma -> plan_prune toplu silme riski), Y4 (cihaz klasörü adı çakışması)
- N3-N6, RS1-RS4, P1-P4, M1-M2 (Kotlin qs/ küçük bulgular), D1-D4, K1, K3'ün anlık silme kısmı (yeni JNI gerekir)
- Kozmetik: MD1 (mod.rs belgesi "silme yok" bayat), S2 (share_jni doc'unda olay 7 eksik), I3-I5, L1-L2 bilgi
- Okunmamış: `FilesActivity`/`GalleryActivity`/`MainActivity`/`NotesActivity`/`Store.kt` büyük kısmı (yalnızca ilgili satırlar okundu), `basic-editor/`

Ayrıntılar ve satır numaraları: `ilerleme_tam_gecmis.txt` (başlıklar için: `grep -n "^AŞAMA\|^\[[0-9]*\]"`).

## 6. ÖNERİLEN SIRA
1. **Kullanıcı kendi makinesinde derlesin** (asıl risk: aşama 26-32 hiç derlenmedi):
   `cd qshare_core && cargo test` · `cd native && cargo test` · `./gradlew assembleDebug`.
   Çıktıyı yeni oturuma yapıştırsın; derleme/test hatalarını düzelt.
2. Derlemede şüpheli noktalar:
   - `File::set_modified` (Rust >= 1.75; CI `stable` kullanıyor)
   - `ZipArchive::by_index_raw`, `(&mut ZipFile).take(..)`
   - Kotlin `Enumeration.asSequence().sumOf { maxOf(it.size, 0L) }`
   - Yeni testlerin beklentileri: `thumbcache` mtime testleri, `tree` sembolik bağ testi (yalnızca unix), `archive` roundtrip, `client` RateGuard
3. Gerçek iki cihazla uçtan uca deneme: Link'e dosya gönderme (L1), Notlar eşitleme (Y2/Y6/B1), Hızlı Paylaş yeniden başlatma (N2),
   büyük JPEG/PNG ile galeri açılışı (I1/I2), zip aç / ziple (A1).
4. Sonra isteğe bağlı: bölüm 5'teki küçük kalemler.
