# Hatim Cüz Takip — indirme linki

https://mgunes013.github.io/hatim/

Uygulamadan paylaşılan tek link. Açan kişiyi telefonuna göre yönlendirir:
Android → Google Play, iPhone/iPad → App Store, bilgisayar → iki buton.

App Store'a çıkınca `index.html` içindeki `APP_STORE_URL` satırını doldurmak yeterli:

```js
var APP_STORE_URL = 'https://apps.apple.com/app/idXXXXXXXXXX';
```

Test için yönlendirmeyi kapatmak: `?noredirect`
