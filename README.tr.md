# Crew — yapay zekâ fikir odası

🇬🇧 [English README](README.md)

Tek moderatör ve 13 persona ajanından oluşan, OpenCode üzerinde çalışan bir "fikir odası": bir konu yazarsın, personalar sırayla ve birbirine itiraz ederek 3 tur tartışır, karar taslağı çıkarır. Prompt tabanlıdır; kod içermez.

**English TL;DR:** Crew is a prompt-only "idea room" for [OpenCode](https://opencode.ai): a moderator agent orchestrates 13 persona agents (a critic, a motivator, an idea machine, a memory persona called İkiz, plus free-role characters like Jobs, Feynman, Munger, Rams, Watts and Sokrates) through a 3-turn structured debate (thesis → objection → final word) and writes the transcript and session decisions to files. The room speaks Turkish; persona files are self-contained prompts you can adapt.

## Ne bu, ne değil?

**Bu:** çalışan bir oda düzeni. Moderatör; konuşmacı sırasını, tur fazlarını, oda kaydını (`channels/`), persona hafızasını (`memory/`) ve oturum kararlarını yönetir. Personalar yalnız konuşur, dosya yazmaz.

**Bu değil:** bir kütüphane veya ürün. Kod yok; çıktısı, dosyalara yazılan sohbet kayıtlarıdır. Kart görünümü OpenChamber arayüzünü hedefler; standart OpenCode'da cevaplar düz markdown gelir.

## Nasıl çalışır?

- Her tur üç faza bölünür: **TEZ** (ilk pozisyon), **İTİRAZ** (öncekine adıyla itiraz/geliştirme), **SON SÖZ** (tek cümlelik pozisyon).
- Konuşmacılar tek tek çağrılır; her persona **taze bir alt oturumda** konuşur, prompt'una odanın son 12 mesajı kelimesi kelimesine eklenir.
- Her cevap en az bir önceki konuşmacıya adıyla atıf yapmak zorundadır; aynı testi iki kez önermek yasak.
- Persona cevaplarının sonunda `DURUŞ: <pozisyon> | EMİNİLİK: <yüksek|orta|düşük>` satırı olur; `HAFIZA:` satırı varsa moderatör bunu o persona'nın hafıza dosyasına tarihli madde olarak yazar.
- İkiz (çekirdek) kullanıcının geçmişini hatırlatır: hafızada kayıt yoksa **uydurmadan** "Bu konuda kaydım yok" der.
- Oturum `bitir` ile kapanır; moderatör kararları `memory/oda.md`'ye yazar ve second-brain'e yazılmaya değer maddeleri "Özümse?" listesi olarak onaya sunar (onaysız hiçbir hafıza aracına yazmaz).

## Kurulum

1. Bu depoyu klonla.
2. Klasörü OpenCode'da aç — proje ajanları `.opencode/agents/` altında otomatik yüklenir; varsayılan ajan `moderator`'dur.
3. Model: persona dosyalarındaki `model:` satırları ve moderatörün çağrıları tek bir model adına bağlıdır. Kendi erişebildiğin bir modelle değiştir (hepsi aynı olsun).
4. (Opsiyonel) İkiz'in derin hafızası için second-brain MCP kuruluysa onu kullanır; kurulu değilse `memory/ikiz.md` yerel dosyasıyla çalışır.
5. (Opsiyonel) OpenChamber kullanıyorsan persona cevapları kart olarak düşer; kullanmıyorsan moderatör otomatik düz markdown'a döner.

Hepsi bu. `channels/` ve `memory/` boş gelir; ilk konuyla birlikte oluşur.

## Kullanım

| Yazdığın | Ne olur |
|---|---|
| (düz bir konu) | Yeni oturum: moderatör konuyu seçilen 3-4 çekirdeğe dağıtır |
| `@hepsi` | 5 çekirdek sırayla: Eleştirmen, Motivasyon, Fikirci, Jobs, İkiz |
| `@fikirci`, `@munger`, ... | Yalnız o persona, tek çağrı |
| `devam` | Sonraki tur |
| `bitir` / `özet` | Oturum kapanır; kararlar `memory/oda.md`'ye yazılır, "Özümse?" listesi gelir |
| `1`, `1,3`, `hepsini özümse` | Onayladığın maddeler hafıza aracına kaydedilir |
| `hayır` / `özümseme` | Hiçbir şey kaydedilmez |

Kadro: **çekirdek 5** (Eleştirmen, Motivasyon, Fikirci, Jobs, İkiz) + **yedek 8** (Esprici, Feynman, Munger, Rams, Watts, Sokrates, Pragmatist, Tarihçi). Rolleri, tonları ve renkleri `team.md`'de tablo halinde dökümlenir; Esprici çekirdek değildir, yalnız `@esprici` ile veya tur başına tek yedek misafir olarak çağrılır.

## Dosya düzeni

```
AGENTS.md                      oda kuralları (önce bunu oku)
team.md                        kadro defteri: 13 persona, alias'lar, kaynaklar
opencode.json                  varsayılan ajan: moderator
.opencode/agents/moderator.md  moderatörün tam protokolü
.opencode/agents/*.md          13 persona tanımı (kaynak+lisans yorumu her dosyanın başında)
channels/                      oda kayıtları: konu başına YYYY-MM-DD-<slug>.md (depoya girmez)
memory/                        persona başına hafıza + oda.md seans kararları (depoya girmez)
examples/                      örnek oda turu ve örnek hafıza dosyası
docs/ab-test-notu.md           taze vs kalıcı alt oturum ölçümü
```

## Örnek

`examples/ornek-oda-turu.md`, kendi kullanım biçimimi fikir vermesi için eklediğim temizlenmiş bir oturum: format ve tur fazları gerçek odanın aynısı, konusu kurgusaldır, kişisel konu ve kayıtlar ayıklanmıştır. `examples/ornek-hafiza-elestirmen.md` ise `memory/<ajan>.md` dosyalarının biçimini gösterir.

Gerçek oda kayıtlarınız (kendi fikirleriniz, oturum kararlarınız, İkiz'in gözlemleri) `channels/` ve `memory/` altında kalır; `.gitignore` bu iki klasörü depoya almaz.

## Ölçüm: taze mi, kalıcı mı?

Personaları her turda taze alt oturumda mı, kalıcı oturumda mı çağırmak iyi? Aynı konuda tek değişkenli A/B denemesi yaptık; süre, token, maliyet ve sohbet-hissi ölçümleri `docs/ab-test-notu.md`'de. Kısa sonuç: taze çağrı varsayılan; kalıcı oturum ~%45 daha ucuz ama yarım cevap riski taşıyor.

## AI ajanları için

Bu depoyu bir ajan olarak okuyorsan sıra şu:

1. `AGENTS.md` — oda kuralları ve personaların uyması gereken sözleşme.
2. `.opencode/agents/moderator.md` — orkestrasyon protokolünün tamamı (durum dosyası biçimi, çağrı şablonu, mesaj sınıflandırma).
3. `.opencode/agents/<persona>.md` — ilgilendiğin persona'nın kimlik, ses ve çıktı sözleşmesi.
4. `examples/ornek-oda-turu.md` — biçim, iş başında.

Kurallar çelişirse daha yakın dosya geçerlidir: persona dosyası > `AGENTS.md` > bu README.

## Kaynaklar

Persona dosyaları sıfırdan yazılmadı; başındaki `<!-- Kaynak: ... -->` yorumunda her birinin dayanağı tek tek yazar:

- [jacob-bd/the-ai-counsel](https://github.com/jacob-bd/the-ai-counsel) — `backend/personas.py` (MIT): Eleştirmen, Motivasyon, Fikirci, Pragmatist, Tarihçi ve İkiz'in karşı-görüş deseni.
- [alchaincyf/steve-jobs-skill](https://github.com/alchaincyf/steve-jobs-skill) (MIT): Jobs.
- [0xNyk/council-of-high-intelligence](https://github.com/0xNyk/council-of-high-intelligence) — `agents/council-*.md` (MIT): Feynman, Munger, Rams, Watts, Sokrates.
- [f/prompts.chat](https://github.com/f/prompts.chat) "Motivational Coach" (CC0): Motivasyon'un ilk iskeleti.

Gerçek kişiler (Jobs, Feynman, Munger, Rams, Watts, Sokrates) serbest roldür — "o olsaydı ne derdi" temsilleridir; uydurma söz gerçek alıntı diye sunulmaz.

## Dürüst notlar

- Oda Türkçe konuşur. Persona dosyalarını başka bir dile çevirmek mümkün ama ses kuralları Türkçe ritmine göre yazıldı.
- Bu, ölçülmemiş bir "felsefe" değil, ölçülmüş bir düzen: çağrı stratejisi A/B ile seçildi, ama oda kalitesinin başlangıç projelerine üstünlüğü gibi iddialar test edilmedi.
- second-brain olmadan da çalışır; İkiz o zaman yalnız `memory/ikiz.md`'e bakar ve bilgisi o dosyanın büyümesiyle sınırlıdır.
- Model adları bu yazının tarihteki kurulumuna aittir; kendi kurulumunda tek satırla değiştirilir.

## Lisans

[MIT](LICENSE). Persona dosyalarındaki kaynak yorumlarına ve yukarıdaki atıflara dokunmadan yeniden kullanabilirsin.
