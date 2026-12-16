# İrrasyonel Sayılar: Ortaya Çıkışı ve Matematikteki Yeri

Web Teknolojileri dersi dönem ödevi (Seçenek A - Bireysel Web Sitesi).

## Açıklama
İrrasyonel sayıların nasıl ortaya çıktığını ve matematikteki yerini anlatan, HTML5 ve CSS3 ile hazırlanmış 7 sayfalık bir bilgi sitesidir.

## Sayfalar
- `ana.html` - Ana sayfa: sayıların temel keşfi
- `irrasyonel.html` - İrrasyonel sayıların ortaya çıkışı ve temel özellikleri
- `kok2.html` - √2, bulunan ilk irrasyonel sayı
- `pi.html` - π sayısı: keşfedilişi ve matematikteki yeri
- `e.html` - e sayısı: keşfedilişi ve matematikteki yeri
- `altin.html` - Altın oran
- `iletisim.html` - İletişim formu

## Diğer dosyalar
- `gorunum.css` - Tüm sayfaların ortak tasarımı
- `kare.svg` - √2 görseli
- `altin.svg` - Altın dikdörtgen görseli
- `kumeler.svg` - Sayı kümeleri diyagramı (`irrasyonel.html`)
- `pi.svg` - Çevrenin açılımı ve π görseli (`pi.html`)
- `e.svg` - (1 + 1/n)ⁿ değerinin e'ye yaklaşma grafiği (`e.html`)

`ana.html` sayfasında ayrıca CSS ile hazırlanmış bir zaman çizelgesi (`ol.zaman`) vardır.

## Tasarım fikri
Sitenin renk ve boyutları, bulunan ilk irrasyonel sayı olan √2 = 1,4142135623730... sayısının rakamlarından türetildi.

- Satır aralığı: 1,414 (√2)
- Sayfa genişliği: √2 × 40rem = 56,57rem
- Renk tonları (hue): rakamlar üçerli gruplanıp 360'a göre mod alındı. 414 → 54, 213 → 213, 562 → 202, 373 → 13
- Boyutlar: sıradaki her rakam için (rakam + 1) × 4 px

| Sıra | Rakam | Değer | Nerede kullanıldı |
|------|-------|-------|-------------------|
| 1 | 4 | 20px | sayfa yan boşluğu |
| 2 | 1 | 8px | başlık ve alt bilgi dikey boşluğu |
| 3 | 4 | 20px | menü bağlantıları arası |
| 4 | 2 | 12px | menü iç boşluğu |
| 5 | 1 | 8px | bilgi kutusu sol çizgisi |
| 6 | 3 | 16px | h2 üst boşluğu |
| 7 | 5 | 24px | görsel üst ve alt boşluğu |
| 8 | 6 | 28px | h1 yazı boyutu |
| 9 | 2 | 12px | tablo hücre boşluğu |
| 10 | 3 | 16px | form etiketi üst boşluğu |
| 11 | 7 | 32px | alt bilgi üst boşluğu |
| 12 | 3 | 16px | düğme iç boşluğu |

Renklerin doygunluk ve açıklık değerleri elle seçildi. `kare.svg` içinde karenin kenarı 100 birim, köşegeni √2 × 100 = 141,42 birimdir. `altin.svg` içinde dikdörtgenin uzun kenarı 100 × 1,618 = 161,8 birimdir.

## Kaynaklar
MacTutor History of Mathematics (St Andrews), Scientific American, Wikipedia, Princeton University Press, MAA, Brilliant.org

## Öğrenci
Ad Soyad: **Mesut TOPRAK**
