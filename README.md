# Agrotech Farm

GitHub Pages üzerinde yayınlanmaya hazır statik oyun paketi.

## Yayınlama
1. Depodaki eski `index.html` dosyasını yenisiyle değiştirin.
2. Bu paketteki `index.html` dosyasını deponun ana dizinine yükleyin.
3. Commit changes ile kaydedin.
4. GitHub → Settings → Pages bölümünde `main` ve `/(root)` seçili olsun.
5. Yayınlama tamamlandıktan sonra siteyi yenileyin.

## Güvenlik ve kayıt bilgisi
- Oyun istemci tarafında çalışır; kayıtlar oyuncunun kendi tarayıcısındaki LocalStorage alanında tutulur.
- JSON yedek içe aktarmada dosya türü/boyutu sınırı ve veri alanı doğrulamaları eklendi.
- Karakter adı ve görünüm değerleri izin verilen karakter/renk listeleriyle sınırlandırıldı.
- Bilinen sayaçlar güvenli sayısal aralığa çekildi; tanınmayan kayıt alanları kopyalanmaz.
- Bu bir statik HTML oyunudur. Sunucu tarafı hesap sistemi, çevrimiçi kayıt veya hileye karşı sunucu doğrulaması içermez.
- Tailwind CDN, Google Fonts ve bir harici görsel adresi kullanılır; bu kaynaklar yüklenmezse oyun temel işlevleriyle açılabilir ancak görünüm/fontlar değişebilir.

## Dosya
- `index.html`: Oyunun tamamı.
