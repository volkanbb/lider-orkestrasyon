# lider-orkestrasyon

Claude Code için orkestrasyon skill'i. Büyük, çok parçalı yazılım işlerinde:

- **Lider:** hesabın planındaki en üst model. Yalnızca ek kullanım kredisiyle çalışan
  modeller (ör. Fable 5) hiçbir rolde seçilmez.
- Lider planlar, sözleşmeleri ve ortak dosyaları (bağımlılıklar, giriş noktaları, taslaklar) işçilerden
  önce kendisi kurar.
- Bağımsız görevler Haiku/Sonnet işçilerine paralel dağıtılır; işçiler yalnızca kendi dosyalarına yazar.
- Lider çıktıyı okur, derler, test eder ve uygulamayı gerçekten çalıştırarak uçtan uca doğrular.
- Başarısız görev bir üst modele, gerekirse lidere yükseltilir.

Skill metni: [`skills/lider-orkestrasyon/SKILL.md`](skills/lider-orkestrasyon/SKILL.md)

## Kurulum

Kişisel skill olarak (tüm projelerde):

```bash
mkdir -p ~/.claude/skills/lider-orkestrasyon
cp skills/lider-orkestrasyon/SKILL.md ~/.claude/skills/lider-orkestrasyon/
```

Yalnızca bir projede: aynı dosyayı projenin `.claude/skills/lider-orkestrasyon/` klasörüne koy.

Kullanım: Claude Code'da `/lider-orkestrasyon` yaz ya da büyük bir işi "orkestra et / planla" diye iste.
