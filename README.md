# Vaktiye 2.0

Namaz vakti, alarm ve konum uygulaması.

## Vakit kaynağı

Sıra: Diyanet resmi site → Ezanvakti API → önbellek (60 dk) → çevrimdışı hesaplayıcı.
Alarmlar her zaman hesaplayıcıdan üretilir, ağdan bağımsızdır.

## Derleme

Yerel derleme yok; her commit CI'da derlenir.
Actions → `build` → artifact `vaktiye-debug` indirilip kurulur.

## Sürüm

`versionCode` CI run numarasından, `versionName` `gradle.properties` içindeki `vaktiye.versionName` değerinden gelir.
