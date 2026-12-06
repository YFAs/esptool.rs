<!-- SPDX-License-Identifier: GPL-2.0-or-later -->

# SOURCE MAP

Bu belge, Python tabanlı esptool kaynaklarının Rust portuna aktarılması için ayrıntılı kaynak haritasıdır. Öncelik: **doğru davranış**, ardından **minimum kopya**, **sıralı I/O**, **düşük gecikme** ve **ölçülebilir hız**.

## 1. Kaynak Kimliği

- Repository: `YFAs/esptool.rs`
- Kaynak sürüm: `esptool 5.7.0`
- Ana kaynak: Python 3.10+
- Hedef: native Rust kütüphanesi ve CLI
- Lisans: GNU GPL-2.0-or-later
- Ana port dizini: `RustESP/`
- Üst plan: `RustESP/README.md`

## 2. Haritanın Okunma Kuralı

Her modül girdisi şu alanları taşımalıdır:

- **Kaynak**: kesin Python dosyası ve sorumluluğu
- **Rust hedefi**: üretilecek crate/modül
- **Performans odakları**: hızlı veri yolu ve gereksiz kopya azaltma kuralları
- **Bağımlılıklar**: doğrudan çağrılar ve veri türleri
- **Doğrulama**: karşılaştırılacak Python testleri ve fixture'ları

## 3. Üst Düzey Port Topolojisi

```text
esptool (Python)                  rust-esptool (önerilen)
────────────────                  ─────────────────────────
esptool/__main__.py       ──>     crates/esptool-cli/src/main.rs
esptool/__init__.py       ──>     crates/esptool-cli/src/cli.rs + library init
esptool/cli_util.py       ──>     crates/esptool-cli/src/cli_util.rs
esptool/loader.py         ──>     crates/esptool-core/src/loader.rs
esptool/cmds.py           ──>     crates/esptool-core/src/cmds.rs
esptool/reset.py          ──>     crates/esptool-core/src/reset.rs
esptool/bin_image.py      ──>     crates/esptool-core/src/image.rs
esptool/targets/          ──>     crates/esptool-core/src/chips/
esptool/targets/stub_flasher/ ──> crates/esptool-core/src/stubs/
esptool/config.py         ──>     crates/esptool-core/src/config.rs
esptool/logger.py         ──>     crates/esptool-core/src/log.rs
esptool/util.py           ──>     crates/esptool-core/src/util.rs
```

Bu layout başlangıç önerisidir; tek workspace oluşana kadar crate sınırları kesin değildir.

## 4. Kritik Port Katmanı: İletişim ve Protokol

### 4.1 `esptool/loader.py`

Ana protokol motoru. ROM ve flasher stub komutlarını, SLIP çerçeveleme/çözümleme, seri I/O, timeout ve ACK akışını taşır.

Rust hedefleri:

- `transport`: seri, TCP/RFC2217 ve test mock transport trait'i
- `slip`: sıfır kopya okuyucu ve sonlu durum makinesi
- `protocol`: ROM/stub paket üretimi ve doğrulama
- `loader`: bağlantı, chip ID, sync, register ve flash transferleri
- `response`: parse edilmiş durum ve hata türleri

Performans kuralları:

- SLIP encode/decode için tek geçiş ve önceden ayrılmış çıktı tamponu kullanılır.
- Seri okumada byte başına alınan Python nesneleri kaldırılır; ham `&[u8]`/`&mut [u8]` kullanılır.
- Tek `read_exact`, deadline ve timeout üreticisi ile gecikme azaltılır.
- ESC baytında gerçek `Vec` büyümesi yerine mevcut kapasite ile yeniden yazılır.
- Stub/ROM cevapları `bytes` yapmadan `Cursor` veya borrow edilmiş arayüz üzerinden okunur.
- Küçük ve tekrarlanan cevaplar için heap kopyası yerine ring/tampon tabanlı API tercih edilir.
- RX buffer'ı chunk + dereference uygun akışla doldurulur; mesaj başına yeniden allocation yapılmaz.

Sınır kontrolleri:

- Tüm uzunluklar `checked_add`, `checked_mul`, `try_reserve` ile doğrulanır.
- Payload/RX boyutu taşmalarına karşı `MAX_*` sınırları zorlanır.
- Timeout, SLIP escape ve hatalı checksum akışları unit test edilir.

### 4.2 `esptool/reset.py`

Classic UART, USB-JTAG/Serial, watchdog ve özel reset zincirlerini içerir.

Rust hedefi: `reset.rs` ve reset strategy trait'leri.

Performans kuralları:

- Reset seçenekleri dinamik dispatch yerine enum/strategy seçimiyle işlensin.
- Zamanlayıcılar heap'e gereksiz thread açmadan tek gecikme scheduler içinde kontrol edilsin.
- Seri ayarlarında tekrar tekrar port açma/kapatma yapılmasın.
- Platform kodları yalnızca OS transport modülünde tutulur.

### 4.3 `esptool/targets/`

Her çip hedefinin ROM adresleri, register adresleri, chip özellikleri, güvenlik ve reset davranışları bulunur.

Rust hedefleri:

- `chips/mod.rs`: registry ve chip ID seçimi
- `chips/esp32.rs`, `esp32c3.rs`, ...: hedef özel metadata
- `chip.rs`: ortak trait ve sabitler
- `target.rs`: dinamik yetenek bayrakları

Hız kuralları:

- Chip registry statik/compile-time tabel olarak tutulur.
- Chip ID eşleşmesi lineer tarama yerine hash/map veya doğrudan match ile yapılır.
- Revision/variant kontrolü için gereksiz allocation yoktur.
- Ortak özelliği trait default yöntemiyle paylaş.

Desteklenen kaynak dosyaları:

- `esp8266.py`
- `esp32.py`
- `esp32c2.py`, `esp32c3.py`, `esp32c5.py`, `esp32c6.py`, `esp32c61.py`
- `esp32e22.py`
- `esp32h2.py`, `esp32h21.py`, `esp32h4.py`
- `esp32p4.py`
- `esp32s2.py`, `esp32s3.py`, `esp32s31.py`

### 4.4 `esptool/targets/stub_flasher/`

İki stub nesli (1 ve 2) ve hedef başına JSON binary payload'ları bulunur.

Rust hedefleri:

- Derleme zamanında veya lazy embed ile stub blob paketi
- Hedef/revizyon metadata index'i
- Stub `text`/`data` segmentlerini ayrı, sıralı yükleme

Performans kuralları:

- Base64 decode runtime yerine build script veya Rust `include_bytes!` pipeline ile yapılabilir.
- Sık kullanılan stub kodu memory-map/once-storage ile tek kez çözülür.
- Stub blob'u gereksiz kopya olmadan segmentlere bölünür.
- Yükleme sırası ve adresler hedef metadata ile sabitlenir.

## 5. Flash ve Firmware Katmanı

### 5.1 `esptool/cmds.py`

Bağlantı, flash erase/write/read, partition, mem read/write, verify, dump ve NAND akışlarının çoğu burada bulunur.

Rust modülleri:

- `commands/connect.rs`
- `commands/flash.rs`
- `commands/read.rs`
- `commands/erase.rs`
- `commands/verify.rs`
- `commands/nand.rs`
- `commands/ram.rs`
- `commands/security.rs`

Optimization hedefleri:

- Write/read bloklarını protocol MTU'ya göre çıkışta bir kez tamponlar.
- Büyük veri transferinde Python'un `bytes` zincirlerini Rust'ta `Buf`, `Chunk` ve `IoSlice` ile azaltır.
- Flash offset bölüntüsü batch planına çevrilir.
- Verify sırasında read + compare tek geçişte yapılır.
- MD5/SHA hesaplamalarında streaming hash API kullanılır.
- CRC/checksum için platform yerleşik/optimize crate seçeneği; ancak doğruluk önce gelir.
- Flash komutlarında paralel I/O kullanılmayabilir; protokol sıralaması değişmeden batch ve buffer coalescing uygulanır.

Dış davranış sınırları:

- Çalışma konumları, erase granularity ve `--force` politikaları korunur.
- Hata ve uyarı metinleri anahtar terim ve güvenlik anlamını kaybetmez.
- Yıkıcı işlemler için açık onay/force mechanismi kaldırılmaz.

### 5.2 `esptool/bin_image.py`

ELF ve ESP imaj header/segment parse, checksum, imza ve merge işlemleri.

Rust hedefleri:

- `image/elf.rs`
- `image/esp.rs`
- `image/segments.rs`
- `image/checksum.rs`
- `image/merge.rs`

Performans kuralları:

- Dosya okunurken `mmap` veya büyük chunk buffering kullanılabilir.
- ELF header ve segment tablosu borrow edilmiş slice üzerinden okunur.
- Tam segment sıralı I/O; araya gereksiz encode/decode eklenmez.
- Merge işlemlerinde girişleri bir kez indexleyip çıkış aralığına sıralı yaz.
- Binary dosya büyüklüğü için checked arithmetic ve reserve zorunlu.

### 5.3 `esptool/uf2_writer.py`

UF2 çıkışı üretir.

Rust hedefi: `image/uf2.rs`.

Performans kuralları:

- Sabit blok boyutlu encode ile tek geçiş.
- Her family/block için metadata cache.
- Chunklardan doğrudan dosya buffer'ına yazma.

## 6. Güvenlik Katmanı

### 6.1 `espsecure/`

RSA/ECDSA imzalama, digest oluşturma, flash şifreleme, AES-XTS ve HSM/SDC işlemlerini içerir.

Kaynak dosyalar:

- `espsecure/__main__.py`
- `espsecure/__init__.py`
- `espsecure/esp_hsm_sign/`
- `espsecure/esp_sdc/`

Rust hedefleri:

- `espsecure-cli`
- `security/sign.rs`
- `security/digest.rs`
- `security/aes_xts.rs`
- `security/hsm.rs`
- `security/sdc.rs`

Performans kuralları:

- Crypto işlemleri güvenlik kaybına yol açmıyorsa streaming API kullanılır.
- Anahtar ve secret veriler string'e dönüştürülmez.
- PEM/DER parse önbelleğe alınır ancak secret lifetime'i kontrollü tutulur.
- Görüntü imzasında hash, ardından signature segmentleri tek plan içinde ilerler.

Önemli ayrım:

- Güvenlik hızından önce doğru anahtar, digest, signature ve padding uyumu gelir.
- Rust crates'lerin audited, LICENSE uyumlu ve maintainer kabulü olan sürümleri seçilir.

### 6.2 `espefuse/`

Yıkıcı eFuse işlemleri, chip özel alan tanımları ve sanal simülasyon katmanı.

Rust hedefleri:

- `efuse/mod.rs`
- `efuse/fields.rs`
- `efuse/operations.rs`
- `efuse/mem_definition.rs`
- `efuse/emulator.rs`
- `efuse/chips/<chip>/`
- `efuse/defs/*.yaml`

Kaynaklar:

- `espefuse/efuse/base_fields.py`
- `espefuse/efuse/base_operations.py`
- `espefuse/efuse/bitstring.py`
- `espefuse/efuse/csv_table_parser.py`
- `espefuse/efuse/emulate_efuse_controller_base.py`
- `espefuse/efuse_defs/*.yaml`
- Chip alt dizinlerindeki `fields.py`, `mem_definition.py`, `operations.py`

Performans kuralları:

- eFuse tanımları derivation/build sırasında compile-time table'a dönüştürülebilir.
- Lookup'lar map yerine struct/enum index ile yapılır.
- Burn planı atomik doğrulama adımlarıyla hazırlanır; sonra tek yürütme akışı uygulanır.
- Emulator, binary fixture ve beklenen çıktı için düşük overhead'li fake transport içerir.

## 7. CLI ve Yardımcı Katmanlar

### 7.1 `esptool/__init__.py` ve `__main__.py`

Versiyon, dışa aktarılan API ve top-level CLI orkestrasyonu.

Rust hedefi:

- `crates/esptool/src/lib.rs`
- `crates/esptool-cli/src/main.rs`

### 7.2 `esptool/cli_util.py`

Ortaya çıkarılmış yardımcılar:

- `ArgParser`, `Cli`, `get_default`, `get_port_count`, `list_ports`, `update_check`, `check_stdout_encoding`

Hız kuralları:

- CLI parse başına bağımlılık yüklenmez; command seçimi önceden statik tabloda tutulur.
- Seroloji/port discovery yalnızca ihtiyaç duyulan komutta çalışır.
- Update-check ağ işi arka planda veya kullanıcı açıkça istediğinde yapılır.
- Terminal encoding ve rich output'lar hot data yolunu etkilemez.

### 7.3 `esptool/config.py`

Kullanıcı config dosyaları ve varsayılan ayarları içerir.

Hız kuralları:

- Config tek kez parse edilir.
- Değerler `Arc`/borrow edilmiş config ile paylaşılır.
- CLI flag'ları config dosyası üzerine son aşamada uygulanır.

### 7.4 `esptool/logger.py`

Log düzeyleri, format ve çıktıyı yönetir.

Hız kuralları:

- Aktif log seviyesi altında log argümanı değerlendirmesi yapılmaz.
- Hot I/O logları formatlanmış ama düşük hacimde tutulur.
- Binary dump'ı yalnızca açık verbose modda ve stream halinde üretir.

## 8. RFC2217 Sunucusu

Kaynak:

- `esp_rfc2217_server.py`
- `esp_rfc2217_server/__main__.py`
- `esp_rfc2217_server/esp_port_manager.py`
- `esp_rfc2217_server/redirector.py`

Rust hedefi: ayrı `rfc2217` binary veya workspace crate'i.

Performans kuralları:

- Event loop üzerinde blocking serial read yapılmaz.
- RX/TX bufferları bounded queue ile kullanılır.
- Telnet protocol parser tek pass'tır.
- Reset ve modem control işlemleri seri I/O için önbelleklenir.

## 9. Test Eşleme

Kaynak testleri Rust'a taşınırken `test/` dosyalarının görevi:

- `test/test_esptool.py`: protokol ve firmware komutları
- `test/test_esptool_sdm.py`: SDM akışları
- `test/test_esptool_sdc.py`: SDC akışları
- `test/test_nand_cmds.py`: NAND komutları
- `test/test_nand_hw.py`: dedicated board gerektiren NAND donanım testi
- `test/test_espsecure.py`: signing/encryption
- `test/test_espsecure_hsm.py`: HSM
- `test/test_espefuse.py`: eFuse alan ve burn simülasyonu
- `test/test_imagegen.py`, `test/test_image_info.py`: imaj üretme ve parse
- `test/test_merge_bin.py`: binary merge
- `test/test_modules.py`: module export ve import
- `test/test_stub_plugin.py`: stub plugin
- `test/test_logger.py`: logging
- `test/test_bitstring.py`: bit dizi işlemleri
- `test/elf2image/`, `test/images/`, `test/secure_images/`: binary fixture'lar

Test bağımlılığı:

- Rust unit testler: hızlı, hardware-free
- Mock transport: deterministik düşük gecikme simülasyonu
- Differential test: Python fixture ve beklenen sonuçların Rust sonuçlarıyla karşılaştırılması
- Property/fuzz: SLIP, image parse, length ve offset sınırları
- Benchmark: flash block, SLIP, ELF parse ve stub load ölçümleri

Donanım testi kuralı:

- `test/test_esptool.py --port <port> --chip <chip> --baud <baud>` ve `test/test_esptool_sdm.py` gibi bağlama gerektiren testler yalnızca kullanıcı adına açık bir dedicated development board verilirse çalıştırılır.
- `test/test_nand_hw.py` ve eFuse burn işlemleri üretim cihazında veya kimliği belirsiz board üzerinde çalıştırılmaz.

## 10. Performans Hedefleri

Sayısal hedefler ilk ölçüm alınmadan nihai SLO olarak kabul edilmez.

Öncelikli ölçümler:

- Seri sync + connect süresi
- SLIP encode/decode throughput
- Stub yükleme süresi
- Flash block read/write throughput
- ELF image parse süresi
- MD5/SHA verify süresi
- eFuse table lookup süresi
- Port discovery süresi
- CLI cold-start süresi
- Heap allocation sayısı ve peak memory

Zorunlu metrikler:

- `p50`, `p95`, `p99` latency
- byte/s throughput
- allocation count
- peak allocation
- CPU usage
- retry count
- timeout count
- binary size

## 11. Optimize Edilmeyecek Alanlar

Şunlarda erken mikro-optimizasyon yapılmaz:

- Bilinmeyen hot path'e branch eklemek
- Güvenlik zinciri ve burn işlemlerini hız uğruna seriize dışındaki akışta bırakmak
- Verify yapmadan write hızını artırmak
- Hatalı timeout'u gizlemek
- Release/Debug farkını benchmark'e yansıtmamak
- `unsafe` ile gelişigüzel binary kısaltma

## 12. Portlama Sırası

1. Workspace, crate sınırları, hata türleri ve transport trait'i.
2. SLIP ve ROM protocol mock testleri.
3. Sync, chip detection, reset ve register işlemleri.
4. Stub yükleme ve temel target registry.
5. Flash read/erase/write/verify.
6. ELF/ESP image generation ve parse.
7. ESP8266/ESP32 aileleri için geniş chip desteği.
8. eFuse emulator ve read işlemleri.
9. espsecure signing/digest/encryption.
10. RFC2217 ve uzaktan seri destek.
11. CLI parity, docs, benchmark ve release paketleme.

## 13. Belgeleme Bağımlılıkları

- Mimarisi: `RustESP/ARCHITECTURE.md`
- Modül açılımı: `RustESP/MODULE_PLAN.md`
- Rust bağımlılıkları: `RustESP/RUST_STACK.md`
- Wire formatı: `RustESP/WIRE_PROTOCOL.md`
- Chip desteği: `RustESP/CHIP_SUPPORT.md`
- Test planı: `RustESP/TEST_STRATEGY.md`
- Güvenlik: `RustESP/SECURITY.md`
- Kararlar: `RustESP/DECISIONS.md`

## 14. Tamamlanma Tanımı

Bir modül portlandı sayılması için:

- Python davranışıyla aynı edge-case ve hata anlamı korunmalıdır.
- En az unit, mock ve fixture testleri geçmelidir.
- Kritik binary işlemler checked arithmetic ve sınır kontrolü içermelidir.
- En az bir benchmark ve allocation ölçümü bulunmalıdır.
- GPL lisansı ve bağımlılık lisansları gözden geçirilmelidir.
- İlgili `PROGRESS.md` girdisi güncellenmelidir.
- Pre-commit ve test yönergelerine uyulmalıdır.
