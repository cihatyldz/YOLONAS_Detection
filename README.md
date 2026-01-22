# 🎯 YOLO-NAS Object Detection

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Super Gradients](https://img.shields.io/badge/Super--Gradients-3.2.1-green.svg)](https://github.com/Deci-AI/super-gradients)

YOLO-NAS modelini kullanarak görüntü ve video üzerinde gerçek zamanlı nesne tespiti yapan Google Colab notebook'u.

## 📋 İçindekiler

- [Özellikler](#-özellikler)
- [Model Bilgileri](#-model-bilgileri)
- [Kurulum](#-kurulum)
- [Kullanım](#-kullanım)
- [Sonuçlar](#-sonuçlar)
- [Lisans](#-lisans)

## ✨ Özellikler

- **YOLO-NAS-L** modeli ile yüksek doğrulukta nesne tespiti
- **COCO** veri seti üzerinde eğitilmiş hazır ağırlıklar
- URL üzerinden görüntü inference
- Yerel dosyalardan görüntü inference
- Video üzerinde nesne tespiti ve işleme
- Model mimarisi görselleştirme
- Google Colab GPU desteği

## 🧠 Model Bilgileri

| Parametre | Değer |
|-----------|-------|
| Model | YOLO-NAS-L |
| Framework | Super-Gradients |
| Pretrained Weights | COCO |
| Input Size | 640 x 640 |
| Confidence Threshold | 0.25 |

### Model Mimarisi

YOLO-NAS (Neural Architecture Search), Deci AI tarafından geliştirilen ve otomatik mimari arama teknikleri kullanılarak optimize edilmiş bir nesne tespit modelidir. Temel bileşenleri:

- **NStageBackbone**: Özellik çıkarımı için çok aşamalı backbone
- **YoloNASStem**: Giriş işleme katmanı
- **QARepVGGBlock**: Kuantizasyona duyarlı yeniden parametrize edilmiş bloklar
- **YoloNASCSPLayer**: Cross-Stage Partial bağlantıları

## 🚀 Kurulum

### Gereksinimler

```bash
# Temel paketler
pip install super-gradients==3.2.1
pip install imutils
pip install roboflow
pip install pytube --upgrade
pip install torchinfo
```

### Google Colab'da Çalıştırma

1. Notebook'u Colab'da açın
2. **Runtime > Change runtime type > GPU** seçin
3. Tüm hücreleri sırasıyla çalıştırın

> ⚠️ **Önemli:** Script'i çalıştırmadan önce Runtime olarak GPU seçtiğinizden emin olun.

## 📖 Kullanım

### Model Yükleme

```python
from super_gradients.training import models

# YOLO-NAS-L modelini COCO ağırlıkları ile yükle
yolo_nas_l = models.get("yolo_nas_l", pretrained_weights="coco")
```

### Görüntü Üzerinde Inference

#### URL'den Görüntü

```python
url = "https://example.com/image.jpg"
yolo_nas_l.predict(url, conf=0.25).show()
```

#### Yerel Dosyadan Görüntü

```python
image_path = '/content/image1.jpg'
yolo_nas_l.predict(image_path, conf=0.25).show()
```

### Video Üzerinde Inference

```python
import os
from IPython.display import HTML
from base64 import b64encode

# Video inference
input_video = '/content/input_video.mp4'
output_video = '/content/detections.mp4'

yolo_nas_l.predict(input_video, conf=0.25).save(output_video)

# Video sıkıştırma (isteğe bağlı)
compressed_path = "/content/result_compressed.mp4"
os.system(f"ffmpeg -i {output_video} -vcodec libx264 {compressed_path}")
```

### Model Mimarisi Görüntüleme

```python
from torchinfo import summary

summary(model=yolo_nas_l,
        input_size=(16, 3, 640, 640),
        col_names=["input_size", "output_size", "num_params", "trainable"],
        col_width=20,
        row_settings=["var_names"])
```

## 📊 Sonuçlar

### Tespit Edilen Nesne Sınıfları (COCO)

Model, 80 farklı nesne sınıfını tespit edebilir:

- **Kişiler:** person
- **Araçlar:** car, bus, truck, motorcycle, bicycle
- **Hayvanlar:** dog, cat, bird, horse, cow, sheep
- **Ev Eşyaları:** chair, couch, bed, dining table, tv
- **Elektronik:** laptop, cell phone, keyboard, mouse
- **Ve daha fazlası...**

### Örnek Çıktılar

| Senaryo | Tespit Edilen Nesneler |
|---------|------------------------|
| İç Mekan | person, tv, chair, couch, bottle, cup |
| Sokak | person, bus, traffic light, handbag, backpack |
| Trafik | car, traffic light, person, truck |

## 📁 Proje Yapısı

```
YOLO-NAS-Object-Detection/
├── YOLO_NAS_Object_Detection.ipynb  # Ana notebook
├── README.md                         # Bu dosya
└── examples/                         # Örnek görüntüler (isteğe bağlı)
    ├── image1.jpg
    └── output/
```

## 🔧 Yapılandırma Seçenekleri

| Parametre | Açıklama | Varsayılan |
|-----------|----------|------------|
| `conf` | Güven eşiği | 0.25 |
| `pretrained_weights` | Ağırlık seti | "coco" |
| `fuse_model` | Model katmanlarını birleştir | True |

## 📚 Kaynaklar

- [Super-Gradients GitHub](https://github.com/Deci-AI/super-gradients)
- [YOLO-NAS Paper](https://arxiv.org/abs/2305.01058)
- [Deci AI](https://deci.ai/)
- [COCO Dataset](https://cocodataset.org/)

## 🤝 Katkıda Bulunma

Katkılarınızı bekliyoruz! Lütfen bir pull request göndermeden önce:

1. Projeyi fork edin
2. Feature branch oluşturun (`git checkout -b feature/amazing-feature`)
3. Değişikliklerinizi commit edin (`git commit -m 'Add amazing feature'`)
4. Branch'i push edin (`git push origin feature/amazing-feature`)
5. Pull Request açın

## 📄 Lisans

Bu proje MIT Lisansı altında lisanslanmıştır. Detaylar için [LICENSE](LICENSE) dosyasına bakın.

## 📬 İletişim

Sorularınız veya önerileriniz için issue açabilirsiniz.

---

⭐ Bu projeyi beğendiyseniz yıldız vermeyi unutmayın!
