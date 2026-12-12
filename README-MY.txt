QR SYSTEM V2.0 — PC + ANDROID

KANDUNGAN
- index.html: aplikasi QR scanner/generator
- manifest.webmanifest: tetapan install PWA
- sw.js: cache offline
- icons/: ikon aplikasi

CARA PASANG ANDROID
1. Host keseluruhan folder ini pada hosting HTTPS (contohnya intranet/web server yang menyokong HTTPS).
2. Buka URL index.html menggunakan Chrome pada Android.
3. Pilih menu Chrome > Install app / Add to Home screen.
4. Buka app dari ikon Home Screen.
5. Tekan Scan guna Kamera dan benarkan akses kamera.
6. Selepas aplikasi berjaya dimuatkan sekali, service worker menyimpan fail untuk penggunaan offline.

PENTING
- Kamera browser memerlukan HTTPS atau localhost; fail HTML yang dibuka terus (file://) biasanya tidak boleh akses kamera.
- Camera QR decoding menggunakan BarcodeDetector terbina dalam Chrome Android. Jika peranti/browser tidak menyokongnya, kemas kini Chrome.
- PC boleh buka index.html terus untuk QR generator dan USB HID scanner; kamera bukan fungsi utama PC build ini.
- Untuk offline selepas pemasangan, buka aplikasi sekurang-kurangnya sekali ketika online supaya cache lengkap.
- Tiada data dihantar ke server oleh kod aplikasi; scan dan QR generation berlaku pada peranti.
