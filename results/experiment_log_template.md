# Dziennik eksperymentów

Skopiuj ten plik do `results/experiment_log.md`. Dopisuj jeden wpis na każdy eksperyment, którego wynik raportujesz. W Zadaniach 2 do 4 wpisy dotyczą wyłącznie validation.

## Wpis: CNN Baseline

- Data: 14.11.2026
- Zadanie: 2
- Poziom (A, B albo C): A
- Cel albo hipoteza: Uzyskanie bazowego wyniku klasyfikacji hieroglifów przy użyciu prostej konwolucyjnej sieci neuronowej trenowanej od podstaw. Wynik będzie punktem odniesienia dla modeli wykorzystujących transfer learning.
- Reprezentacja i preprocessing:
  - Obrazy wejściowe RGB.
  - Przycięcie obrazu na podstawie bounding boxów z pliku `_annotations.csv`, z niewielkim marginesem.
  - Zmiana rozmiaru do 64 × 64 px z zachowaniem proporcji obrazu.
  - Konwersja do tensora PyTorch.
  - Normalizacja wartości pikseli do zakresu [-1, 1].
- Model i hiperparametry:
  - CNN z trzema blokami konwolucyjnymi.
  - Liczba kanałów odpowiednio 16, 32, 64 w kolejnych blokach.
  - W każdym bloku: konwolucja 3 × 3, ReLU i MaxPooling 2 × 2.
  - Adaptive Average Pooling do rozmiaru 1 × 1.
  - Klasyfikator: Flatten, Dropout (0.3), Linear.
  - Funkcja straty: CrossEntropyLoss.
  - Optymalizator: Adam.
  - Learning rate: 0.001.
  - Batch size: 32.
  - Liczba epok: 20
- Co jest zamrożone, a co trenowane: Wszystkie warstwy modelu są trenowane od początku. Nie wykorzystano wag wstępnie wytrenowanych.
- Sposób wyboru hiperparametrów: Ocena wyników na zbiorze validation po każdej epoce. Wybór epoki na podstawie macro F1.
- Seed: 42.
- Wynik na validation (metryka główna i pomocnicze): Macro F1-score: 0.8946, Accuracy: 0.8946, Macro precision: 0.9115, Macro recall: 0.9000
- Koszt (czas, sprzęt, pamięć): Trening na CPU; Czas treningu z walidacją: 405.28 s
- Pliki z wynikami w `results/`: 
    - `validation/cnn_baseline_classification_report.csv` - szczegółowy raport metryk dla poszczególnych klas
    - `validation/cnn_baseline_metrics.csv` - metryki na validation
    - `validation/cnn_baseline_predictions.csv` - prawdziwa oraz przewidziana klasa
- Wnioski: Uzyskane wyniki wskazują, że model CNN osiąga dobre rezultaty w klasyfikacji hieroglifów na zbiorze walidacyjnym. Wysoka wartość Macro F1-score oraz zbliżone wartości Macro Precision i Macro Recall świadczą o dobrym balansie między poprawnością predykcji a rozpoznawaniem poszczególnych klas. Model poprawnie klasyfikuje większość hieroglifów, jednak nadal występują pomyłki między wizualnie podobnymi klasami, m.in. Boy i Man, Mascot i Divide oraz Fish i Nile_Fish. Jednym z możliwych ograniczeń jest niewielka rozdzielczość obrazów oraz stosunkowo prosta architektura, które mogą utrudniać rozpoznawanie drobnych szczegółów. Podsumowując, model stanowi dobrą konfigurację bazową do dalszych eksperymentów. W kolejnej części projektu zastosowany zostanie transfer learning, aby sprawdzić, czy bardziej zaawansowana architektura i wcześniej wyuczone reprezentacje pozwolą poprawić skuteczność klasyfikacji.

## Wpis: ResNet18 (Pretrained)

- Data: 12.12.2026
- Zadanie: 3
- Poziom (A, B albo C): B
- Cel albo hipoteza: Sprawdzenie, czy wykorzystanie architektury ResNet-18, wstępnie wytrenowanej na zbiorze ImageNet oraz z wyuczonymi na tym zbiorze danych reprezentacjami, pozwoli poprawić skuteczność klasyfikacji hieroglifów względem CNN Baseline, bez konieczności dostrajania całej sieci. 
- Reprezentacja i preprocessing:
  - Obrazy wejściowe RGB.
  - Przycięcie obrazu na podstawie bounding boxów z pliku `_annotations.csv`, z niewielkim marginesem.
  - Zmiana rozmiaru do 224 × 224 px, zgodnie ze standardowym rozmiarem wejściowym wykorzystanych wag ResNet-18.
  - Konwersja obrazu do tensora PyTorch i zmiana kolejności wymiarów na CHW (Channels, Height, Width).
  - Normalizacja z wykorzystaniem średnich i odchyleń standardowych dla kanałów RGB ImageNetu.
- Model i hiperparametry:
  - Architektura: ResNet-18.
  - Wagi początkowe: ImageNet-1K pretrained (ResNet18_Weights.IMAGENET1K_V1) - zamrożone.
  - Warstwa klasyfikacyjna: zastąpiona nową warstwą liniową z 95 wyjściami, odpowiadającymi liczbie klas symboli hieroglifów.
  - Funkcja straty: CrossEntropyLoss.
  - Optymalizator: Adam.
  - Learning rate: 0.001.
  - Batch size: 32.
  - Liczba epok: 20
- Co jest zamrożone, a co trenowane: Trenowana jest wyłącznie nowa warstwa klasyfikacyjna. Pozostałe parametry ResNet-18 są zamrożone.
- Sposób wyboru hiperparametrów (na validation albo walidacją krzyżową w obrębie train): Zgodny ze sposobem wyboru dla CNN Baseline, tj. ocena wyników na zbiorze validation po każdej epoce i wybór najlepszej na podstawie macro F1.
- Seed:  42.
- Wynik na validation (metryka główna i pomocnicze): Macro F1-score: 0.9784, Accuracy: 0.9769, Macro precision: 0.9830, Macro recall: 0.9819
- Koszt (czas, sprzęt, pamięć): 
  - Trening na GPU (NVIDIA L4).
  - Czas treningu z walidacją: 159.59 s.
  - Zaobserwowane zużycie RAM wynosiło około 4 GB.
- Pliki z wynikami w results/:
    - `validation/resnet18_pretrained_classification_report.csv` - szczegółowy raport metryk dla poszczególnych klas
    - `validation/resnet18_pretrained_metrics.csv` - metryki na validation
    - `validation/resnet18_pretrained_predictions.csv` - prawdziwa oraz przewidziana klasa
- Wnioski: ResNet-18 osiągnął bardzo wysoką skuteczność klasyfikacji, uzyskując Macro F1-score na poziomie 0.9784, w porównaniu z 0.8946 dla CNN Baseline. Poprawa była widoczna również we wszystkich metrykach pomocniczych. Model skutecznie rozpoznawał klasy, które sprawiały trudności modelowi bazowemu, a pozostałe pomyłki dotyczyły głównie symboli bardzo podobnych wizualnie, które są prawie nierozróżnialne dla ludzkiego obserwatora (Foot i Leg, Nile_Fish i Fish, Limit i Wall). Wyniki wskazują, że reprezentacje cech wyuczone podczas treningu na ImageNet dobrze sprawdzają się również w klasyfikacji hieroglifów. Co istotne, tak wysoką skuteczność uzyskano bez dostrajania bazowej architektury ResNet-18, trenując jedynie nową warstwę klasyfikacyjną. Kolejnym krokiem będzie sprawdzenie, czy fine-tuning wybranych warstw pozwoli jeszcze bardziej poprawić rozróżnianie podobnych klas, czy popełnione błędy wynikają wyłącznie z ograniczeń danych.