# Kombilink: ESPHome ile internetsiz çalışabilen kombi termostatı

İki ESP kartından oluşan, **Home Assistant ve internet olmadan da çalışmaya devam eden** bir kombi termostatı.
Termostat mantığı (PID) HA'da değil, anakartın kendi içinde çalışır. HA yalnızca ayar yapmak ve izlemek için kullanılır.

```
 Home Assistant ──(API)──▶  ANAKART (NodeMCU / ESP8266)            RÖLE KARTI (ESP-01 / ESP8266)
                            SHT3x sıcaklık+nem, TM1637 ekran,  ──▶  GPIO0 → röle → kombi
                            buzzer, PID termostat      HTTP (REST)  HA'ya bağlı değil
                                     │                              Anakarttan haber gelmezse
                                     └─ yedek: röle kartının AP'sine bağlanır   kendi yedek döngüsüne girer
```

## Neden böyle?

Smart Thermostat gibi HA tabanlı çözümlerde HA veya internet gidince kontrol bozulabiliyor. Bu projede:

- Karar **anakartta** verilir, röle kartı yalnızca komut alır.
- İki kart birbirine **yerel ağdan HTTP ile** konuşur. İnternet ve HA gerekmez.
- Router da giderse röle kartı kendi Wi-Fi ağını açar, anakart ona bağlanır.
- Her katmanda bir güvenlik önlemi vardır (aşağıda).

## Donanım

| Kart | Çip | Bağlantılar |
|---|---|---|
| Anakart | NodeMCU (ESP8266) | SHT3x (I²C: SDA=GPIO4, SCL=GPIO5), TM1637 ekran (CLK=GPIO14, DIO=GPIO12), buzzer (GPIO0) |
| Röle kartı | ESP-01 röle modülü (ESP8266) | Röle GPIO0 (ters mantık) |

> ESP-01 kartında GPIO0 açılışta kısa süre dalgalanabilir. Isıtıcıyı sürerken bunu göz önünde bulundur.

## Şemalar

**Blok şeması**

![Blok şeması](docs/images/blok-sema.svg)

**Anakart bağlantıları (NodeMCU, SHT3x, TM1637, buzzer)**

![Anakart bağlantı şeması](docs/images/baglanti-anakart.svg)

**Röle kartı bağlantıları (ESP-01 röle modülü, kombi)**

![Röle kartı bağlantı şeması](docs/images/baglanti-role.svg)

> Bağlantı şemaları pin atamalarını yapılandırma dosyasından alır. Modül kartları ve güç/sürücü devreleri senin donanımına göre değişebilir, kablolamadan önce kendi modüllerinin etiketlerini kontrol et.

## Dosyalar

```
esphome/
  kombilink-anakart.yaml     # NodeMCU: sensör, PID, ekran, buzzer, tüm HA varlıkları
  kombilink-relay.yaml       # ESP-01: röle + güvenlik/yedek mantığı
  secrets.yaml.example       # secrets.yaml için şablon
docs/images/               # README ekran görüntüleri ve şemalar (SVG)
.github/workflows/           # her gönderimde iki yapılandırmayı derler
```

## Kurulum

1. `esphome/secrets.yaml.example` dosyasını `secrets.yaml` olarak kopyala ve doldur.
   API anahtarı için: `openssl rand -base64 32`
2. **Önce röle kartını**, sonra anakartı yükle (anakart, rölenin yeni REST adreslerini kullanır).
3. IP adreslerini kendi ağına göre ayarla (varsayılanlar): anakart `192.168.2.55`, röle `192.168.2.19`, ağ geçidi `192.168.2.1`.
4. Anakartı HA'ya ekle. Röle kartı HA'ya eklenmez.
5. Eski Smart Thermostat varlıklarını kaldır, aynı röleyi iki yerden sürmesin.

## Nasıl çalışır?

**Termostat:** `pid` climate bileşeni 0-1 arası bir görev oranı üretir. Anakart bunu bir döngüde (varsayılan 15 dk) röleyi açıp kapatarak uygular (zaman oranlı kontrol). Hedef sıcaklık adımı 0.1 °C'dir. Kp/Ki/Kd HA'dan ayarlanır ve **autotune** ile otomatik bulunur, sonuç kalıcı kaydedilir.

**Güvenlik katmanları**

| Durum | Ne olur |
|---|---|
| Anakartla röle arasında 3 dk haber yok | Röle kendi yedek döngüsüne girer (varsayılan 15 dk kapalı / 15 dk açık). Anakart gelince döngü durur. |
| Router yok | Röle kendi ağını (`kombilink-role`) açar, anakart ona geçer ve kontrol sürer. |
| SHT3x okunamıyor (5 dk) | PID yedek sensörü kullanır (`sensor.ortalama_sicaklik`). Yedek de yoksa röle yedek döngüye geçer. |
| Röle yeni açıldı | En az **Minimum Çalışma Süresi** (varsayılan 5 dk) kadar çalışır, sık aç-kapa yapmaz. Zorla Kapalı, termostatı kapatma, sensör kaybı ve autotune bunu atlar. |
| Dış sıcaklık eşiğin üstünde | Sistem kapalı bekler (`sensor.gemliktemp`, HA bağlı değilse uygulanmaz). |
| Elektrik gidip gelme | Tüm ayarlar kalıcıdır. Yalnızca "Röle Zorlama" Otomatik'e döner. |

**HA bildirimleri:** Hatalar Home Assistant'ta hem **kalıcı bildirim** (kenar çubuğundaki zil) hem de "Sorun" türünde sensör olarak görünür. Hata düzelince bildirim kendiliğinden kapanır.

| Sensör | Ne zaman "Açık" |
|---|---|
| Röle Bağlantı Hatası | Röleye 3 dk'dır ulaşılamıyor |
| Sensör Hatası (SHT3x) | SHT3x, sensör zaman aşımı süresi (varsayılan 5 dk) boyunca okunamıyor |
| Router Bağlantısı Yok (Yedek Ağ) | Anakart rölenin yedek ağında çalışıyor |

- **Autotune** başlayınca ve bitince de bildirim gelir. Bitişte bulunan yeni Kp/Ki/Kd değerleri bildirimde yazar. Autotune'u iptal edersen (anakart yeniden başlar) bitiş bildirimi gelmez.
- Bildirimlerin gelmesi için HA'da **Ayarlar → Cihazlar → ESPHome → cihaz → Yapılandır** altında **"Allow the device to perform Home Assistant actions"** seçeneği açık olmalıdır.
- Router kesintisi sırasında HA'ya ulaşılamaz. Bu yüzden "router kesintisi yaşandı" bildirimi router geri geldikten sonra gelir.
- Telefona bildirim göndermek için örnek otomasyon (varlık adlarını ve `notify` servisini kendi HA'na göre değiştir):

```yaml
automation:
  - alias: Kombilink hata bildirimi
    triggers:
      - trigger: state
        entity_id:
          - binary_sensor.kombilink_anakart_role_baglanti_hatasi
          - binary_sensor.kombilink_anakart_sensor_hatasi_sht3x
          - binary_sensor.kombilink_anakart_router_baglantisi_yok_yedek_ag
        to: "on"
    actions:
      - action: notify.mobile_app_TELEFONUN_ADI
        data:
          title: "Kombilink"
          message: "{{ trigger.to_state.name }}"
```

**Ekran (TM1637):** sıcaklık, nem, saat, röle durumu; autotune sürerken `Auto`, yedek sensör kullanılırken `Hoci`.

## HA'da görünenler (anakart)

- **Termostat** (climate): hedef sıcaklık ve mod
- **Röle Durumu**, **Röle Bağlantısı**, **Etkin Sıcaklık**, **Temperature**, **Humidity**
- **Röle Zorlama:** Otomatik / Zorla Açık / Zorla Kapalı (2 saat sonra Otomatik'e döner)
- **Dış Sıcaklığı Takip Et** (anahtar), **Dış Sıcaklık Eşiği**, **Dış Sıcaklık Kilidi**
- **PID Kp / Ki / Kd**, **PID Autotune Başlat / İptal**, **PID Autotune Çalışıyor**
- **Sıcaklık Kalibrasyon Farkı** (varsayılan -2.6 °C)
- Süre/eşik ayarları: döngü süresi, minimum çalışma süresi, sensör zaman aşımı, alt/üst oran eşiği, ekran parlaklığı
- Röle kartının yedek döngü süreleri (anakart röleye gönderir)
- **Röle Yeniden Başlat**, **Restart Nodemcu**

## Ekran görüntüleri

Home Assistant'ta anakart cihazının kartları:

<table>
  <tr>
    <th>Kontroller</th>
    <th>Sensörler</th>
    <th>Yapılandırma</th>
  </tr>
  <tr>
    <td valign="top"><img src="docs/images/kontroller.png" alt="Kontroller kartı: Buzzer Sustur, Dış Sıcaklığı Takip Et, Dış Sıcaklık Eşiği, Röle Zorlama, Termostat"></td>
    <td valign="top"><img src="docs/images/sensorler.png" alt="Sensörler kartı: Dış Sıcaklık Kilidi, Etkin Sıcaklık, PID Çıkış, Röle Bağlantısı ve Röle Durumu"></td>
    <td valign="top"><img src="docs/images/yapilandirma.png" alt="Yapılandırma kartı: PID, süre, eşik, buzzer ve röle ayarları"></td>
  </tr>
</table>

## Test listesi

1. Tarayıcıda `http://192.168.2.19/switch/Relay` aç, `state` içeren JSON dönmeli.
2. HA'yı kapat, hedef sıcaklığı yükselt: röle 30 sn içinde açılmalı.
3. Anakartın fişini çek: röle yaklaşık 3 dk sonra yedek döngüye girmeli.
4. Router'ı kapat: röle kartı `kombilink-role` ağını açmalı, anakart ona geçmeli. Router gelince geri dönmeli.
5. SHT3x'in I²C kablosunu çek: ~5 dk sonra yedek sensöre geçilmeli.

## Bilinen sınırlar

- Yedek sensör ve dış sıcaklık HA'dan geldiği için HA gidince kullanılamaz.
- Yedek döngü sıcaklığa bakmaz. Uzun kesintilerde evin aşırı ısınma/soğuma riskini göz önünde bulundur.
- Router'sız yedek mod, anakartı rölenin ağına geçirir. Bu durumda HA'ya ulaşılamaz.
- Saat HA'dan alınır. Anakart HA'sız yeniden başlarsa ekranda saat görünmez (ısıtmayı etkilemez).
- Röle kartında kimlik doğrulama yoktur, aynı ağdaki herkes röleyi tetikleyebilir.
- Kod cihazda uzun süre denenmeden gerçek bir kombiye bağlanmamalıdır. Önce yük olmadan test et.

## Güvenlik

API anahtarını, OTA şifrelerini ve Wi-Fi bilgilerini asla depoya koyma. Hepsi `secrets.yaml` içindedir ve `.gitignore` tarafından dışlanır.
