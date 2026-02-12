# Perbandingan Kinerja YOLOv8 dan RetinaNet untuk Deteksi Sampah Organik dan Anorganik

## Deskripsi
Proyek ini merupakan bagian dari penelitian skripsi yang bertujuan untuk membangun dan mengevaluasi sistem deteksi otomatis sampah organik dan anorganik berbasis *deep learning*. Penelitian ini membandingkan kinerja dua model *object detection*, yaitu YOLOv8 dan RetinaNet, guna menentukan model yang paling efektif dalam mendukung proses pemilahan sampah secara otomatis.

## Tujuan
- Mengembangkan sistem deteksi sampah berbasis deep learning.
- Membandingkan performa YOLOv8 dan RetinaNet.
- Menganalisis keunggulan dan keterbatasan masing-masing model.

## Model yang Digunakan
- YOLOv8 (Ultralytics)
- RetinaNet (TensorFlow & KerasCV)

## Dataset
Dataset yang digunakan merupakan dataset deteksi objek sampah dengan dua kelas utama: **Sampah Organik** dan **Sampah Anorganik**.

Link dataset:  
https://app.roboflow.com/projek-daffa/deteksi-sampah-organik-anorganik-u33at

## Metode Evaluasi
Evaluasi performa dilakukan menggunakan metrik:
- mAP (mean Average Precision)
- Precision
- Recall

