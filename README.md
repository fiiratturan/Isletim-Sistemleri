# İşletim Sistemleri: Ölümcül Kilitlenme (Deadlock) Tespit Algoritması

Sakarya Üniversitesi İşletim Sistemleri dersi (yaz okulu) ödevi. Java ile yazılmış konsol programı; verilen kaynak atama ve istek matrislerine göre sistemde ölümcül kilitlenme olup olmadığını bulur, kilitlenme yoksa proseslerin tamamlanabileceği sırayı, varsa kilitlenen prosesleri yazdırır.

## Algoritma

Ödev tanımı açıkça **kilitlenme tespit algoritmasını** istiyor, Banker algoritmasını değil (`docs/odev-tanimi.pdf`). İkisi aynı "güvenli sıra arama" fikrini kullanır ama farklı soruları cevaplar:

| | Banker algoritması (kaçınma) | Tespit algoritması (bu ödev) |
|---|---|---|
| Ne zaman çalışır? | Her kaynak isteğinde, isteği vermeden önce | Belirli aralıklarla veya şüphe olduğunda |
| Girdi | Allocation + **Max** (en fazla ihtiyaç) → Need = Max − Allocation | Allocation + **Request** (şu anki bekleyen istek) |
| Soru | "Bu isteği verirsem sistem güvenli kalır mı?" | "Sistem şu anda kilitli mi, hangi prosesler kilitli?" |

Bu programda kullanılan adımlar:

1. **Available** hesaplanır: toplam kaynaklardan (A=7, B=2, C=6) tüm proseslere atanmış miktarlar çıkarılır.
2. Henüz bitmemiş ve isteği (`Request[i]`) mevcut kaynaklarla (`Available`) karşılanabilen bir proses aranır.
3. Böyle bir proses bulunursa bittiği varsayılır; elindeki kaynaklar (`Allocation[i]`) `Available`'a geri eklenir ve proses sıraya yazılır (`|P0|->|P2|->...`).
4. Bir tur boyunca hiçbir proses ilerleyemiyorsa, bitmemiş prosesler **ölümcül kilitlenmede**dir.
5. Bütün prosesler bitebiliyorsa **kilitlenme yoktur**; yazdırılan sıra güvenli çalışma sırasıdır.

Kod `deadlock_algorithm.java` içindedir:

| Metot | Görevi |
|---|---|
| `main` | Kaynak sayılarını ve `allocation` / `request` matrislerini tanımlar, sonuçları yazdırır |
| `PrintMatris` | Matrisi `| 0 1 0 |` biçiminde yazdırır |
| `Available` | Boşta kalan kaynak vektörünü hesaplar |
| `MatrisControl` | Bütün proseslerin bitip bitmediğini kontrol eder |
| `ControlProcess` | Tespit algoritmasını çalıştırır, sırayı veya kilitlenen prosesleri yazar |

## Örnek Çıktılar

Koddaki veriyle (P3'ün isteği `1 0 0`, P4'ün isteği `0 0 2`) bütün prosesler tamamlanır:

![Ölümcül kilitlenme yok](docs/ekran-goruntuleri/kilitlenme-yok.png)

P3 ve P4'ün istekleri `9 0 0` ve `9 0 2` yapıldığında P0, P2 ve P1 bittikten sonra kalan kaynaklar yetmez; P3 ve P4 kilitlenir:

![Ölümcül kilitlenme var](docs/ekran-goruntuleri/kilitlenme-var.png)

Kodun metot metot ekran görüntüleri `docs/ekran-goruntuleri/kod/` klasöründedir.

## Kullanılan Teknolojiler

- Java 17
- Eclipse IDE

## Klasör Yapısı

```
deadlock-tespit-algoritmasi/      # Eclipse projesi
├── .project, .classpath
└── src/
    ├── module-info.java
    └── deadlock_package/
        └── deadlock_algorithm.java
docs/
├── odev-tanimi.pdf               # Ödev tanımı
└── ekran-goruntuleri/            # Örnek çıktılar ve kod ekran görüntüleri
```

## Derleme ve Çalıştırma

### Eclipse

**File > Import > Existing Projects into Workspace** ile `deadlock-tespit-algoritmasi` klasörünü içe aktarın, `deadlock_algorithm.java` dosyasında **Run As > Java Application** seçin.

### Komut satırı (JDK 17+)

```bash
cd deadlock-tespit-algoritmasi
javac -encoding UTF-8 -d out src/module-info.java src/deadlock_package/deadlock_algorithm.java
java -p out -m deadlock/deadlock_package.deadlock_algorithm
```

Farklı bir senaryo denemek için `main` metodundaki `allocation`, `request` matrislerini ve `A`, `B`, `C` toplam kaynak değerlerini değiştirin.
