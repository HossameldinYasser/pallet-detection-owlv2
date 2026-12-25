# Detecting wrapped pallets with OWLv2

A small experiment: can an open-vocabulary detector find pallets wrapped in stretch film?

## Main findings
- OWLv2 does find wrapped pallets (79% recall), but out of the box it draws far too many boxes on film and cartons (18% precision).
- Removing the "plastic film" prompt cut false alarms from 51 to 17 with no pallets lost. The model recognises a wrapped pallet by its wooden base, not the film.
- A simple rule on how boxes are nested (group vs. part of the same pallet) raised precision to 50%.
- On 4 unseen images, recall held up, but precision dropped (background pallets on shelves).

| Experiment | Wrapped recall | Wrapped precision | False alarms |
|---|---|---|---|
| Baseline | 79% | 18% | 51 |
| No film prompt | 79% | 39% | 17 |
| No film prompt + group rule | 79% | 50% | 11 |

![results](results_chart.png)

## How to run
Open `pallet_detection_owlv2.ipynb` in Google Colab (GPU runtime), upload a folder `pallet_test/` with `normal/`, `wrapped/` and `labels.csv`, and run the cells in order.

## Limitations
16 images, scored by eye; rules were designed on the same images they were tested on.
