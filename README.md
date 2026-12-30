# Vietnam Karaoke Audio & RTA Acoustic Tuning Handbook

[![Live Web Reference](https://img.shields.io/badge/Docs-GitHub%20Pages-0ea5e9?style=flat-square)](https://tai-dt.github.io/vietnam-karaoke-audio-rta-guide/)
[![Interactive Tools](https://img.shields.io/badge/Free%20Tools-audiotailoc.com%2Fcong--cu-10b981?style=flat-square)](https://audiotailoc.com/cong-cu)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](./LICENSE)

Open-source Vietnamese & English acoustic engineering reference for **karaoke system design**, **speaker-to-amplifier RMS & impedance matching**, **RTA anti-feedback DSP PEQ calibration**, and **5-device signal-chain wiring** — compiled from real field measurements by audio technicians at **[Audio Tài Lộc](https://audiotailoc.com)** (Ho Chi Minh City, since 2014).

> **Interactive Web Calculators (Free, No Login):**
> - [Speaker & Power Amplifier RMS / 8Ω–4Ω Pairing Calculator](https://audiotailoc.com/cong-cu/tinh-cong-suat-loa-va-cuc-day)
> - [RTA Anti-Feedback & DSP PEQ Notch Lookup (63Hz–16kHz)](https://audiotailoc.com/cong-cu/tra-cuu-tan-so-hu-micro-rta)

---

## 1. Speaker & Power Amplifier RMS / Impedance Matching (1.5× – 2.0× Headroom Rule)

The most common cause of burned HF treble drivers in home and commercial karaoke rooms is **amplifier clipping** from underpowered amplifiers — not overpowered amplifiers.

### Formula

```text
Recommended Amp RMS per Channel (at Z Ω) = Speaker Continuous RMS (at Z Ω) × [1.5 .. 2.0]
```

### Reference Pairing Matrix

| Room Area (m²) | Typical Full-Range Pair (8Ω) | Speaker RMS / Unit | Recommended Amp / Ch @ 8Ω | Parallel Wiring Warning |
| --- | --- | --- | --- | --- |
| 15 – 22 m² | Bass 25cm (10") | 250W – 350W | 400W – 600W | 2×8Ω parallel = 4Ω (safe on 4Ω-rated amp) |
| 22 – 35 m² | Bass 30cm (12") | 350W – 500W | 600W – 900W | Check 4Ω power spec before chaining 2 pairs |
| 35 – 50 m²+ | Bass 30cm Pro / Dual Pair | 500W – 700W | 800W – 1,200W | Never wire 2×4Ω in parallel (2Ω triggers Protect) |

- Full interactive calculator with live model suggestions: **[Tính công suất loa & cục đẩy](https://audiotailoc.com/cong-cu/tinh-cong-suat-loa-va-cuc-day)**
- Deep-dive Vietnamese guide: **[Kinh nghiệm phối ghép loa karaoke và cục đẩy 2026](https://audiotailoc.com/tin-tuc/kinh-nghiem-phoi-ghep-loa-karaoke-va-cuc-day-cong-suat-2026)**
- Amplifier topology guide: **[So sánh cục đẩy Class H, Class TD & Class D](https://audiotailoc.com/tin-tuc/so-sanh-cuc-day-class-h-class-td-va-class-d-2026)**

---

## 2. RTA Anti-Feedback Frequency & DSP PEQ Notch Matrix (63Hz – 16kHz)

When tuning a digital karaoke processor (CAF A5, CAF EF-Q10, E3 K8900, E3 S7, X5/X6), cut room-resonance peaks using narrow **Notch PEQ filters** (`Q = 8.0–14.0`) instead of wide graphic-EQ dips that make vocals muddy or tiring.

| Frequency Band | Acoustic Symptom | Suggested PEQ Action | Q-Factor | Engineering Note |
| --- | --- | --- | --- | --- |
| **63Hz – 125Hz** | Low rumble, mic handling noise, booming walls | Mic **HPF 80–100Hz** (24dB/oct); cut -3 to -5dB if sub overlaps | 3.0 – 5.0 | Check sub-to-full phase (0°/180°) & delay |
| **160Hz – 315Hz** | Muddy, boxy vocal ("ùm giọng") | Narrow cut **-3dB to -5dB** on room mode peak | 5.0 – 8.0 | Common in 15–25m² concrete living rooms |
| **400Hz – 800Hz** | Honky, hollow room resonance ("ong phòng") | Cut **-3dB to -4dB** at measured RTA spike | 6.0 – 9.0 | Move speakers ≥30cm from side walls |
| **1.25kHz – 2.5kHz** | Nasal screech / early mic howl ("hú trung") | Notch cut **-4dB to -6dB** | **8.0 – 12.0** | Preserve surrounding vocal presence |
| **3.15kHz – 6.3kHz** | Sharp feedback whistle ("rít chói") | Surgical notch **-4dB to -6dB** | **10.0 – 14.0** | Keep automatic FBE at level **1–2** max |
| **8kHz – 16kHz** | Harsh sibilance ("xì chói chữ S") | High-shelf trim **-1.5dB to -3dB** or LPF 14–16kHz | 1.5 – 3.0 | Avoid excessive treble boost on mic path |

### Starting DSP Vocal Effect Baseline (Home Living Room 20–35m²)

- **Mic HPF:** `80Hz` (male) / `90–100Hz` (female or echoey rooms)
- **Echo Delay:** `210 – 225 ms` · **Repeat:** `48% – 55%` · **Echo HPF/LPF:** `100Hz / 6.5kHz`
- **Reverb Time:** `2,400 – 2,800 ms` · **Pre-Delay:** `25 – 35 ms` · **Reverb HPF/LPF:** `150Hz / 8.5kHz`
- **FBE (Feedback Eliminator):** Level `1` or `2` after RTA PEQ notch cuts

- Interactive filterable lookup tool: **[Bảng tra cứu tần số hú micro RTA](https://audiotailoc.com/cong-cu/tra-cuu-tan-so-hu-micro-rta)**
- Step-by-step tutorial: **[Hướng dẫn chỉnh vang số chống hú A-Z](https://audiotailoc.com/tin-tuc/huong-dan-chinh-vang-so-chong-hu)** & **[Chỉnh Echo/Reverb X5 & E3](https://audiotailoc.com/tin-tuc/cach-chinh-echo-reverb-vang-so-x5-e3-hat-nhe)**

---

## 3. Standard 5-Device Karaoke Signal Chain & Power Sequencer Order

```text
[Smart TV / Okara M15] --(Optical PCM / RCA)--> [DSP Mixer (Vang Số)]
[UHF Wireless Mic RX]  --(6.3mm / XLR)-------> [DSP Mixer (Vang Số)]
                                                    |
                    +--(XLR ML/MR)--> [Power Amp CH1/CH2] --(Speakon 1+/1-)--> [Full-Range Pair]
                    +--(XLR SUB)----> [Active Sub OR Amp CH3/CH4] -----------> [Subwoofer]
```

### Safe Power-On / Power-Off Sequence (Eliminates Speaker "Pop")

Using an 8-channel power sequencer (e.g., [CAF QS-108](https://audiotailoc.com/tin-tuc/bo-quan-ly-nguon-dien-am-thanh-la-gi-cach-dau-caf-qs-108)):
1. **Turn ON order (CH1 → CH8):** Source (TV / Okara) → Wireless Mic RX → DSP Mixer → Active Sub → Power Amplifier (**last**).
2. **Turn OFF order (CH8 → CH1):** Power Amplifier (**first**) → Active Sub → DSP Mixer → Mic RX → Source.

- Full wiring manual: **[Cách đấu dàn karaoke gia đình 5 thiết bị chuẩn không hú](https://audiotailoc.com/tin-tuc/cach-dau-dan-karaoke-gia-dinh-chuan-khong-hu)**

---

## 4. Machine-Readable Resources & Professional Support

- **Public MCP Server for AI Agents:** `https://audiotailoc.com/mcp` ([GitHub repo](https://github.com/Tai-DT/audiotailoc-mcp-skill))
- **In-Home RTA Measurement & DSP Calibration (Ho Chi Minh City):** [Audio Tài Lộc RTA Service](https://audiotailoc.com/dich-vu/can-chinh-am-thanh)
- **Showroom & Acoustic Test Room:** Audio Tài Lộc — 248 Đường số 5, P. Bình Hưng Hòa, Q. Bình Tân, TP. Hồ Chí Minh · Hotline/Zalo: `0768 426 262`
