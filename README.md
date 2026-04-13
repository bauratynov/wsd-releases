<h1 align="center">wsd</h1>

<p align="center">
  <strong>WS-Discovery ONVIF camera scanner. Find cameras in 3 lines of code.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Language-C99-blue?style=for-the-badge" alt="C99">
  <img src="https://img.shields.io/badge/Dependencies-Zero-brightgreen?style=for-the-badge" alt="0 deps">
  <img src="https://img.shields.io/badge/License-Commercial-orange?style=for-the-badge" alt="License">
</p>

---

## Overview

`wsd` is part of the **NVR Pipeline** — a complete embedded video surveillance stack written in pure C99 with zero external dependencies.

WS-Discovery ONVIF camera scanner. Find cameras in 3 lines of code.

## NVR Pipeline Architecture

```
Discovery    Control     Capture      Analysis     Recording    Playback
┌─────┐    ┌────────┐   ┌─────────┐  ┌──────────┐ ┌────────┐  ┌────────┐
│ wsd │───>│minisoap│──>│micrortsp│─>│framedelta│─>│minimux │─>│hlsserv │
└─────┘    └────────┘   │ tsdemux │  │ objtrack │  │ diskio │  └────────┘
                        └─────────┘  │ nalmeta  │  │ vstore │
                                     └──────────┘  └────────┘
```

## Download

> **[Download Latest Release →](https://github.com/bauratynov/wsd-releases/releases/latest)**

Available as static library (.a / .lib) and header files.

---

<p align="center">
  Part of <a href="https://github.com/bauratynov/nvr-stack-releases">NVR Pipeline</a> — Built in Kazakhstan 🇰🇿
</p>
