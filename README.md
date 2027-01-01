# ⚽ Gol! Futbol

**Minecraft Java için gerçek futbol modu.** Tek komutla stat kurulur, maç başlar. Botlara karşı ya da arkadaşlarınla karşılıklı oynarsın.

### 📥 [MODU İNDİR](https://github.com/clipmonster/gol-futbol/releases/latest)

| Sürüm | Gereken | Dil |
|---|---|---|
| Minecraft **Java 26.4** | **Fabric** + **Fabric API** | Türkçe, İngilizce |

<p>
<img src="resimler/stat.jpg" width="24%" alt="Stat">
<img src="resimler/kaleci.jpg" width="24%" alt="Uçan kaleci">
<img src="resimler/penalti.jpg" width="24%" alt="Penaltı">
<img src="resimler/tac.jpg" width="24%" alt="Taç atışı">
</p>

🎬 [Videosunu izle](https://youtube.com/shorts/GycZk2clTtc)

## ✨ Neler var?
- Tribünleri dolu stat, dalgalanan kale ağı
- Uçan, topu tutan ve çelen kaleciler
- Kayarak müdahale, faul ve penaltı
- Korner, taç ve aut
- Şut gücü, falso, pas, orta ve kafa vuruşu
- Gol tekrarı, skor tabelası ve küçük harita
- Formalar, seyirci ve maç sesleri
- 2,5 dakikalık iki devre

## 🔧 Nasıl kurulur?
1. [Fabric](https://fabricmc.net/use/installer/)'i Minecraft **26.4** için kur.
2. [Fabric API](https://www.curseforge.com/minecraft/mc-mods/fabric-api)'nin 26.4 sürümünü indir.
3. [Bu modu indir](https://github.com/clipmonster/gol-futbol/releases/latest) (`gol-futbol-1.0.1.jar`).
4. İki dosyayı da `mods` klasörüne at. Klasörü açmak için: Windows + R, sonra `%appdata%\.minecraft\mods`
5. Oyunu Fabric ile aç, dünyana gir ve `/futbol mac` yaz.

> ⚠️ Stat, kurulduğu yerdeki blokların yerine geçer. Geniş ve boş bir yer seç. `/futbol geri` eski yeri geri getirir.

## ⌨️ Komutlar

**Maç**

| Komut | Ne yapar? |
|---|---|
| `/futbol mac` | Maçı başlatır, boş yerlere bot koyar. Yakında saha yoksa stadı da kurar |
| `/futbol mac kolay` | Kolay botlar |
| `/futbol mac normal` | Normal botlar |
| `/futbol mac zor` | Zor botlar |
| `/futbol mac arkadas` | Sadece oyuncular oynar, yalnız kaleciler bottur |
| `/futbol mac botsuz` | Hiç bot olmaz |
| `/futbol bitir` | Maçı bitirir |

**Takım**

| Komut | Ne yapar? |
|---|---|
| `/futbol takim kirmizi` | Kırmızı takıma geçersin |
| `/futbol takim mavi` | Mavi takıma geçersin |

**Stat ve saha**

| Komut | Ne yapar? |
|---|---|
| `/futbol stat` | Stat kurar (6'ya 6) |
| `/futbol stat kucuk` | Küçük stat (4'e 4) |
| `/futbol stat buyuk` | Büyük stat (8'e 8) |
| `/futbol saha` | Tribünsüz saha kurar, `kucuk` ve `buyuk` burada da olur |
| `/futbol geri` | Son kurulanı kaldırır, eski yeri geri getirir |
| `/futbol top` | Önüne bir top koyar |

Takım seçmeyi herkes yazabilir. Diğer komutlar için op ya da hile izni gerekir.

## 🎮 Tuşlar

| Tuş | Ne yapar? |
|---|---|
| Sol tık, basılı tut | Şut. Ne kadar tutarsan o kadar sert |
| Sağ tık | Pas |
| Sağ tık, basılı tut | Orta |
| Bırakırken A ya da D | Falso |
| Top havadayken sol tık | Kafa vuruşu |
| R | Kayarak müdahale. Rakibe çarparsan faul! |
| Eğil + sağ tık | Topu eline al (maç dışında) |

Topa vurmak için elin boş olmalı.

## 👥 Arkadaşlarla nasıl oynanır?
1. Mod **hem sunucuda hem her oyuncunun bilgisayarında** olmalı.
2. Herkes takımını seçer: `/futbol takim kirmizi` ya da `/futbol takim mavi`
3. Op olan kişi `/futbol mac arkadas` ya da `/futbol mac botsuz` yazar. En az 2 oyuncu gerekir.

## ❓ Sık sorulanlar
**Bedrock'ta çalışır mı?** Bu sürüm Java için. Bedrock sürümü [burada](https://github.com/clipmonster/gol-futbol-bedrock).

**Voleybol da var mı?** Evet, [burada](https://github.com/clipmonster/smac-voleybol).

**Başka Minecraft sürümünde çalışır mı?** Şimdilik sadece 26.4.

**Forge ya da Paper'da çalışır mı?** Hayır, Fabric gerekir.

**Hata buldum, nereye yazayım?** [Buraya](https://github.com/clipmonster/gol-futbol/issues) yaz ya da videonun altına yorum bırak.

---

## 🇬🇧 English
Real football for **Minecraft Java 26.4** (Fabric + Fabric API). [Download](https://github.com/clipmonster/gol-futbol/releases/latest), put the jar in your `mods` folder and type `/futbol mac`.

- `/futbol stat` builds a stadium, `/futbol geri` removes it
- `/futbol mac kolay|normal|zor` match with easy, normal or hard bots
- `/futbol mac arkadas` friends only, keepers are bots. `/futbol mac botsuz` no bots
- `/futbol takim kirmizi|mavi` join red or blue
- Hold left click: shoot. Right click: pass, hold for a lob. R: slide tackle

The server and every player need the mod.

---
Clipmonster: [YouTube](https://www.youtube.com/@Shortix69) · [Instagram](https://www.instagram.com/clipmonster.whatif/) · [TikTok](https://www.tiktok.com/@clipmonster.whatif)

Yapay zekâ yardımıyla yapıldı. © 2027 Clipmonster, tüm hakları saklıdır ([lisans](LICENSE)).
