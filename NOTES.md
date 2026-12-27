# Known from my last project
- The TDS signal is the A0 hole on the empty 4-hole header. The 3-pin socket is for a temperature probe.
- A reading stuck near 0.9 V suggested a loose or wrong wire.
- Use an ADC1 pin (GPIO 32-39). ADS2 doesn't work while WiFi is on.
- My tap water read about 54-66 ppm at 0.14-0.18 V, near the ESP32's lower limit.
