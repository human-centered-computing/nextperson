[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextPerson

## Amaç

**NextPerson, insanla ilgili tüm bilgilerin bir araya getirildiği bağımsız NextLife modülüdür.** Yetkili kurumlar, servisler ve diğer modüllerdeki kişi bilgilerinin tek noktada toplandığı, kişi merkezli bilgi ve erişim merkezidir; yalnızca temel profil veya kişi dizini değildir.

## Bilgi kapsamı (tasarım)

- Yetkili kaynaklardan erişilebilen insanla ilgili tüm bilgiler: temel profil ve ilişkiler, kurumsal üyelikler, eğitim, çalışma hayatı, görevler, projeler, katkılar, belgeler, geri bildirimler, hizmet geçmişi ve diğer ilgili alan kayıtları. Liste genişletilebilir; hiçbir veri kategorisi varsayılan olarak toplanmaz veya açıklanmaz.
- Kişi, NextID ile kimliği doğrulandıktan ve gerekli yetkilendirme yapıldıktan sonra kendisine ait erişilebilir bilgileri tek noktadan görebilir. Kurumsal veya vekâlete dayalı erişim onaylanan amaç ve alanlarla sınırlıdır.
- NextPerson, dağıtık kayıtları doğrulanmış kişi referanslarıyla eşleyerek bütünleştirir. Zamanlanmış veri toplama veya kayıt gerekiyorsa onaylı kaynak arayüzleri (uygun olduğunda NextIntegration/NextCollect) kullanılır; kaynak sahipliği, veri kökeni, güncellik ve düzeltme yolları korunur. Yalnızca gerekçelendirilen bilgiler saklanır; kimlik doğrulama bilgileri NextID'de, alana özgü esas kayıtlar kaynak sistemlerde kalır.
- Ortak çok kurumlu NextID ve kurumun kendi NextID'si kurulumlarının ikisini destekler; varsayılan küresel kimlik, ad veya e-posta eşleşmesi yerine doğrulanmış sağlayıcı/kurum kapsamlı tanımlayıcılar ve eşlemeler kullanır. Kurumlar arası yetkisiz açıklama engellenir.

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
