# Thing-Graph · Canlı bilgi grafiğiyle yapay zekâ düşünme sistemi

**Karmaşık bir soruyu küçük sorulara bölüp cevapları canlı bir bilgi grafiğinde biriktiren ve olayları 2D/3D zaman motoruyla adım adım canlandıran yapay zekâ düşünme sistemi.**

*An AI reasoning system that breaks a hard question into small ones, grows a live knowledge graph from the answers and replays events on a 2D/3D time engine.*

> Bu depo projenin **ön gösterimidir**. Kaynak kodu kapalıdır. Ekranlarda Thing-Graph'ın çekirdek motor olarak çalıştığı *Visual Teacher 2* arayüzü görünür.

![Bilgi grafiğinin büyümesi](media/s1-graph.jpg)

## Nasıl çalışır?

1. **Böl.** İstek (ör. *"tencerede kaynayan sütün taşma animasyonu"*) parçalara, özelliklere ve gereksinimlere ayrılır.
2. **Sor ve biriktir.** Paralel çalışan karar ajanları küçük sorular sorar; ilişkileri, olayları ve zamanı çıkarır. Her cevap grafiğe bir düğüm ya da bağ olarak eklenir; aynı şeyi anlatan düğümler birleştirilir, çelişkiler işaretlenir.
3. **Zamanı kur.** Olaylar, evreler, haller ve döngüler gerçek zaman etiketleriyle bir zaman çizelgesine yerleşir. Zaman motoru sahneyi adım adım oynatır ve geri sarar.
4. **Cevapla.** Dil modeli son cevabı doğrudan değil bu grafikten kurar. Ölçümlü bir denetim döngüsü ve bağlam sıkıştırması, büyük grafiklerde bile cevabı tutarlı tutar.

Testlerde aynı modelin doğrudan cevabına göre belirgin biçimde daha tutarlı sonuç verdi.

## Ekranlar

![Zaman çizelgesi](media/s2-timeline.jpg)
**Zaman 2D.** Olaylar, evreler ve haller zamana yerleşir; nedensellik bağları çizilir, her an için o andaki haller listelenir.

![Zaman 3D](media/s3-depth.jpg)
**Zaman 3D.** Zaman derinliğe akar; temel durum t = 0 zemininde, her kesit o anın grafiğidir.

| | |
|---|---|
| ![Galata Kulesi grafiği](media/tg-galata.jpg) | ![Odak özeti](media/tg-pelikan-ozet.jpg) |
| **Ajan üssü.** 4 ajanın paralel çalışması, gündem ve olay akışı. | **Odak özeti.** Olması gerekenler ve grafikte bunları kimin karşıladığı. |

## Durum

Araştırma ve geliştirme aşamasında; yerelde çalışıyor.

---

Geliştiren: **Taha Arvas** · [LinkedIn](https://www.linkedin.com/in/taha-arvas/) · [GitHub](https://github.com/qDeizer)
