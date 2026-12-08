# Обновление тарифов ЖКУ с 1 октября 2026 (версия 0.2.28)

Дата сбора: 8 декабря 2026 года. Обновлены вода, водоотведение, горячая вода, отопление, газ и ТКО для 86 регионов, где оставались данные на 1 июля 2025 года. Москва, Санкт-Петербург и Севастополь обновлены в 0.2.25.

## Методика

- Значения — тарифы для населения регионального центра с НДС, действующие с 01.10.2026.
- «документ» — решение регулятора, страница поставщика или расчетного центра; ссылка указана в таблице.
- «сводная таблица» — https://dompassport.ru/tarify/ или https://tktek.ru/tarify (электроэнергия новых регионов, газ).
- ТКО: тарифы за м³ пересчитаны на человека по нормативу 1,9 м³ в год.
- Оценки: ГВС = ХВС + 0,06 Гкал/м³ × отопление; водоотведение = ХВС × 0,758 (медиана по найденным); ТКО = значение 2025 года × индекс региона с 01.10.2026.
- Электроэнергия сохранена из 0.2.25, кроме Смоленской области (исправлено 5,96 → 6,73 ₽) и ДНР, ЛНР, Запорожской и Херсонской областей (обновлены по https://tktek.ru/tarify; ночная зона пропорционально).
- Платеж семьи из 3 человек (`bill`): 12 м³ ХВС + 8 м³ ГВС + 20 м³ водоотведения + 250 кВт·ч + 0,85 Гкал отопления + 30 м³ газа (если есть сетевой газ) + ТКО × 3. `bill_estimated = true`, если в расчете есть оценка.
- Уровень дороговизны (`tier`) пересчитан по квинтилям платежа.
- Среднее по РФ: 8 616 ₽ (среднее арифметическое по 89 регионам), медиана 8 669 ₽.
- Херсонская область: нет данных по отоплению и ГВС, дата оставлена 01.07.2025; в платеже для них использованы медианы по регионам.

## Источники по регионам

### Алтайский край
- ХВС: 42.76 — документ (https://barnaul.rosvodokanal.ru/users/corporate/rates/)
- ГВС: 260.13 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 41.36 — документ (https://barnaul.rosvodokanal.ru/users/corporate/rates/)
- Отопление: 3622.9 — документ (https://my-gkh.ru/getcitytariff/barnaul)
- Газ: 10.25 — документ (https://www.asferainfo.ru/news/135562-tarify-zkh-v-altajskom-krae-vyrastut-s-1-oktabra-skolko-pridetsa-platit-za-svet-i-vodu)
- ТКО: 130.41 — документ (https://www.asferainfo.ru/news/135562-tarify-zkh-v-altajskom-krae-vyrastut-s-1-oktabra-skolko-pridetsa-platit-za-svet-i-vodu)
- Платеж: 8967 ₽, дата: 2026-10-01

### Амурская область
- ХВС: 46.29 — документ (https://www.blag-rkc.ru/potrebiteliam-men/tarify/212-tarify-s-01-10-2026-g)
- ГВС: 255.04 — документ (https://www.blag-rkc.ru/potrebiteliam-men/tarify/212-tarify-s-01-10-2026-g)
- Водоотведение: 41.96 — документ (https://www.blag-rkc.ru/potrebiteliam-men/tarify/212-tarify-s-01-10-2026-g)
- Отопление: 3712.0 — сводная таблица (https://dompassport.ru/tarify/)
- Газ: 14.49 — документ (https://realty.yandex.ru/journal/post/prikaz-utverzhdyon-novye-tarify-na-gaz-nachnut-dejstvovat-s-1-oktyabrya-v-priamure/)
- ТКО: 90.28 — документ, пересчет на чел. (https://www.blag-rkc.ru/potrebiteliam-men/tarify/212-tarify-s-01-10-2026-g)
- Платеж: 8873 ₽, дата: 2026-10-01

### Архангельская область
- ХВС: 69 — документ (https://arh.rosvodokanal.ru/users/corporate/rates/)
- ГВС: 247.19 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 63.62 — документ (https://arh.rosvodokanal.ru/users/corporate/rates/)
- Отопление: 2969.89 — документ (https://my-gkh.ru/getcitytariff/arkhangelsk)
- Газ: 9.61338 — документ (https://my-gkh.ru/getcitytariff/arkhangelsk)
- ТКО: 154.56 — оценка (значение 2025 года × индекс)
- Платеж: 9452 ₽, дата: 2026-10-01

### Астраханская область
- ХВС: 38.14 — документ (https://astrvodokanal.ru/abonentam/tarify-2026-s-oktyabrya.php)
- ГВС: 203.46 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 47.99 — документ (https://astrvodokanal.ru/abonentam/tarify-2026-s-oktyabrya.php)
- Отопление: 2755.39 — документ (https://my-gkh.ru/getcitytariff/astrakhan)
- Газ: 8.73787 — документ (http://www.publication.pravo.gov.ru/file/pdf?eoNumber=3001202609240002)
- ТКО: 147.71 — документ (https://www.astrgorod.ru/information/informaciya-dlya-naseleniya)
- Платеж: 8145 ₽, дата: 2026-10-01

### Белгородская область
- ХВС: 45 — документ (https://bel.ru/news/2026-09-24/kommunalka-podorozhaet-kak-izmenyatsya-tarify-v-belgorodskoy-oblasti-s-1-oktyabrya-5690344)
- ГВС: 207.81 — документ (https://my-gkh.ru/getcitytariff/belgorod)
- Водоотведение: 46.95 — документ (https://bel.ru/news/2026-09-24/kommunalka-podorozhaet-kak-izmenyatsya-tarify-v-belgorodskoy-oblasti-s-1-oktyabrya-5690344)
- Отопление: 3262.5 — документ (https://my-gkh.ru/getcitytariff/belgorod)
- Газ: 10.15613 — документ (https://www.garant.ru/files/6/2/2205726/2205726.rtf)
- ТКО: 116.48 — документ (https://bel.ru/news/2026-09-24/kommunalka-podorozhaet-kak-izmenyatsya-tarify-v-belgorodskoy-oblasti-s-1-oktyabrya-5690344)
- Платеж: 8266 ₽, дата: 2026-10-01

### Брянская область
- ХВС: 37.49 — документ (https://my-gkh.ru/getcitytariff/bryansk)
- ГВС: 274.55 — документ (https://bryansktoday.ru/article/272896)
- Водоотведение: 30.56 — документ (https://my-gkh.ru/getcitytariff/bryansk)
- Отопление: 4080.16 — документ (https://my-gkh.ru/getcitytariff/bryansk)
- Газ: 10.53 — документ (http://publication.pravo.gov.ru/file/pdf?eoNumber=3201202609290003)
- ТКО: 109.8 — документ, пересчет на чел. (https://bryansk.media/2026/10/01/tariffs-5/)
- Платеж: 9008 ₽, дата: 2026-10-01

### Владимирская область
- ХВС: 57.02 — документ (https://my-gkh.ru/getcitytariff/vladimir)
- ГВС: 270.46 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 42.58 — документ (https://my-gkh.ru/getcitytariff/vladimir)
- Отопление: 3557.4 — документ (https://my-gkh.ru/getcitytariff/vladimir)
- Газ: 8.47 — сводная таблица (https://dompassport.ru/tarify/)
- ТКО: 138.85 — документ, пересчет на чел. (https://base.garant.ru/413245509/b89690251be5277812a78962f6302560/)
- Платеж: 9351 ₽, дата: 2026-10-01

### Волгоградская область
- ХВС: 41.02 — документ (https://avolgograd.com/articles/zkh-tariffs-26-2026)
- ГВС: 232.7 — документ (https://bloknot-volgograd.ru/news/kommunalka-v-volgogradskoy-oblasti-rezko-podorozha-2015730)
- Водоотведение: 26.48 — документ (https://avolgograd.com/articles/zkh-tariffs-26-2026)
- Отопление: 3366.43 — документ (https://avolgograd.com/articles/zkh-tariffs-26-2026)
- Газ: 13.73397 — документ (https://avolgograd.com/articles/zkh-tariffs-26-2026)
- ТКО: 91.06 — документ (https://www.volgograd.kp.ru/daily/277817.4/5306608/)
- Платеж: 8303 ₽, дата: 2026-10-01

### Вологодская область
- ХВС: 54.58 — документ (https://volwater.ru/tarif)
- ГВС: 153.34 — документ (https://my-gkh.ru/getcitytariff/vologda)
- Водоотведение: 35.75 — документ (https://volwater.ru/tarif)
- Отопление: 2877.98 — документ (https://vgts35.ru/o-kompanii/news/uvedomlyaem-ob-izmenenii-tarifa-na-teplovuyu-energiyu-s-01102026-g)
- Газ: 8.677 — документ (https://vologda.bezformata.com/listnews/virastut-tarifi/163584191)
- ТКО: 129.2 — документ, пересчет на чел. (https://vologda.bezformata.com/listnews/virastut-tarifi/163584191)
- Платеж: 7716 ₽, дата: 2026-10-01

### Воронежская область
- ХВС: 40.94 — документ (https://my-gkh.ru/getcitytariff/voronezh)
- ГВС: 230.65 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 46.73 — документ (https://my-gkh.ru/getcitytariff/voronezh)
- Отопление: 3161.76 — документ (https://my-gkh.ru/getcitytariff/voronezh)
- Газ: 12.1 — документ (http://publication.pravo.gov.ru/file/pdf?eoNumber=3601202609100001)
- ТКО: 114.1 — документ, пересчет на чел. (https://voronezh1.ru/text/gorod/2026/10/01/76671267/)
- Платеж: 8336 ₽, дата: 2026-10-01

### Донецкая Народная Республика
- ХВС: 9.64 — документ (https://kt-dpr.gosuslugi.ru/news/17447/)
- ГВС: 163.94 — документ (https://arbimedia.ru/donetsk-dnr/tarify-zhkh-2026)
- Водоотведение: 7.31 — оценка (ХВС × 0.758)
- Отопление: 2449.13 — документ (https://kt-dpr.gosuslugi.ru/news/17447/)
- Газ: 6.61 — документ (https://kt-dpr.gosuslugi.ru/news/17447/)
- ТКО: 67.33 — документ (https://kt-dpr.gosuslugi.ru/news/17447/)
- Платеж: 4778 ₽, дата: 2026-10-01

### Еврейская автономная область
- ХВС: 45.36 — документ (https://my-gkh.ru/getcitytariff/birobidzhan)
- ГВС: 363.4 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 34.38 — оценка (ХВС × 0.758)
- Отопление: 5300.62 — документ (https://my-gkh.ru/getcitytariff/birobidzhan)
- Газ: — — нет сетевого газа
- ТКО: 122.98 — оценка (значение 2025 года × индекс)
- Платеж: 10594 ₽, дата: 2026-10-01

### Забайкальский край
- ХВС: 49.54 — документ (https://my-gkh.ru/getcitytariff/chita)
- ГВС: 142.95 — документ (https://www.chita.ru/text/economics/2026/10/01/76667579/)
- Водоотведение: 32.86 — документ (https://vodokanalchita.ru/useful-info/tarif_norma.php)
- Отопление: 2816.84 — документ (https://my-gkh.ru/getcitytariff/chita)
- Газ: — — нет сетевого газа
- ТКО: 134.25 — документ (https://www.chita.ru/text/economics/2026/10/01/76667579/)
- Платеж: 6505 ₽, дата: 2026-10-01

### Запорожская область
- ХВС: 53.5 — документ (https://ria-m.tv/news/397214/na-skolko-v-melitopole-i-na-tot-zaporojskoy-oblasti-vyirosli-kommunalnyie-tarifyi-polnyiy-perechen-(foto).html)
- ГВС: 199.95 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 30.47 — документ (https://ria-m.tv/news/397214/na-skolko-v-melitopole-i-na-tot-zaporojskoy-oblasti-vyirosli-kommunalnyie-tarifyi-polnyiy-perechen-(foto).html)
- Отопление: 2440.84 — документ (https://ria-m.tv/news/397214/na-skolko-v-melitopole-i-na-tot-zaporojskoy-oblasti-vyirosli-kommunalnyie-tarifyi-polnyiy-perechen-(foto).html)
- Газ: 6.91 — документ (https://ria-m.tv/news/416424/za-chto-otdavat-vsyu-zarplatu-v-melitopole-okkupatsionnyie-vlasti-odnovremenno-podnyali-tarifyi-na-gaz-vodu-svet-i-musor-(skrinyi).html)
- ТКО: 66.06 — документ (https://ria-m.tv/news/416424/za-chto-otdavat-vsyu-zarplatu-v-melitopole-okkupatsionnyie-vlasti-odnovremenno-podnyali-tarifyi-na-gaz-vodu-svet-i-musor-(skrinyi).html)
- Платеж: 6049 ₽, дата: 2026-10-01

### Ивановская область
- ХВС: 37.12 — документ (https://my-gkh.ru/getcitytariff/ivanovo)
- ГВС: 275.38 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 29.22 — документ (https://my-gkh.ru/getcitytariff/ivanovo)
- Отопление: 3971.0 — сводная таблица (https://dompassport.ru/tarify/)
- Газ: 12.71 — документ (https://i3vestno.ru/article/2026/10/01/s_1_oktyabrya_izmenyatsya_tarify_na_zhku)
- ТКО: 126.26 — документ (https://kstati.news/news/society/v-ivanovskoy-oblasti-s-1-oktyabrya-podorozhayut-kommunalnye-uslugi/)
- Платеж: 9338 ₽, дата: 2026-10-01

### Иркутская область
- ХВС: 20.85 — документ (https://my-gkh.ru/getcitytariff/irkutsk)
- ГВС: 173.1 — документ (https://irkobl.ru/sites/sti/For_grazhd/otvet/)
- Водоотведение: 25.36 — документ (https://my-gkh.ru/getcitytariff/irkutsk)
- Отопление: 2480.89 — документ (https://my-gkh.ru/getcitytariff/irkutsk)
- Газ: — — нет сетевого газа
- ТКО: 119.26 — документ, пересчет на чел. (https://ircity.ru/text/society/2026/10/01/76665358/)
- Платеж: 5134 ₽, дата: 2026-10-01

### Кабардино-Балкарская Республика
- ХВС: 24.01 — документ (https://my-gkh.ru/getcitytariff/nalchik)
- ГВС: 213.35 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 15.59 — документ (https://my-gkh.ru/getcitytariff/nalchik)
- Отопление: 3155.75 — документ (https://my-gkh.ru/getcitytariff/nalchik)
- Газ: 9.27894 — документ (https://info-gkh.ru/regiontariff/kabardino-balkarskaya-respublika)
- ТКО: 81.1 — оценка (значение 2025 года × индекс)
- Платеж: 7143 ₽, дата: 2026-10-01

### Калининградская область
- ХВС: 47.42 — документ (http://guk39.ru/tarify-zhkh/)
- ГВС: 290.13 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 29.27 — документ (http://guk39.ru/tarify-zhkh/)
- Отопление: 4045.25 — документ (https://my-gkh.ru/getcitytariff/kaliningrad)
- Газ: 15.64 — документ (http://guk39.ru/tarify-zhkh/)
- ТКО: 141.58 — документ, пересчет на чел. (http://guk39.ru/tarify-zhkh/)
- Платеж: 9678 ₽, дата: 2026-10-01

### Калужская область
- ХВС: 64.49 — документ (https://pressa40.ru/kak-izmenyatsya-tarify-na-zhkh-v-kaluzhskoy-oblasti-s-1-oktyabrya/)
- ГВС: 286.33 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 42.59 — документ (https://pressa40.ru/kak-izmenyatsya-tarify-na-zhkh-v-kaluzhskoy-oblasti-s-1-oktyabrya/)
- Отопление: 3697.32 — документ (https://my-gkh.ru/getcitytariff/kaluga)
- Газ: 13.42 — документ (https://tarusskij-r40.gosweb.gosuslugi.ru/dlya-zhiteley/poleznye-materialy/tarify-oplaty-uslug-zhkh/)
- ТКО: 110.48 — документ, пересчет на чел. (https://obninsk.ru/obninsk/jkh/tarifi/)
- Платеж: 9873 ₽, дата: 2026-10-01

### Камчатский край
- ХВС: 73 — документ (https://my-gkh.ru/getcitytariff/petropavlovsk-kamchatskiy)
- ГВС: 347.92 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 59 — документ (https://dv-obzor.online/news/kamchatka-utility-tariffs-rise)
- Отопление: 4582 — документ (https://dv-obzor.online/news/kamchatka-utility-tariffs-rise)
- Газ: 12.84 — документ (https://my-gkh.ru/getcitytariff/petropavlovsk-kamchatskiy)
- ТКО: 74.42 — документ, пересчет на чел. (https://dv-obzor.online/news/kamchatka-utility-tariffs-rise)
- Платеж: 10998 ₽, дата: 2026-10-01

### Карачаево-Черкесская Республика
- ХВС: 38.03 — документ (https://my-gkh.ru/getcitytariff/cherkessk)
- ГВС: 214.94 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 19.02 — документ (https://www.garant.ru/files/2/6/2221862/2221862.rtf)
- Отопление: 2948.45 — документ (https://my-gkh.ru/getcitytariff/cherkessk)
- Газ: 10.46577 — документ (https://mrgkchr.ru/press-center/news/izmenenie-ceny-na-gaz-dlya-fizicheskih-lic-abonentov-s-1-oktyabrya-2026-goda.html)
- ТКО: 92.33 — документ, пересчет на чел. (https://www.garant.ru/files/2/6/2221862/2221862.rtf)
- Платеж: 7396 ₽, дата: 2026-10-01

### Кемеровская область (Кузбасс)
- ХВС: 41.93 — сводная таблица (https://dompassport.ru/tarify/)
- ГВС: 173.15 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 53.86 — документ (https://ukrussy42.ru/tarify-i-normativy)
- Отопление: 2186.98 — документ (https://ukrussy42.ru/tarify-i-normativy)
- Газ: 9.15 — документ (https://my-gkh.ru/getcitytariff/kemerovo)
- ТКО: 103.04 — документ (https://ukrussy42.ru/tarify-i-normativy)
- Платеж: 6901 ₽, дата: 2026-10-01

### Кировская область
- ХВС: 46.6 — документ (https://my-gkh.ru/getcitytariff/kirov)
- ГВС: 272.42 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 37.2 — документ (https://gorodkirov.ru/news/v-kirove-podnyali-kommunalnye-tarify-s-1-oktyabrya)
- Отопление: 3763.66 — документ (https://www.newsler.ru/society/2026/10/22/v-kirove-vyros-tarif-na-otoplenie-i-goryachuyu-vodu)
- Газ: 12.58 — документ (https://m.vk.ru/wall-59750825_538968)
- ТКО: 121.97 — оценка (значение 2025 года × индекс)
- Платеж: 9095 ₽, дата: 2026-10-01

### Костромская область
- ХВС: 42.64 — документ (https://info-gkh.ru/regiontariff/kostromskaya-oblast)
- ГВС: 250.42 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 32.32 — оценка (ХВС × 0.758)
- Отопление: 3463.07 — документ (https://info-gkh.ru/regiontariff/kostromskaya-oblast)
- Газ: 10.44 — документ (https://tktek.ru/tarify/kostromskaya-oblast)
- ТКО: 122.75 — оценка (значение 2025 года × индекс)
- Платеж: 8671 ₽, дата: 2026-10-01

### Краснодарский край
- ХВС: 52.09 — документ (https://tkuk.ru/rate/)
- ГВС: 232.21 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 47.03 — документ (https://tkuk.ru/rate/)
- Отопление: 3001.97 — документ (https://tkuk.ru/rate/)
- Газ: 8.79 — документ (https://93.ru/text/gorod/2026/10/04/76671091/)
- ТКО: 107.67 — документ, пересчет на чел. (https://www.trashcomp.com/)
- Платеж: 8639 ₽, дата: 2026-10-01

### Красноярский край
- ХВС: 48.37 — документ (https://www.kraskom.com/abonent/tarifs/)
- ГВС: 333.73 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 31.42 — документ (https://www.kraskom.com/abonent/tarifs/)
- Отопление: 4756.0 — сводная таблица (https://dompassport.ru/tarify/)
- Газ: — — нет сетевого газа
- ТКО: 211.97 — документ (https://arbimedia.ru/krasnoyarsk/tarify-zhkh-2026)
- Платеж: 9750 ₽, дата: 2026-10-01

### Курганская область
- ХВС: 55.14 — документ (https://my-gkh.ru/getcitytariff/kurgan)
- ГВС: 254.59 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 46.67 — документ (https://45-region.ru/economics/v-zaurale-s-1-oktyabrya-vyrosli-tarify-zhkkh-id560013/)
- Отопление: 3324.13 — документ (https://my-gkh.ru/getcitytariff/kurgan)
- Газ: 11.54 — документ (http://www.tarif.kurganobl.ru/assets/files/templates2/2026/3/Pp_37_1_16_09_2026.pdf)
- ТКО: 118.14 — документ (https://45-region.ru/economics/v-zaurale-s-1-oktyabrya-vyrosli-tarify-zhkkh-id560013/)
- Платеж: 8578 ₽, дата: 2026-10-01

### Курская область
- ХВС: 39.19 — документ (https://kursk.ru/upload/iblock/a7f/5skmua0bth654jp59o9woifbaxmh6exi/Naselenie-2026-g._VODA-I-VODOOTV.xlsx)
- ГВС: 224.58 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 30.55 — документ (https://kursk.ru/upload/iblock/a7f/5skmua0bth654jp59o9woifbaxmh6exi/Naselenie-2026-g._VODA-I-VODOOTV.xlsx)
- Отопление: 3089.76 — документ (https://kurskadmin.gosuslugi.ru/netcat_files/47/307/kzhkh_normativy_tarify_16012026.pdf)
- Газ: 10.35 — документ (https://kursk.ru/upload/iblock/a9b/4fkb65g9l3h3a1q7hi3a6viql6ydsew2/TSeny-na-Gaz-prirodnyy-na-2026-god.doc)
- ТКО: 125.26 — документ, пересчет на чел. (https://kurskadmin.gosuslugi.ru/netcat_files/47/307/kzhkh_normativy_tarify_16012026.pdf)
- Платеж: 7820 ₽, дата: 2026-10-01

### Ленинградская область
- ХВС: 69.56 — документ (https://apeterburg.com/news/429130)
- ГВС: 268.31 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 69.43 — документ (https://apeterburg.com/news/429130)
- Отопление: 3312.5 — документ (https://apeterburg.com/news/429130)
- Газ: 9.42 — документ (https://dompassport.ru/tarify/leningradskaya-oblast/)
- ТКО: 203.4 — документ, пересчет на чел. (https://apeterburg.com/news/429130)
- Платеж: 9938 ₽, дата: 2026-10-01

### Липецкая область
- ХВС: 47.4 — документ (https://ckolipetsk.ru/tariffs.html)
- ГВС: 262.92 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 41.59 — документ (https://ckolipetsk.ru/tariffs.html)
- Отопление: 3591.92 — документ (https://my-gkh.ru/getcitytariff/lipeck)
- Газ: 9.76 — документ (https://mrg48.ru/consumers/individual/calculation/)
- ТКО: 124.01 — документ, пересчет на чел. (https://ckolipetsk.ru/tariffs.html)
- Платеж: 8827 ₽, дата: 2026-10-01

### Луганская Народная Республика
- ХВС: 54.97 — документ (https://lugansk-r181.gosweb.gosuslugi.ru/dlya-zhiteley/novosti-i-reportazhi/novosti_2405.html)
- ГВС: 215.73 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 33.43 — документ (https://lugansk-r181.gosweb.gosuslugi.ru/dlya-zhiteley/novosti-i-reportazhi/novosti_2405.html)
- Отопление: 2679.36 — документ (https://lugansk-r181.gosweb.gosuslugi.ru/dlya-zhiteley/novosti-i-reportazhi/novosti_2405.html)
- Газ: 7.39248 — документ (https://lugansk-r181.gosweb.gosuslugi.ru/dlya-zhiteley/novosti-i-reportazhi/novosti_2405.html)
- ТКО: 117.93 — документ (https://lugansk-r181.gosweb.gosuslugi.ru/dlya-zhiteley/novosti-i-reportazhi/novosti_2405.html)
- Платеж: 6622 ₽, дата: 2026-10-01

### Магаданская область
- ХВС: 37.14 — документ (https://my-gkh.ru/getcitytariff/magadan)
- ГВС: 303.35 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 74.03 — документ (https://my-gkh.ru/getcitytariff/magadan)
- Отопление: 4436.88 — документ (https://my-gkh.ru/getcitytariff/magadan)
- Газ: — — нет сетевого газа
- ТКО: 166.9 — оценка (значение 2025 года × индекс)
- Платеж: 10740 ₽, дата: 2026-10-01

### Московская область
- ХВС: 71.87 — документ (https://my-gkh.ru/getorganization/mup-balashikhinskiy-vodokanal)
- ГВС: 291.48 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 75.16 — документ (https://arbimedia.ru/balashiha/tarify-zhkh-2026)
- Отопление: 3660.16 — документ (https://teplo.balcomsys.ru/abonentam/tarif/)
- Газ: 10.73 — документ (https://ktc.mosreg.ru/download/document/15198797)
- ТКО: 192.05 — документ, пересчет на чел. (https://arbimedia.ru/balashiha/tarify-zhkh-2026)
- Платеж: 11037 ₽, дата: 2026-10-01

### Мурманская область
- ХВС: 66 — документ (https://www.citymurmansk.ru/img/all/1884_tarify_okk_na__2026_god.xlsx)
- ГВС: 371.96 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 44.44 — документ (https://www.citymurmansk.ru/img/all/1884_tarify_okk_na__2026_god.xlsx)
- Отопление: 5099.4 — документ (https://www.citymurmansk.ru/img/all/1884_tarify_okk_na__2026_god.xlsx)
- Газ: — — нет сетевого газа
- ТКО: 194.81 — документ, пересчет на чел. (https://www.citymurmansk.ru/img/all/1884_tarify_okk_na__2026_god.xlsx)
- Платеж: 10755 ₽, дата: 2026-10-01

### Ненецкий автономный округ
- ХВС: 83.94 — документ (https://ugrct.adm-nao.ru/dlya-grazhdan/)
- ГВС: 287.69 — документ (https://ugrct.adm-nao.ru/dlya-grazhdan/)
- Водоотведение: 183.4 — документ (https://ugrct.adm-nao.ru/dlya-grazhdan/)
- Отопление: 3395.76 — документ (https://ugrct.adm-nao.ru/dlya-grazhdan/)
- Газ: — — нет сетевого газа
- ТКО: 126.13 — документ, пересчет на чел. (https://ugrct.adm-nao.ru/dlya-grazhdan/)
- Платеж: 12434 ₽, дата: 2026-10-01

### Нижегородская область
- ХВС: 43.78 — документ (https://nobl.ru/upload/uf/11a/wqrl73rt9xox33mz3q5q0p5trlf46um0/uk264.pdf)
- ГВС: 212 — документ (https://my-gkh.ru/getcitytariff/nizhniy-novgorod)
- Водоотведение: 32.67 — документ (https://nobl.ru/upload/uf/11a/wqrl73rt9xox33mz3q5q0p5trlf46um0/uk264.pdf)
- Отопление: 3310.0 — сводная таблица (https://dompassport.ru/tarify/)
- Газ: 9.25233 — документ (https://my-gkh.ru/getcitytariff/nizhniy-novgorod)
- ТКО: 150.0 — документ, пересчет на чел. (https://nobl.ru/upload/uf/11a/wqrl73rt9xox33mz3q5q0p5trlf46um0/uk264.pdf)
- Платеж: 7963 ₽, дата: 2026-10-01

### Новгородская область
- ХВС: 48.1 — документ (https://info-gkh.ru/regiontariff/novgorodskaya-oblast)
- ГВС: 288.49 — документ (https://info-gkh.ru/regiontariff/novgorodskaya-oblast)
- Водоотведение: 36.98 — документ (https://novvedomosti.ru/news/economy/116420/)
- Отопление: 3776.82 — документ (https://my-gkh.ru/getcitytariff/velikiy-novgorod)
- Газ: 9.79 — документ (https://novmrg.ru/news/5259)
- ТКО: 142.35 — оценка (значение 2025 года × индекс)
- Платеж: 9436 ₽, дата: 2026-10-01

### Новосибирская область
- ХВС: 31.66 — документ (https://degkh.ru/deyatelnost/gil_hoz/tarify/tarify-na-kommunalnye-uslugi/)
- ГВС: 200.25 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 28.96 — документ (https://degkh.ru/deyatelnost/gil_hoz/tarify/tarify-na-kommunalnye-uslugi/)
- Отопление: 2809.9 — документ (https://zhkh54.ru/tariff/)
- Газ: 8.37 — сводная таблица (https://dompassport.ru/tarify/)
- ТКО: 101.32 — документ (https://degkh.ru/deyatelnost/gil_hoz/tarify/tarify-na-kommunalnye-uslugi/)
- Платеж: 6665 ₽, дата: 2026-10-01

### Омская область
- ХВС: 31.9 — документ (https://admomsk.gosuslugi.ru/netcat_files/817/22019/DGEP_Tarify_14.01.2026.pdf)
- ГВС: 184.34 — документ (https://newsomsk.ru/news/165010-kommunalne_plateji_v_omskoy_oblasti_vrastut_s_okty/)
- Водоотведение: 36.7 — документ (https://admomsk.gosuslugi.ru/netcat_files/817/22019/DGEP_Tarify_14.01.2026.pdf)
- Отопление: 3030.63 — документ (https://omsk-r52.gosweb.gosuslugi.ru/netcat_files/817/22019/DGEP_Tarify_14.01.2026.pdf)
- Газ: 13.66 — документ (https://omsk-r52.gosweb.gosuslugi.ru/netcat_files/817/22019/Informatsiya_po_tarifam_22.10.2026.pdf)
- ТКО: 210.8 — документ (https://omsk-r52.gosweb.gosuslugi.ru/netcat_files/817/22019/DGEP_Tarify_14.01.2026.pdf)
- Платеж: 7980 ₽, дата: 2026-10-01

### Оренбургская область
- ХВС: 50.45 — документ (https://oren.rosvodokanal.ru/users/individual/rates/)
- ГВС: 247.0 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 40.28 — документ (https://oren.rosvodokanal.ru/users/individual/rates/)
- Отопление: 3275.75 — документ (https://my-gkh.ru/getcitytariff/orenburg)
- Газ: 9.58 — документ (https://orenburgregiongaz.ru/fizicheskim-licam/ceny-za-gaz-i-sposoby-oplaty)
- ТКО: 119.39 — документ (https://oren.aif.ru/money/fas-proverila-tarify-v-sfere-obrashcheniya-s-tko-v-orenburgskoy-oblasti)
- Платеж: 8114 ₽, дата: 2026-10-01

### Орловская область
- ХВС: 34.29 — документ (http://xn----7sbaziciajg0bxqhf5cxgd2cf.xn--p1ai/news)
- ГВС: 163.37 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 28.71 — документ (http://xn----7sbaziciajg0bxqhf5cxgd2cf.xn--p1ai/news)
- Отопление: 2151.29 — документ (https://info-gkh.ru/regiontariff/orlovskaya-oblast)
- Газ: 11.17 — документ (https://tktek.ru/tarify/orlovskaya-oblast)
- ТКО: 117.92 — документ (http://xn----7sbaziciajg0bxqhf5cxgd2cf.xn--p1ai/news)
- Платеж: 6470 ₽, дата: 2026-10-01

### Пензенская область
- ХВС: 44.68 — документ (https://uprgkh.pnzreg.ru/news/obshchestvo/10809/)
- ГВС: 227.06 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 29.65 — документ (https://uprgkh.pnzreg.ru/news/obshchestvo/10809/)
- Отопление: 3039.68 — документ (https://penza.bezformata.com/listnews/uslugi-v-oktyabre/163553044)
- Газ: 8.42492 — документ (https://penza.press/173783-s-1-oktiabria-penzencev-jdet-povyshenie-tarifov-jkh.html)
- ТКО: 120.67 — оценка (значение 2025 года × индекс)
- Платеж: 7609 ₽, дата: 2026-10-01

### Пермский край
- ХВС: 58.68 — документ (https://www.zuk-perm.ru/?p=documents&id=&did=5859)
- ГВС: 269.99 — документ (https://www.zuk-perm.ru/?p=documents&id=&did=5859)
- Водоотведение: 52.05 — документ (https://www.zuk-perm.ru/?p=documents&id=&did=5859)
- Отопление: 3360.0 — сводная таблица (https://dompassport.ru/tarify/)
- Газ: 9.98 — документ (https://progorod59.ru/region/view/v-prikame-s-1-oktabra-vstupaut-v-silu-novye-tarify-na-zku)
- ТКО: 185.48 — документ (https://www.zuk-perm.ru/?p=documents&id=&did=5859)
- Платеж: 9362 ₽, дата: 2026-10-01

### Приморский край
- ХВС: 53.44 — документ (https://my-gkh.ru/getcitytariff/vladivostok)
- ГВС: 269.45 — документ (https://arbimedia.ru/vladivostok/tarify-zhkh-2026)
- Водоотведение: 41.68 — документ (https://my-gkh.ru/getcitytariff/vladivostok)
- Отопление: 3348.92 — документ (https://my-gkh.ru/getcitytariff/vladivostok)
- Газ: 10.75397 — документ (http://publication.pravo.gov.ru/file/pdf?eoNumber=2501202610010029)
- ТКО: 104.73 — документ, пересчет на чел. (https://spzv.ru/)
- Платеж: 8729 ₽, дата: 2026-10-01

### Псковская область
- ХВС: 43.98 — документ (https://vdkpskov.ru/tarify/)
- ГВС: 224.42 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 34.86 — документ (https://vdkpskov.ru/tarify/)
- Отопление: 3007.37 — документ (https://my-gkh.ru/getcitytariff/pskov)
- Газ: 9.98 — документ (http://www.publication.pravo.gov.ru/file/pdf?eoNumber=6001202609170002)
- ТКО: 133.45 — документ, пересчет на чел. (https://pln-pskov.ru/dzhkh/599692.html)
- Платеж: 8189 ₽, дата: 2026-10-01

### Республика Адыгея
- ХВС: 31.07 — документ (https://my-gkh.ru/getcitytariff/maykop)
- ГВС: 298.46 — документ (https://my-gkh.ru/getcitytariff/maykop)
- Водоотведение: 23.55 — оценка (ХВС × 0.758)
- Отопление: 4184.55 — документ (https://my-gkh.ru/getcitytariff/maykop)
- Газ: 9.79521 — документ (https://maikop.bezformata.com/listnews/dlya-zhiteley-adigei/164208052/)
- ТКО: 112.89 — оценка (значение 2025 года × индекс)
- Платеж: 9498 ₽, дата: 2026-10-01

### Республика Алтай
- ХВС: 73.32 — документ (https://my-gkh.ru/getcitytariff/gorno-altaysk)
- ГВС: 372.3 — документ (https://my-gkh.ru/getcitytariff/gorno-altaysk)
- Водоотведение: 51.34 — документ (https://my-gkh.ru/getcitytariff/gorno-altaysk)
- Отопление: 4326.79 — документ (https://my-gkh.ru/getcitytariff/gorno-altaysk)
- Газ: 9.28 — документ (https://info-gkh.ru/regiontariff/altay-respublika)
- ТКО: 100.44 — оценка (значение 2025 года × индекс)
- Платеж: 11355 ₽, дата: 2026-10-01

### Республика Башкортостан
- ХВС: 44.73 — документ (https://erkcufa.ru/docs/tarifs/tarif2026.pdf)
- ГВС: 268.1 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 49.65 — документ (https://erkcufa.ru/docs/tarifs/tarif2026.pdf)
- Отопление: 3722.77 — документ (https://erkcufa.ru/docs/tarifs/tarif2026.pdf)
- Газ: 11.67 — документ (https://erkcufa.ru/docs/tarifs/tarif2026.pdf)
- ТКО: 124.38 — документ, пересчет на чел. (https://erkcufa.ru/docs/tarifs/tarif2026.pdf)
- Платеж: 8950 ₽, дата: 2026-10-01

### Республика Бурятия
- ХВС: 41.61 — документ (https://my-gkh.ru/getcitytariff/ulan-ude)
- ГВС: 203.51 — документ (https://egov-buryatia.ru/rst/activities/monitoring/tariffs.php)
- Водоотведение: 51.04 — документ (https://arigus.tv/news/city/171037-v-ulan-ude-stali-izvestny-novye-tarify-zhkkh/)
- Отопление: 3172.65 — документ (https://egov-buryatia.ru/rst/activities/monitoring/tariffs.php)
- Газ: — — нет сетевого газа
- ТКО: 97.07 — документ, пересчет на чел. (https://egov-buryatia.ru/rst/activities/monitoring/tariffs.php)
- Платеж: 7849 ₽, дата: 2026-10-01

### Республика Дагестан
- ХВС: 29.14 — документ (https://my-gkh.ru/getcitytariff/makhachkala)
- ГВС: 220.53 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 14.38 — документ (https://minenergord.e-dag.ru/index.php/documents/download/91514)
- Отопление: 3189.87 — документ (https://my-gkh.ru/getcitytariff/makhachkala)
- Газ: 9.34 — документ (https://minenergord.e-dag.ru/storage/uploads/editor/files/1791895956_Hb8ToAL9jl.docx)
- ТКО: 86.18 — оценка (значение 2025 года × индекс)
- Платеж: 6764 ₽, дата: 2026-10-01

### Республика Ингушетия
- ХВС: 56.95 — документ (https://base.garant.ru/414701829/)
- ГВС: 184.63 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 34.49 — документ (https://base.garant.ru/414701829/)
- Отопление: 2128.0 — сводная таблица (https://dompassport.ru/tarify/)
- Газ: 8.75188 — документ (http://www.publication.pravo.gov.ru/file/pdf?eoNumber=0601202610020001)
- ТКО: 76.09 — оценка (значение 2025 года × индекс)
- Платеж: 6685 ₽, дата: 2026-10-01

### Республика Калмыкия
- ХВС: 72.68 — документ (https://my-gkh.ru/getcitytariff/elista)
- ГВС: 262.07 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 24.95 — документ (https://kalmykia-online.ru/news/26716)
- Отопление: 3156.53 — документ (https://my-gkh.ru/getcitytariff/elista)
- Газ: 9.10418 — документ (http://publication.pravo.gov.ru/file/pdf?eoNumber=0801202610010001)
- ТКО: 63.54 — документ, пересчет на чел. (https://kalmykia-online.ru/news/26716)
- Платеж: 8720 ₽, дата: 2026-10-01

### Республика Карелия
- ХВС: 66.38 — документ (https://xn--10-1lcy4a.xn--p1ai/fizicheskim-liczam/tarifyi-i-normativyi/)
- ГВС: 274.93 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 50.43 — документ (https://xn--10-1lcy4a.xn--p1ai/fizicheskim-liczam/tarifyi-i-normativyi/)
- Отопление: 3475.84 — документ (https://ptzgovorit.ru/shortread/zhiteley-karelii-zhdet-sereznoe-povyshenie-tarifov-za-kommunalku)
- Газ: 8.67 — документ (https://my-gkh.ru/getcitytariff/petrozavodsk)
- ТКО: 103.77 — документ (https://karelinform.ru/news/2026-09-21/tarify-zhkh-kak-podorozhayut-kommunalnye-uslugi-s-1-oktyabrya-2026-goda-5687492)
- Платеж: 9055 ₽, дата: 2026-10-01

### Республика Коми
- ХВС: 83.59 — документ (https://my-gkh.ru/getcitytariff/syktyvkar)
- ГВС: 288.28 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 74.75 — документ (https://info-gkh.ru/regiontariff/komi-respublika)
- Отопление: 3411.52 — документ (https://my-gkh.ru/getcitytariff/syktyvkar)
- Газ: 8.87593 — документ (https://www.consultant.ru/law/review/reg/rlaw/rlaw0962026-10-02.html)
- ТКО: 155.66 — оценка (значение 2025 года × индекс)
- Платеж: 10430 ₽, дата: 2026-10-01

### Республика Крым
- ХВС: 54.67 — документ (https://my-gkh.ru/getcitytariff/simferopol)
- ГВС: 293.93 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 31.74 — документ (https://my-gkh.ru/getcitytariff/simferopol)
- Отопление: 3987.64 — документ (https://my-gkh.ru/getcitytariff/simferopol)
- Газ: 7.7765 — документ (https://my-gkh.ru/getcitytariff/simferopol)
- ТКО: 86.71 — документ (https://acrimea.com/articles/zkh-tariffs-26-2026)
- Платеж: 8888 ₽, дата: 2026-10-01

### Республика Марий Эл
- ХВС: 27.36 — документ (https://my-gkh.ru/getcitytariff/yoshkar-ola)
- ГВС: 206.06 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 32.76 — документ (https://my-gkh.ru/getcitytariff/yoshkar-ola)
- Отопление: 2978.25 — документ (http://publication.pravo.gov.ru/file/pdf?eoNumber=1201202609250003)
- Газ: 10.83 — сводная таблица (https://dompassport.ru/tarify/)
- ТКО: 103.33 — документ, пересчет на чел. (https://base.garant.ru/415085707/)
- Платеж: 7361 ₽, дата: 2026-10-01

### Республика Мордовия
- ХВС: 61.87 — документ (https://vksar.ru/tarif.php)
- ГВС: 256.93 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 30.62 — документ (https://vksar.ru/tarif.php)
- Отопление: 3251.04 — документ (https://my-gkh.ru/getcitytariff/saransk)
- Газ: 9.07201 — документ (https://www.mordovregiongaz.ru/person/services/calculations/prices/)
- ТКО: 136.52 — оценка (значение 2025 года × индекс)
- Платеж: 8393 ₽, дата: 2026-10-01

### Республика Саха (Якутия)
- ХВС: 116.45 — документ (https://exo-ykt.ru/articles/s-1-oktyabrya-podorozhali-zhku-novye-tarify-na-vodu-v-yakutske)
- ГВС: 341.5 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 78.71 — документ (https://exo-ykt.ru/articles/s-1-oktyabrya-podorozhali-zhku-novye-tarify-na-vodu-v-yakutske)
- Отопление: 3750.77 — документ (https://14.ru/text/gorod/2026/11/14/76762605/)
- Газ: 13.23 — документ (https://my-gkh.ru/getcitytariff/yakutsk)
- ТКО: 157.43 — документ (https://yakutskecoseti.ru/fizicheskim-litsam/)
- Платеж: 12491 ₽, дата: 2026-10-01

### Республика Северная Осетия — Алания
- ХВС: 36.66 — документ (https://region15.ru/tarify-na-kommunalnye-uslugi-v-severnoj-osetii-izmenilis-s-1-oktyabrya/)
- ГВС: 201.7 — документ (https://my-gkh.ru/getcitytariff/vladikavkaz)
- Водоотведение: 15.47 — документ (https://region15.ru/tarify-na-kommunalnye-uslugi-v-severnoj-osetii-izmenilis-s-1-oktyabrya/)
- Отопление: 3700.87 — документ (https://my-gkh.ru/getcitytariff/vladikavkaz)
- Газ: 9.53 — документ (https://tktek.ru/tarify/severnaya-osetiya-alaniya)
- ТКО: 98.86 — оценка (значение 2025 года × индекс)
- Платеж: 7834 ₽, дата: 2026-10-01

### Республика Татарстан
- ХВС: 42.18 — документ (https://my-gkh.ru/getcitytariff/kazan)
- ГВС: 247.22 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 52.64 — документ (https://my-gkh.ru/getcitytariff/kazan)
- Отопление: 3417.39 — документ (https://my-gkh.ru/getcitytariff/kazan)
- Газ: 9.28 — документ (https://my-gkh.ru/getcitytariff/kazan)
- ТКО: 131.51 — документ (https://kt.tatarstan.ru/index.htm/news/2478511.htm)
- Платеж: 8732 ₽, дата: 2026-10-01

### Республика Тыва
- ХВС: 54.44 — документ (https://my-gkh.ru/getcitytariff/kyzyl)
- ГВС: 224.71 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 33.92 — документ (https://my-gkh.ru/getcitytariff/kyzyl)
- Отопление: 2837.82 — документ (https://sibgenco.ru/upload/iblock/724/uuhau1w8o7gqbo3mltc5if00jx1gkdx2.pdf)
- Газ: — — нет сетевого газа
- ТКО: 117.8 — документ (https://www.ituva.ru/news/628.html)
- Платеж: 7347 ₽, дата: 2026-10-01

### Республика Хакасия
- ХВС: 17.39 — документ (http://publication.pravo.gov.ru/file/pdf?eoNumber=1901202512190001)
- ГВС: 171.17 — документ (https://my-gkh.ru/getcitytariff/abakan)
- Водоотведение: 13.18 — оценка (ХВС × 0.758)
- Отопление: 2792.04 — документ (https://sibgenco.ru/upload/iblock/7c5/id82zc6x4y5w69uq3ysqp1e73a8f705w.pdf)
- Газ: — — нет сетевого газа
- ТКО: 63.45 — документ (https://r-19.ru/news/obshchestvo/199088/)
- Платеж: 5323 ₽, дата: 2026-10-01

### Ростовская область
- ХВС: 69.15 — документ (https://abcconsalt.ru/kommunalnye-tarify)
- ГВС: 253.73 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 48.43 — документ (https://abcconsalt.ru/kommunalnye-tarify)
- Отопление: 3076.35 — документ (https://my-gkh.ru/getcitytariff/rostov-na-donu)
- Газ: 10.22 — документ (https://abcconsalt.ru/kommunalnye-tarify)
- ТКО: 177.34 — документ (https://abcconsalt.ru/kommunalnye-tarify)
- Платеж: 8947 ₽, дата: 2026-10-01

### Рязанская область
- ХВС: 43.64 — документ (https://m.rzn.info/articles/novye-tarify-zhkh-v-ryazani-kotorye-nachnut-dejstvovat-s-1-oktyabrya-2026-goda-59830.html)
- ГВС: 285.41 — документ (https://m.rzn.info/articles/novye-tarify-zhkh-v-ryazani-kotorye-nachnut-dejstvovat-s-1-oktyabrya-2026-goda-59830.html)
- Водоотведение: 51.9 — документ (https://m.rzn.info/articles/novye-tarify-zhkh-v-ryazani-kotorye-nachнут-dejstvovat-s-1-oktyabrya-2026-goda-59830.html)
- Отопление: 4041.86 — документ (https://m.rzn.info/articles/novye-tarify-zhkh-v-ryazani-kotorye-nachнут-dejstvovat-s-1-oktyabrya-2026-goda-59830.html)
- Газ: 11 — документ (https://m.rzn.info/articles/novye-tarify-zhkh-v-ryazani-kotorye-nachнут-dejstvovat-s-1-oktyabrya-2026-goda-59830.html)
- ТКО: 172.05 — документ (https://m.rzn.info/articles/novye-tarify-zhkh-v-ryazani-kotorye-nachнут-dejstvovat-s-1-oktyabrya-2026-goda-59830.html)
- Платеж: 10142 ₽, дата: 2026-10-01

### Самарская область
- ХВС: 58.56 — документ (https://dbe-samara.ru/gorozhanam/plata-za-uslugi-2/plata-za-kommun-uslugi/tarify-na-kom-uslugi/)
- ГВС: 253.55 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 35.4 — документ (https://dbe-samara.ru/gorozhanam/plata-za-uslugi-2/plata-za-kommun-uslugi/tarify-na-kom-uslugi/)
- Отопление: 3249.81 — документ (https://my-gkh.ru/getcitytariff/samara)
- Газ: 11.95 — документ (https://dbe-samara.ru/gorozhanam/plata-za-uslugi-2/plata-za-kommun-uslugi/tarify-na-kom-uslugi/)
- ТКО: 136.86 — документ, пересчет на чел. (https://dbe-samara.ru/gorozhanam/plata-za-uslugi-2/plata-za-kommun-uslugi/tarify-na-kom-uslugi/)
- Платеж: 8708 ₽, дата: 2026-10-01

### Саратовская область
- ХВС: 42.69 — документ (https://a-saratov.com/articles/zkh-tariffs-26-2026)
- ГВС: 246.86 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 23.41 — документ (https://a-saratov.com/articles/zkh-tariffs-26-2026)
- Отопление: 3402.82 — документ (https://reporter64.ru/content/view/novye-tarify-zhkh-v-saratovskoj-oblasti-s-oktyabrya-2026-razbiraem-ceny-s-ciframi)
- Газ: 11.77 — документ (https://my-gkh.ru/getcitytariff/saratov)
- ТКО: 103.84 — документ, пересчет на чел. (https://prov-telegraf.ru/news/saratovczam-nazvali-stoimost-kommunalnyix-uslug-s-1-oktyabrya-2026-goda)
- Платеж: 8020 ₽, дата: 2026-10-01

### Сахалинская область
- ХВС: 43.23 — документ (https://sakhalin.rosvodokanal.ru/users/individual/rates/)
- ГВС: 244.59 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 30.54 — документ (https://sakhalin.rosvodokanal.ru/users/individual/rates/)
- Отопление: 3355.92 — документ (https://info-gkh.ru/regiontariff/sakhalinskaya-oblast)
- Газ: 4.54 — документ (https://dompassport.ru/tarify/sakhalinskaya-oblast/)
- ТКО: 104.34 — документ (https://kholmsk.gosuslugi.ru/netcat_files/119/5437/2026_na_sayt_tarify_dlya_naseleniya_utv._REK.xlsx)
- Платеж: 8108 ₽, дата: 2026-10-01

### Свердловская область
- ХВС: 59.41 — документ (https://xn--96-mlc8b4a.xn--p1ai/news/news.htm?idi=1677)
- ГВС: 247.0 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 36.83 — документ (https://xn--96-mlc8b4a.xn--p1ai/news/news.htm?idi=1677)
- Отопление: 3126.56 — документ (https://aekaterinburg.com/news/98978)
- Газ: 8.48 — документ (https://aekaterinburg.com/news/98978)
- ТКО: 184.78 — документ (https://xn--96-mlc8b4a.xn--p1ai/news/news.htm?idi=1677)
- Платеж: 8679 ₽, дата: 2026-10-01

### Смоленская область
- ХВС: 45.5 — документ (https://www.smoladmin.ru/gostyam-i-zhitelyam/zhile-nedvizhimost-zhkh/tarify-dlya-naseleniya-normativy-potrebleniya-kommunalnyh-uslug/zhilischno-kommunalnye-uslugi/tarify-na-zhilischno-kommunalnye-uslugi-dlya-naseleniya-goroda-smolenska-na-2026-god/)
- ГВС: 268.5 — документ (https://www.smoladmin.ru/gostyam-i-zhitelyam/zhile-nedvizhimost-zhkh/tarify-dlya-naseleniya-normativy-potrebleniya-kommunalnyh-uslug/zhilischno-kommunalnye-uslugi/tarify-na-zhilischno-kommunalnye-uslugi-dlya-naseleniya-goroda-smolenska-na-2026-god/)
- Водоотведение: 32.06 — документ (https://www.smoladmin.ru/gostyam-i-zhitelyam/zhile-nedvizhimost-zhkh/tarify-dlya-naseleniya-normativy-potrebleniya-kommunalnyh-uslug/zhilischno-kommunalnye-uslugi/tarify-na-zhilischno-kommunальные-uslugi-dlya-naseleniya-goroda-smolenska-na-2026-god/)
- Отопление: 2864.29 — документ (https://www.smoladmin.ru/gostyam-i-zhitelyam/zhile-nedvizhimost-zhkh/tarify-dlya-naseleniya-normativy-potrebleniya-kommunalnyh-uslug/zhilischno-kommunальные-uslugi/tarify-na-zhilischno-kommunальные-uslugi-dlya-naseleniya-goroda-smolenska-na-2026-god/)
- Газ: 9.22 — документ (https://www.smoladmin.ru/gostyam-i-zhitelyam/zhile-nedvizhimost-zhkh/tarify-dlya-naseleniya-normativy-potrebleniya-kommunalnyh-uslug/zhilischno-kommunальные-uslugi/tarify-na-zhilischno-kommunальные-uslugi-dlya-naseleniya-goroda-smolenska-na-2026-god/)
- ТКО: 163.16 — документ, пересчет на чел. (https://www.smoladmin.ru/gostyam-i-zhitelyam/zhile-nedvizhimost-zhkh/tarify-dlya-naseleniya-normativy-potrebleniya-kommunalnyh-uslug/zhilischno-kommunальные-uslugi/tarify-na-zhilischno-kommunальные-uslugi-dlya-naseleniya-goroda-smolenska-na-2026-god/)
- Платеж: 8218 ₽, дата: 2026-10-01

### Ставропольский край
- ХВС: 64.44 — документ (https://my-gkh.ru/getcitytariff/stavropol)
- ГВС: 308.0 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 36.34 — документ (https://my-gkh.ru/getcitytariff/stavropol)
- Отопление: 4059.25 — документ (https://my-gkh.ru/getcitytariff/stavropol)
- Газ: 9.9 — документ (https://my-gkh.ru/getcitytariff/stavropol)
- ТКО: 233.5 — документ (https://tarif26.ru/goroda/stavropol/tarify-zhku/)
- Платеж: 10387 ₽, дата: 2026-10-01

### Тамбовская область
- ХВС: 41.5 — документ (https://my-gkh.ru/getcitytariff/tambov)
- ГВС: 248.62 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 40.1 — документ (https://my-gkh.ru/getcitytariff/tambov)
- Отопление: 3452.05 — документ (https://my-gkh.ru/getcitytariff/tambov)
- Газ: 9.87471 — документ (https://www.tamrg.ru/person/services/tariffs/)
- ТКО: 149.89 — документ, пересчет на чел. (https://kt.tmbreg.ru/about-general/info-departament.html?view=article&id=10972:tariff-dep&catid=2)
- Платеж: 8669 ₽, дата: 2026-10-01

### Тверская область
- ХВС: 34.29 — документ (https://www.afanasy.biz/news/economy/260822)
- ГВС: 218.2 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 42.69 — документ (https://www.afanasy.biz/news/economy/260822)
- Отопление: 3065.2 — документ (https://www.afanasy.biz/news/economy/260822)
- Газ: 13.056 — документ (https://www.afanasy.biz/news/economy/260822)
- ТКО: 135.24 — документ (https://tsjtver.kvado.ru/news/42866)
- Платеж: 8069 ₽, дата: 2026-10-01

### Томская область
- ХВС: 86.95 — документ (https://www.riatomsk.ru/article/20260926/kak-izmenyatsya-tarifi-na-zhku-v-tomske-s-1-oktyabrya)
- ГВС: 293.98 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 58.97 — документ (https://anovosibirsk.com/news/65528)
- Отопление: 3450.44 — документ (https://www.riatomsk.ru/article/20260926/kak-izmenyatsya-tarifi-na-zhku-v-tomske-s-1-oktyabrya)
- Газ: 8.4306 — документ (https://www.gro-siberia.ru/fileadmin/org/gro-tomsk/f/person/services/price/tom_10-2026.pdf)
- ТКО: 68.73 — документ, пересчет на чел. (https://www.riatomsk.ru/article/20260926/kak-izmenyatsya-tarifi-na-zhku-v-tomske-s-1-oktyabrya)
- Платеж: 9484 ₽, дата: 2026-10-01

### Тульская область
- ХВС: 50.14 — документ (https://my-gkh.ru/getcitytariff/tula)
- ГВС: 262.64 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 24.85 — документ (https://my-gkh.ru/getcitytariff/tula)
- Отопление: 3541.66 — документ (https://mktula.ru/news/n/na-skolko-v-tulskoy-oblasti-vyrosli-tarify-zhkkh-bylo-i-stalo/)
- Газ: 9.45 — документ (https://1tulatv.ru/novosti/262556-tarify-zhkh-v-tulskoy-oblasti-s-1-oktyabrya-vyrastut-v-srednem-na-98.html)
- ТКО: 203.09 — документ (https://tulapressa.ru/2026/10/indeksaciya-tarifa-na-kommunalnuyu-uslugu-obrashhenie-s-tko-s-1-oktyabrya-2026-goda/)
- Платеж: 9003 ₽, дата: 2026-10-01

### Тюменская область
- ХВС: 68.7 — документ (https://tyumen.rosvodokanal.ru/users/individual/rates/)
- ГВС: 233.48 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 48.82 — документ (https://tyumen.rosvodokanal.ru/users/individual/rates/)
- Отопление: 2746.32 — документ (https://my-gkh.ru/getcitytariff/tyumen)
- Газ: 8.33123 — документ (https://yk72.ru/uploads/yk72/files/%D0%A2%D0%B0%D1%80%D0%B8%D1%84%D1%8B%20%D0%BD%D0%B0%20%D0%BA%D0%BE%D0%BC%D0%BC%D1%83%D0%BD%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B5%20%D1%83%D1%81%D0%BB%D1%83%D0%B3%D0%B8%20%D1%81%201%20%D0%BE%D0%BA%D1%82%D1%8F%D0%B1%D1%80%D1%8F%202026%20%D0%B3%D0%BE%D0%B4%D0%B0.pdf)
- ТКО: 239.81 — документ (https://yk72.ru/uploads/yk72/files/%D0%A2%D0%B0%D1%80%D0%B8%D1%84%D1%8B%20%D0%BD%D0%B0%20%D0%BA%D0%BE%D0%BC%D0%BC%D1%83%D0%BD%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B5%20%D1%83%D1%81%D0%BB%D1%83%D0%B3%D0%B8%20%D1%81%201%20%D0%BE%D0%BA%D1%82%D1%8F%D0%B1%D1%80%D1%8F%202026%20%D0%B3%D0%BE%D0%B4%D0%B0.pdf)
- Платеж: 8165 ₽, дата: 2026-10-01

### Удмуртская Республика
- ХВС: 54.74 — документ (https://my-gkh.ru/getcitytariff/izhevsk)
- ГВС: 297.3 — документ (https://ijevsk.bezformata.com/listnews/kommunalnie/165344483/)
- Водоотведение: 39.6 — документ (https://xn--19-6kcm4cfm.xn--p1ai/%D0%B8%D0%B7%D0%BC%D0%B5%D0%BD%D0%B5%D0%BD%D0%B8%D0%B5-%D1%82%D0%B0%D1%80%D0%B8%D1%84%D0%BE%D0%B2-%D0%BD%D0%B0-%D0%BA%D0%BE%D0%BC%D0%BC%D1%83%D0%BD%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B5-%D1%83%D1%81/)
- Отопление: 3604.95 — документ (https://udm-info.ru/news/2026-11-20/chto-proishodit-s-tarifami-zhiteley-udmurtii-vozmutili-summy-v-platezhkah-za-oktyabr-5736270)
- Газ: 9.5 — документ (https://my-gkh.ru/getcitytariff/izhevsk)
- ТКО: 148.38 — документ (https://udm-info.ru/news/2026-11-20/chto-proishodit-s-tarifami-zhiteley-udmurtii-vozmutili-summy-v-platezhkah-za-oktyabr-5736270)
- Платеж: 9322 ₽, дата: 2026-10-01

### Ульяновская область
- ХВС: 40.71 — документ (https://my-gkh.ru/getcitytariff/ulyanovsk)
- ГВС: 251.79 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 30.86 — оценка (ХВС × 0.758)
- Отопление: 3518 — документ (https://ulpressa.ru/2026/12/08/gennadij-antonczev-pochemu-spravedlivaya-czena-za-otoplenie-v-ulyanovske-s-1-oktyabrya-2026-goda-vyrosla-na-20/)
- Газ: 9.18 — документ (https://my-gkh.ru/getcitytariff/ulyanovsk)
- ТКО: 118.69 — оценка (значение 2025 года × индекс)
- Платеж: 8309 ₽, дата: 2026-10-01

### Хабаровский край
- ХВС: 86.62 — документ (http://khb-rkc.ru/%D1%82%D0%B0%D1%80%D0%B8%D1%84%D1%8B/)
- ГВС: 251.07 — документ (https://vmeste.xn--80alqkehdhf.xn--p1ai/tarif.php)
- Водоотведение: 64.6 — документ (https://arbimedia.ru/habarovsk/tarify-zhkh-2026)
- Отопление: 3450.54 — документ (http://khb-rkc.ru/%D1%82%D0%B0%D1%80%D0%B8%D1%84%D1%8B/)
- Газ: 11.86 — документ (https://arbimedia.ru/habarovsk/tarify-zhkh-2026)
- ТКО: 125.91 — документ, пересчет на чел. (http://khb-rkc.ru/%D1%82%D0%B0%D1%80%D0%B8%D1%84%D1%8B/)
- Платеж: 9924 ₽, дата: 2026-10-01

### Ханты-Мансийский автономный округ — Югра
- ХВС: 90.39 — документ (https://my-gkh.ru/getcitytariff/khanty-mansiysk)
- ГВС: 287.27 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 86.94 — документ (https://my-gkh.ru/getcitytariff/khanty-mansiysk)
- Отопление: 3281.28 — документ (https://my-gkh.ru/getcitytariff/khanty-mansiysk)
- Газ: — — нет сетевого газа
- ТКО: 154.98 — оценка (значение 2025 года × индекс)
- Платеж: 9568 ₽, дата: 2026-10-01

### Херсонская область
- ХВС: 49.25 — документ (https://oblvoda.ru/potrebitelyam/tarify/)
- ГВС: — — нет данных
- Водоотведение: 29.73 — документ (https://oblvoda.ru/potrebitelyam/tarify/)
- Отопление: — — нет данных
- Газ: 5.86 — документ (https://kaxovskij-r74.gosweb.gosuslugi.ru/dlya-zhiteley/novosti-i-reportazhi/novosti_6566.html)
- ТКО: 75.82 — документ, пересчет на чел. (https://gov.khogov.ru/wp-content/uploads/sites/4/2026/01/tarifnaya-politika-2026-god.pdf)
- Платеж: 7327 ₽, дата: 2025-07-01

### Челябинская область
- ХВС: 44.2 — документ (https://my-gkh.ru/getcitytariff/chelyabinsk)
- ГВС: 117.28 — документ (https://www.gss74.ru/)
- Водоотведение: 33.28 — документ (https://my-gkh.ru/getcitytariff/chelyabinsk)
- Отопление: 2511.36 — документ (https://my-gkh.ru/getcitytariff/chelyabinsk)
- Газ: 12.17 — документ (https://my-gkh.ru/getcitytariff/chelyabinsk)
- ТКО: 142.02 — документ (https://achelyabinsk.com/articles/zkh-tariffs-26-2026)
- Платеж: 6405 ₽, дата: 2026-10-01

### Чеченская Республика
- ХВС: 33.88 — документ (https://my-gkh.ru/getcitytariff/grozny)
- ГВС: 217.15 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 25.68 — оценка (ХВС × 0.758)
- Отопление: 3054.47 — документ (https://my-gkh.ru/getcitytariff/grozny)
- Газ: 7.29637 — документ (https://info-gkh.ru/regiontariff/chechenskaya-respublika)
- ТКО: 88.33 — документ, пересчет на чел. (https://www.kavkaz-uzel.eu/articles/426314)
- Платеж: 6893 ₽, дата: 2026-10-01

### Чувашская Республика
- ХВС: 46.38 — документ (https://my-gkh.ru/getcitytariff/cheboksary)
- ГВС: 208.86 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 35.16 — оценка (ХВС × 0.758)
- Отопление: 2708.0 — сводная таблица (https://dompassport.ru/tarify/)
- Газ: 9.11 — документ (https://my-gkh.ru/getcitytariff/cheboksary)
- ТКО: 139.55 — документ (https://mosk.cap.ru/news/2026/01/29/news-3)
- Платеж: 7324 ₽, дата: 2026-10-01

### Чукотский автономный округ
- ХВС: 101.24 — документ (https://my-gkh.ru/getcitytariff/anadyr)
- ГВС: 390.47 — документ (https://my-gkh.ru/getcitytariff/anadyr)
- Водоотведение: 76.74 — оценка (ХВС × 0.758)
- Отопление: 2418.32 — документ (https://my-gkh.ru/getcitytariff/anadyr)
- Газ: — — нет сетевого газа
- ТКО: 203.04 — оценка (значение 2025 года × индекс)
- Платеж: 11748 ₽, дата: 2026-10-01

### Ямало-Ненецкий автономный округ
- ХВС: 88 — документ (https://my-gkh.ru/getorganization/ao-salekhardenergo)
- ГВС: 232.38 — оценка (ХВС + 0,06 Гкал/м³ × отопление)
- Водоотведение: 99 — документ (https://my-gkh.ru/getorganization/ao-salekhardenergo)
- Отопление: 2406.27 — документ (https://www.slenergo.ru/page/ogranichenie-rejima-posesheniya/)
- Газ: 6.15 — документ (https://dompassport.ru/tarify/)
- ТКО: 186.3 — оценка (значение 2025 года × индекс)
- Платеж: 8876 ₽, дата: 2026-10-01

### Ярославская область
- ХВС: 48.41 — документ (http://express-sever.ru/news/news_post/tarify-s-01-10-26-po-31-12-26)
- ГВС: 263.19 — документ (http://express-sever.ru/news/news_post/tarify-s-01-10-26-po-31-12-26)
- Водоотведение: 36.6 — документ (http://express-sever.ru/news/news_post/tarify-s-01-10-26-po-31-12-26)
- Отопление: 3239.59 — документ (http://express-sever.ru/news/news_post/tarify-s-01-10-26-po-31-12-26)
- Газ: 12.83356 — документ (https://alternativa-yar.ru/?page_id=94)
- ТКО: 150.95 — документ (http://express-sever.ru/news/news_post/tarify-s-01-10-26-po-31-12-26)
- Платеж: 8585 ₽, дата: 2026-10-01
