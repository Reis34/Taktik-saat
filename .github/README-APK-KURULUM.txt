SAMSUNG GALAXY WATCH 5 PRO — APK OLUŞTURMA VE YÜKLEME REHBERİ
==============================================================

Bu klasör, kod gerektirmeyen (hasCode="false") resmi Wear OS Watch Face Format (WFF v2)
Android Studio / Gradle projesidir. Tek adımda .APK dosyasına dönüştürüp saatinize kurabilirsiniz.

1. YÖNTEM: ANDROID STUDIO İLE APK ÇIKTISI ALMA (ÖNERİLEN)
--------------------------------------------------------
1) Bilgisayarınızda Android Studio'yu açın ve "Open" ile bu klasörü seçin.
2) Gradle eşitlemesi bitince üst menüden:
   Build > Build Bundle(s) / APK(s) > Build APK(s) seçeneğine tıklayın.
3) Oluşan dosya konumu:
   app/build/outputs/apk/debug/app-debug.apk

2. YÖNTEM: TERMİNALDEN TEK KOMUTLA APK DERLEME VE KURMA
-------------------------------------------------------
- APK oluşturmak için:
  ./gradlew assembleDebug

- Saatinizde: Ayarlar > Saat Hakkında > Yazılım Bilgisi > Yazılım Sürümü'ne 7 kez dokunup
  Geliştirici Seçenekleri'ni açın; "ADB hata ayıklama" ve "Kablosuz hata ayıklama"yı aktif edin.

- Saate bağlanıp APK'yı kurmak için:
  adb connect SAAT_IP_ADRESI:PORT
  adb install -r app/build/outputs/apk/debug/app-debug.apk

3. YÖNTEM: TELEFONDAN DOĞRUDAN SAATE APK KURMA (WEAR INSTALLER 2 / BUGJAEGER)
-----------------------------------------------------------------------------
Ürettiğiniz app-debug.apk dosyasını Android telefonunuza atın. Telefonunuzdaki
"Wear Installer 2" veya "Bugjaeger" uygulamasıyla saatinizin IP adresine bağlanarak
APK'yı kablosuz olarak doğrudan Galaxy Watch 5 Pro'ya yükleyebilirsiniz.

4. YÖNTEM: SAMSUNG WATCH FACE STUDIO (SADECE XML İLE)
-----------------------------------------------------
Android Studio kullanmak istemezseniz Samsung'un ücretsiz "Watch Face Studio"
programında yeni 450x450 proje açıp "Build" tuşuyla doğrudan imzalı APK üretebilirsiniz.
