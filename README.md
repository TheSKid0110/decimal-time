# Decimal Time

A Windows x64 analog clock written in [Order](https://github.com/TheSKid0110/order-lang). It reads local system time and displays it on a ten-hour dial with a digital readout.

**[Download DecimalClock.exe](https://github.com/TheSKid0110/decimal-time/releases/latest/download/DecimalClock.exe)** from [Releases](https://github.com/TheSKid0110/decimal-time/releases). Run it directly. Drag the title bar to move the clock and click × to quit.

## Reading the dial

A day has 10 decimal hours, each with 100 minutes of 100 seconds. One decimal second lasts 864 milliseconds.

- The ivory hour hand makes one turn per day.
- The mint minute hand makes one turn per decimal hour.
- The orange second hand makes one turn per decimal minute.

For minutes and seconds, each small division counts as one unit. The numeral 3 marks 30 and the numeral 7 marks 70.

| Local time | Decimal time |
| --- | --- |
| 00:00 | 0:00:00 |
| 06:00 | 2:50:00 |
| 12:00 | 5:00:00 |
| 18:00 | 7:50:00 |

## Build on Windows x64

Use [Order 0.10.0 Alpha](https://github.com/TheSKid0110/order-lang/releases/tag/v0.10.0-alpha) and the Visual Studio x64 C++ build tools. Open an x64 Native Tools Command Prompt in this directory with the compiler on your PATH.

```bat
orderc analog.ord -o DecimalClock.exe
editbin /SUBSYSTEM:WINDOWS DecimalClock.exe
```

The second command lets the clock open without a console. The program uses Win32 and GDI for the window and drawing, and the Windows C runtime for sine and cosine.
