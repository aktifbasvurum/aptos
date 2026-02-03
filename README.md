# Termux ile Android'de Unmineable Aptos Mining

Bu repo, Android telefonunda Termux kullanarak Unmineable üzerinden APT (Aptos) proxy mining yapmanı sağlar.

**UYARI – OKU LÜTFEN**
- Telefon mining çok verimsiz (günde 0.0001 APT bile zor)
- Telefon çok ısınır, batarya çabuk biter, cihaz zarar görebilir
- Uzun süre çalıştırma, telefonunu yakma!
- Sadece deneme amaçlıdır, kar bekleme

### Gereksinimler
- Termux (F-Droid'dan indir – Play Store'daki eski kalır)
- Unmineable hesabı + APT cüzdan adresin (unmineable.com'da oluştur)

### Adım Adım Kurulum (Termux'ta sırayla yaz)

1. Termux'u aç ve şu komutları gir (her satırı tek tek yaz, enter'a bas):

```bash
pkg update -y && pkg upgrade -y
pkg install wget git proot -y
termux-setup-storage
termux-wake-lock   # ekran açık kalsın diye
