# STM32 Engineering Journey

From hobby-style firmware to deterministic, measurable, fault-aware STM32 engineering.

This repository is an 11-week STM32 learning path focused on building embedded systems that are not only working, but also measured, stress-tested, and explainable.

The course emphasizes:

- non-blocking firmware
- DMA and interrupt discipline
- deterministic timing
- logic analyzer based verification
- WCET, jitter, latency, and CPU-load measurement
- fault injection and safe-state design
- watchdog-supervised recovery
- capstone-level system integration

---

## Repository Structure

```text
README.md
docs/
  course_quality_standard.md
  student_roadmap.md
weeks/
  week1-a.md
  week1-b.md
  week2.md
  ...
  week11.md
```

### Main Documents

| File | Purpose |
| :--- | :--- |
| [docs/student_roadmap.md](docs/student_roadmap.md) | Student-facing roadmap and learning path |
| [docs/course_quality_standard.md](docs/course_quality_standard.md) | Quality, timing, verification, and reporting standard for all labs |
| [weeks/](weeks/) | Detailed weekly lab documents |

---

## How to Use This Course

Recommended order:

1. Read [docs/student_roadmap.md](docs/student_roadmap.md).
2. Read [docs/course_quality_standard.md](docs/course_quality_standard.md).
3. Work through the weekly labs in order.
4. For each week, produce measurement evidence, not only working code.
5. Use Week 11 as the final capstone integration project.

Every lab should answer:

```text
What did I build?
What did I measure?
What failed when I stressed it?
How did the system recover?
```

---

## Weekly Labs

| Week | Topic | File |
| :--- | :--- | :--- |
| Week 1-A | System architecture, clocks, first board bring-up | [weeks/week1-a.md](weeks/week1-a.md) |
| Week 1-B | Extended clock, memory, and startup discipline | [weeks/week1-b.md](weeks/week1-b.md) |
| Week 2 | Core reflexes: non-blocking UART RX | [weeks/week2.md](weeks/week2.md) |
| Week 3 | Cooperative scheduler and state machines | [weeks/week3.md](weeks/week3.md) |
| Week 4 | ADC fundamentals and measurement discipline | [weeks/week4.md](weeks/week4.md) |
| Week 5 | DMA, ping-pong buffers, and data ownership | [weeks/week5.md](weeks/week5.md) |
| Week 6 | Timer TRGO and deterministic sampling | [weeks/week6.md](weeks/week6.md) |
| Week 7 | I2C/SPI resilience and bus recovery | [weeks/week7.md](weeks/week7.md) |
| Week 8 | Hardware acceleration and cycle-level profiling | [weeks/week8.md](weeks/week8.md) |
| Week 9 | CMSIS-DSP FFT pipeline and frequency analysis | [weeks/week9.md](weeks/week9.md) |
| Week 10 | Watchdog, fault recovery, and safe-state design | [weeks/week10.md](weeks/week10.md) |
| Week 11 | Capstone: vibration monitoring integration project | [weeks/week11.md](weeks/week11.md) |

---

## Engineering Standard

All weekly labs should follow [docs/course_quality_standard.md](docs/course_quality_standard.md).

At minimum, each lab should define:

- measurable requirements
- expected timing behavior
- logic analyzer marker pins
- WCET or latency measurement method
- fault injection scenario
- pass/fail table
- known limitations

Code that merely runs is not enough. The expected standard is:

```text
working + measured + stressed + explained
```

---

## Required Tools

Baseline tools:

- STM32CubeIDE / CubeMX
- STM32G4 development board, such as NUCLEO-G491RE
- logic analyzer or oscilloscope
- UART terminal
- Git

Recommended tools:

- Python for PC-side validation
- Cppcheck or another static analyzer
- CMSIS-DSP for DSP labs
- spreadsheet or Markdown tables for measurement reports

---

## Core Engineering Ideas

This course repeatedly returns to a few rules:

1. Blocking code hides timing failures.
2. DMA data ownership must be explicit.
3. ISR code must be short and bounded.
4. `volatile` is not a concurrency solution by itself.
5. Timing claims need measurement evidence.
6. Every fault needs a class: transient, persistent, or catastrophic.
7. Watchdog refresh should prove system health, not hide broken code.
8. Safe-state behavior must be designed before the fault happens.

---

## Final Capstone

The final project is [Week 11](weeks/week11.md): an industrial-style vibration monitoring and alarm module.

It integrates:

- ADC + Timer TRGO + DMA
- ping-pong data processing
- CMSIS-DSP FFT
- UART telemetry with CRC
- task health monitoring
- fault taxonomy
- safe-state behavior
- watchdog-supervised recovery

The goal is not a flashy demo. The goal is a small embedded product prototype with measurable timing, defined failure behavior, and evidence-backed acceptance criteria.

---

## License / Usage

Use, adapt, and extend these materials for learning and teaching. If you use them in a classroom or workshop, keep the measurement-first spirit intact.

