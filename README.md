# Terminal WebRTC test istemcisi

`webrtc_test_client.py`, `index.html` içindeki PeerJS sunucusuna istemci olarak
bağlanır. Sinyalleşme sunucusu içermez; dışarıdaki PeerJS sunucusunu kullanır.

## Kurulum

Python 3.10 veya üzeri ile:

```powershell
python -m pip install -r requirements.txt
```

Proje klasörüne şu dosyaları koyun:

- `test.mp4` — test video akışı
- `test.mp3` — test ses akışı

İstemci yalnızca ilgili aktarım sorusuna `Evet` denirse ilgili dosyayı açar.
`aiortc`/PyAV medya dosyasını döngüde okur; bilgisayarda kamera veya mikrofon
gerekmez.

## Çalıştırma

```powershell
python webrtc_test_client.py
```

Başlangıçta istemci ID'si, video ve ses aktarımı sorulur. ID boş bırakılırsa
`ddd-ddd` biçiminde rastgele ID üretilir. Ardından karşı tarafın PeerJS ID'si
istenir. Boş bırakırsanız gelen çağrıyı bekler.

Komutlar:

- `/connect 123-456` — JSON sohbet data channel bağlantısı açar
- `/call 123-456` — seçili medya akışlarıyla arama başlatır
- `/chat merhaba` veya doğrudan metin — açık sohbet kanallarına mesaj gönderir
- `/quit` — çıkar

Varsayılan dosya adlarını değiştirmek için:

```powershell
python webrtc_test_client.py --video-file .\ornek.mp4 --audio-file .\ornek.mp3
```

## Raspberry Pi kamerası (`/metepi`)

`metepi.html`, sabit `metepi` ID'li Pi'ye bağlanır: görüntü, mesajlaşma ve canlı
kamera ayarları. Pi'de iki dosya `~/WebRTC` içinde yan yana durur:

- `raspi_webrtc_client.py` → `webRTCClient.py` (`.venv` ile çalışır)
- `raspi_camera_worker.py` → `camera_worker.py` (sistem Python'u, otomatik başlar)

```bash
sudo apt install --no-install-recommends python3-picamera2
cd ~/WebRTC && .venv/bin/python webRTCClient.py
```

Terminale yazılan satırlar bağlı sayfalara mesaj olarak gider. Web'den gelen
mesajlar `handle_text()` fonksiyonuna düşer.
