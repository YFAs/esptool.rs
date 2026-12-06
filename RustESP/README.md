# RustESP Port Planı

## Amaç

Bu klasör, `YFAs/esptool.rs` deposundaki Python tabanlı esptool projesinin Rust diline **baştan portlanması** için yaşayan proje planıdır. Hedef, mevcut Python sürümünün işlevsel davranışını korurken Rust dilinin tip güvenliği, tekil hata modeli ve statik derleme avantajlarını kullanmak; mevcut sürümün yerine geçmek için aşamalı, test edilebilir bir port oluşturmak.

## Onay durumu

- Kullanıcı ifadelerine göre proje bakımcıları Rust portuna onay vermiştir.
- Port açılışı için gereksiz issue/PR işlemi yapılmayacaktır.
- Bu klasördeki belgeler port mimarisini, kapsamı ve ilerlemeyi tanımlar.

## Kaynak sürüm

- Depo: `YFAs/esptool.rs`
- Repo ID: `1485554259`
- Tanım: Serial utility for flashing, provisioning, and interacting with Espressif SoCs.
- Kaynak sürümün sürüm bilgisi: `esptool/__init__.py` içinde `5.7.0` olarak kaydedilmiş.
- Ana kaynak dili: Python 3.10+.
- Hedef dil: Rust.
- Lisans: GNU GPL-2.0-or-later.

## Port kapsamı

Port aşağıdaki ana işlev alanlarını kapsamalıdır:

1. Seri port keşfi ve bağlantı.
2. ESP ROM bootloader ve flasher stub protokolü.
3. Çip algılama ve çip spesifik hedef tanımları.
4. Flash okuma, yazma, silme, doğrulama ve imaj işlemleri.
5. `espsecure`: güvenli önyükleme imzalama ve flash şifreleme.
6. `espefuse`: eFuse okuma, yazma ve koruma işlemleri.
7. RFC2217 uzak seri port sunucusu.
8. Rust kütüphane API'si ve CLI uygulamaları.

## İlk hedef: davranış uyumluluğu

İlk sürüm, kaynak Python projesinin aşağıdaki dış davranışlarını korumayı hedeflemelidir:

- Temel komutların anlamı ve sonucu.
- Çip ve port seçenekleri.
- Reset zincirleri.
- SLIP paket formatı ve bootloader komut protokolü.
- Flasher stub yükleme ve yükseltme akışı.
- Flash veri bütünlüğü kontrolleri.
- Güvenlik kontrolleri ve tehlikeli işlem uyarıları.
- Hata metinlerinin anlaşılır ve teşhis edilebilir olması.

## Depo içindeki ana kaynak alanları

- `esptool/loader.py`: ROM/stub protokolü, SLIP iletişimi, port ve reset akışı.
- `esptool/cmds.py`: bağlantı, flash, NAND, imaj ve güvenlik işlemleri.
- `esptool/__init__.py`: CLI orkestrasyonu ve mevcut sürüm bilgisi.
- `esptool/bin_image.py`: ELF ve ESP firmware image biçimleri.
- `esptool/reset.py`: klasik, USB-JTAG/Serial, özel ve watchdog resetleri.
- `esptool/targets/`: çip hedefleri, bellek haritaları, flash/eFuse özellikleri ve stub tanımları.
- `esptool/targets/stub_flasher/`: base64 ile paketlenmiş hedef stub JSON dosyaları.
- `espsecure/`: RSA/ECDSA, HSM, AES-XTS, Secure Boot ve SDC işlemleri.
- `espefuse/`: eFuse tanımları, alanlar, işleme katmanı ve sanal eFuse denetleyicisi.
- `esp_rfc2217_server/`: RFC2217 port yönlendirme/reset davranışı.
- `test/`: host, modül, imaj, eFuse, güvenlik ve donanım testleri.
- `docs/en/`: kullanıcı belgeleri ve mimari açıklamalar.

## Çalışma prensibi

1. Kaynak Python kodunun davranışını modül/modül çıkar.
2. Donanım adreslerini ve protokol sabitlerini hedef tanımlarında topla.
3. Rust'ta önce güvenli veri yapıları ve hata tipleri oluştur.
4. Seri taşımayı testler ve mock transport ile doğrula.
5. Çip hedeflerini artımlı ekle.
6. Her aşamada Python sürümüne karşı entegrasyon testleri çalıştırılabilir hale getir.
7. Donanım testleri yalnızca kullanıcı tarafından isimlendirilmiş özel development board varsa uygulanmalıdır.

## Kapsam dışı başlangıç varsayımları

İlk iterasyonda aşağıdakiler kapsamın genişlemesini geciktirmelidir:

- Eski/ beta çiplerin tam desteği.
- HSM donanım entegrasyonunun tüm PKCS#11 özellikleri.
- Çalıştırılabilir görsel arayüz.
- Python API ile yüzde yüz sembolik API uyumluluğu.
- Eski komut adlarının sonsuz geri uyumluluğu.

## Kesin portlama kuralları

- `unwrap` ve `expect` sadece testlerde veya hiç gerçekleşmemesi kanıtlanmış invariantlarda kullanılacaktır.
- Doğrudan `unsafe` kullanılmayacak; gerekirse kısıtlı modül ve açıklamalı güvenlik gerekçesi uygulanacaktır.
- SLIP çerçeveleme bağımsız olarak fuzz/test edilecektir.
- Büyük binary işlemlerine heap'e gereksiz kopya yapılmayacaktır.
- Kritik uzunluklar `checked_add`, `checked_mul` veya eşdeğer kontrollerle hesaplanacaktır.
- Flash/eFuse işlemlerinde yıkıcı etkiler için açık güvenlik kuralları korunacaktır.
- Python test fixture ve beklenen çıktı değerleri port testlerinde kullanılabilir kanıt olarak tutulacaktır.

## Çalışma dizini

Tüm port belgeleri şu klasörde tutulacaktır:

```text
RustESP/
  README.md
  SOURCE_MAP.md
  ARCHITECTURE.md
  MODULE_PLAN.md
  RUST_STACK.md
  CHIP_SUPPORT.md
  TEST_STRATEGY.md
  WIRE_PROTOCOL.md
  CLI_DESIGN.md
  SECURITY.md
  ROADMAP.md
  PROGRESS.md
  DECISIONS.md
```

## Lisans uyumu

Port, GPL-2.0-or-later lisansı altında hazırlanmalıdır. Yeni dosyalarda SPDX başlığı kullanılmalı ve üçüncü taraf Rust bağımlılıklarının lisansları uyumluluk açısından kontrol edilmelidir.
