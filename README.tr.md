<p align="center">
  <img src="assets/banner.tr.svg" alt="CAD for Anything: mekanik parçaları her yapay zeka ve her CAD programıyla tasarlayın" width="100%">
</p>

<p align="center">
  <a href="README.md">English</a> · <b>Türkçe</b>
</p>

<p align="center">
  <a href="https://github.com/d0ukan/cad-for-anything/actions/workflows/ci.yml"><img src="https://github.com/d0ukan/cad-for-anything/actions/workflows/ci.yml/badge.svg" alt="ci"></a>
  <img src="https://img.shields.io/badge/s%C3%BCr%C3%BCm-v0.6.5-1d4f7a" alt="sürüm v0.6.5">
  <a href="LICENSE"><img src="https://img.shields.io/badge/lisans-MIT-green" alt="MIT lisansı"></a>
  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-555" alt="Windows, macOS, Linux">
</p>

<p align="center">
  <b>Mekanik parçanı herhangi bir yapay zeka ve CAD programıyla adım adım tasarla.</b><br>
  3D baskı · CNC · sac metal. Kurulum yok, hesap yok.
</p>

<p align="center">
  <img src="assets/demo.tr.gif" alt="Demo: bir duvar braketinin gereksinimleri, taslağı, 3D modeli, gerilme analizi ve teslimi" width="100%">
  <br><sub>Örnek: <a href="examples/MB001-wall-bracket/README.md">examples/MB001</a> duvar braketi. Analiz isteğe bağlıdır.</sub>
</p>

## 🚀 Hızlı başlangıç

1. **Use this template**'e tıkla ya da ZIP indir (Git gerekmez).
2. Klasörü veya repo linkini herhangi bir yapay zeka sohbetine ver ve de ki:
   *"Bununla bir parça tasarlamak istiyorum."*
3. Birkaç kısa soruyu cevapla. Yapay zeka yol gösterir, her adımı sen onaylarsın.

Kural dosyaları İngilizcedir; yapay zeka seninle Türkçe konuşabilir.

## ✨ Neler var

- 💬 **Sırayla kısa sorular.** Cevaplar `project/requirements.md`'ye yazılır.
- 🖨️ **İstersen önce 3D baskı prototip** (`P01`, `P02` …), sonra gerçek parça (`R01`).
- 🔍 **İki bağımsız kontrol:** çalışır mı, üretilebilir mi?
- 🚦 **Üç onay kapısı senin:** gereksinimler → tasarım → teslim dosyaları.
- 🧮 **İsteğe bağlı analiz:** elle hesap, FEA (dayanım) veya CFD (akış), sadece istersen.
- 🔒 **Kilitli teslim dosyaları:** adlar, revizyonlar ve parça listesi.
- 💸 **Düşük token:** yapay zeka başta üç kısa dosya okur, gerisini sadece gerekince açar.

## 🗺️ Nasıl çalışır

```mermaid
flowchart LR
    A([💬 Sorular]) --> G0{{G0 ✔}}
    G0 --> D[📐 Tasarım]
    D --> R[🔍 Kontroller]
    R -- düzelt --> D
    R --> G1{{G1 ✔}}
    G1 --> E[📦 Dışa aktar]
    E --> REL{{RELEASE ✔}}
    REL -- prototip olmadı --> D
    classDef gate fill:#ffcc4d,stroke:#b38600,color:#000
    class G0,G1,REL gate
```

Her şey **tek sohbette** olur. Yapay zeka kendi başına yeni sohbet açmaz,
sen istemeden commit yapmaz. Ayrıntılar: [AGENTS.md](AGENTS.md) · [ROLES.md](ROLES.md).

## 🔌 CAD programınla çalışır

| CAD programı | Yapay zeka nasıl yardım eder |
| :--- | :--- |
| Fusion · Inventor · SolidWorks · CATIA · Onshape · FreeCAD | 🔌 MCP sunucun varsa doğrudan modeller, yoksa 📝 adım adım anlatır |
| [CadQuery](https://github.com/CadQuery/cadquery) · [build123d](https://github.com/gumyr/build123d) · [OpenSCAD](https://openscad.org) · [JSCAD](https://github.com/jscad/OpenJSCAD.org) | 🐍 Modeli kod olarak yazar ve çalıştırır ([örnek](examples/MB001-wall-bracket/README.md)) |
| Diğer her şey | 📝 Adım adım anlatır; sen ekran görüntüsü veya dosya gönderirsin |

Daha fazlası: [CAD erişimi](rules/06-cad-access.md) · [analiz araçları](rules/07-analysis.md).

## 🛠️ Yardımcı araç (isteğe bağlı)

Python 3.10+, bağımlılık yok.

```
python scripts/cadctl.py next     # şimdi ne yapılacak
python scripts/cadctl.py status   # proje durumu
python scripts/cadctl.py check    # teslim dosyaları tamam mı?
python scripts/cadctl.py bom      # parça listesi ağaç olarak
```

## 📁 Dosyalar

| Yol | Ne |
| :--- | :--- |
| `AGENTS.md` | Buradan başla (yapay zeka için) |
| `ROLES.md` | Roller ve onay kapıları |
| `rules/` | Kimlikli kısa kurallar, sadece gerekince açılır |
| `project/` | Senin projen: gereksinimler, parça listesi, modeller, teslim dosyaları |
| `examples/` | Bitmiş bir örnek |
| `scripts/cadctl.py` | Yardımcı araç |

## 🤝 Katkı

[CONTRIBUTING.md](CONTRIBUTING.md) ve [CHANGELOG.md](CHANGELOG.md). MIT lisansı.
