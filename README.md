# opus-lider-orkestrasyon

Claude Code için orkestrasyon skill'i. Büyük, çok parçalı yazılım işlerinde:

- **Lider:** hesabın planındaki en üst model (bugün Opus). Yalnızca ek kullanım kredisiyle çalışan
  modeller (ör. Fable 5) hiçbir rolde seçilmez.
- Lider planlar, sözleşmeleri ve ortak dosyaları (bağımlılıklar, giriş noktaları, taslaklar) işçilerden
  önce kendisi kurar.
- Bağımsız görevler Haiku/Sonnet işçilerine paralel dağıtılır; işçiler yalnızca kendi dosyalarına yazar.
- Lider çıktıyı okur, derler, test eder ve uygulamayı gerçekten çalıştırarak uçtan uca doğrular.
- Başarısız görev bir üst modele, gerekirse lidere yükseltilir.

Skill metni: [`skills/opus-lider-orkestrasyon/SKILL.md`](skills/opus-lider-orkestrasyon/SKILL.md)

## Kurulum

Kişisel skill olarak (tüm projelerde):

```bash
mkdir -p ~/.claude/skills/opus-lider-orkestrasyon
cp skills/opus-lider-orkestrasyon/SKILL.md ~/.claude/skills/opus-lider-orkestrasyon/
```

Yalnızca bir projede: aynı dosyayı projenin `.claude/skills/opus-lider-orkestrasyon/` klasörüne koy.

Kullanım: Claude Code'da `/opus-lider-orkestrasyon` yaz ya da büyük bir işi "orkestra et / planla" diye iste.
