# A/B notu: taze alt oturum vs kalıcı alt oturum

Odada her persona her turda ayrı bir alt ajan olarak çağrılır. Bu not, iki çağrı stratejisini aynı konu ve aynı konuşmacılarla karşılaştıran tek değişkenli denemenin ölçüm özetidir. (Denemenin konu adı ve dökümleri kişisel olduğundan burada paylaşılmaz; yöntem ve sayılar aynen korunmuştur.)

Yöntem: 4 konuşmacı, 3 tur (TEZ → İTİRAZ → SON SÖZ), boş persona hafızası, aynı model. İki yol:

- **A — taze çağrı:** her çağrıda yeni alt oturum; prompt'a odanın son 12 mesajı kelimesi kelimesine eklenir.
- **B — kalıcı oturum:** persona başına tek alt oturum; 2. ve 3. tur aynı oturumda devam eder.

| Ölçüt | A — taze çağrı | B — kalıcı oturum |
|---|---|---|
| Duvar süresi | 70.9 sn | 56.7 sn |
| Input token (oturum toplamı) | 71.068 | 29.750 |
| Output token | 6.501 | 5.646 |
| Cache-read | 186.752 | 141.952 |
| Yaklaşık maliyet | $0.0304 | $0.0167 |
| Başka persona adı geçen cevap | 11/12 | 10/12 |
| Kendi pozisyonunu değiştirme/geri çekme | 4/12 | 5/12 |
| Aynı testi tekrar etme | yok | yok |

## Ne görünüyor

- Her iki yolda da sohbet hissi oluştu: cevapların neredeyse tamamı başka birini adıyla anıyor, kimse aynı testi ikinci kez önermiyor.
- **A** disiplinli bir "son 12 mesaj" penceresi tutar; her cevap taze bağlamla gelir ama her çağrı persona sistem promptunu yeniden işler — input ve cache maliyeti belirgin yüksek.
- **B** daha ucuz ve hızlı; persona kendi önceki cevabını tam hatırlar, self-düzeltme daha görünür. Riski: kalıcı oturum bir araç adımında takılıp yarım cevap döndürebiliyor (denemede bir kez görüldü).

## Karar

**A varsayılan.** B'nin tek gerçek avantajı maliyet/hız ve tam hatırlama; tek gerçek riski yarım kalan cevap. B belirgin biçimde daha iyi çıkarsa moderatörün A3 çağrısı kalıcı oturuma çevrilir.
