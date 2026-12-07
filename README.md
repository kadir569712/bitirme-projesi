# BİTİRME PROJESİ
GNU Octave Mikrodalga Görüntüleme ile Akciğer Kanseri Tespiti (Ensemble)
# PROJE ADI
GNU Octave mikrodalga görüntüleme akciğer kanseri veri setindeki görüntülere medyan filtre ve CLAHE ön işleme uygulandıktan sonra DenseNet121, Xception ve ResNet50V2 mimarilerinin Soft Voting topluluk (ensemble) yaklaşımıyla ikili sınıflandırılması.
# PROBLEM
Akciğer Kanseri Tespitinde Derin Öğrenme Modellerinin Karşılaştırılması ve Topluluk (Ensemble) Öğrenmesi ile Başarının ArtırılmasıAkciğer kanseri, dünya genelinde kansere bağlı ölümlerin en yaygın nedenlerinden biri olup, hastalığın erken teşhisi tedavi başarı oranını ve hastaların hayatta kalma şansını doğrudan etkilemektedir. Geleneksel tıbbi görüntüleme yöntemlerinin doktorlar tarafından manuel olarak incelenmesi, hem zaman alıcı bir süreçtir hem de insan faktörüne bağlı hata veya yorum farklılıkları riskini barındırmaktadır. Bu noktada, yapay zeka ve derin öğrenme algoritmaları, tıbbi görüntülerin analizinde hızlı, objektif ve yüksek doğrulukta destekleyici araçlar olarak öne çıkmaktadır.Bu projenin temel problemi, akciğer görüntü veri setleri üzerinde (örneğin X-ray veya Tomografi görüntüleri) hangi derin öğrenme mimarilerinin tümörlü ve sağlıklı dokuları ayırt etmede daha başarılı olduğunu tespit etmek ve farklı modellerin güçlü yönlerini birleştirerek nihai tahmin performansını daha da optimize etmektir.Bu amaç doğrultusunda projede üç farklı derin öğrenme yöntemi  önceden eğitilmiş ağlar temel alınarak sıfırdan veya ince ayar -fine tuning- ile eğitilen modeller) kullanılmıştır. Görüntüler üzerinde medyan filtresi ve CLAHE gibi tıbbi görüntü işlemeye özel ön işleme (preprocessing) teknikleri uygulanarak mikrodalga parazitleri temizlenmiş ve tümör/doku kontrastı artırılmıştır. Buna rağmen, tek bir modelin (yöntemin) kullanılması, farklı veri örüntülerine veya radyolojik artefaktlara karşı modelin spesifik hatalar yapmasına sebep olabilmektedir. Bu problemleri aşmak için proje de bir topluluk  yaklaşımları geliştirildi. Seçilen bu üç bağımsız yöntemin tahmin sonuçları bir araya getirilerek çoğunluk oylaması (majority voting) veya ağırlıklı ortalama gibi yöntemlerle son karar mekanizması oluşturuldu.
Sonuç, projemizin odaklandığı problemler; akciğer görüntülerindeki kanserli dokuların tespitlerinde, farklı tıbbi görüntü filtreleriyle desteklenmiş üç değişik derin öğrenme modelinin performanslarını ölçmek ve bu modelleri bir "topluluk" yapısında birleştirerek tekil modellerin zayıflıklarını kapatan, klinik kullanıma daha uygun, hata payı minimize edildi ve genel doğruluğu yüksek bir yapay zeka destekli teşhis aracı geliştirmektir.

# Görüntü Türü ve Veri Seti Bilgileri

 # Görüntü Türü: Mikrodalga görüntüleme 
 # Veri Seti Adı: GNU Octave Microwave Imaging Lung Cancer Dataset (`anieetorudofia/gnu-octave-microwave-imaging-lung-cancer-dataset`, arşiv: `mw_lung_dataset.zip`)
 # Sınıf Başına Görüntü Sayısı:** Toplam 4.000 görüntü — `healthy`: 2.000 (Train: 1.600, Val: 200, Test: 200), `tumorous`: 2.000 (Train: 1.600, Val: 200, Test: 200)
 # Hasta Sayısı: Veri seti dokümantasyonunda/raporunda açıkça belirtilmemiştir; GNU Octave mikrodalga görüntüleme örnekleri temel alınmaktadır.
 # Kullanım İzni / Lisans: unknown

 # Başarı Ölçütleri
 
 # Test Kümesinde Duyarlılık (Sensitivity / Recall):** `≥ 0.85` *(Mevcut Ensemble test sonucu: `0.83` / `167/200`)*
 # Test Kümesinde Özgünlük (Specificity):** `≥ 0.90` *(Mevcut Ensemble test sonucu: `0.95` / `191/200`)*
# Ek Metrikler:** Accuracy (`0.90`), F1-Score (`0.8883`), Precision, Confusion Matrix ve Classification Report
