# 🎯 NİŞANGAH: Düğüm Operasyonu

Çekirdek mantığı tamamen **sıfırdan yazılmış bağlı listeler** üzerine kurulu, tarayıcıda çalışan birinci şahıs nişan oyunu.
*Veri Yapıları ve Algoritmalar* dersi dönem projesi.

**▶ Oyna:** https://mesutkisi11.github.io/nisangah-oyunu/

![Oyun ekranı](ekran.png)

## Hikâye

Siber bir eğitim tesisinde ajanlar "Düğüm" kod adlı operasyona hazırlanıyor. Her görev bir eğitim senaryosu: temel eğitim, flick testi, raylı hedefler, dron takibi ve rüzgâr tünelinde keskin nişancılık. Finalde tesisin güvenlik robotları ele geçirilir ve geri ateş eder; son dalgada boss robotu **BEKÇİ-0** gelir.

## Görevler

| Görev | Ad | Kullanılan yapı |
|---|---|---|
| G-01 | Eğitim Poligonu | Adımlar `LinkedQueue`'dan sırayla çıkar |
| G-02 | Flick Testi | 30 hedef kuyrukta bekler |
| G-03 | Raylı Hedefler | Ray rotası bir `DoublyLinkedList` |
| G-04 | Tracking | Dronlar kuyruktan gelir |
| G-05 | Keskin Nişancı | Röle zinciri bir `SinglyLinkedList` |
| G-06 | Ele Geçirilmiş Tesis | Kuyruğun içinde kuyruk (dalga → birimler) |
| G-07 | Zincir Yılan | Düşmanın kendisi bir `DoublyLinkedList` |

## Bağlı listelerin oyundaki karşılıkları

| Yapı | Oyunda ne? |
|---|---|
| `LinkedStack` | **Şarjör**: son takılan mermi ilk atılır (LIFO) |
| `CircularDoublyLinkedList` | **Silah çarkı**: Q/E ile önceki/sonraki, sondan sonra başa döner |
| `LinkedQueue` | **Dalga ve olay kuyruğu**: hedefler, ses/efekt olayları, eğitim adımları |
| `DoublyLinkedList` | **Aktif hedefler**: vurulan hedef `remove(node)` ile O(1) silinir |
| `DoublyLinkedList` | **Kombo zinciri**: her isabet sona eklenir, ıskada zincir kopar |
| `SinglyLinkedList` (free-list) | **Nesne havuzları**: mermi izi, kıvılcım, kovan… `acquire/release` O(1) |
| `CircularLinkedList` | **Killcam**: son 3 saniyenin halka tamponu |
| `SinglyLinkedList` | **Görev haritası**: `current = current.next` |
| `SortedLinkedList` | **Skor tablosu**: her görev için ilk 10 |

Zincir Yılan'da (G-07) HEAD'i vurursan `head ← head.next`, TAIL'i vurursan `tail ← tail.prev` olur. Ortadan vurursan `splitAt` ile liste ikiye bölünür, kopan parça yetişirse `concat` ile geri birleşir.

> Çekirdek mantıkta JavaScript dizi metotları (`push`, `pop`, `shift`, `splice`, `sort`…) **kullanılmadı**. Bütün yapılar düğüm ve işaretçilerle yazıldı.

## Big-O

| Yapı | Ekle | Sil | Erişim |
|---|---|---|---|
| LinkedStack | push O(1) | pop O(1) | peek O(1) |
| LinkedQueue | enqueue O(1) | dequeue O(1) | peek O(1) |
| SinglyLinkedList | addFirst/Last O(1) | removeFirst O(1), remove(v) O(n) | get(i) O(n) |
| DoublyLinkedList | pushBack O(1) | remove(node) O(1) | nodeAt(i) O(n) |
| CircularDoublyLinkedList | add O(1) | remove(node) O(1) | next/prev O(1) |
| SortedLinkedList | insert O(n) | trim O(n) | first O(1) |
| FreeListPool | acquire O(1) | release O(1) | aktif gezinti O(k) |

## Kontroller

| Tuş | İşlev |
|---|---|
| W A S D | Hareket |
| Fare / Sol tık | Nişan al / ateş |
| Sağ tık | Nişangahtan bak |
| SHIFT | Koş (dürbünde nefes tut) |
| SPACE | Zıpla |
| C / CTRL | Çömel (siper) |
| V | Yuvarlan |
| R | Yeniden doldur |
| Q / E / teker, 1–4 | Silah değiştir |
| **TAB** | **Canlı veri yapısı paneli** (← → ile sekme) |
| G | Eğitim modu (0.25× yavaş çekim) |
| ESC | Duraklat |

## Öne çıkanlar

- **Anlatımlı İzle modu**: bot oynar, her önemli işlemde oyun durup hangi veri yapısının ne yaptığını açıklar.
- **Canlı veri yapısı paneli (TAB)**: şarjör yığını, kuyruklar ve listeler oyun sırasında anlık olarak çizilir.
- **Test modu**: adresin sonuna `?test=1` ekleyince oyunun kendi test paketi çalışır.

## Çalıştırma

Kurulum gerekmez. `index.html` dosyasına çift tıkla ya da yukarıdaki linkten oyna. Three.js (r160) CDN'den yüklendiği için internet bağlantısı gerekir.

## Teknolojiler

JavaScript · Three.js · HTML/CSS. Tek dosya, framework yok.

Sonra

Yazdıktan sonra Ctrl+Shift+V ile VS Code'da README'nin GitHub'da nasıl görüneceğini önizleyebilirsin.

Daha git init yapmadın, o yüzden önceki mesajdaki 3. adımdan devam et. Commit'e index.html, README.md ve ekran.png birlikte girsin.
