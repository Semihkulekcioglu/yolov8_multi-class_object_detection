[English](README.md) | [Türkçe](README.tr.md)

# YOLOv8 Nesne Tespiti Projesi

Bu proje, YOLOv8 modelini kullanarak gerçek zamanlı nesne tespiti yapan bir Python uygulamasıdır. OpenCV ve ONNX Runtime kullanılarak geliştirilmiştir.

## Özellikler

- Görüntü ve video dosyalarından nesne tespiti
- Webcam üzerinden gerçek zamanlı nesne tespiti
- COCO veri seti üzerinde eğitilmiş YOLOv8n modeli desteği
- Özelleştirilebilir güven eşiği
- Tespit edilen nesneler için sınıf etiketi ve güven skoru gösterimi

## Gereksinimler

```bash
pip install -r requirements.txt
```

## Kullanım

Program aşağıdaki parametrelerle çalıştırılabilir:

```bash
python detection.py --source [KAYNAK] --names [SINIF_ISIMLERI] --model [MODEL] --tresh [ESIK_DEGERI] --thickness [CIZGI_KALINLIGI]
```

### Parametreler

- `--source`: Görüntü/video dosyası yolu veya webcam için "0" (varsayılan: "data/videos/road.mp4")
- `--names`: Sınıf isimlerinin bulunduğu dosya (varsayılan: "data/class.names")
- `--model`: ONNX model dosyası (varsayılan: "yolov8n.onnx")
- `--tresh`: Güven eşiği (varsayılan: 0.25)
- `--thickness`: Sınırlayıcı kutu çizgi kalınlığı (varsayılan: 2)

### Örnek Kullanım

```bash
# Video dosyası ile kullanım
python detection.py --source data/videos/road.mp4

# Webcam ile kullanım
python detection.py --source 0

# Görüntü dosyası ile kullanım
python detection.py --source data/images/horses.jpg
```

## Proje Yapısı

```
├── data/
│   ├── class.names        # COCO veri seti sınıf isimleri
│   ├── images/           # Örnek görüntü dosyaları
│   └── videos/           # Örnek video dosyaları
├── detection.py          # Ana program
├── requirements.txt      # Gerekli Python paketleri
└── yolov8n.onnx         # YOLOv8 nano model
```

## Lisans

Bu proje MIT lisansı altında lisanslanmıştır. Detaylar için [LICENSE](LICENSE) dosyasına bakınız.
