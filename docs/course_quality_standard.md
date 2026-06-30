# Course Quality Standard

## 1. Purpose

This document defines the engineering quality bar for every lab in this STM32 course.

It is not a real ISO 26262, IEC 61508, or IEC 62304 certification package. It is an education-focused validation standard that teaches the habits used in safety-conscious embedded engineering:

- measurable requirements
- deterministic timing
- non-blocking architecture
- explicit data ownership
- controlled fault recovery
- repeatable verification evidence

Every weekly lab must answer one question:

> What did you prove, how did you measure it, and what happens when it fails?

---

## 2. Scope

This standard applies to:

- all weekly lab documents in `weeks/`
- all student firmware produced from those labs
- final capstone work
- lab reports, screenshots, timing tables, and fault injection evidence

This standard does not replace:

- the STM32 reference manual
- device datasheets
- board user manuals
- official safety certification processes
- professional safety case documentation

---

## 3. Architectural Rules

### 3.1. Measurable Requirements

Vague goals are not accepted.

Bad:

```text
UART should be reliable.
```

Good:

```text
UART packet loss shall be 0 under 115200 baud continuous traffic for the defined test duration.
```

Every lab must define:

- expected behavior
- numeric limit
- measurement method
- pass/fail decision

### 3.2. Non-Blocking Design

Production-style firmware must not block the main control path.

Forbidden in time-critical paths:

- `HAL_Delay()`
- polling loops waiting forever
- blocking UART transmit
- `printf()` inside ISR
- sensor read functions without timeout

Allowed only when bounded and justified:

- short fixed-count loops
- timeout-protected polling during initialization
- debug-only blocking code clearly marked as such

### 3.3. DMA Data Ownership

DMA and CPU must never own the same buffer region at the same time.

Required rule:

```text
DMA owns active transfer region.
CPU owns only the completed region.
```

For ping-pong buffers:

```text
HT event -> CPU may process first half while DMA writes second half.
TC event -> CPU may process second half while DMA wraps to first half.
```

Any violation is treated as a correctness failure even if the output looks plausible.

### 3.4. ISR Rules

Interrupt handlers must be short and bounded.

ISR may:

- set flags
- increment counters
- toggle timing marker GPIOs
- copy a small fixed amount of data if justified

ISR must not:

- run FFT or heavy DSP
- write to LCD
- print to UART
- call blocking HAL functions
- wait for a peripheral to become ready
- contain unbounded loops

### 3.5. Shared Data and Concurrency

Variables shared between ISR and main/scheduler code must be declared `volatile`.

`volatile` is not atomic. Any read-modify-write operation shared between ISR and main must be protected.

Examples:

```c
__disable_irq();
sharedCounter++;
__enable_irq();
```

or, if supported and justified:

```c
__atomic_fetch_add(&sharedCounter, 1U, __ATOMIC_RELAXED);
```

Critical sections must be short. HAL calls and long computations must not run with interrupts disabled.

### 3.6. Memory Rules

Dynamic allocation is not allowed in lab firmware.

Forbidden:

```c
malloc()
calloc()
realloc()
free()
```

Required:

- static/global buffers for DMA and DSP
- `.map` file inspection
- stack usage awareness
- explicit buffer size table in final reports

Large buffers must not be allocated on the stack.

### 3.7. Startup Rules

System startup must be deterministic.

Required boot sequence:

1. Initialize HAL and system clock.
2. Configure GPIO markers.
3. Run runtime self-checks.
4. Initialize peripherals.
5. Verify critical hardware readiness where applicable.
6. Start DMA/timers in a controlled order.
7. Enter known system state.

The system must not enable complex asynchronous flows before required state and buffers are initialized.

### 3.8. Watchdog Policy

The watchdog is a system health supervisor, not a heartbeat LED.

Watchdog refresh is allowed only when:

- scheduler is alive
- critical tasks completed within deadline
- data acquisition is valid
- communication layer is not blocking the system
- fault manager permits refresh

Watchdog must not be refreshed inside ISR.

Every watchdog lab must report:

- watchdog type: IWDG or WWDG
- configured timeout/window
- refresh period
- lockup test result
- reset cause after watchdog reset
- debug freeze behavior

---

## 4. Timing and Measurement Rules

### 4.1. Required Timing Metrics

Every lab must report the relevant metrics:

- WCET
- latency
- jitter
- throughput
- missed deadline count
- overrun count
- CPU active duty-cycle or utilization estimate

### 4.2. DWT Cycle Counter

DWT is the preferred tool for short code timing.

Required validation:

```text
DWT->CYCCNT must be observed increasing before WCET numbers are accepted.
```

If CubeIDE does not show DWT in SFR view, use manual addresses:

```text
DWT_CTRL   = 0xE0001000
DWT_CYCCNT = 0xE0001004
```

Recommended init:

```c
static void DWT_CycleCounter_Init(void)
{
    CoreDebug->DEMCR |= CoreDebug_DEMCR_TRCENA_Msk;

#if defined(DWT_LAR)
    DWT->LAR = 0xC5ACCE55U;
#endif

    DWT->CYCCNT = 0U;
    DWT->CTRL |= DWT_CTRL_CYCCNTENA_Msk;
}
```

If `DWT->LAR` is not defined by the CMSIS header, do not use that line.

### 4.3. GPIO Timing Markers

Every timing-critical lab must define marker pins.

Examples:

| Marker | Meaning |
| :--- | :--- |
| TASK_START | Task execution start |
| TASK_DONE | Task execution end |
| DMA_HT | DMA half-transfer event |
| DMA_TC | DMA transfer-complete event |
| FFT_START | DSP calculation start |
| FFT_DONE | DSP calculation end |
| SAFE_STATE | Safe-state active |
| WDG_REFRESH | Watchdog refresh attempt |
| CPU_ACTIVE | Scheduler executing non-idle work |

The report must include logic analyzer or oscilloscope evidence for key claims.

### 4.4. CPU Utilization

The preferred method is a CPU active marker.

```text
CPU_ACTIVE HIGH  -> scheduler/task code running
CPU_ACTIVE LOW   -> idle or WFI
```

Logic analyzer duty-cycle:

```text
cpu_utilization_percent = CPU_ACTIVE duty cycle
```

Idle counters are allowed only as secondary evidence because `__WFI()` and interrupt behavior can make them misleading.

### 4.5. Deadline Rules

Every periodic or event-driven task must define:

- period or event interval
- WCET
- deadline
- deadline margin
- missed deadline counter

Example:

| Task | Period | WCET | Deadline | Margin |
| :--- | ---: | ---: | ---: | ---: |
| DSP Pipeline | 128 ms | 3 ms | 128 ms | 125 ms |
| Telemetry | 100 ms | 0.5 ms | 100 ms | 99.5 ms |
| Fault Manager | 10 ms | 0.2 ms | 10 ms | 9.8 ms |

Average CPU load is not enough. A single long task can still break a cooperative scheduler.

---

## 5. Data Integrity Rules

### 5.1. UART Telemetry

Telemetry must not block the main system.

Required:

- sequence counter
- packet length or fixed packet contract
- CRC or checksum
- TX queue full behavior
- packet loss/error counters

If the TX queue is full, the system must define one behavior:

- drop newest packet
- drop oldest packet
- set degraded communication flag
- reduce telemetry rate

Blocking forever is not allowed.

### 5.2. CRC Rules

CRC method must be explicitly documented.

Required:

- polynomial or peripheral default
- initial value if relevant
- byte order
- word packing
- whether CRC field itself is excluded
- PC/reference comparison when possible

Hardware CRC warning:

STM32 CRC peripherals commonly operate on 32-bit words. If the application sends byte packets over UART, hardware CRC can differ from software byte-stream CRC unless alignment, padding, and endian policy are fixed.

Required for hardware CRC:

```text
sizeof(packet) is known.
packet layout is stable.
CRC field is excluded.
word packing is documented.
PC-side reference uses the same policy.
```

---

## 6. Fault Taxonomy

Every lab must classify errors.

| Class | Meaning | Example | Expected Response |
| :--- | :--- | :--- | :--- |
| Transient | temporary, isolated | one CRC error | discard, count, retry |
| Persistent | repeated or stable failure | sensor timeout | degraded mode or safe-state |
| Catastrophic | system trust is broken | HardFault, stack corruption | safe-state and reset/log policy |

Do not reset for every transient fault. Do not ignore catastrophic faults.

---

## 7. Safe-State Rules

Safe-state must be explicit.

A safe-state may include:

- stop PWM
- stop motor command
- disable actuator output
- mark signal invalid
- stop watchdog refresh if reset is desired
- send final fault telemetry if possible
- latch error marker GPIO

Safe-state latency must be defined from a clear start point.

Preferred measurement:

```text
FAULT_INJECT rising edge -> SAFE_STATE rising edge
```

The report must state:

- fault injection method
- detection path
- fault manager period
- measured latency
- expected worst-case latency

---

## 8. Fault Injection Requirements

Every lab must include at least one fault injection test.

Examples:

| Area | Fault Injection |
| :--- | :--- |
| Clock | HSE/CSS failure simulation |
| UART | corrupt packet or continuous traffic |
| DMA | forced overrun or missed block |
| ADC | invalid input, saturation, wrong sample rate |
| I2C | SDA low / bus lock |
| SPI | missing device / wrong chip select |
| DSP | artificial delay causing missed deadline |
| Watchdog | `while (1)` lockup |
| Stack | controlled stack canary violation |

The expected behavior must be written before the test is run.

---

## 9. Debug and Hardware Evidence

Every lab report should include the relevant evidence:

- CubeMX configuration screenshots
- logic analyzer screenshots
- DWT cycle values
- Live Expressions variables
- register evidence where useful
- UART terminal output
- `.map` file summary
- fault injection result

Never rely only on "it looked like it worked."

---

## 10. Board and Toolchain Checks

### 10.1. Pin Conflicts

Debug marker pins must not conflict with active peripherals.

Example:

```text
PA5 may be user LED on NUCLEO boards, but may also be SPI1_SCK / Arduino D13.
```

If SPI is used, move heartbeat to another free GPIO and document the change.

### 10.2. UART VCP Path

When using ST-LINK Virtual COM Port:

- confirm selected USART
- confirm alternate function pins
- confirm COM port visibility
- confirm board solder bridge path if needed
- document board revision

For NUCLEO-G491RE, check the board user manual for USART2/VCP solder bridge details such as SB17, SB18, SB22, and SB23 where applicable.

### 10.3. FPU and CMSIS-DSP

For CMSIS-DSP `f32` functions:

- target must be Cortex-M4F compatible
- FPU must be enabled
- Float ABI should be hard-float
- `ARM_MATH_CM4` should be defined
- `SCB->CPACR` should show FPU access enabled

Recommended runtime check:

```c
static uint8_t FPU_IsEnabled(void)
{
    return ((SCB->CPACR & (0xFU << 20)) == (0xFU << 20)) ? 1U : 0U;
}
```

If FPU is not enabled, FFT timing results are invalid and float instructions may fault.

---

## 11. Static Analysis and Code Quality

### 11.1. Minimum Style Rules

Required:

- no dynamic allocation
- no recursion
- no unbounded loops in safety-critical code
- no blocking calls in ISR
- no hidden global state without ownership comment
- no magic timing constants without explanation

### 11.2. Static Analysis Tools

Education-friendly tools:

| Tool | Use |
| :--- | :--- |
| Cppcheck | general C/C++ static analysis, MISRA addon awareness |
| GCC `-fanalyzer` | basic path-sensitive analysis |
| Clang Static Analyzer | deeper static checks |
| SonarCloud | useful for public projects when configured |

Industry tools to know:

| Tool | Note |
| :--- | :--- |
| PC-lint / PC-lint Plus | common in safety-critical embedded C |
| Polyspace | formal analysis, often used in regulated domains |
| aiT / RapiTime | WCET analysis tools |

### 11.3. MISRA Awareness

This course does not claim full MISRA compliance, but students must understand why these rules matter:

| Rule Idea | Why It Matters |
| :--- | :--- |
| no recursion | prevents stack exhaustion |
| no dynamic allocation | avoids fragmentation and unpredictable failure |
| controlled pointer casts | prevents memory corruption |
| bounded loops | supports WCET reasoning |
| single ownership of data | avoids race conditions |

---

## 12. Required Report Template

Each lab report should include:

1. Objective
2. Hardware and pin map
3. CubeMX/peripheral configuration
4. Architecture diagram or data flow
5. Timing budget
6. Memory budget when relevant
7. Logic analyzer marker table
8. Measured results
9. Fault injection result
10. Known limitations
11. Final pass/fail table

---

## 13. Standard Acceptance Checklist

Before a weekly lab is considered complete:

- [ ] Requirement is measurable.
- [ ] Peripheral configuration is documented.
- [ ] Blocking behavior is removed or justified.
- [ ] DMA ownership is clear where DMA is used.
- [ ] ISR work is short and bounded.
- [ ] Shared ISR/main data is protected.
- [ ] WCET or latency is measured.
- [ ] Logic analyzer marker evidence exists for critical timing.
- [ ] Fault injection was performed.
- [ ] Fault class and recovery behavior are documented.
- [ ] Safe-state behavior is defined where relevant.
- [ ] Watchdog behavior is tested where relevant.
- [ ] `.map` file or memory usage is checked when large buffers are used.
- [ ] CRC/data integrity policy is documented where packets are used.
- [ ] Known hardware pin conflicts are resolved.

---

## 14. Naming and Commit Convention

Recommended commit format:

```text
Week N: <verb phrase describing measured engineering outcome>
```

Examples:

```text
Week 5: Validate ADC DMA ping-pong ownership and overrun handling
Week 9: Build real-time CMSIS-DSP FFT pipeline with aliasing validation
Week 11: Integrate vibration monitoring capstone with safety validation
```

---

## 15. Final Note

The goal of this course is not to make firmware that merely runs. The goal is to make firmware whose behavior can be explained, measured, stressed, and defended.

If a claim has no measurement, it is only a hope.

