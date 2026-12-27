<p align="center"><img src="medya/simge.svg" width="88" alt=""></p>
<h1 align="center">FELEK</h1>
<p align="center">Yörüngeden yola inen, kaydırdıkça ilerleyen bir film.<br>Tasarım, ses ve geliştirme: <a href="https://www.linkedin.com/in/bedirhanelcik/">Bedirhan Elçik</a></p>
<p align="center"><a href="README.md">For English</a></p>

[![Filmden kesitler: uydu, bulutlar, New York, çip, araba](medya/kapak.webp)](https://github.com/Bedirhanelcik/FELEK/raw/main/medya/film.mp4)

<p align="center"><b><a href="https://github.com/Bedirhanelcik/FELEK/raw/main/medya/film.mp4">Filmin tamamını sesli izlemek için indir</a></b> (83 saniye, 9 MB) · <a href="https://github.com/Bedirhanelcik/FELEK/raw/main/medya/felek.mp4">yüksek kalite</a> (33 MB)</p>

Tasarım anlamında bugüne kadar yaptığım en iyi iş bu.

FELEK, bir yapay zekâ sisteminin uydudan başlayıp bulutların, New York'un, bir sunucu odasının ve bir çipin içinden geçerek yoldaki bir arabaya ulaşmasını anlatıyor. Kesme yok, sayfa değişimi yok. Kaydırıyorsun, kamera 408 kilometreden yerin 18 metre altına iniyor, sonra seni direksiyonun arkasına bırakıyor.

Açılıştaki Dünya kısa bir video döngüsü. Ondan sonra gördüğün her sahne, tarayıcının içinde o anda çiziliyor.

## Yolculuk

| | |
|---|---|
| ![Bulutların üstündeki uydu](medya/03-bulutlar.webp) | ![Bulutlardan düşen altın çip kutusu ve karlı dağlar](medya/04-dugum.webp) |
| **243 km.** Güneş alan, gölgesi olan, içinden geçilen bulutlar | **2,7 km.** Bütün akışın toplandığı kutu, bulut denizine düşüyor |
| ![Işıkları yanan sunucu rafı](medya/06-sunucu.webp) | ![Katmanlarına ayrılan çip](medya/07-cip.webp) |
| **Yerin 18 metre altı.** Sunucu odası ve tek bir raf | **Çipin içi.** Katman katman açılıyor |
| ![Zekâ katmanı kartları](medya/08-kartlar.webp) | ![Köprüde giden araba ve New York silüeti](medya/09-kopru.webp) |
| **Zekâ katmanı.** Her kartın kendi 3B nesnesi ve kendi ezgisi var | **Yol.** Aynı zekâ artık direksiyonda |

## New York gerçek

![Gün batımında yukarıdan Manhattan](medya/05-new-york.webp)

Şehri uydurmadım. New York'un resmî 3B bina modelini aldım, 2024 hava fotoğraflarını zemine ve çatılara işledim, cepheleri binaların yapım yılına ve yüksekliğine göre seçtim. Ortaya 22.740 binası ve sokaklarında akan 5.200 aracı olan bir şehir çıktı. Sonra hepsini tarayıcıda akacak kadar küçülttüm: binaların tamamı 6 MB.

Karşı kıyıdaki New Jersey'nin sahil çizgisi de gerçek; oradaki binalar ise temsilî.

## Sesi bir film gibi kurdum

Müziği bu proje için besteledim. Tek bir parça çalmıyor: on ayrı katman aynı anda dönüyor ve kaydırdıkça aralarındaki denge değişiyor. Uzayda sakin, ilk kaydırmada ritim giriyor, şehre inerken doruğa çıkıyor, sunucu odasında geri çekiliyor. Sahne değişirken müzik hiç kesilmediği için geçişler duyulmuyor, hissediliyor.

Yazıların daktilo sesi, düğmenin kliği, geçişlerin gövdesi: hepsini kodla sıfırdan ürettim ve müzikle aynı tona oturttum. Zekâ katmanındaki kartlar sırayla açıldığında, küçük notaları tek bir ezgiyi tamamlıyor.

Kulaklıkla izle.

## Modeller ve ışık

Uyduyu, sunucu rafını ve sunucuları Blender'da, Python ile yazdığım script'lerle modelledim; bir ölçüyü değiştirip modeli baştan üretebiliyorum. Çipi ve içindeki devreleri doğrudan kodla çizdim. Bulutlar, sis, ıslak yoldaki yansıma ve filmin ışığı kendi yazdığım GLSL shader'larıyla three.js üzerinde çalışıyor. Hareketin yumuşaklığı GSAP ve Lenis'ten, uydunun gerçek konumu SGP4 hesabından geliyor.

![Beyaz stüdyoda, dev ekranın önünde duran araba](medya/10-studyo.webp)

Araba sahnesi benim için filmin kırılma anı. Köprüde giderken kamera geri çekiliyor, yol bitiyor ve bütün şehrin bir stüdyo perdesi olduğu ortaya çıkıyor. Arabanın temel modeli Hari Prasath R'ye ait; boyasını, camını, jantını ve iç mekânını yeniden ele aldım, FELEK olarak giydirdim ve sahneyi etrafına kurdum.

## Filmden çıkan ürün

![FELEK Drive: yol durumu ve tek cümlelik tavsiye](medya/drive.webp)

Filmin sonunda "Felek hiç var olmadı" yazıyor. Yine de küçük bir parçasını çalışır hâle getirdim. **FELEK Drive** bulunduğun yerin havasına ve zeminine bakıp sana tek bir şey söylüyor: yol nasıl, öndeki araçla aranda kaç saniye olmalı. İstersen sesli okuyor. Filmin içindeki uydu geçişi ve New York'un yol durumu da canlı veriden geliyor.

Bu bir tahmindir; hava modeline dayanır, yoldaki bir sensöre değil.

## Her ekranda

![Telefonda dört sahne](medya/telefon.webp)

Telefon (dik ve yan), tablet, dizüstü ve ultra geniş ekran için ayrı ayrı düzenlendi. 200 Hz ekranda, bulutlardan şehre inen bölümde kare başına ortalama 5 milisaniye ölçtüm. İngilizce ve Türkçe çalışıyor, klavyeyle başlatılabiliyor, cihazında "hareketi azalt" açıksa sakinleşiyor.

## Kodlar nerede?

Bu depo bir vitrin: filmi, görselleri ve arkasındaki hikâyeyi gösterir. Kaynak kod bende, gizli bir depoda duruyor. Nasıl çalıştığını merak ediyorsan ya da işe alım için görmek istiyorsan yaz, birlikte bakalım.

## Bana ulaş

Markan için böyle bir deneyim istiyorsan yaz:

- **E-posta:** [bedrhanelck@outlook.com](mailto:bedrhanelck@outlook.com)
- **LinkedIn:** [linkedin.com/in/bedirhanelcik](https://www.linkedin.com/in/bedirhanelcik/)

## Lisans

© 2026 Bedirhan Elçik. Tüm hakları saklıdır. Buradaki tasarımı, videoyu, müziği ve görselleri yazılı iznim olmadan kullanamaz, kopyalayamaz veya dağıtamazsın. Ayrıntı: [LICENSE](LICENSE).

Araba modeli, New York verisi, NASA görüntüleri, bazı akustik çalgı kayıtları, yazı tipleri ve kütüphaneler kendi sahiplerine aittir ve kendi lisanslarıyla kullanılır. Tam liste: [CREDITS.md](CREDITS.md).
