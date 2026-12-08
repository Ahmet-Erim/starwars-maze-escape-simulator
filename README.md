# 🌌 Star Wars Maze Escape Simulator

![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?logo=python&logoColor=white)
![Pygame](https://img.shields.io/badge/Pygame-2.x-green)
![Algorithm](https://img.shields.io/badge/Algorithm-BFS-orange)

**[English](#english) · [Türkçe](#türkçe)**

---

## English

A Star Wars–themed maze game built with Pygame and object-oriented design. You play as Master Yoda or Luke Skywalker and try to reach the trophy, while villains chase you using **BFS shortest-path** algorithms, each with its own movement rules.

### Features

- **Character selection**: Master Yoda (3 hearts, supports half-hearts = 6 units) or Luke Skywalker (3 hearts).
- **Three villains with different pathfinding rules**:
  - **Darth Vader** ignores walls and comes straight at you.
  - **Kylo Ren** can jump 2 cells at a time.
  - **Stormtrooper** moves 1 cell at a time through open paths.
- After every move you make, each villain recomputes its shortest path to you and takes a step.
- Getting caught costs health, plays a sound and sends everyone back to their start positions.
- **Map loaded from a text file** (`harita.txt`), with doors, arrows and path traces drawn on screen.
- Falls back to simple shapes if image files are missing, and runs silently without a sound device.

### Concepts Practised

- Object-oriented design (characters share a base class and override movement)
- Breadth-first search (BFS) on a grid, with per-character move rules
- Game loop, event handling and rendering in Pygame

### Getting Started

```bash
cd "Project 1 - LAB2"
pip install pygame
python app.py
```

Controls: **arrow keys** to move. Reach the trophy to win; lose all hearts and it's game over.

More details, including the map format: [Project 1 - LAB2/README.md](Project%201%20-%20LAB2/README.md) (Turkish).

---

## Türkçe

Pygame ve nesne yönelimli tasarım ile geliştirilmiş, Star Wars temalı bir labirent oyunu. Master Yoda ya da Luke Skywalker olarak kupaya ulaşmaya çalışırsın; kötü karakterler ise her biri kendi hareket kurallarına sahip **BFS en kısa yol** algoritmalarıyla seni kovalar.

### Özellikler

- **Karakter seçimi**: Master Yoda (3 kalp, yarım kalp desteğiyle 6 birim) veya Luke Skywalker (3 kalp).
- **Farklı yol bulma kurallarına sahip üç kötü karakter**:
  - **Darth Vader** duvarları yok sayarak doğrudan sana gelir.
  - **Kylo Ren** tek hamlede 2 kare sıçrayabilir.
  - **Stormtrooper** açık yollarda birer kare ilerler.
- Her hamlenden sonra tüm kötü karakterler sana olan en kısa yolu yeniden hesaplar ve bir adım atar.
- Yakalanınca can kaybedilir, ses efekti çalar ve herkes başlangıç noktasına döner.
- **Harita metin dosyasından yüklenir** (`harita.txt`); kapılar, oklar ve yol izleri ekranda gösterilir.
- Görseller eksikse basit şekiller çizilir, ses cihazı yoksa oyun sessiz devam eder.

### Uygulanan Kavramlar

- Nesne yönelimli tasarım (karakterler ortak bir temel sınıftan türeyip hareketi kendine göre tanımlar)
- Izgara üzerinde, karaktere özel hareket kurallarıyla genişlik öncelikli arama (BFS)
- Pygame'de oyun döngüsü, olay yönetimi ve çizim

### Kurulum ve Çalıştırma

```bash
cd "Project 1 - LAB2"
pip install pygame
python app.py
```

Kontroller: Hareket için **yön tuşları**. Kupaya ulaşırsan kazanırsın, tüm kalpler biterse oyun biter.

Harita biçimi dahil ayrıntılı açıklama: [Project 1 - LAB2/README.md](Project%201%20-%20LAB2/README.md)
