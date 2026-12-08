# Internship Project Support

Staj proje teslimi için teknik destek çalışma alanı. Orijinal proje sahipliği korunur; destek ve doğrulama adımları burada belgelenir.

| Proje | Zorunlu işlem | Durum |
| --- | --- | --- |
| NovaStoreDB | 5 tablo ilişki görseli | [SVG ilişki diyagramı hazır](novastore-db/docs/NovaStoreDB-ERD.svg); SQL Server üzerinde çalıştırılmadı |
| Mini Katalog | Flutter sürümü | [Flutter 3.50.1 / Dart 3.14.0 doğrulandı](submission-guides/FLUTTER.md) |
| TaskFlow API | Postman ekran görüntüleri | [7/7 manuel test başarılı; ekran görüntüleri eklendi](taskflow-backend-api/docs/screenshots/README.md) |

## Kaynaklar

- [TaskFlow](https://github.com/nis35nisa/taskflow-backend-api/tree/37f6e5c4ec8de22e45dd11fc6210b7cbf4a7ee4a)
- [Mini Katalog](https://github.com/nis35nisa/mini-katalog-flutter/tree/e1301311181475ef423d4948576572076dca6afd)
- NovaStoreDB: proje sahibinin ilettiği SQL metni.

Kaynak kodların çalışma kopyaları aktarılmıştır. Yeniden aktarım gerekirse Windows'ta `powershell -ExecutionPolicy RemoteSigned -File .\import-sources.ps1` ile oluşturun. Betik mevcut dosyaları ezmez; kaynak revizyonlarını sabitler. Üretilen kopyaları inceleyip normal Git commit ile ekleyin.

## Kapsam

Sadece belirtilen üç eksiklik. Yeni özellikler, mimari değişiklikleri ve güvenlik iyileştirmeleri kapsam dışıdır. Test edilmemiş sonuçlar başarılı olarak gösterilmez. Staj kurumunun dış destek kurallarına uyulmalıdır.

