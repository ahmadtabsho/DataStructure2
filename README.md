# Ride-Sharing Simulation with a Heap

A C++ simulation of *İyilik Yolum* ("My Path of Kindness"), a fictional app in which volunteer drivers pick up people who need a ride, such as elderly, ill, disabled or pregnant passengers. Passengers are served by priority using a hand-written **max heap**.

Coursework for **Data Structures** (Assignment 2), Computer Engineering, Harran University, Spring 2021–2022.

## What it does

- Loads a 25×25 city map with stations such as hospitals, pharmacies, schools and markets.
- Moves a car along its route one cell at a time.
- Picks up waiting passengers, up to 4 at once, with higher priority scores first.
- Drops passengers at their destinations and writes a log to `hedef<N>.txt` and `sonuc<N>.txt`.

## Current scope

The assignment asks for shortest-route planning for several drivers. This version does not include a shortest-path algorithm: it simulates the **first car on a predefined route**, and shows the pickup, priority and drop-off logic.

## Files

The source is in `200504072_Ahmed_Tabso_Odev2/`.

| File | Purpose |
|------|---------|
| `main.cpp` | Loads the map and runs the simulation |
| `Car.h/.cpp` | Car movement, pickup and drop-off |
| `StationAndNeedHelpHuman.h/.cpp` | Stations and passengers |
| `MaxHeap.h/.cpp`, `List.h/.cpp`, `Node.h` | Data structures |
| `veri_yapilari_odev2/` | Assignment brief (Turkish PDF) and map |

## Build

```bash
cd 200504072_Ahmed_Tabso_Odev2
cp veri_yapilari_odev2/harita.txt .
g++ main.cpp -o rides
./rides
```

## Known issue

The map has 25 rows and columns, but `MAX_ROWS` and `MAX_COLUMNS` are set to 24 and also used as the array size. This out-of-bounds access crashes the program with GCC on Linux.
