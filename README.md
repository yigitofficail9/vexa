# Vexa

Yerel sunucu üzerinde çalışmak üzere kurgulanan, modüler yapıda tasarlanmış kişisel bir yapay zeka çalışma istasyonudur. Günlük asistanlık ve üretkenlik akışını; yazılım geliştirme, güvenlik simülasyonu, kariyer ve hukuk modülleriyle tek bir arayüzde birleştirir.

## Öne Çıkan Özellikler

* **Modüler Çalışma Alanı:** Sohbet ekranının yanı sıra hukuk, güvenlik simülasyonu ve geliştirme araçlarını birbirinden izole bileşenler halinde sunar.
* **Hukuk Modülleri:** Mevzuat/içtihat araştırması, dilekçe ve sözleşme taslağı oluşturma, süre/harç hesaplama ve dava dosyası takibi gibi araçları tek bir çalışma alanında toplar. Harici servislere (Prolex Hukuk, Consülto) yönelik başlatıcı/köprü ve yedek (`fallback`) akışlarını destekler.
* **Geliştirme ve Simülasyon:** Kali Linux masaüstü simülasyonu, kod önizleme/hata ayıklama ve C, Python, Java gibi diller için VS Code entegrasyonunu hedefler.
* **Kariyer Araçları:** ATS özgeçmiş analizi ve mülakat simülasyonu gibi senaryoları destekler.
* **Yerel Yapı ve Erişim Koruması:** Yerel sunucu odaklı çalışır; yapılandırma için `.env`, erişim güvenliği için `.htaccess` (`403`) kurallarıyla korunur.

## Kurulum ve Güvenlik Notu

* Depoyu yerelde çalıştırırken kendi `.env` dosyanızı `.env.example` üzerinden oluşturun; gizli anahtarları veya kişisel verileri depoya eklemeyin.
* `.htaccess` dosyasının sunucu tarafında aktif olduğundan ve hassas dizinlere erişimi kısıtladığından emin olun.

## Yasal Uyarı

Hukuk modüllerindeki taslak, analiz ve hesaplamalar yalnızca genel bilgilendirme amaçlıdır; resmi hukuki danışmanlık veya avukat görüşü yerine geçmez. Harici servislerin erişim durumu, kota veya oturum/plan koşulları ilgili platformlara bağlı olarak değişebilir.
<img width="1600" height="790" alt="image" src="https://github.com/user-attachments/assets/c5b1e353-f673-47f2-ae89-e197bba9f201" />
<img width="1600" height="758" alt="image" src="https://github.com/user-attachments/assets/6e04f534-e4b4-49b1-950c-764c97ee48b8" />
<img width="1600" height="780" alt="image" src="https://github.com/user-attachments/assets/4ed2f752-756d-43ca-9040-ad15d5b6cc03" />
<img width="1600" height="784" alt="image" src="https://github.com/user-attachments/assets/8aadb1f4-9db4-45af-8956-1bbad1c5d344" />

