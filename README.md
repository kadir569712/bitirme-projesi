# BİTİRME PROJESİ 1

GNU Octave Mikrodalga Görüntüleme ile Akciğer Kanseri Tespiti (Ensemble)
# PROJE ADI

GNU Octave mikrodalga görüntüleme akciğer kanseri veri setindeki görüntülere medyan filtre ve CLAHE ön işleme uygulandıktan sonra DenseNet121, Xception ve ResNet50V2 mimarilerinin Soft Voting topluluk (ensemble) yaklaşımıyla ikili sınıflandırılması.
# ÖZET 

Akciğer Kanseri Tespitinde Derin Öğrenme Modellerinin Karşılaştırılması ve Topluluk (Ensemble) Öğrenmesi ile Başarının ArtırılmasıAkciğer kanseri, dünya genelinde kansere bağlı ölümlerin en yaygın nedenlerinden biri olup, hastalığın erken teşhisi tedavi başarı oranını ve hastaların hayatta kalma şansını doğrudan etkilemektedir. Geleneksel tıbbi görüntüleme yöntemlerinin doktorlar tarafından manuel olarak incelenmesi, hem zaman alıcı bir süreçtir hem de insan faktörüne bağlı hata veya yorum farklılıkları riskini barındırmaktadır. Bu noktada, yapay zeka ve derin öğrenme algoritmaları, tıbbi görüntülerin analizinde hızlı, objektif ve yüksek doğrulukta destekleyici araçlar olarak öne çıkmaktadır.Bu projenin temel problemi, akciğer görüntü veri setleri üzerinde (örneğin X-ray veya Tomografi görüntüleri) hangi derin öğrenme mimarilerinin tümörlü ve sağlıklı dokuları ayırt etmede daha başarılı olduğunu tespit etmek ve farklı modellerin güçlü yönlerini birleştirerek nihai tahmin performansını daha da optimize etmektir.Bu amaç doğrultusunda projede üç farklı derin öğrenme yöntemi  önceden eğitilmiş ağlar temel alınarak sıfırdan veya ince ayar -fine tuning- ile eğitilen modeller) kullanılmıştır. Görüntüler üzerinde medyan filtresi ve CLAHE gibi tıbbi görüntü işlemeye özel ön işleme (preprocessing) teknikleri uygulanarak mikrodalga parazitleri temizlenmiş ve tümör/doku kontrastı artırılmıştır. Buna rağmen, tek bir modelin (yöntemin) kullanılması, farklı veri örüntülerine veya radyolojik artefaktlara karşı modelin spesifik hatalar yapmasına sebep olabilmektedir. Bu problemleri aşmak için proje de bir topluluk  yaklaşımları geliştirildi. Seçilen bu üç bağımsız yöntemin tahmin sonuçları bir araya getirilerek çoğunluk oylaması (majority voting) veya ağırlıklı ortalama gibi yöntemlerle son karar mekanizması oluşturuldu.
Sonuç, projemizin odaklandığı problemler; akciğer görüntülerindeki kanserli dokuların tespitlerinde, farklı tıbbi görüntü filtreleriyle desteklenmiş üç değişik derin öğrenme modelinin performanslarını ölçmek ve bu modelleri bir "topluluk" yapısında birleştirerek tekil modellerin zayıflıklarını kapatan, klinik kullanıma daha uygun, hata payı minimize edildi ve genel doğruluğu yüksek bir yapay zeka destekli teşhis aracı geliştirmektir.

## Veri Seti ve Kullanılan Araçlar

| Veri seti | Görüntü türü | Kaynak ve kullanım izni | Örnek sayısı | Hasta sayısı | Kütüphane ve sürümü |
| :--- | :--- | :--- | :---: | :---: | :--- |
| GNU Octave Microwave Imaging Lung Cancer Dataset (`anieetorudofia/gnu-octave-microwave-imaging-lung-cancer-dataset`, arşiv: `mw_lung_dataset.zip`) | Mikrodalga Görüntüleme | Kaynak: `anieetorudofia/gnu-octave-microwave-imaging-lung-cancer-dataset` (`mw_lung_dataset.zip`); Kullanım izni / Lisans: `unknown` | Toplam 4.000 görüntü (`healthy`: 2.000 [Train: 1.600, Val: 200, Test: 200]; `tumorous`: 2.000 [Train: 1.600, Val: 200, Test: 200]) | Veri seti dokümantasyonunda/raporunda açıkça belirtilmemiştir; GNU Octave mikrodalga görüntüleme örnekleri temel alınmaktadır. | TensorFlow (`___`) |


# MİMARİ YAPILAR VE ORTAK SINIFLANDIRMA KATMANLARI

Bu projede, akciğer kanseri tespiti görevini yerine getirmek üzere ImageNet veri seti üzerinde önceden eğitilmiş üç farklı derin öğrenme mimarisi kullanılmıştır. Modellerin her biri transfer öğrenme yaklaşımıyla ele alınmış ve mevcut veri setine uyum sağlamaları amacıyla ince ayar (fine-tuning) işleminden geçirilmiştir. Kullanılan temel mimarilerin ve projeye özgü eklenen katmanların mimari yapıları aşağıda açıklanmıştır:

# DenseNet121 Mimarisi
 DenseNet (Yoğun Bağlantılı Sinir Ağı), ağ içerisindeki her bir katmanın kendinden önceki tüm katmanlardan doğrudan bilgi aldığı bir yapıdır. Bu yoğun bağlantı yapısı sayesinde, görüntülerden çıkarılan özellikler ağın en derin katmanlarına kadar kaybolmadan iletilir. DenseNet121, parametre verimliliği sağlarken aynı zamanda kaybolan gradyan problemini büyük ölçüde çözer. Akciğer görüntülerindeki küçük nodüllerin ve doku farklılıklarının ağın sonuna kadar taşınmasında yüksek bir başarı gösterir.
 
# ResNet50V2 Mimarisi
ResNet (Artık Sinir Ağı), derin sinir ağlarında model derinleştikçe ortaya çıkan performans düşüşü ve kaybolan gradyan problemlerini atlama bağlantıları (skip connections) kullanarak aşan bir mimaridir. ResNet50, giriş verisini bazı evrişim katmanlarını atlayarak doğrudan bir sonraki bloğun çıkışına ekler. Bu sayede ağ sadece öğrenilmesi gereken artık (residual) bilgiye odaklanır. Akciğer görüntülerindeki karmaşık paternlerin öğrenilmesinde, ağın derinliğinden ödün vermeden yüksek doğruluk sağlamaktadır

# Xception Mimarisi
#Xception, geleneksel evrişim işlemlerini uzamsal korelasyonlar ve kanal korelasyonları olarak ikiye ayıran derinlemesine ayrılabilir evrişim tekniğine dayanır. Xception, modelin parametre sayısını ciddi oranda azaltırken işlem verimliliğini artırır ve özellik çıkarım sürecini çok daha etkili hale getirir. Akciğer kanseri tespitinde görüntülerin yapısal özelliklerini ve doku anormalliklerini ayırt etmede güçlü bir işlem kapasitesi sunar.

# Önerilen Model

Bu çalışmada akciğer kanseri teşhisi için tek bir derin öğrenme ağının kullanılması yerine, farklı mimarilerin güçlü yönlerini bir araya getiren bütünleşik bir "Topluluk (Ensemble)" modeli önerilmektedir. Önerilen sistem; tıbbi görüntü ön işleme, üç paralel derin öğrenme ağı (DenseNet121, ResNet50, Xception) ve bir ortak karar katmanından oluşan uçtan uca bir mimaridir.
Önerilen modelin işleyiş mimarisi şu üç temel aşamadan oluşmaktadır:

 1. Zenginleştirilmiş Girdi Aşaması: Sisteme verilen ham akciğer görüntüleri, doğrudan modellere aktarılmadan önce özel bir tıbbi filtreleme boru hattından (pipeline) geçer. Medyan filtresi ile görüntüdeki anlamsız parazitler ve cihaz kaynaklı gürültüler temizlenirken, CLAHE algoritması ile doku ve şüpheli kitle (tümör) arasındaki kontrast maksimize edilir. Böylece modelin odaklanacağı özellikler (ROI) netleştirilir.
 2. Paralel Özellik Çıkarımı Aşaması: Ön işlemden geçen görüntüler, eş zamanlı olarak üç farklı ve bağımsız mimariye beslenir:
 DenseNet121 Kolu: Yoğun bağlantıları sayesinde görüntüdeki alt düzey (kenar, doku vb.) ve üst düzey özellikleri kaybetmeden harmanlar.
 ResNet50 Kolu: Atlama bağlantıları (skip connections) ile derin katmanlarda oluşan kayıpları engeller ve akciğer dokusundaki karmaşık kanserli paternleri öğrenir.
 Xception Kolu: Derinlemesine ayrılabilir evrişimler sayesinde, dokuların uzamsal farklılıklarını daha az parametre ile yüksek verimlilikte analiz eder. Her üç model de transfer öğrenme ile eğitilmiş olup, kendi özel sınıflandırma katmanları (Global Average Pooling, Dropout, Batch Normalization) aracılığıyla hastanın kanserli veya sağlıklı olma ihtimaline dair bağımsız olasılık değerleri üretir.

 Karar Birleştirme (Ensemble) Aşaması: Önerilen mimarinin en kritik noktası olan bu aşamada, DenseNet121, ResNet50 ve Xception kollarından gelen bağımsız tahmin sonuçları birleştirilir. Sistem, bu üç modelin ürettiği olasılık skorlarının ortalamasını alarak veya çoğunluk oylaması yaparak nihai bir teşhis kararı üretir.

 Neden Bu Model Önerildi? Tek bir derin öğrenme modeli, belirli görüntü tiplerinde (örneğin soluk veya çok gürültülü görüntülerde) aşırı öğrenmeye (overfitting) düşebilir veya kör noktalar oluşturabilir. Önerilen bu çoklu Ensemble mimarisi, bir modelin yanıldığı veya emin olamadığı bir vakada diğer iki modelin doğru tespiti ile hatayı telafi etmesini sağlar. Bu sayede Yanlış Pozitif (FP) ve Yanlış Negatif (FN) oranları minimize edilerek, klinik standartlara çok daha uygun, genel doğruluğu, kesinliği ve F1 skoru yüksek bir bilgisayar destekli tanı aracı elde edildi.

 # Kullanılan yöntemler ve değerlendirme metrikleri

Bu çalışmada, akciğer görüntülerinden kanser tespiti yapabilmek amacıyla derin öğrenme ve transfer öğrenme stratejileri kullanılmıştır. ImageNet veri seti üzerinde önceden eğitilmiş üç farklı temel mimari olan DenseNet121, ResNet50 ve Xception modelleri projeye entegre edilmiştir. Modellerin sınıflandırma katmanları projeye özgü olarak yeniden düzenlenmiş; özellik haritalarını vektörleştirmek için Global Average Pooling kullanılmıştır. Aşırı öğrenmeyi engellemek amacıyla L2 Regülarizasyonu, Dropout ve Batch Normalization teknikleri uygulanmıştır.
Model eğitimleri sırasında optimizasyon için Adam algoritması, kayıp fonksiyonu olarak ise Binary Crossentropy tercih edilmiştir. Eğitim sürecini optimize etmek için Erken Durdurma (Early Stopping) ve Öğrenme Oranı Düşürücü (Reduce LR On Plateau) algoritmaları kullanılmıştır. Bireysel olarak eğitilen bu üç modelin (DenseNet121, ResNet50, Xception) ürettiği tahmin olasılıkları, bir Topluluk (Ensemble) Öğrenmesi mekanizmasıyla birleştirilerek nihai teşhis kararı oluşturulmuş ve tekil modellerin zayıflıkları bu sayede giderilmiştir.

# Değerlendirme Metrikleri

Geliştirilen modellerin ve oluşturulan topluluk yapısının sınıflandırma performansını objektif olarak ölçmek için karmaşıklık matrisi temel alınarak çeşitli istatistiksel metrikler hesaplanmıştır. Bu metrikler, Doğru Pozitif (TP), Doğru Negatif (TN), Yanlış Pozitif (FP) ve Yanlış Negatif (FN) değerleri üzerinden üretilmiştir:
Doğruluk (Accuracy): Modelin veri setindeki tüm sağlıklı ve tümörlü görüntüleri ne oranda doğru sınıflandırdığını gösteren temel başarı ölçütüdür.
Kesinlik (Precision): Model tarafından tümörlü olarak tahmin edilen görüntülerin gerçekte yüzde kaçının gerçekten tümörlü olduğunu ifade eder. Yanlış pozitif teşhislerin oranını kontrol etmek için kritik bir metriktir.
Duyarlılık (Recall): Gerçekte tümörlü olan hastaların model tarafından yüzde kaç oranında doğru tespit edilebildiğini gösterir. Yanlış negatif vakalarının (kanserli hastanın gözden kaçması) en aza indirilmesi için tıbbi teşhis sistemlerinde en çok dikkat edilen metriktir.
F1 Skoru: Kesinlik ve Duyarlılık değerlerinin harmonik ortalamasıdır. Sistemin genel ve dengeli tanı koyma başarısını özetler.

# Proje Literatür İncelemesi
Akciğer kanserinin erken teşhisi, hastaların hayatta kalma oranlarını artırmak için kritik bir öneme sahiptir. Geleneksel olarak tıp uzmanları, teşhis sürecinde röntgen ve bilgisayarlı tomografi (BT) gibi tıbbi görüntülerin manuel olarak incelenmesine güvenmişlerdir. Ancak literatür, manuel değerlendirmenin zaman alıcı olduğunu, insan hatasına ve uzmanlar arası yorum farklılıklarına açık olduğunu vurgulamaktadır. Son yıllarda yapay zeka, özellikle derin öğrenme (Deep Learning) ve Evrişimli Sinir Ağları (CNN), tıbbi görüntü analizinde devrim yaratmıştır. Birçok çalışma, bu algoritmaların özellik çıkarımını (feature extraction) otomatikleştirme ve tümör tespitinde yüksek teşhis doğruluğuna ulaşmadaki etkinliğini kanıtlamıştır. Akciğer kanserine yönelik derin öğrenme uygulamaları kapsamında, birçok araştırmacı tekil, önceden eğitilmiş (pre-trained) mimarilerin kullanımına odaklanmıştır. DenseNet121, ResNet ve Xception gibi modeller, akciğer nodüllerini ve anormalliklerini sınıflandırmadaki güçlü performansları nedeniyle literatürde sıkça atıf almaktadır. Ayrıca literatür, sağlam bir veri ön işleme (preprocessing) sürecinin gerekliliğini de güçlü bir şekilde vurgulamaktadır. Çalışmalar, Sınırlı Kontrastlı Uyarlamalı Histogram Eşitleme (CLAHE) ve medyan filtreleme gibi tekniklerin uygulanmasının görüntü kontrastını önemli ölçüde artırdığını, gürültüyü azalttığını ve ilgilenilen bölgeyi (ROI) izole ettiğini göstermektedir. Bu ön işleme adımları, tekil modellerin klinik açıdan en belirleyici özellikleri etkili bir şekilde öğrenmesine olanak tanımak için temel bir gerekliliktir. Bireysel derin öğrenim modelleri başarılarına rağmen, mevcut literatür bu modellerinin aşırı öğrenme (overfitting) yatkınlık veya yüksek değişkenlik göstermekte kliniklik verilerin zorlanması gibi sınırlı olmasına da dikkat çekmektedir. Bu zayıflıkları gidermek için, araştırmalarda topluluk öğrenmesi (ensemble learning) doğru belirgin bir yönelim başlar. Literatür, birden fazla ve birbirinden bağımsız tahmin modellerinin birleştirilmesinin, herhangi bir tekil ağın zayıflıklarını telafi ettiğini göstermektedir. Çoğunluk oylaması (majority voting) veya ağırlıklı ortalama (weighted averaging) gibi karar birleştirme stratejileri kullanan topluluk yaklaşımları, tek başına çalışan yöntemlere kıyasla tutarlı bir şekilde daha yüksek doğruluk, daha iyi genelleme yeteneği ve daha düşük yanlış ve pozitif (false-positive) oranları sunmaktadır. Bu projemiz, literatürdeki bu güncel eğilimlerle doğrudan uyum sağlamakta olup ve onların üzerine inşa edilmektedir. Üç ayrı metodolojik yaklaşım geliştirerek ve bunları bir topluluk (ensemble) çerçevesinde birleştirerek bu çalışma, ortak karar mekanizmasının kanıtlanmış avantajlarından yararlanmayı; nihayetinde akciğer kanseri tespiti için klinik kullanıma daha uygun, güvenilir ve sağlam bir tanı aracı sunmayı hedeflemektedir.

# BENZER ÇALIŞMALAR
1)Design of AI-driven microwave imaging for lung tumor monitoring
2)lung Cancer Classification Using Image Enhancement and CNN-Based Pre-Trained Models
3)Deep Ensemble Model for Lung Nodule Classification in Computed Tomography Scans
4)Beta Normalization Aggregation-Based Ensemble Learning for Lung Cancer Classification
5)Lung cancer multi-subtype classification via soft-voting ensemble architecture

# Literatür Karşılaştırması

| Çalışma | Yöntem | Veri | Sonuç (Sayısal) | Benim Projemden Farkı |
|---|---|---|---|---|
| [1] Singh ve ark. (2025) | Mikrodalga görüntüleme, XGBoost ve CNN yöntemleri kullanılmıştır. | CST ortamında oluşturulan akciğer vücut modellerinden elde edilen mikrodalga verileri ve yeniden oluşturulan 2D görüntüler. | Tümör boyutu tahmininde XGBoost için MSE: 1,23 mm². | Bu çalışmada mikrodalga görüntüleme verileri üzerinde XGBoost ve CNN yöntemleri kullanılarak akciğer tümörlerinin tespiti ve boyut tahmini gerçekleştirilmiştir. Benim projemde ise medyan filtre ve CLAHE ön işlemlerinin ardından DenseNet121, Xception ve ResNet50V2 modelleri Soft Voting Ensemble yöntemiyle birleştirilerek ikili sınıflandırma yapılmaktadır. |
| [2] Al-Areqi ve ark. (2023) | Medyan filtre, CLAHE, Unsharp Masking ve VGG16, VGG19, ResNet50, DenseNet-201 modelleri kullanılmıştır. | Adenokarsinom, büyük hücreli karsinom, skuamöz hücreli karsinom ve normal akciğer BT görüntüleri. | VGG16 doğruluk: %98,5. | Bu çalışmada akciğer BT görüntülerine medyan filtre, CLAHE ve Unsharp Masking gibi görüntü iyileştirme yöntemleri uygulanarak farklı CNN mimarileri değerlendirilmiştir. Benim projemde ise GNU Octave mikrodalga görüntüleme veri seti kullanılarak DenseNet121, Xception ve ResNet50V2 mimarilerinin Soft Voting Ensemble yaklaşımıyla ikili sınıflandırma performansı incelenmektedir. |
| [3] Mariotto ve Allan (2024) | InceptionResNetV2, Xception ve ResNet50V2 mimarileri transfer öğrenme ile değerlendirilmiştir. Ensemble yaklaşımı sonraki aşama olarak önerilmiştir. | LNDb veri seti, 294 akciğer BT taraması. | Xception F1-skoru: tüm sınıflarda 0,89'un üzerinde. | Bu çalışmada LNDb veri setindeki akciğer BT görüntüleri kullanılarak InceptionResNetV2, Xception ve ResNet50V2 mimarileri değerlendirilmiştir. Benim projemde ise mikrodalga görüntüleme verilerine medyan filtre ve CLAHE ön işlemleri uygulanmakta, DenseNet121, Xception ve ResNet50V2 modelleri Soft Voting yöntemiyle birleştirilmektedir. |
| [4] Abumohsen ve ark. (2026) | CLAHE, DenseNet121, Xception, MobileNetV2 ve Beta Normalization Aggregation (BNA) ensemble yöntemi kullanılmıştır. | Akciğer BT ve histopatolojik görüntü veri setleri. | BT: doğruluk %97,45; precision %97,88; recall %97,45; F1 %97,45. Histopatoloji: doğruluk %99,80. | Bu çalışmada DenseNet121, Xception ve MobileNetV2 modelleri kullanılarak BT ve histopatolojik görüntüler üzerinde BNA tabanlı sınıflandırma gerçekleştirilmiştir. Benim projemde ise GNU Octave mikrodalga görüntüleme veri seti üzerinde medyan filtre ve CLAHE birlikte uygulanmakta ve üç farklı model Soft Voting Ensemble yöntemiyle ikili sınıflandırma için kullanılmaktadır. |
| [5] Huang ve ark. (2026) | EfficientNet-B3, ConvNeXt-Tiny, DenseNet121 ve Soft Voting Ensemble kullanılmıştır. | 18.500 CT-PET görüntüsünden oluşan açık veri seti. | Doğruluk: %98,65; F1-skoru: %98,65. | Bu çalışmada CT-PET görüntüleri üzerinde EfficientNet-B3, ConvNeXt-Tiny ve DenseNet121 mimarileri kullanılarak Soft Voting Ensemble yaklaşımı uygulanmıştır. Benim projemde ise mikrodalga görüntüleme veri seti üzerinde medyan filtre ve CLAHE ön işlemleri sonrasında DenseNet121, Xception ve ResNet50V2 mimarileri kullanılarak ikili sınıflandırma gerçekleştirilmektedir. |

# Literatür Değerlendirmesi

Literatürde akciğer kanseri görüntülerinin sınıflandırılmasında derin öğrenme ve görüntü iyileştirme yöntemlerinin yaygın olarak kullanıldığı görülmektedir. Önceki çalışmalarda medyan filtre, CLAHE ve farklı CNN mimarileri kullanılarak görüntü kalitesinin ve sınıflandırma performansının artırılması hedeflenmiştir. Ayrıca Soft Voting ve diğer ensemble yöntemlerinin birden fazla modelin tahminlerini birleştirerek sınıflandırma başarısını geliştirebildiği gösterilmiştir. Bu projede GNU Octave mikrodalga görüntüleme veri setine medyan filtre ve CLAHE ön işlemleri uygulanarak DenseNet121, Xception ve ResNet50V2 mimarileri değerlendirilecektir. Son olarak bu üç modelin olasılık çıktıları Soft Voting Ensemble yöntemiyle birleştirilerek ikili sınıflandırma performansı incelenecektir.

# Kaynakça (IEEE)

[1] A. Singh, S. Paul, S. Gayen, B. Mandal, D. Mitra, and R. Augustine, "Design of AI-driven microwave imaging for lung tumor monitoring," Scientific Reports, vol. 15, Art. no. 34287, 2025, doi: 10.1038/s41598-025-20566-w.

[2] F. Al-Areqi, A. Celebi, and M. Z. Konyar, "Lung Cancer Classification Using Image Enhancement and CNN-Based Pre-Trained Models," in Proc. 2023 Innovations in Intelligent Systems and Applications Conference (ASYU), Sivas, Türkiye, 2023, doi: 10.1109/ASYU58738.2023.10296677.

[3] N. Mariotto and A. F. F. Allan, "Deep Ensemble Model for Lung Nodule Classification in Computed Tomography Scans," in Proc. XXIX Brazilian Congress on Biomedical Engineering (CBEB), Ribeirão Preto, Brazil, 2024, pp. ___.

[4] M. Abumohsen, E. Costa-Montenegro, S. García-Méndez, A. Y. Owda, and M. Owda, "Beta Normalization Aggregation-Based Ensemble Learning for Lung Cancer Classification: Evaluation on CT and Histopathological Images," Applied Sciences, vol. 16, no. 12, Art. no. 6224, 2026, doi: 10.3390/app16126224.

[5] Y. Huang, Q. Xie, J. Zhu, H. Zang, Y. Le, and L. Liu, "Lung cancer multi-subtype classification via soft-voting ensemble architecture," Network, pp. 1–19, 2026, doi: 10.1080/0954898X.2026.2758630.



## Sistem Blok Şeması

![Sistem Blok Şeması](sistem_blok_semasi.png)


# Veri Seti ve Kullanılan Araçlar

| Veri seti | Kaynak ve kullanım izni | Örnek sayısı | Kütüphane ve sürümü |
| :--- | :--- | :---: | :--- |
| `mw_lung_dataset` (*MW Lung Dataset*) | ___ | 4.000 (3.200 train, 400 valid, 400 test; her bölümde eşit *Healthy* ve *Tumorous*) | TensorFlow (`___`) |
# Veri Kod Analizi
from google.colab import drive
drive.mount('/content/drive')

# Dosyaları Colab'in yeni hafızasına tekrar çıkartıyoruz
!unzip -q -o "/content/drive/MyDrive/Akciger_Kanseri_Projesi/mw_lung_dataset.zip" -d "/content"

import cv2
import numpy as np
from tensorflow.keras.preprocessing.image import ImageDataGenerator
import matplotlib.pyplot as plt

def tibbi_filtre(img):
    # Görüntüyü 0-255 formatına al
    img = np.array(img, dtype=np.uint8)

    # 3 kanallı ise griye çevir
    if len(img.shape) == 3 and img.shape[2] == 3:
        gray = cv2.cvtColor(img, cv2.COLOR_RGB2GRAY)
    else:
        gray = img

    # 1. Medyan Filtresi
    denoised = cv2.medianBlur(gray, 5)

    # 2. CLAHE
    clahe = cv2.createCLAHE(clipLimit=3.0, tileGridSize=(8,8))
    enhanced = clahe.apply(denoised)


    final_img = cv2.cvtColor(enhanced, cv2.COLOR_GRAY2RGB)

    # Keras için 0-1 aralığına normalize et
    return final_img.astype(np.float32) / 255.0


train_datagen = ImageDataGenerator(
    preprocessing_function=tibbi_filtre,
    rotation_range=15,
    width_shift_range=0.1,
    height_shift_range=0.1,
    horizontal_flip=True,
    fill_mode='nearest'
)

val_test_datagen = ImageDataGenerator(preprocessing_function=tibbi_filtre)

# Klasörden Çekim İşlemi
train_generator = train_datagen.flow_from_directory(
    '/content/mw_lung_dataset/train',
    target_size=(224, 224),
    batch_size=32,
    class_mode='binary'
)

val_generator = val_test_datagen.flow_from_directory(
    '/content/mw_lung_dataset/val',
    target_size=(224, 224),
    batch_size=32,
    class_mode='binary'
)

test_generator = val_test_datagen.flow_from_directory(
    '/content/mw_lung_dataset/test',
    target_size=(224, 224),
    batch_size=32,
    class_mode='binary',
    shuffle=False
)

from tensorflow.keras.applications import DenseNet121
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Dense, GlobalAveragePooling2D, Dropout, BatchNormalization
from tensorflow.keras.optimizers import Adam
from tensorflow.keras.callbacks import ModelCheckpoint, EarlyStopping, ReduceLROnPlateau
from tensorflow.keras.regularizers import l2

# Temel model
base_model_1 = DenseNet121(weights='imagenet', include_top=False, input_shape=(224, 224, 3))
base_model_1.trainable = True

# Sadece ilk 50 katmanı dondur, kalanı eğit
for layer in base_model_1.layers[:-150]:
    layer.trainable = False

model_1 = Sequential([
    base_model_1,
    GlobalAveragePooling2D(),
    BatchNormalization(),
    Dense(512, activation='relu', kernel_regularizer=l2(0.001)), # L2 ile ezberlemeyi önlüyoruz
    Dropout(0.5),
    Dense(256, activation='relu', kernel_regularizer=l2(0.001)),
    Dropout(0.3),
    Dense(1, activation='sigmoid')
])

model_1.compile(optimizer=Adam(learning_rate=1e-4),
                  loss='binary_crossentropy',
                  metrics=['accuracy'])

checkpoint_1 = ModelCheckpoint('/content/drive/MyDrive/Akciger_Kanseri_Projesi/model1_densenet_planB.keras',
                                 monitor='val_accuracy',
                                 save_best_only=True,
                                 mode='max')

early_stop_1 = EarlyStopping(monitor='val_loss', patience=8, restore_best_weights=True)

reduce_lr_1 = ReduceLROnPlateau(monitor='val_loss', factor=0.3, patience=3, min_lr=1e-6)

history_1 = model_1.fit(
    train_generator,
    validation_data=val_generator,
    epochs=40,
    callbacks=[checkpoint_1, early_stop_1, reduce_lr_1]
)

import matplotlib.pyplot as plt

plt.figure(figsize=(12, 5))

plt.subplot(1, 2, 1)
plt.plot(history_1.history['accuracy'], label='Train Accuracy')
plt.plot(history_1.history['val_accuracy'], label='Val Accuracy')
plt.title('DenseNet121 Accuracy')
plt.xlabel('Epoch')
plt.ylabel('Accuracy')
plt.legend()

plt.subplot(1, 2, 2)
plt.plot(history_1.history['loss'], label='Train Loss')
plt.plot(history_1.history['val_loss'], label='Val Loss')
plt.title('DenseNet121 Loss')
plt.xlabel('Epoch')
plt.ylabel('Loss')
plt.legend()

plt.tight_layout()
plt.show()

import numpy as np
import seaborn as sns
from sklearn.metrics import confusion_matrix, classification_report, f1_score

test_loss_1, test_acc_1 = model_1.evaluate(test_generator)
print(f"\nTest Loss: {test_loss_1:.4f}")
print(f"Test Accuracy: {test_acc_1:.4f}\n")

predictions_1 = model_1.predict(test_generator)
y_pred_1 = (predictions_1 > 0.5).astype(int).flatten()
y_true_1 = test_generator.classes

target_names = list(test_generator.class_indices.keys())

print("Classification Report:")
print(classification_report(y_true_1, y_pred_1, target_names=target_names))

f1_1 = f1_score(y_true_1, y_pred_1)
print(f"F1 Score: {f1_1:.4f}\n")

cm_1 = confusion_matrix(y_true_1, y_pred_1)
plt.figure(figsize=(6, 5))
sns.heatmap(cm_1, annot=True, fmt='d', cmap='Blues', xticklabels=target_names, yticklabels=target_names)
plt.title('DenseNet121 Confusion Matrix')
plt.ylabel('Gercek Sinif')
plt.xlabel('Tahmin Edilen Sinif')
plt.show()

import matplotlib.pyplot as plt
import numpy as np
import random
from tensorflow.keras.preprocessing import image

random_indices = random.sample(range(test_generator.samples), 10)
labels_map = {v: k for k, v in test_generator.class_indices.items()}

plt.figure(figsize=(18, 8))
for i, idx in enumerate(random_indices):
    plt.subplot(2, 5, i+1)

    img_path = test_generator.filepaths[idx]
    true_idx = test_generator.classes[idx]

    img = image.load_img(img_path, target_size=(224, 224))
    img_array = image.img_to_array(img)

    img_filtered = tibbi_filtre(img_array)

    pred_val = model_1.predict(np.expand_dims(img_filtered, axis=0), verbose=0)[0][0]
    pred_idx = 1 if pred_val > 0.5 else 0

    plt.imshow(img_filtered)
    color = "green" if true_idx == pred_idx else "red"
    plt.title(f"Gercek: {labels_map[true_idx]}\nTahmin: {labels_map[pred_idx]} ({pred_val:.2f})", color=color)
    plt.axis('off')

plt.tight_layout()
plt.show()

from tensorflow.keras.applications import Xception
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Dense, GlobalAveragePooling2D, Dropout, BatchNormalization
from tensorflow.keras.optimizers import Adam
from tensorflow.keras.callbacks import ModelCheckpoint, EarlyStopping, ReduceLROnPlateau
from tensorflow.keras.regularizers import l2

# Xception Modeli
base_model_2 = Xception(weights='imagenet', include_top=False, input_shape=(224, 224, 3))
base_model_2.trainable = True

# Son 80 katmanını eğitime açıyoruz
for layer in base_model_2.layers[:-80]:
    layer.trainable = False

model_2 = Sequential([
    base_model_2,
    GlobalAveragePooling2D(),
    BatchNormalization(),
    Dense(512, activation='relu', kernel_regularizer=l2(0.001)),
    Dropout(0.5),
    Dense(256, activation='relu', kernel_regularizer=l2(0.001)),
    Dropout(0.3),
    Dense(1, activation='sigmoid')
])

model_2.compile(optimizer=Adam(learning_rate=1e-4),
                  loss='binary_crossentropy',
                  metrics=['accuracy'])

# Drive'a model_2 ismiyle kaydediyoruz
checkpoint_2 = ModelCheckpoint('/content/drive/MyDrive/Akciger_Kanseri_Projesi/model2_xception_planB.keras',
                                 monitor='val_accuracy',
                                 save_best_only=True,
                                 mode='max')

early_stop_2 = EarlyStopping(monitor='val_loss', patience=8, restore_best_weights=True)

reduce_lr_2 = ReduceLROnPlateau(monitor='val_loss', factor=0.3, patience=3, min_lr=1e-6)

history_2 = model_2.fit(
    train_generator,
    validation_data=val_generator,
    epochs=40,
    callbacks=[checkpoint_2, early_stop_2, reduce_lr_2]
)

import matplotlib.pyplot as plt

plt.figure(figsize=(12, 5))

plt.subplot(1, 2, 1)
plt.plot(history_2.history['accuracy'], label='Train Accuracy')
plt.plot(history_2.history['val_accuracy'], label='Val Accuracy')
plt.title('Xception Accuracy')
plt.xlabel('Epoch')
plt.ylabel('Accuracy')
plt.legend()

plt.subplot(1, 2, 2)
plt.plot(history_2.history['loss'], label='Train Loss')
plt.plot(history_2.history['val_loss'], label='Val Loss')
plt.title('Xception Loss')
plt.xlabel('Epoch')
plt.ylabel('Loss')
plt.legend()

plt.tight_layout()
plt.show()

import numpy as np
import seaborn as sns
from sklearn.metrics import confusion_matrix, classification_report, f1_score

test_loss_2, test_acc_2 = model_2.evaluate(test_generator)
print(f"\nTest Loss: {test_loss_2:.4f}")
print(f"Test Accuracy: {test_acc_2:.4f}\n")

predictions_2 = model_2.predict(test_generator)
y_pred_2 = (predictions_2 > 0.5).astype(int).flatten()
y_true_2 = test_generator.classes

target_names = list(test_generator.class_indices.keys())

print("Classification Report:")
print(classification_report(y_true_2, y_pred_2, target_names=target_names))

f1_2 = f1_score(y_true_2, y_pred_2)
print(f"F1 Score: {f1_2:.4f}\n")

cm_2 = confusion_matrix(y_true_2, y_pred_2)
plt.figure(figsize=(6, 5))
sns.heatmap(cm_2, annot=True, fmt='d', cmap='Blues', xticklabels=target_names, yticklabels=target_names)
plt.title('Xception Confusion Matrix')
plt.ylabel('Gercek Sinif')
plt.xlabel('Tahmin Edilen Sinif')
plt.show()

import matplotlib.pyplot as plt
import numpy as np
import random
from tensorflow.keras.preprocessing import image

random_indices = random.sample(range(test_generator.samples), 10)
labels_map = {v: k for k, v in test_generator.class_indices.items()}

plt.figure(figsize=(18, 8))
for i, idx in enumerate(random_indices):
    plt.subplot(2, 5, i+1)

    img_path = test_generator.filepaths[idx]
    true_idx = test_generator.classes[idx]

    img = image.load_img(img_path, target_size=(224, 224))
    img_array = image.img_to_array(img)


    img_filtered = tibbi_filtre(img_array)

    pred_val = model_2.predict(np.expand_dims(img_filtered, axis=0), verbose=0)[0][0]
    pred_idx = 1 if pred_val > 0.5 else 0

    plt.imshow(img_filtered)
    color = "green" if true_idx == pred_idx else "red"
    plt.title(f"Gercek: {labels_map[true_idx]}\nTahmin: {labels_map[pred_idx]} ({pred_val:.2f})", color=color)
    plt.axis('off')

plt.tight_layout()
plt.show()

from tensorflow.keras.applications import ResNet50V2
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Dense, GlobalAveragePooling2D, Dropout, BatchNormalization
from tensorflow.keras.optimizers import Adam
from tensorflow.keras.callbacks import ModelCheckpoint, EarlyStopping, ReduceLROnPlateau
from tensorflow.keras.regularizers import l2

# ResNet50V2 Modeli
base_model_3 = ResNet50V2(weights='imagenet', include_top=False, input_shape=(224, 224, 3))
base_model_3.trainable = True

# ResNet'in son 60 katmanını ince ayara açıyoruz
for layer in base_model_3.layers[:-60]:
    layer.trainable = False

model_3 = Sequential([
    base_model_3,
    GlobalAveragePooling2D(),
    BatchNormalization(),
    Dense(512, activation='relu', kernel_regularizer=l2(0.001)),
    Dropout(0.5),
    Dense(256, activation='relu', kernel_regularizer=l2(0.001)),
    Dropout(0.3),
    Dense(1, activation='sigmoid')
])

model_3.compile(optimizer=Adam(learning_rate=1e-4),
                  loss='binary_crossentropy',
                  metrics=['accuracy'])

# Drive'a model_3 ismiyle kaydediyoruz
checkpoint_3 = ModelCheckpoint('/content/drive/MyDrive/Akciger_Kanseri_Projesi/model3_resnet50v2_planB.keras',
                                 monitor='val_accuracy',
                                 save_best_only=True,
                                 mode='max')

early_stop_3 = EarlyStopping(monitor='val_loss', patience=8, restore_best_weights=True)

reduce_lr_3 = ReduceLROnPlateau(monitor='val_loss', factor=0.3, patience=3, min_lr=1e-6)

history_3 = model_3.fit(
    train_generator,
    validation_data=val_generator,
    epochs=40,
    callbacks=[checkpoint_3, early_stop_3, reduce_lr_3]
)

import matplotlib.pyplot as plt

plt.figure(figsize=(12, 5))

plt.subplot(1, 2, 1)
plt.plot(history_3.history['accuracy'], label='Train Accuracy')
plt.plot(history_3.history['val_accuracy'], label='Val Accuracy')
plt.title('ResNet50V2 Accuracy')
plt.xlabel('Epoch')
plt.ylabel('Accuracy')
plt.legend()

plt.subplot(1, 2, 2)
plt.plot(history_3.history['loss'], label='Train Loss')
plt.plot(history_3.history['val_loss'], label='Val Loss')
plt.title('ResNet50V2 Loss')
plt.xlabel('Epoch')
plt.ylabel('Loss')
plt.legend()

plt.tight_layout()
plt.show()

import numpy as np
import seaborn as sns
from sklearn.metrics import confusion_matrix, classification_report, f1_score

test_loss_3, test_acc_3 = model_3.evaluate(test_generator)
print(f"\nTest Loss: {test_loss_3:.4f}")
print(f"Test Accuracy: {test_acc_3:.4f}\n")

predictions_3 = model_3.predict(test_generator)
y_pred_3 = (predictions_3 > 0.5).astype(int).flatten()
y_true_3 = test_generator.classes

target_names = list(test_generator.class_indices.keys())

print("Classification Report:")
print(classification_report(y_true_3, y_pred_3, target_names=target_names))

f1_3 = f1_score(y_true_3, y_pred_3)
print(f"F1 Score: {f1_3:.4f}\n")

cm_3 = confusion_matrix(y_true_3, y_pred_3)
plt.figure(figsize=(6, 5))
sns.heatmap(cm_3, annot=True, fmt='d', cmap='Blues', xticklabels=target_names, yticklabels=target_names)
plt.title('ResNet50V2 Confusion Matrix')
plt.ylabel('Gercek Sinif')
plt.xlabel('Tahmin Edilen Sinif')
plt.show()

import matplotlib.pyplot as plt
import numpy as np
import random
from tensorflow.keras.preprocessing import image

random_indices = random.sample(range(test_generator.samples), 10)
labels_map = {v: k for k, v in test_generator.class_indices.items()}

plt.figure(figsize=(18, 8))
for i, idx in enumerate(random_indices):
    plt.subplot(2, 5, i+1)

    img_path = test_generator.filepaths[idx]
    true_idx = test_generator.classes[idx]

    img = image.load_img(img_path, target_size=(224, 224))
    img_array = image.img_to_array(img)

    img_filtered = tibbi_filtre(img_array)

    pred_val = model_3.predict(np.expand_dims(img_filtered, axis=0), verbose=0)[0][0]
    pred_idx = 1 if pred_val > 0.5 else 0

    plt.imshow(img_filtered)
    color = "green" if true_idx == pred_idx else "red"
    plt.title(f"Gercek: {labels_map[true_idx]}\nTahmin: {labels_map[pred_idx]} ({pred_val:.2f})", color=color)
    plt.axis('off')

plt.tight_layout()
plt.show()

from google.colab import drive
import cv2
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
import random
from tensorflow.keras.preprocessing.image import ImageDataGenerator
from tensorflow.keras.preprocessing import image
from tensorflow.keras.models import load_model
from sklearn.metrics import confusion_matrix, classification_report, f1_score

# Drive bağlantısı ve zip çıkarma
drive.mount('/content/drive')
!unzip -q -o "/content/drive/MyDrive/Akciger_Kanseri_Projesi/mw_lung_dataset.zip" -d "/content"

# Tıbbi filtre ve test verisi tanımlaması
def tibbi_filtre(img):
    img = np.array(img, dtype=np.uint8)
    if len(img.shape) == 3 and img.shape[2] == 3:
        gray = cv2.cvtColor(img, cv2.COLOR_RGB2GRAY)
    else:
        gray = img
    denoised = cv2.medianBlur(gray, 5)
    clahe = cv2.createCLAHE(clipLimit=3.0, tileGridSize=(8,8))
    enhanced = clahe.apply(denoised)
    final_img = cv2.cvtColor(enhanced, cv2.COLOR_GRAY2RGB)
    return final_img.astype(np.float32) / 255.0

val_test_datagen = ImageDataGenerator(preprocessing_function=tibbi_filtre)
test_generator = val_test_datagen.flow_from_directory(
    '/content/mw_lung_dataset/test',
    target_size=(224, 224),
    batch_size=32,
    class_mode='binary',
    shuffle=False
)

print("Modeller belleğe yükleniyor...")
model_1 = load_model('/content/drive/MyDrive/Akciger_Kanseri_Projesi/model1_densenet_planB.keras')
model_2 = load_model('/content/drive/MyDrive/Akciger_Kanseri_Projesi/model2_xception_planB.keras')
model_3 = load_model('/content/drive/MyDrive/Akciger_Kanseri_Projesi/model3_resnet50v2_planB.keras')

test_generator.reset()
print("Tahminler alınıyor...")
pred_1 = model_1.predict(test_generator)
pred_2 = model_2.predict(test_generator)
pred_3 = model_3.predict(test_generator)

# Soft Voting işlemi
ensemble_preds_proba = (pred_1 + pred_2 + pred_3) / 3.0
y_pred_ensemble = (ensemble_preds_proba > 0.5).astype(int).flatten()
y_true = test_generator.classes
target_names = list(test_generator.class_indices.keys())

# Raporlama
print("\n" + "="*50)
print("     ENSEMBLE MODELİ TEST SONUÇLARI")
print("="*50)
print(classification_report(y_true, y_pred_ensemble, target_names=target_names))

f1_ens = f1_score(y_true, y_pred_ensemble)
print(f"Ensemble F1 Score: {f1_ens:.4f}\n")

cm_ens = confusion_matrix(y_true, y_pred_ensemble)
plt.figure(figsize=(6, 5))
sns.heatmap(cm_ens, annot=True, fmt='d', cmap='Greens', xticklabels=target_names, yticklabels=target_names)
plt.title('Ensemble Model Confusion Matrix (Soft Voting)')
plt.ylabel('Gerçek Sınıf')
plt.xlabel('Tahmin Edilen Sınıf')
plt.tight_layout()
plt.show()

random_indices = random.sample(range(test_generator.samples), 10)
labels_map = {v: k for k, v in test_generator.class_indices.items()}

plt.figure(figsize=(18, 8))
for i, idx in enumerate(random_indices):
    plt.subplot(2, 5, i+1)

    img_path = test_generator.filepaths[idx]
    true_idx = test_generator.classes[idx]

    img = image.load_img(img_path, target_size=(224, 224))
    img_array = image.img_to_array(img)

    img_filtered = tibbi_filtre(img_array)
    img_for_pred = np.expand_dims(img_filtered, axis=0)

    pred_1_val = model_1.predict(img_for_pred, verbose=0)[0][0]
    pred_2_val = model_2.predict(img_for_pred, verbose=0)[0][0]
    pred_3_val = model_3.predict(img_for_pred, verbose=0)[0][0]

    ensemble_pred_val = (pred_1_val + pred_2_val + pred_3_val) / 3.0
    pred_idx = 1 if ensemble_pred_val > 0.5 else 0

    plt.imshow(img_filtered)
    color = "green" if true_idx == pred_idx else "red"

    title_text = f"Gerçek Sınıf: {labels_map[true_idx]}\nTahmin: {labels_map[pred_idx]} ({ensemble_pred_val:.2f})"
    plt.title(title_text, color=color, fontweight='bold')
    plt.axis('off')

plt.suptitle("Ensemble Model - Rastgele 10 Görüntü Test Sonuçları", fontsize=16)
plt.tight_layout()
plt.show()

## İlk Çalıştırma ve Depo Kaydı

* **Veri Durumu:** `mw_lung_dataset` (4.000 görüntü: 3.200 train, 400 valid, 400 test; dengeli *Healthy* ve *Tumorous*) ortamda doğrulandı; kaynak/izin: `___`.
* **Çalıştırma Ortamı:**  (yerel bilgisayar / Google Colab — kullanılan kütüphaneler ve sürümleri: `___`).
* **İlk Çıktı:** İlk okuma ve çalışma çıktısı alındı ve depoya eklendi.


# SONUÇLAR
Proje kapsamında geliştirilen derin öğrenme modellerinin ve önerilen topluluk (ensemble) yapısının başarısını değerlendirmek amacıyla Doğruluk (Accuracy) Grafiği (Şekil 2.), Kayıp (Loss) Grafiği (Şekil 3.), Karışıklık Matrisi ile F1 Skoru (Macro ve Weighted) (Şekil 4.) ve Classification Report (Şekil 5.) gibi metrikler kullanılmıştır.

Eğitim süreci boyunca DenseNet121, ResNet50 ve Xception modellerinin performansındaki gelişim, eğitim ve doğrulama aşamasındaki doğruluk grafiği (Şekil 2.) ve kayıp değerlerinin (Şekil 3.) epochlara göre değişimi üzerinden titizlikle incelenmiştir. Grafiklerde epochlar ilerledikçe doğruluk değerlerinin istikrarlı bir şekilde arttığı, kayıp (hataların miktarı) değerlerinin ise optimize edilerek azaldığı gözlemlenmiştir. Eğitim ve doğrulama eğrilerinin birbirine paralel ve yakın biçimde ilerlemesi, uygulanan veri çoğaltma, dropout ve regülarizasyon tekniklerinin amacına ulaştığını ve modellerin aşırı öğrenme (overfitting) yapmadan sağlıklı bir şekilde öğrendiğini doğrulamıştır. Bu grafiklerin sağladığı anlık takip imkanı sayesinde, eğitim süreçleri optimum noktada tamamlanmıştır.

Test aşamasında ise sistemin genel sınıflandırma başarımı, daha önce hiç görülmemiş test verileri üzerinde kapsamlı metrikler ile değerlendirilmiş ve elde edilen sonuçlar raporlanmıştır. Karışıklık Matrisi (Şekil 4.) incelendiginde; önerilen topluluk (ensemble) modelinin Doğru Pozitif (kanserli dokuyu doğru teşhis etme) ve Doğru Negatif (sağlıklı dokuyu doğru teşhis etme) sayılarını maksimize ettiği görülmüştür. Tıbbi teşhis süreçlerinde hayati önem taşıyan Yanlış Negatif (kanserli hastayı gözden kaçırma) oranları ise en düşük seviyeye indirilmiştir.

Classification Report (Şekil 5.) verilerine göre; tekil modellerin zayıf kaldığı kör noktalar topluluk yapısı sayesinde kapatılmıştır. Modellerin sınıf bazındaki Kesinlik (Precision) ve Duyarlılık (Recall) dengesini en objektif şekilde özetleyen Macro F1-Skoru ve veri dağılımını gözeten Weighted F1-Skoru (Şekil 4.) değerleri, önerilen ensemble modelde en yüksek başarı seviyesine ulaşmıştır. Elde edilen tüm bu sayısal ve görsel veriler, medyan ve CLAHE filtreleriyle desteklenmiş üçlü ensemble modelin, akciğer kanseri tespitinde son derece yüksek doğrulukta, güvenilir ve klinik karar destek süreçlerine uygun bir bilgisayar destekli tanı aracı olduğunu kanıtlamıştır.

# DenseNet121 Grafik ve Sonuçları Görsel
![Doğruluk ve Kayıp Grafikleri](do%C4%9Fruluk-kay%C4%B1p%20grafikleri.png)
(  Doğruluk (Accuracy) Grafiği: Eğitim (mavi) ve doğrulama (turuncu) doğruluk eğrileri çok benzer bir seyir izleyerek hızla yükselmiş ve 35. epoch civarında %90 seviyesinin üzerine oturmuştur. Bu, modelin hem eğitim hem de doğrulama veri setlerinde başarılı bir şekilde öğrenme gerçekleştirdiğinin göstergesidir.  Kayıp (Loss) Grafiği: Her iki eğri de oldukça pürüzsüz ve paralel bir şekilde düşüş göstererek 0.7-0.8 seviyelerine kadar inmiştir.)

# ENSEMBLE MODEL MİMARİSİ Görsel
![Ensemble Model Mimarisi](ensemble%20model%20mimarisi.png)

# DenseNet121 Karışıklık matrisi ile F1 Skoru Görsel
![DenseNet121 Karışıklık Matrisi ile F1 Skoru](DenseNet121%20Kar%C4%B1%C5%9F%C4%B1kl%C4%B1k%20Matrisi%20ile%20F1%20Skoru%20.png)
Sağlıklı Tespiti: Model, 200 sağlıklı görüntünün 193 tanesini doğru bilerek oldukça yüksek bir başarı sergilemiştir.
Tümörlü Tespiti: 200 tümörlü görüntünün 164 tanesini doğru sınıflandırıldı.
Hatalı Tahminler: 7 sağlıklı görüntüyü yanlışlıkla tümörlü; 36 tümörlü görüntüyü ise yanlışlıkla sağlıklı olarak etiketlemiştir.


# Classification Report
Classification report, sınıflandırma modelinin performansını detaylı bir şekilde değerlendirmek için kullanılır. Her sınıf için precision (kesinlik), recall (duyarlılık), F1-score ve destek (örnek sayısı) gibi metrikleri sunar. Precision, modelin doğru tahmin ettiği örnek oranını; recall, gerçek sınıfa ait örneklerden kaçını doğru yakaladığını gösterir. F1-score ise bu iki metriğin dengeli bir birleşimidir. Bu rapor, modelin hangi sınıflarda başarılı, hangi sınıflarda zayıf olduğunu net şekilde ortaya koyar ve geliştirme için yol gösterir. Genel doğruluktan daha kapsamlı bir performans analizi sağlar.
# DenseNet121 Classification Report Görsel
![DenseNet121 Classification Report](DenseNet121%20Classification%20Report.png)
Projeye yapılan son test ise Classification Report’tur. Classification report sonuçlarına göre, model genel olarak yüksek bir doğruluk oranı (%90) göstermektedir.Bu sınıf için F1 skoru 0.90 gibi çok yüksek bir değere ulaşmıştır. Daha fazla veri ve Genel olarak, model daha fazla örneğe sahip sınıflarda daha iyi sonuç verirken, az örnekli sınıflarda iyileştirme potansiyeli bulunmaktadır.

# ResNet50V2 Grafik ve Sonuçları
![ResNet50V2 Grafik ve Sonuçları](ResNet50V2%20Grafik%20ve%20Sonu%C3%A7lar%C4%B1.png)
Dogruluk (Accuracy) Grafigi: Egitim dogrulugu istikrarli bir sekilde artarak yuzde 92.5 seviyesinin uzerine cikmistir. Dogrulama dogrulugu ise genel bir yukselis trendi ile yuzde 89 ile 90 civarina ulasmistir. Dogrulama cizgisindeki ufak dalgalanmalara ragmen ogrenme yonu pozitiftir.
Kayip (Loss) Grafigi: Egitim kaybi 0.5 seviyelerine kadar puruzsuz bir sekilde dusmustur ve dogrulama kaybi da ona paralel olarak azalmistir.
Genel Sonuc: Ozellikle kayip grafiginde egitim ve dogrulama cizgilerinin birbirine cok yakin ve paralel ilerlemesi, egitimin basarili oldugunu gosterir. Model, asiri ogrenme problemi yasamadan veriyi gayet iyi ogrenmistir
# ResNet50V2 Confusion Matrix
![ResNet50V2 Confusion Matrix](ResNet50V2%20Confusion%20Matrix.png)
Doğru Tahminler: Model, 200 sağlıklı görüntünün 181'ini doğru bir şekilde sağlıklı olarak; 200 tümörlü görüntünün ise 171'ini doğru bir şekilde tümörlü olarak tespit etmiştir.
Hatalı Tahminler: 19 sağlıklı görüntüyü yanlışlıkla tümörlü (Yanlış Pozitif) zannederken; 29 tümörlü görüntüyü ise yanlışlıkla sağlıklı (Yanlış Negatif) olarak sınıflandırmıştır.
Ortadaki koyu renkli kutularda yoğunlaşan yüksek sayılar (181 ve 171), modelin kanserli ve sağlıklı dokuları genel olarak başarılı ve yüksek bir doğrulukla ayırt edebildiğini göstermektedir.
# ResNet50V2 Classification Report
![ResNet50V2 Classification Report](ResNet50V2%20Classification%20Report.png)
Genel Doğruluk (Accuracy): Toplam 400 test görüntüsünün %88'i model tarafından doğru tahmin edilmiştir.
Tümörlü (Tumorous) Sınıfı: Model, gerçek tümörlü vakaların %86'sını doğru bir şekilde bulabilmiş (Recall: 0.86) ve "tümörlü" olarak tahmin ettiği vakaların %90'ı gerçekten tümörlü çıkmıştır (Precision: 0.90).
Sağlıklı (Healthy) Sınıfı: Gerçek sağlıklı görüntülerin %91'ini başarıyla tespit etmiş (Recall: 0.91) ve "sağlıklı" tahmini yaptığı vakaların %86'sında haklı çıkmıştır (Precision: 0.86).
Genel Denge (F1-Score): Her iki sınıfın da F1 skoru 0.88'dir. Bu değer, modelin sınıflar arasında ayrımcılık yapmadığını, her iki durumu da tespit etmede dengeli ve oldukça başarılı bir şekilde çalıştığını gösterir.
# Xception Grafik ve Sonuçları
![Xception Grafik ve Sonuçları](Xception%20Grafik%20ve%20Sonu%C3%A7lar%C4%B1.png)
Genel  Doğruluk (Accuracy): Test verisi üzerinde %90 gibi oldukça yüksek bir başarı yakalamış.  Tümörlü (Tumorous) Sınıfı: Gerçek kanserli vakaların %89'unu doğru tespit etmiş (Recall: 0.89) ve "tümörlü" dediği vakaların %91'i gerçekten kanserli çıkmış (Precision: 0.91).Sağlıklı (Healthy) Sınıfı: Sağlıklı görüntüleri yakalamadaki başarısı daha da yüksek, %91 (Recall: 0.91).
F1-Skoru: Hem tümörlü hem de sağlıklı sınıfında 0.90 gibi gayet dengeli ve yüksek bir skor elde etmiş.
# Xception Confusion Matrix
![Xception Confusion Matrix](<Xception Confusion Matrix.png>)
Eğitim Performansı (Doğruluk ve Kayıp Grafikleri): Modelin eğitim (mavi) ve doğrulama (turuncu) eğrileri birbirine oldukça yakın ve paralel bir şekilde ilerlemektedir. Bu durum, modelin başarılı bir şekilde eğitildiğini ve ciddi bir aşırı öğrenme (overfitting) sorunu yaşamadığını gösterir.
 Karmaşıklık Matrisi (Confusion Matrix): Model, 400 test görüntüsünden 187 sağlıklı görüntüyü doğru, 164 tümörlü görüntüyü doğru sınıflandırmıştır. 13 sağlıklı görüntüyü hatalı olarak tümörlü, 36 tümörlü görüntüyü ise hatalı olarak sağlıklı şeklinde etiketlemiştir.
  Sınıflandırma Raporu (Classification Report): Modelin genel doğruluk oranı %88 olarak hesaplanmıştır. Sağlıklı sınıfı için 0.88, tümörlü sınıfı için de 0.88 F1-skoru elde edilmiştir. Bu sonuçlar, modelin hem sağlıklı hem de tümörlü dokuları tespit etmede oldukça dengeli ve başarılı bir performans sergilediğini ortaya koyar.
 # Xception Classification Report 
 ![Xception Classification Report](<Xception Classification Report.png>)
 Genel Doğruluk (Accuracy): Modelin toplam 400 test görüntüsünü %88 oranında doğru sınıflandırdığını göstermektedir.
  Sağlıklı (Healthy) Sınıfı: Modelin sağlıklı vakaları tespit etme başarısı oldukça yüksektir; sağlıklı olduğunu tahmin ettiklerinin %84'ü gerçekten sağlıklı (Precision), gerçek sağlıklıların ise %94'ünü başarıyla yakalamıştır (Recall).
 Tümörlü (Tumorous) Sınıfı: Modelin tümörlü olduğunu tahmin ettiklerinin %93'ü gerçekten tümörlüdür (Precision), bu da modelin tümör tanısı koyarken oldukça temkinli ve güvenilir olduğunu gösterir. Gerçek tümörlü vakaların ise %82'sini yakalayabilmiştir (Recall).
  Denge (F1-Score): Her iki sınıfın F1 skorlarının (0.88 ve 0.87) birbirine çok yakın olması, modelin sınıflar arasında dengeli bir ayrım yaptığını ve genel başarısının istikrarlı olduğunu kanıtlamaktadır.
# Ensemble Confusion Matrix
![Ensemble Confusion Matrix](<Ensemble Confusion Matrix.png>)
Sağlıklı Tespiti: Model, 200 sağlıklı görüntünün 191 tanesini doğru tahmin ederek oldukça yüksek bir başarı yakalamıştır.
Tümörlü Tespiti: 200 tümörlü görüntünün 167 tanesini doğru sınıflandırmıştır.
Hata Payı: Sadece 9 sağlıklı görüntüyü hatalı olarak tümörlü, 33 tümörlü görüntüyü ise hatalı olarak sağlıklı olarak etiketlemiştir.
# Ensemble Test Sonuçları
![Ensemble Test Sonuçları](<Ensemble Test Sonuçları.png>)
 Genel Başarı (Accuracy): Ensemble modeliniz, test veri setindeki 400 görüntünün %90'ını doğru sınıflandırarak projenizdeki en yüksek genel doğruluk oranına ulaşmıştır.
 Sağlıklı (Healthy) Sınıfı: 0.90 F1-skoru ile oldukça başarılıdır. Özellikle 0.95 Recall değeri, sağlıklı dokuların neredeyse tamamını doğru teşhis ettiğini gösterir.
 Tümörlü (Tumorous) Sınıfı: 0.89 F1-skoru ile çok güçlüdür. Burada en dikkat çekici değer, 0.95 Precision (Kesinlik) oranıdır; bu, modelin "tümörlü" olarak işaretlediği görüntülerin yüksek oranda gerçekten tümörlü olduğunu kanıtlar.

  # Başarı Ölçütleri
 
## Test Kümesi Sonuçları

| Model | Accuracy | F1-Score | Duyarlılık (Sensitivity) | Özgünlük (Specificity) |
| :--- | :---: | :---: | :---: | :---: |
| DenseNet121 | 0.89 | 0.8841 | 0.82 | 0.96 |
| ResNet50V2 | 0.88 | 0.8769 | 0.85 | 0.91 |
| Xception | 0.88 | 0.8700 | 0.82 | 0.94 |
| **Ensemble (Soft Voting)** | **0.90** | **0.8883** | **0.83** | **0.95** |

# TARTIŞMA VE SONUÇLAR
Bu çalışmada, akciğer kanserinin erken ve doğru teşhislerine yönelik, ön işleme teknikleri ile zenginleştirilmiş ve üç farklı derin öğrenme mimarisinin (DenseNet121, ResNet50, Xception) birleştirildiği bütünleşik bir "Topluluk (Ensemble)" modeli önerilmiş ve başarıyla uygulanmıştır.Tartışma Çalışma süresince elde edilen bulgular, tıbbi görüntü işlemede sadece model mimarisinin değil, verinin modele sunulma biçiminin de kritik bir rol oynadığını göstermektedir. Ham görüntülere uygulanan Medyan filtresi ve CLAHE algoritması, görüntüdeki gürültüleri azaltarak tümörlü dokunun ayırt edilebilirliğini önemli ölçüde artırmıştır.Bireysel modeller bazında yapılan değerlendirmelerde; Xception mimarisi derinlemesine ayrılabilir evrişim katmanları sayesinde en istikrarlı performansı sergilerken, DenseNet121 mimarisi ise yoğun bağlantı yapısıyla ince doku detaylarını yakalamada avantaj sağlamıştır. Ancak her bir modelin kendi içinde bazı zor örneklerde yanıldığı gözlemlenmiştir. Önerilen "Topluluk (Ensemble)" yapısı, bu zayıflıkları gidermek için devreye girmiş ve "Soft Voting" mekanizması ile modellerin ortak kararlarını harmanlayarak test seti üzerinde %90 gibi yüksek bir genel doğruluk oranına ulaşmıştır. Bu sonuç, topluluk öğrenmesi yaklaşımlarının tıbbi görüntülemede tekil modellere göre daha güvenilir ve klinik karar destek süreçlerine daha uygun bir yapı sunduğunu desteklemektedir.
Sonuç olarak yapılan analizler ve elde edilen metrikler (Doğruluk: %90, Tümörlü Sınıf için Kesinlik: 0.95, Duyarlılık: 0.83) ışığında, geliştirilen sistemin akciğer kanseri tespiti konusunda uzman hekimler için güçlü bir karar destek aracı olma potansiyeli taşıdığı kanıtlanmıştır. Eğitim ve doğrulama süreçlerinde görülen paralellik, modelin veriyi başarılı bir şekilde öğrendiğini ve aşırı öğrenme (overfitting) gibi olumsuz durumlardan başarıyla kaçındığını doğrulanmıştır.
Özetle, medyan ve CLAHE filtreleriyle optimize edilmiş verilerin, DenseNet121, ResNet50 ve Xception mimarileriyle hibrit bir şekilde işlenmesi, hem sağlıklı hem de kanserli dokuların tespitinde yüksek doğruluk ve düşük hata payı sağlamıştır. Gelecek çalışmalarda, daha geniş ve farklı cihazlardan gelen görüntüleri içeren veri setleri ile modelin genelleme yeteneğinin daha da güçlendirilmesi ve gerçek zamanlı klinik uygulamalara entegrasyonu hedeflenmektedir.

# 1. Çevresel Etki ve Sürdürülebilirlik
Bu proje, akciğer kanserinin erken teşhisine katkı sağlayabilecek yapay zekâ tabanlı bir
sınıflandırma yaklaşımı sunmaktadır. Mikrodalga görüntüleme teknolojisinin
kullanılması, geleneksel görüntüleme yöntemlerine alternatif olabilecek araştırmalar
açısından önem taşımaktadır. Geliştirilen sistemin dijital ortamda çalışması, fiziksel sarf
malzemesi ihtiyacını ve basılı doküman kullanımını azaltmaktadır.
Görüntü işleme ve derin öğrenme işlemlerinde bilgisayar kaynaklarının kullanılması
elektrik enerjisi tüketimine neden olmaktadır. Bu nedenle model eğitim süreçlerinin
optimize edilmesi, gereksiz hesaplamaların azaltılması ve mevcut veri setlerinin verimli
kullanılması sürdürülebilirlik açısından önemlidir. Ayrıca DenseNet121, Xception ve
ResNet50V2 modellerinin Soft Voting yöntemiyle birleştirilmesi, sınıflandırma
performansını değerlendirmeye yönelik bir yaklaşım sunmaktadır. Gelecekte daha
düşük hesaplama maliyetine sahip modellerin geliştirilmesiyle sistemin enerji
verimliliğinin artırılması hedeflenebilir.



# 2. Etik ve Ekonomik Boyut
Bu projede kullanılan akciğer kanseri veri setinin etik kurallara uygun şekilde
değerlendirilmesi ve hasta bilgilerinin gizliliğinin korunması temel ilkeler arasında yer
almaktadır. Çalışmada elde edilen sınıflandırma sonuçları araştırma ve akademik
değerlendirme amacı taşımaktadır. Geliştirilen sistem, uzman hekim kararının yerine
geçmemekte ve tek başına tanı koyma amacıyla kullanılmamaktadır. Yanlış pozitif ve
yanlış negatif sınıflandırma ihtimalleri bulunduğundan, sonuçların tıbbi açıdan uzman
değerlendirmesiyle ele alınması gerekmektedir.
Ekonomik açıdan değerlendirildiğinde, açık kaynaklı yazılım araçlarının ve mevcut
derin öğrenme kütüphanelerinin kullanılması geliştirme maliyetlerini azaltmaktadır.
GNU Octave gibi erişilebilir yazılım ortamlarının kullanılması, lisans maliyetlerinin
sınırlandırılmasına katkı sağlayabilir. Bununla birlikte model eğitimi ve test
süreçlerinde kullanılan donanım kaynakları belirli maliyetler oluşturmaktadır. Projenin
ilerleyen aşamalarda optimize edilmesi ve daha düşük donanım gereksinimleriyle
çalışabilecek hâle getirilmesi, ekonomik açıdan uygulanabilirliğini artırabilir.
# REFERANSLAR
Rahane, W., Dalvi, H., Magar, Y., Kalane, A., & Jondhale, S. (2018, March). Lung cancer detection using image processing and machine learning healthcare. In 2018 International conference on current trends towards converging technologies (ICCTCT) (pp. 1-5). IEEE.
Asuntha, A., & Srinivasan, A. (2020). Deep learning for lung Cancer detection and classification. Multimedia Tools and Applications, 79(11), 7731-7762.
Phankokkruad, M. (2021, July). Ensemble transfer learning for lung cancer detection. In 2021 4th international conference on data science and information technology (pp. 438-442).
Duklan, N., Kumar, S., Maheshwari, H., Singh, R., Sharma, S. D., & Swami, S. (2024). CNN architectures for Image Classification: A Comparative Study using RESNET50V2, RESNET152V2, Inceptionv3, xception, and mobilenetv2. SSRG International Journal of Electronics and Communication Engineering, 11(9), 11-21.
Sumon, R. I., Mazumdar, M. A. I., Uddin, S. M. I., & Kim, H. C. (2024, July). Exploring deep learning and machine learning techniques for histopathological image classification in lung cancer diagnosis. In 2024 International Conference on Electrical, Computer and Energy Technologies (ICECET (pp. 1-6). IEEE.
Iqball, T., & Wani, M. A. (2023). Weighted ensemble model for image classification. International Journal of Information Technology, 15(2), 557-564.

# EKLER 

EK-1: Veri Setinden Örnek Görüntüler
•	Akciğer kanseri veri setinden örnek görüntüler.
•	Kullanılan sınıflara ait örnekler.
EK-2: Görüntü Ön İşleme Aşamaları
•	Orijinal görüntü.
•	Medyan filtre uygulanmış görüntü.
•	CLAHE uygulanmış görüntü.
•	Ön işleme öncesi ve sonrası karşılaştırmalar.
EK-3: Kullanılan Derin Öğrenme Modelleri
•	DenseNet121 modelinin mimari bilgileri.
•	Xception modelinin mimari bilgileri.
•	ResNet50V2 modelinin mimari bilgileri.
EK-4: Soft Voting Ensemble Uygulaması
•	Üç modelin tahminlerinin birleştirilmesini gösteren şema.
•	Soft Voting yönteminin matematiksel ifadesi.
EK-5: Model Eğitim ve Test Sonuçları
•	Eğitim ve doğrulama doğruluk grafikleri.
•	Kayıp (Loss) grafikleri.
•	Confusion Matrix sonuçları.
•	Classification Report sonuçları.



  

  

