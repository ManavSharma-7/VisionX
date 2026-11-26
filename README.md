# VisionX — CPU-Only Eye-Gaze Cursor Control

Real-time, hands-free assistive cursor control built for standard commodity laptops—operating on a **2 MP stock webcam** and **CPU-only compute** without dedicated GPU acceleration or external eye-tracking hardware.

> **Recognition:** Presented at the **JK Science Congress (Dec 2024)** | National Finalist (Top 300 teams) at the **IISF 2025 S&T Hackathon (Dec 2025)**.

---

## Overview & Motivation

Most vision-based gaze trackers assume modern GPUs, high-resolution sensors, or controlled laboratory lighting. On older CPU-only laptops, running deep convolutional models introduces severe frame lag that makes real-time cursor control unusable for people with severe motor impairments.

**VisionX** trades deep feature extractors for a deterministic, lightweight pipeline paired with a fast per-session lighting calibration step—keeping per-frame latency predictable on constrained hardware while making failure modes explicit and measurable.

---

## System Pipeline

```text
[2 MP Webcam Frame]
        │
        ▼
[Haar-Cascade Eye ROI Detection]
        │
        ▼
[64×64 Grayscale Crop → 4096-D Vector]
        │
        ▼
[15s Guided Calibration (Automated Frame Clustering)]
        │
        ▼
[6-State Linear SVM Classifier]  ──►  {UP, DOWN, LEFT, RIGHT, CENTER, CLOSED}
        │
        ▼
[FPS-Throttled OS Cursor Controller]
