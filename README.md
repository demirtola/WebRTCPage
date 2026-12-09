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

## Raspberry Pi için sade istemci

Modern Raspberry Pi kameralarında `rpicam-vid` kullanılır; USB/V4L2 kamera
varsa `/dev/video0` yedeği kullanılır. Mikrofon varsa ALSA `default` cihazı
açılır:

```bash
python3 -m pip install -r requirements.txt
python3 raspi_webrtc_client.py
```

Program `metepiHHMM` biçiminde ID üretir. Karşı taraf ID'sini komut satırından
da verebilirsiniz: `python3 raspi_webrtc_client.py 123-456`. Gelen sohbet
mesajları terminale yazdırılır.

HTML tarafındaki sohbet eski varsayılan BinaryPack serileştirmesini kullansa da
istemci küçük sohbet mesajları için bunu da okuyup yazabilir. Python istemcisinin
başlattığı sohbet ise daha kolay birlikte çalışabilirlik için JSON serileştirmesi
kullanır.
