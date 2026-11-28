# ♛ N Vezir Oyunu

Tarayıcıda oynanan N vezir bulmacası. N×N tahtaya N vezir yerleştir; hiçbir vezir başka birini tehdit etmesin.

## Nasıl oynanır?

1. Tahta boyutunu seç (4×4 ile 12×12 arası, varsayılan 8×8) ve **Oyunu başlat**'a bas.
2. Bir kareye tıklayınca vezir konur, vezire tekrar tıklayınca kaldırılır.
3. İki vezir aynı satırda, sütunda ya da çaprazda olursa:
   - ikisi de kırmızıya döner ve aralarına kırmızı bir çizgi çekilir,
   - alttaki kutuda hangi vezirlerin neden çakıştığı yazar (ör. *a8 ile c6 aynı çaprazda*).
4. Tehdit edilen kareler hafif kırmızıyla boyanır; kalan güvenli kareler yeterli değilse oyun seni uyarır.
5. N vezirin hepsini çakışmasız yerleştirince bulmaca çözülür.

**Geri al**, **Temizle** ve **Boyutu değiştir** düğmeleri de var.

## Çalıştırma

Tek dosyadan oluşur, kurulum gerekmez: `index.html` dosyasını tarayıcıda aç.
