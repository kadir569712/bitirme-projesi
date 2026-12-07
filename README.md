# BİTİRME PROJESİ
GNU Octave Mikrodalga Görüntüleme ile Akciğer Kanseri Tespiti (Ensemble)
# PROJE ADI
GNU Octave mikrodalga görüntüleme akciğer kanseri veri setindeki görüntülere medyan filtre ve CLAHE ön işleme uygulandıktan sonra DenseNet121, Xception ve ResNet50V2 mimarilerinin Soft Voting topluluk (ensemble) yaklaşımıyla ikili sınıflandırılması.
# PROBLEM
Akciğer Kanseri Tespitinde Derin Öğrenme Modellerinin Karşılaştırılması ve Topluluk (Ensemble) Öğrenmesi ile Başarının ArtırılmasıAkciğer kanseri, dünya genelinde kansere bağlı ölümlerin en yaygın nedenlerinden biri olup, hastalığın erken teşhisi tedavi başarı oranını ve hastaların hayatta kalma şansını doğrudan etkilemektedir. Geleneksel tıbbi görüntüleme yöntemlerinin doktorlar tarafından manuel olarak incelenmesi, hem zaman alıcı bir süreçtir hem de insan faktörüne bağlı hata veya yorum farklılıkları riskini barındırmaktadır. Bu noktada, yapay zeka ve derin öğrenme algoritmaları, tıbbi görüntülerin analizinde hızlı, objektif ve yüksek doğrulukta destekleyici araçlar olarak öne çıkmaktadır.Bu projenin temel problemi, akciğer görüntü veri setleri üzerinde (örneğin X-ray veya Tomografi görüntüleri) hangi derin öğrenme mimarilerinin tümörlü ve sağlıklı dokuları ayırt etmede daha başarılı olduğunu tespit etmek ve farklı modellerin güçlü yönlerini birleştirerek nihai tahmin performansını daha da optimize etmektir.Bu amaç doğrultusunda projede üç farklı derin öğrenme yöntemi  önceden eğitilmiş ağlar temel alınarak sıfırdan veya ince ayar -fine tuning- ile eğitilen modeller) kullanılmıştır. Görüntüler üzerinde medyan filtresi ve CLAHE gibi tıbbi görüntü işlemeye özel ön işleme (preprocessing) teknikleri uygulanarak mikrodalga parazitleri temizlenmiş ve tümör/doku kontrastı artırılmıştır. Buna rağmen, tek bir modelin (yöntemin) kullanılması, farklı veri örüntülerine veya radyolojik artefaktlara karşı modelin spesifik hatalar yapmasına sebep olabilmektedir. Bu problemleri aşmak için proje de bir topluluk  yaklaşımları geliştirildi. Seçilen bu üç bağımsız yöntemin tahmin sonuçları bir araya getirilerek çoğunluk oylaması (majority voting) veya ağırlıklı ortalama gibi yöntemlerle son karar mekanizması oluşturuldu.
Sonuç, projemizin odaklandığı problemler; akciğer görüntülerindeki kanserli dokuların tespitlerinde, farklı tıbbi görüntü filtreleriyle desteklenmiş üç değişik derin öğrenme modelinin performanslarını ölçmek ve bu modelleri bir "topluluk" yapısında birleştirerek tekil modellerin zayıflıklarını kapatan, klinik kullanıma daha uygun, hata payı minimize edildi ve genel doğruluğu yüksek bir yapay zeka destekli teşhis aracı geliştirmektir.

# Görüntü Türü ve Veri Seti Bilgileri

 #Görüntü Türü: MikroDalga Görüntüleme
 #Veri Seti Adı: GNU Octave Microwave Imaging Lung Cancer Dataset (`anieetorudofia/gnu-octave-microwave-imaging-lung-cancer-dataset`, arşiv: `mw_lung_dataset.zip`)
 #Sınıf Başına Görüntü Sayısı:** Toplam 4.000 görüntü — `healthy`: 2.000 (Train: 1.600, Val: 200, Test: 200), `tumorous`: 2.000 (Train: 1.600, Val: 200, Test: 200)
 #Hasta Sayısı: Veri seti dokümantasyonunda/raporunda açıkça belirtilmemiştir; GNU Octave mikrodalga görüntüleme örnekleri temel alınmaktadır.
 #Kullanım İzni / Lisans: unknown

 # Başarı Ölçütleri
 
## Test Kümesi Sonuçları

| Model | Accuracy | F1-Score | Duyarlılık (Sensitivity) | Özgünlük (Specificity) |
| :--- | :---: | :---: | :---: | :---: |
| DenseNet121 | 0.89 | 0.8841 | 0.82 | 0.96 |
| ResNet50V2 | 0.88 | 0.8769 | 0.85 | 0.91 |
| Xception | 0.88 | 0.8700 | 0.82 | 0.94 |
| **Ensemble (Soft Voting)** | **0.90** | **0.8883** | **0.83** | **0.95** |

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

