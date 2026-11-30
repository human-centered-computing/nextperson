# NextPerson

[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md)

## Amaç

NextPerson, NextLife ekosisteminde farklı kurum ve servislerde bulunan kişiye ait bilgileri kişi merkezli, birleşik bir görünümde erişilebilir kılan bağımsız bilgi erişimi ve entegrasyon modülüdür.

## Sorumluluk sınırları

| Modül | Sorumluluk |
| --- | --- |
| NextID | Ekosistem genelinde tekil, kalıcı kişi kimliğini tesis etmek ve doğrulamak. |
| NextRole | Bu kimliğe bağlı rolleri, izinleri ve erişim politikalarını tanımlamak ve değerlendirmek. |
| NextPerson | Kişiye ait yetkili bilgi sorgularını karşılamak; bağlı sistemlerden kayıtları çekmek ve birleştirmek. |

NextPerson, kişi bilgilerinin mantıksal sorgu noktasıdır; kurumların asıl kayıt sistemlerinin veya kimlik sağlayıcısının yerine geçmez.

## Bilgi erişim akışı

1. NextID, talep sahibinin kimliğini doğrular ve tekil kimliğini belirler.
2. NextRole, talep sahibinin kendi bilgilerine erişimi ile kurumsal veya yetki devrine dayalı erişim dahil, izin verilen bilgileri ve işlemleri belirler.
3. NextPerson, sorgulanan tekil kişi kimliğini yetkili kaynak sistemlerin kimlikleriyle eşleştirir.
4. Kaynak bağdaştırıcıları servis, API veya onaylı diğer entegrasyon yöntemleriyle bilgileri çeker.
5. NextPerson, kaynak, zaman bilgisi, doğrulama durumu ve erişilemeyen veya çelişen kayıtları gösteren birleşik bir görünüm sunar.

## Tasarım ilkeleri

- Tek bir mantıksal kişi profili, tüm kayıtların merkezi olarak depolanmasını gerektirmez. Öncelik, dağıtık kaynaklara ihtiyaç anında erişimdir; önbellek yalnızca gerekli, izinli ve korumalı olduğunda kullanılır.
- Yetki, kişi, kurum, veri kategorisi ve işlem bazında uygulanır. Kimlik doğrulama tüm verilere erişim anlamına gelmez.
- Veri minimizasyonu, amaç sınırlaması, saklama şartları, yürürlükteki hukuk ve kişi hakları gözetilir. Depoda gerçek kişisel veri veya erişim bilgisi tutulmaz.
- Veri kaynağı, düzeltme yolları, erişim geçmişi ve denetlenebilir entegrasyon sağlanır.
- Yeni kurum bağdaştırıcıları temel kişi kimliği modeli değiştirilmeden eklenebilir.

## Durum

Mimari ve kapsam tanımı aşaması. Üretim arayüzleri, bağdaştırıcılar veya veri depolama henüz geliştirilmemiştir.
