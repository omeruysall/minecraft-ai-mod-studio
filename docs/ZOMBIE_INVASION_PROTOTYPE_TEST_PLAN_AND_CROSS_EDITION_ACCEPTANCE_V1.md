# Zombie Invasion — Prototype Test Plan and Cross-Edition Acceptance Criteria v1

**Status:** Proposed test specification; not approved or executed  
**Date:** 2026-11-29  
**Targets:** Java 26.3 + Fabric; Bedrock 26.60 + stable `@minecraft/server` 2.11.0; experimental APIs disabled  
**Machine-readable companion:** `schemas/zombie-invasion-prototype-test-plan.v1.json`  
**Source scope:** 84 candidate features (72 Tier A, 12 Tier B); all remain unapproved.

## 1. Purpose and execution rule

This plan converts the eight prototype gates into **62 test cases**. Each case must run independently on both target editions. A Java pass does not imply Bedrock support, and vice versa.

No test result may be inferred from documentation, source inspection or successful packaging alone. Runtime evidence must identify exact Minecraft version, loader/API version, project revision, scenario, seed, logs and artifact SHA-256.

## 2. Test inventory

| Gate | Test focus | Cases |
|---|---|---:|
| P-01 | Özel zombi varlığı ve yapay zekâ | 8 |
| P-02 | Yakın dövüş, ateşli silah, cephane ve ses | 10 |
| P-03 | Sırt çantası, envanter ve kayıt güvenliği | 9 |
| P-04 | Tarif ve ganimet | 7 |
| P-05 | Oyuncu durumu, POI keşfi ve kalıcılık | 7 |
| P-06 | HUD ve bağlamsal bildirim | 5 |
| P-07 | Build, paketleme ve temiz kurulum | 8 |
| P-08 | Üç işlevsel landmark ve harita | 8 |
| **Total** | **Both target editions independently** | **62** |

Severity distribution: 42 critical, 19 major, 1 minor. All cases start as `not_run`.

## 3. Global acceptance invariants

1. **Server authority:** damage, ammo, durability, loot, player state and POI discovery are validated and committed by the authoritative world runtime.
2. **Item conservation:** for every transfer/craft/reload/death operation, calculate item counts before and after. Any unexplained item creation or loss is a critical failure.
3. **Idempotency:** replaying the same action ID must not repeat damage, consume a second bullet, grant a second loot reward or rediscover a POI.
4. **Persistence:** close/reopen, chunk reload and supported migration must preserve all durable state. Corrupt data must not reset the entire world.
5. **Determinism:** fixed seed + fixed initial state + fixed event sequence must produce the same normalized outcome within each target. Java and Bedrock need not use the same PRNG implementation; they must satisfy the same expected fixture result.
6. **Parity:** compare normalized gameplay outcomes, not native engine internals or pixel-identical UI.
7. **No experimental APIs:** Bedrock test configuration must use stable API 2.11.0 only.
8. **Evidence:** every executed test gets a separate evidence record; screenshots alone are insufficient for stateful/authority tests.

## 4. P-01 — Zombie entity, navigation and AI

**Feature IDs:** ENT-001, ENT-003, ENT-006, ENT-007, ENT-008, ENT-016, ENT-012, ENT-017.

**Objective:** prove one custom zombie end-to-end before implementing the full Walker/Runner/Brute roster.

### P01-01 — Temiz dünyada varlık kaydı
- Preconditions: Boş test dünyası; hedef sürüm tam eşleşmiş
- Steps: Walker spawn komutu/fixture ile bir varlık üret
- Expected: Varlık tek kez oluşur; doğru namespace/type ID ile kaydedilir; yükleme hatası yoktur
- Severity: **CRITICAL**
- Targets: Java and Bedrock, separately

### P01-02 — Model ve hitbox uyumu
- Preconditions: Walker görünür, sabit test konumunda
- Steps: Ön, yan, arka görünüş; ayak zemini; yakın/uzak mesafe kontrolü
- Expected: Model görünür; hitbox modelle kabul edilen tolerans içinde; zemine gömülme/uçma yok
- Severity: **MAJOR**
- Targets: Java and Bedrock, separately

### P01-03 — Animasyon durumları
- Preconditions: Walker idle, move, attack, hurt ve death durumlarına girebilir
- Steps: Durumları kontrollü sırayla tetikle
- Expected: Her durum doğru animasyon/ses/partikül ile oynar; aynı anda çakışan ana animasyon yok
- Severity: **MAJOR**
- Targets: Java and Bedrock, separately

### P01-04 — Engel ve navigasyon
- Preconditions: Walker ile oyuncu arasında duvar, kapı, köşe ve 1 blok engel testleri
- Steps: Oyuncu sabit ve hareketli hedef olarak sırayla kullanılır
- Expected: Walker ulaşılabilir hedefe native pathfinding ile yönelir; duvar içinden geçmez; takılma watchdog sınırını aşmaz
- Severity: **CRITICAL**
- Targets: Java and Bedrock, separately

### P01-05 — Hedef ve tehdit seçimi
- Preconditions: Oyuncu görünürlük ve ses menzili sınırlarında
- Steps: Görüşe gir/çık; ses olayı üret; menzil dışına çık
- Expected: Hedef edinme/bırakma kuralları deterministik sınırlar içinde; geçersiz hedef seçilmez
- Severity: **MAJOR**
- Targets: Java and Bedrock, separately

### P01-06 — Hasar ve ölüm
- Preconditions: Bilinen sağlık/hasar fixture değerleri
- Steps: Bir kontrollü saldırı, ölüm eşiği altı/üstü vuruş
- Expected: Hasar bir kez uygulanır; sağlık negatif olmaz; ölüm/loot olayı tek kez
- Severity: **CRITICAL**
- Targets: Java and Bedrock, separately

### P01-07 — Spawn limiti ve temizleme
- Preconditions: Bölge spawn cap ve despawn parametreleri tanımlı
- Steps: Cap'e kadar üret; cap üstü talep et; oyuncu bölgeden uzaklaşsın
- Expected: Cap aşılmaz; uzak simülasyon sınırlı; oyuncu yakınında aktif varlık kaybolmaz
- Severity: **MAJOR**
- Targets: Java and Bedrock, separately

### P01-08 — Chunk/world reload
- Preconditions: Walker kaydedilebilir konumda
- Steps: Chunk unload/reload ve dünya kapat/aç
- Expected: Desteklenen persistence politikasıyla konum/sağlık/kimlik korunur; kopya varlık oluşmaz
- Severity: **CRITICAL**
- Targets: Java and Bedrock, separately


**Gate exit:** all critical cases pass on both targets; navigation, entity state and spawn caps are recorded. Walker is only the initial prototype; Runner and Brute require later archetype-specific regression cases before full roster acceptance.

## 5. P-02 — Melee, firearm, ammunition, durability and noise

**Feature IDs:** ITEM-005, ITEM-009, COM-001, COM-002, COM-003, COM-004, COM-010, ENT-008.

**Objective:** verify the combat authority boundary and the complete shot/reload/noise loop.

### P02-01 — Yakın dövüş menzil sınırı
- Preconditions: Sabit hedef ve bilinen silah reach değeri
- Steps: Menzil içinde ve dışında saldır
- Expected: İçeride kabul edilen tek hasar; dışarıda sıfır hasar ve sıfır dayanıklılık tüketimi
- Severity: **CRITICAL**

### P02-02 — Ateşli silah temel atış
- Preconditions: Şarjör 5, yedek 20, hedef sabit
- Steps: Bir geçerli atış yap
- Expected: Şarjör 4; yedek 20; hedefte tanımlı hasar; tek weapon_fired ve noise_emitted olayı
- Severity: **CRITICAL**

### P02-03 — Cephane yok
- Preconditions: Şarjör 0, yedek 0
- Steps: Ateş et
- Expected: Atış reddedilir; hasar/mermi/ses/cephane yan etkisi oluşmaz; kullanıcıya anlaşılır geri bildirim
- Severity: **CRITICAL**

### P02-04 — Doldurma atomikliği
- Preconditions: Şarjör 2/5, yedek 7
- Steps: Doldurma başlat; bitmeden eylemi iptal et; tekrar doldur
- Expected: İptalde kural tanımlı; tamamlandığında şarjör 5, yedek 4; toplam mermi korunur
- Severity: **CRITICAL**

### P02-05 — Aynı istek kimliğinin tekrarı
- Preconditions: Tek atış için sabit action/event ID
- Steps: Aynı atış isteğini iki kez gönder
- Expected: İkinci istek reddedilir/idempotent; ikinci hasar ve ammo tüketimi yok
- Severity: **CRITICAL**

### P02-06 — Geçersiz menzil/duvar arkası isabet
- Preconditions: Hedef menzil dışında veya görüş hattı kapalı
- Steps: İstemci vuruş talebi gönder
- Expected: Sunucu isabeti reddeder; hedef sağlığı değişmez; ammo tüketimi tanımlı başarısız-atış politikasına uyar
- Severity: **CRITICAL**

### P02-07 — Ses olayı ve zombi tepkisi
- Preconditions: İki zombi: biri ses menzilinde, biri dışında
- Steps: Silahı ateşle; olay izini ve AI hedefini gözle
- Expected: Tek ses olayı; yakın zombi tehdit kuralına göre yönelir; dışarıdaki zombi eşik dışındaysa tepki vermez
- Severity: **MAJOR**

### P02-08 — Dayanıklılık ve kırılma
- Preconditions: Silah/alet dayanıklılığı düşük ve yüksek durumlarda
- Steps: Saldırıları tekrarla; sıfır dayanıklılık sınırını aş
- Expected: Dayanıklılık tek kez ve doğru miktarda azalır; sıfır altına inmez; kırık eşya kurala göre kullanılamaz
- Severity: **MAJOR**

### P02-09 — Hasar kaynağı ve zırh
- Preconditions: Walker hedefi ve test hasar türleri
- Steps: Aynı saldırıyı farklı direnç profillerine uygula
- Expected: Ortak hasar sözleşmesindeki hesaplama iki hedefte aynı normalize sonucu verir
- Severity: **MAJOR**

### P02-10 — Hızlı tıklama/ateş spam
- Preconditions: Cooldown tanımlı
- Steps: Cooldown boyunca tekrarlı ateş/atak talebi gönder
- Expected: Sunucu cooldown uygular; fazladan mermi/hasar üretilmez; çökme olmaz
- Severity: **CRITICAL**


**Gate exit:** no invalid hit, duplicate damage, duplicate ammo consumption or missing noise event. Any Bedrock limitation around aim/recoil/first-person feedback must be recorded separately from core hit/ammo parity.

## 6. P-03 — Backpacks, inventory and persistence safety

**Feature IDs:** ITEM-001, ITEM-007, ITEM-009, UI-003, ENT-017, QA-013.

**Objective:** validate storage capacity, transfer atomicity, no nested backpacks, save/reload and Bedrock stable-API UI feasibility.

### P03-01 — Çanta kapasite sınırı
- Preconditions: Bir test çantası, boş envanter, bilinen kapasite C
- Steps: C slot doldur; C+1. öğeyi eklemeyi dene
- Expected: C kapasite kabul edilir; C+1 reddedilir/oyuncu envanterinde kalır; eşya kaybı yok
- Severity: **CRITICAL**

### P03-02 — Kısmi stack aktarımı
- Preconditions: Oyuncuda 64 stack, çantada 10 boşluk
- Steps: 54 adet aktar
- Expected: Tam 54 taşınır; kaynak 10 kalır; hedef 54 olur; toplam 64 korunur
- Severity: **CRITICAL**

### P03-03 — Tam dolu hedef
- Preconditions: Çanta dolu, oyuncuda ek eşya
- Steps: Aktarım yap
- Expected: Aktarım reddedilir; iki envanter de değişmeden kalır
- Severity: **CRITICAL**

### P03-04 — Çanta iç içe koyma engeli
- Preconditions: Bir çanta içinde ikinci çanta talebi
- Steps: Nested backpack aktarımını dene
- Expected: İşlem reddedilir; döngüsel/sonsuz kapasite oluşmaz
- Severity: **CRITICAL**

### P03-05 — Eşzamanlı transfer yarışı
- Preconditions: Aynı slot/stack için iki hızlı transfer isteği
- Steps: İki isteği aynı tick/işlem penceresinde tetikle
- Expected: Sonuç atomik ve tutarlı; negatif stack, kopya veya kayıp yok
- Severity: **CRITICAL**

### P03-06 — Kaydet/yükle
- Preconditions: Çantada farklı stack ve hasarlı item verisi
- Steps: Dünyayı kaydet, kapat, tekrar aç
- Expected: Slot sırası, miktar, item ID ve desteklenen metadata korunur
- Severity: **CRITICAL**

### P03-07 — Ölüm/düşürme politikası
- Preconditions: Çanta dolu ve oyuncu ölüm durumunda
- Steps: Ölüm politikasını tetikle
- Expected: Onaylanan politika uygulanır; çanta ve içeriği çift kopyalanmaz/kaybolmaz
- Severity: **CRITICAL**

### P03-08 — Bozuk kayıt kurtarma
- Preconditions: Test dünyasının kopyasında hatalı/eksik çanta kaydı
- Steps: Dünyayı yükle
- Expected: Tüm dünya sıfırlanmaz; kayıt karantinaya alınır/diagnostic üretilir; kurtarılabilir veri korunur
- Severity: **CRITICAL**

### P03-09 — Bedrock UI/UX uygulanabilirliği
- Preconditions: Bedrock stabil API hedefi, çanta örneği
- Steps: Çantayı aç, taşı, kapat, yeniden aç; touch ve gamepad girişleri dene
- Expected: Çanta içeriği güvenilir şekilde yönetilir; kabul edilen UX sözleşmesini karşılar; beta API gerekmez
- Severity: **CRITICAL**


**Hard blocker:** if Bedrock cannot deliver a persistent and understandable backpack interaction using stable APIs, the team must revise the design or obtain approval for a clearly documented native-container fallback. Do not claim equivalent custom backpack UI without evidence.

## 7. P-04 — Crafting and loot

**Feature IDs:** CRAFT-001, CRAFT-010, ITEM-001, ITEM-003.

**Objective:** preserve vanilla Crafting Table behavior while adding one mod recipe and one deterministic loot table.

### P04-01 — Vanilla Crafting Table korunumu
- Preconditions: Temiz dünya ve vanilla tarifler
- Steps: Vanilla tariflerini aç ve craft et
- Expected: Vanilla Crafting Table ve tarifleri çalışmaya devam eder; mod bunları bozmaz
- Severity: **CRITICAL**

### P04-02 — Bir mod tarifi
- Preconditions: Bir temel mod eşyası tarifi ve yeterli malzeme
- Steps: Tarifi craft et
- Expected: Doğru çıktı miktarı; doğru malzeme tüketimi; çift çıktı yok
- Severity: **CRITICAL**

### P04-03 — Eksik malzeme
- Preconditions: Tarif için bir malzeme eksik
- Steps: Craft girişimini yap
- Expected: İşlem reddedilir; malzeme/çıktı değişmez
- Severity: **MAJOR**

### P04-04 — Loot ağırlıkları
- Preconditions: Sabit seed ve tanımlı loot tablosu
- Steps: Aynı fixture'ı iki kez çalıştır
- Expected: Aynı seed ve bağlamda aynı normalize sonuç; ağırlık toplamı geçerli
- Severity: **MAJOR**

### P04-05 — Loot sınırları
- Preconditions: Minimum/maksimum drop sayısı
- Steps: Çoklu simülasyon ve sınır seed'leri
- Expected: Drop sayısı sınırlar içinde; geçersiz item ID yok; negatif miktar yok
- Severity: **MAJOR**

### P04-06 — Loot bir kez ödüllendirme
- Preconditions: Bir container/POI loot ID
- Steps: Aç, kaydet/yükle, tekrar aç
- Expected: Loot yeniden verilemez; depleted state korunur
- Severity: **CRITICAL**

### P04-07 — İki hedef tarif/loot parity
- Preconditions: Aynı tarif ve seed fixture'ı
- Steps: Java ve Bedrock'ta ayrı ayrı çalıştır
- Expected: Çıktı item ID/miktar ve loot sonucu ortak sözleşmeyle eşleşir
- Severity: **MAJOR**


**Gate exit:** vanilla crafting remains intact; mod recipe consumes exact ingredients; loot cannot be farmed repeatedly from one depleted source.

## 8. P-05 — Player state, POI discovery and save/load

**Feature IDs:** PLY-001, PLY-002, PLY-003, WORLD-013, STRUCT-010, ENT-017, QA-013.

**Objective:** prove durable player/world state and one-time discovery behavior.

### P05-01 — Oyuncu alanı değişimi
- Preconditions: Stamina/attribute başlangıç değeri tanımlı
- Steps: Bir stamina tüketimi ve toparlanma senaryosu çalıştır
- Expected: Değerler sınırlandırılır; ortak state transition ile eşleşir
- Severity: **MAJOR**

### P05-02 — POI ilk keşif
- Preconditions: Market undiscovered
- Steps: Keşif alanına gir
- Expected: Market discovered olur; tek event ve tek ödül
- Severity: **CRITICAL**

### P05-03 — POI tekrar keşif
- Preconditions: Market already discovered
- Steps: Alan dışına çıkıp tekrar gir
- Expected: İkinci ödül/event yok; durum değişmez
- Severity: **CRITICAL**

### P05-04 — Üç landmark kayıtları
- Preconditions: Market, Hospital, Police Station kayıtları
- Steps: Her birini keşfet; kaydet/yükle
- Expected: Üç ID, konum ve discovery state korunur
- Severity: **CRITICAL**

### P05-05 — World restart
- Preconditions: Oyuncu state ve POI state kayıtlı
- Steps: Dünyayı kapat/aç
- Expected: Kayıtlı alanlar korunur; varsayılanlara sessiz reset yok
- Severity: **CRITICAL**

### P05-06 — Şema migration
- Preconditions: Önceki desteklenen schema fixture'ı
- Steps: Yeni sürümle yükle
- Expected: Deterministik migration; alan kaybı yok; migration version ilerler
- Severity: **CRITICAL**

### P05-07 — Bozuk veri
- Preconditions: Bozuk oyuncu veya POI kaydı
- Steps: Test kopyasında yükleme
- Expected: Hata teşhisi; world load güvenli; diğer kayıtlar korunur
- Severity: **CRITICAL**


**Gate exit:** Market, Hospital and Police Station IDs remain stable and their discovery state survives restart. Migration and malformed-record recovery are mandatory before save format freeze.

**Persistence design reference:** `docs/ZOMBIE_INVASION_PERSISTENCE_SAVE_MIGRATION_AND_RECOVERY_DESIGN_V1.md` and `schemas/zombie-invasion-persistence-design.v1.json` refine the existing P05-04 through P05-07 assertions. They specify staged migration, interruption before/after commit, duplicate transaction replay, checkpoint fallback, malformed-record quarantine and no silent reset. These are assertion refinements only: the suite remains 62 cases, and P-05 remains `not_run` on both targets until real evidence exists. The record families, atomic consistency groups and 16 fault-injection boundaries are enumerated in `docs/ZOMBIE_INVASION_PERSISTENCE_RECORD_CATALOG_AND_FAULT_INJECTION_MATRIX_V1.md` and `schemas/zombie-invasion-persistence-record-catalog.v1.json`.

## 9. P-06 — HUD and contextual interaction

**Feature IDs:** UI-001, UI-008, PLY-001, PLY-003.

**Objective:** show authoritative player status and relevant POI prompts on each target, while accepting platform-native UI differences.

### P06-01 — Temel HUD alanları
- Preconditions: Can, stamina ve etkileşim bağlamı hazır
- Steps: HUD'ı aç; değerleri değiştir
- Expected: Gösterilen değerler authoritative state ile eşleşir; stale value sınırı belirlenir
- Severity: **MAJOR**

### P06-02 — Bağlamsal etkileşim
- Preconditions: Market/Hospital/Police Station etkileşim noktası
- Steps: Yaklaş, uzaklaş, etkileşim tuşu/formu kullan
- Expected: Yalnızca menzil içinde doğru prompt; menzil dışı prompt kapanır
- Severity: **MAJOR**

### P06-03 — Bedrock touch/gamepad
- Preconditions: Bedrock hedef cihaz girişi
- Steps: HUD/form navigasyonunu touch ve gamepad ile dene
- Expected: Kritik eylemler klavye/mouse gerektirmeden erişilebilir veya sınırlama açıkça belgeli
- Severity: **MAJOR**

### P06-04 — HUD değer manipülasyonu
- Preconditions: İstemci tarafında sahte değer/istek denemesi
- Steps: Client state'i değiştirerek sunucuya istek gönder
- Expected: Sunucu authoritative state'i korur; sahte can/stamina kabul edilmez
- Severity: **CRITICAL**

### P06-05 — Erişilebilirlik ve okunabilirlik
- Preconditions: Farklı çözünürlük ve GUI scale
- Steps: HUD'ı farklı ekranlarda kontrol et
- Expected: Kritik metin kesilmez; kontrast/ölçek kabul edilen okunabilirlik eşiğini karşılar
- Severity: **MINOR**


**Gate exit:** critical status values and interaction outcomes match the shared contract. Pixel-identical UI is not required; semantic parity is.

## 10. P-07 — Reproducible build, packaging and clean installation

**Feature IDs:** BASE-001, BASE-002, BASE-004, BASE-008, BASE-009, BASE-011, SHIP-001, SHIP-002, SHIP-003, SHIP-004, SHIP-005, SHIP-006, SHIP-008, SHIP-010, SHIP-011, SHIP-012, QA-001, QA-002, QA-004, QA-008.

**Objective:** prove that a clean checkout can produce installable target-specific artifacts and that independent clean profiles can load them.

### P07-01 — Java temiz build
- Preconditions: Temiz checkout; Java 26.3, seçilen JDK/Gradle/Fabric sürümleri
- Steps: Build pipeline çalıştır
- Expected: JAR üretildi; exit code 0; bağımlılık sürümleri kilitli; checksum oluşturuldu
- Severity: **CRITICAL**

### P07-02 — Bedrock paket doğrulama
- Preconditions: BP/RP kaynakları ve sabit 2.11.0 stable API
- Steps: JSON, manifest ve dependency validator çalıştır
- Expected: Şema/UUID/dependency hatası yok; beta/experimental dependency yok
- Severity: **CRITICAL**

### P07-03 — Java temiz kurulum
- Preconditions: Yeni test profili, yalnızca gerekli Fabric bağımlılıkları
- Steps: JAR'ı kur; yeni dünya oluştur
- Expected: Mod yüklenir; registry/asset crash yok; doğru sürüm raporlanır
- Severity: **CRITICAL**

### P07-04 — Bedrock temiz import
- Preconditions: Yeni Bedrock test profili
- Steps: mcaddon/mcworld içe aktar; BP/RP etkinleştir; dünya aç
- Expected: Paketler hatasız içe aktarılır; entity/item/structure yüklenir; deneysel ayar istenmez
- Severity: **CRITICAL**

### P07-05 — Çıktı bütünlüğü
- Preconditions: Build çıktıları ve manifest
- Steps: SHA-256 hesapla; arşivi açıp dosya envanterini karşılaştır
- Expected: Manifestteki hash ve dosya listesi birebir; eksik/ekstra bilinmeyen dosya yok
- Severity: **MAJOR**

### P07-06 — Tekrar üretilebilir build
- Preconditions: Aynı commit, aynı kilitli ortam
- Steps: İki ayrı temiz runner'da build al
- Expected: İçerik hash'i veya belgelenmiş nondeterministic alanlar dışında aynı çıktı; farklar açıklanır
- Severity: **MAJOR**

### P07-07 — Yanlış sürüm/loader engeli
- Preconditions: Uyumsuz sürüm profili
- Steps: Yüklemeyi dene
- Expected: Açık uyumluluk uyarısı; bozuk dünya oluşturma veya sessiz yükleme yok
- Severity: **CRITICAL**

### P07-08 — İndirme ve kurulum talimatı
- Preconditions: Üretilmiş paketler
- Steps: Temiz kullanıcı profiline yalnız talimatları ver
- Expected: Bağımsız kurulumcu adımları tamamlar; eksik bağımlılık ve izinler belirtilir
- Severity: **MAJOR**


**Gate exit:** Java JAR and Bedrock BP/RP/world outputs install cleanly on exact target versions. Exact Fabric Loom/Gradle and Bedrock pack format/dependency pins must be resolved before this gate can run.

## 11. P-08 — Functional Market, Hospital and Police Station

**Feature IDs:** WORLD-012, WORLD-013, STRUCT-001, STRUCT-003, STRUCT-008, STRUCT-010, UI-008.

**Objective:** validate the three required first-slice landmarks as functional POIs, not decorative structures.

### P08-01 — Harita spawn ve sınır
- Preconditions: Hazırlanmış harita ve spawn koordinatı
- Steps: Yeni dünya oluştur
- Expected: Oyuncu güvenli başlangıç noktasında doğar; world border ve safe zone uygulanır
- Severity: **CRITICAL**

### P08-02 — Market işlevi
- Preconditions: Market POI fixture
- Steps: İçeri gir; loot/etkileşim noktalarını kullan
- Expected: Market benzersiz ID ile keşfedilir; tanımlı loot/etkileşimleri çalışır
- Severity: **CRITICAL**

### P08-03 — Hastane işlevi
- Preconditions: Hospital POI fixture
- Steps: İçeri gir; medikal loot/etkileşimleri kullan
- Expected: Hastane benzersiz ID ile keşfedilir; tanımlı medikal etkileşimleri çalışır
- Severity: **CRITICAL**

### P08-04 — Polis Merkezi işlevi
- Preconditions: Police Station POI fixture
- Steps: İçeri gir; güvenlik/loot etkileşimlerini kullan
- Expected: Polis Merkezi benzersiz ID ile keşfedilir; tanımlı etkileşimleri çalışır
- Severity: **CRITICAL**

### P08-05 — POI kimlik/konum kararlılığı
- Preconditions: Aynı map ID ve sürüm
- Steps: Dünya reload ve paket güncellemesi yap
- Expected: Landmark ID/koordinatları değişmez; keşif kayıtları doğru POI'ye bağlı kalır
- Severity: **CRITICAL**

### P08-06 — Yapı çakışması ve erişilebilirlik
- Preconditions: Yapıların çevresi ve iç rotaları
- Steps: Kapı, merdiven, koridor, loot noktaları dolaş
- Expected: Kritik rota kapalı/ulaşılamaz değil; spawn noktası blok içinde değil
- Severity: **MAJOR**

### P08-07 — Platform harita parity
- Preconditions: Aynı harita tasarım girdisi
- Steps: Java ve Bedrock dünyalarını ayrı üret
- Expected: Üç POI'nin semantik konumu, isim/kimliği ve işlev listesi eşleşir; platform sunum farkları kaydedilir
- Severity: **CRITICAL**

### P08-08 — Kaydet/yükle ve loot tükenmesi
- Preconditions: POI keşfedilmiş ve loot alınmış
- Steps: Dünyayı kapat/aç; tekrar loot dene
- Expected: Discovery ve depleted state korunur; loot tekrar çoğalmaz
- Severity: **CRITICAL**


**Gate exit:** all three landmarks have stable IDs, accessible geometry, meaningful interactions, persistent discovery and target-specific evidence.

## 12. Cross-edition parity comparison

The same fixture ID, initial normalized state and event sequence are used on both platforms. Compare:
- canonical entity/item/POI IDs;
- item counts, magazine/reserve ammo and durability;
- normalized damage and target health delta;
- reload result and cooldown acceptance;
- noise event count/class and expected threat response;
- loot outcome and reward count;
- player/world schema version and persisted POI state;
- build/package identity and clean import result.

Native AI path timing, animation timing, sound attenuation implementation and UI layout may differ only where documented and approved. Item duplication/loss, extra damage, ammo duplication, repeated loot, lost POI state and save corruption are never acceptable parity differences.

## 13. Severity and gate decisions

- **Critical:** blocks the prototype gate. No release workaround without an explicit scope revision and approval.
- **Major:** must pass, or have a documented, user-approved limitation and regression test.
- **Minor:** may be deferred to Tier B only with a tracked issue and acceptance owner.

A gate passes only when every critical case passes on both editions, all major cases pass or have approved exceptions, and evidence is attached. A test may be `blocked` if the exact target toolchain/runtime is unavailable; blocked is not passed.

## 14. Evidence record required per execution

Each evidence entry must include:
- evidence ID, edition, exact Minecraft version, loader/API version;
- mod/pack revision and artifact SHA-256;
- test case ID, fixture/seed, initial and final normalized state;
- pass/fail/blocked result, logs and reproducible steps;
- tester/runtime details and known limitations.

## 15. Current execution status

| Metric | Current |
|---|---:|
| Test gates designed | 8 |
| Test cases designed | 62 |
| Critical cases | 42 |
| Major cases | 19 |
| Minor cases | 1 |
| Executed | 0 |
| Passed / failed / blocked | 0 / 0 / 0 |
| Java runtime evidence | 0 |
| Bedrock runtime evidence | 0 |
| Cross-edition parity evidence | 0 |

**No implementation claim:** this document and JSON are test designs only. They do not indicate that code, builds, imports, or in-game tests exist or have succeeded. Manifest revision 1 remains unapproved.


## 16. Case-level traceability closure

The machine-readable test plan now maps each of the 62 prototype cases to:
- one or more candidate feature IDs;
- requirement IDs;
- acceptance-criteria IDs;
- existing catalog test-case IDs (kept distinct from the new prototype case ID);
- primary specification paths.

All 62 cases have mappings, and the mapped feature IDs remain inside the 84-ID candidate set. This closes the **case-to-feature/requirement/acceptance reference mapping** for this test-plan revision. It does not mean the catalog's target-specific acceptance criteria have been executed or that Java/Bedrock coverage status has changed.


## 11. Semantic parity policy

The detailed comparison classes, exact authoritative invariants, event normalization, determinism, evidence requirements and fail-closed rules are defined in `docs/ZOMBIE_INVASION_CROSS_EDITION_SEMANTIC_PARITY_POLICY_V1.md` with machine-readable companion `schemas/zombie-invasion-cross-edition-semantic-parity-policy.v1.json`. The policy is proposed and not approved; DEC-021 remains open. No tolerance is implicit and no test result is inferred.
