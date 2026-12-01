# Bilişim Sistemleri Altyapı ve Teknolojileri - Kulüp Sunucusu

- **Ad Soyad:** Saleh Huseynov
- **Yayın Portu:** 8551

## Yapılan Adımlar

- **Adım 0 (Depo ve SSH):** GitHub üzerinde `bsat-kulup-sunucu` adında herkese açık boş bir depo oluşturdum, SSH anahtarı ekleyip Ubuntu ortamına klonladım ve Git kullanıcı bilgilerimi tanımladım.
- **Adım 1 (Makineyi Tanıma):** `free -h`, `df -h /`, `ip -br addr` ve `nproc` komutlarıyla sistemin RAM, kök disk doluluğu, ağ arayüzleri/IP adresi ve işlemci çekirdek bilgilerini inceleyip `kanitlar/1-makine.txt` dosyasına kaydettim.
- **Adım 2 (Kulüp Klasörü):** `kulup` grubunu oluşturup kullanıcımı bu gruba ekledim. `/srv/kulup` klasörünü oluşturup sahipliğini kendi kullanıcım ve `kulup` grubuna verdim, izinleri `775` (`drwxrwxr-x`) olarak ayarladım.
- **Adım 3 (Web Sunucusu):** Nginx paketini kurdum, `/etc/nginx/sites-available/default` dosyasında portu `8551` ve kök dizini `/srv/kulup` yapacak şekilde güncelledim; `nginx -t` ile test edip servisi yeniden başlattım ve açılışta etkinleştirdim.
- **Adım 4 (Duyuru Betiği ve Cron):** `duyurular.txt` dosyasına kulüp duyurularını yazdım. `duyuru.sh` betiğinde satır sayısını (`cat` ve `wc -l`) ve zamanı (`date`) tamamlayıp çalıştırma izni verdim; `crontab -e` ile betiğin her 5 dakikada bir otomatik çalışmasını sağladım.
- **Adım 5 (Ağdan Kontrol):** `ss -tln` ile `8551` portunun dinlendiğini doğruladım. `curl -I http://localhost:8551` ile `200 OK` yanıtını aldım ve Windows tarayıcısından sayfayı açıp görüntüledim.
- **Adım 6 (Günlükler):** `journalctl` ile Nginx servis günlüğünün ve `sudo tail` ile `/var/log/nginx/access.log` erişim günlüğünün son 5 satırını alıp gelen istekleri inceledim.
- **Adım 7 (Yedekleme):** Ev dizinimde `yedek` klasörü oluşturup `/srv/kulup` dizinini `tar -czf` ile `kulup-2026-12-01.tar.gz` arşivine yedekledim ve içeriğini `tar -tvzf` ile kontrol ettim.

## Yapay Zekâ Kullanımı

Bu ödevde WSL + Ubuntu kurulumu sırasında, GitHub SSH "read-only key" hatasının çözümünde ve adımların sırasıyla uygulanıp komut çıktılarının anlamlarının kontrol edilmesinde yapay zekâ asistanından rehberlik aldım. Tüm komutları Ubuntu terminalimde kendim çalıştırıp çıktılarını kontrol ettim.
