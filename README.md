# Sound Reactive Infinity Table

A coffee table with an infinity mirror built into the base. An addressable LED
loop sits between a mirror and a two-way mirrored pane, so the lights appear to
recede into a tunnel — and the whole thing reacts to sound in the room.

![The finished table with the Lego Millennium Falcon on top](images/falcon2.png)

- [How it works](#how-it-works)
- [Bill of materials](#bill-of-materials)
- [Wiring](#wiring)
- [Power and safety](#power-and-safety)
- [Firmware setup](#firmware-setup)
- [Modes](#modes)
- [Tuning](#tuning)
- [Troubleshooting](#troubleshooting)
- [Build notes](#build-notes)

## How it works

A SparkFun Sound Detector listens to the room. Its **envelope** output is an
analog voltage that tracks how loud things are right now, which the Arduino
samples on A0.

The firmware then:

1. **Calibrates** at boot — it measures the ambient noise level for 1.5 seconds
   and treats anything quieter than that as silence. This is what lets the same
   sketch work in a quiet living room and at a party.
2. **Normalises** the signal with automatic gain control, so it responds to
   *relative* loudness rather than needing hard-coded thresholds.
3. **Smooths** the result with a fast-attack / slow-release envelope follower,
   so the light rises instantly on a beat and falls off gracefully instead of
   flickering.
4. **Renders** one of three effects at ~60 FPS.

### Project history

This was a continuation of an earlier Sound Reactive Christmas Tree build. I
originally wanted a display case for the Lego Millennium Falcon, then thought
about making the display light up and react. I didn't have a coffee table at
the time, so the two ideas merged: build the table, put the Falcon on top, and
put an infinity mirror in the base.

## Bill of materials

| Qty | Part | Notes |
| --- | --- | --- |
| 1 | Arduino Uno or Nano | Any 5 V ATmega328P board |
| 1 | SparkFun Sound Detector (SEN-12642) | The **envelope** pin is the one we use |
| 50 | WS2812B addressable LEDs | A strip cut to fit the perimeter |
| 1 | 5 V power supply, 3 A minimum | See [Power and safety](#power-and-safety) |
| 1 | 10 kΩ potentiometer | Sensitivity control |
| 1 | Momentary pushbutton | Cycles effect modes (optional) |
| 1 | Toggle / slide switch | Mains-side or 5 V-side power switch |
| 1 | 330 Ω – 470 Ω resistor | In series with the LED data line |
| 1 | 1000 µF electrolytic capacitor, ≥ 6.3 V | Across the strip's 5 V and GND |
| 1 | Table or frame | The outer body |
| 1 | Smaller frame | Sits inside, holds the LED loop |
| 1 | Pane of glass | Front surface |
| 1 | Mirror | Back surface |
| 1 | Two-way mirror film | Applied to the glass |
| — | Jumper wire, super glue, power tools | |

> The original parts list called for a 25 µF capacitor. **1000 µF** is the
> value Adafruit recommends for a strip this size — it buffers the inrush
> current when all the LEDs switch on at once, which is exactly the moment a
> sound-reactive build hits hardest.

## Wiring

![Wiring diagram: Sound Detector, potentiometer and mode button on the Arduino's left-hand pins; LED strip on D6 through a resistor, with its own 5 V supply and a shared ground](images/wiring.svg)

Where two wires cross with a small hop over one another they are *not*
connected; a solid dot means a real joint. The same connections are written out
below if you'd rather work from a table.

> The older `images/schematic.png` is kept for history only. It's left over
> from the Christmas tree build — it shows a capacitive touch pad and no LED
> strip. **Use the diagram above, not that one.**

### Sound Detector → Arduino

| Sound Detector | Arduino |
| --- | --- |
| VCC | 5V |
| GND | GND |
| ENVELOPE | A0 |

`GATE` and `AUDIO` are not used.

### Potentiometer (sensitivity) → Arduino

| Pot | Arduino |
| --- | --- |
| One outer leg | 5V |
| Wiper (centre) | A1 |
| Other outer leg | GND |

### Mode button → Arduino

| Button | Arduino |
| --- | --- |
| One leg | D2 |
| Other leg | GND |

No pull-up resistor needed — the sketch enables the internal one and reads the
pin as active-low.

### LED strip

| Strip | Connects to |
| --- | --- |
| DIN | Arduino D6, **through the 330–470 Ω resistor** |
| 5V | Power supply +5 V |
| GND | Power supply GND **and** Arduino GND |

The shared ground between the Arduino and the LED supply is not optional. Without
it the data signal has no reference and the strip will behave erratically or not
at all.

If you haven't wired the pot or the button yet, set `ENABLE_POT` or
`ENABLE_MODE_BUTTON` to `0` at the top of the sketch. An unconnected analog pin
floats and picks up noise, which would make the sensitivity jump around on its
own.

## Power and safety

Fifty WS2812B pixels draw roughly **60 mA each at full white — about 3 A total**.
A few consequences:

- **Do not power the strip from the Arduino's 5 V pin.** USB supplies only about
  500 mA, which is enough for a handful of pixels before the regulator browns out
  or overheats. Feed the strip from its own 5 V supply.
- The sketch caps output at `MAX_BRIGHTNESS 180` (of 255), which keeps a typical
  scene around 1–1.5 A. A 5 V 3 A supply is the practical minimum; 4 A gives
  comfortable headroom.
- Wire power to the strip **before** the data line, and connect ground first.
- For a run this long, inject 5 V and ground at both ends of the strip to avoid
  a visible brightness fall-off and colour shift at the far end.
- Keep the capacitor physically close to the strip's power input.

## Firmware setup

**Dependency:** [Adafruit NeoPixel](https://github.com/adafruit/Adafruit_NeoPixel)
**version 1.10.0 or newer** (the sketch uses `ColorHSV()` and `gamma32()`).

1. Install the library: Arduino IDE → *Tools → Manage Libraries…* → search
   "Adafruit NeoPixel" → Install.
2. Open `sound-reactive-infinity-table/sound-reactive-infinity-table.ino`.
3. Select your board and port under *Tools*.
4. If your build differs, adjust `NUM_PIXELS` and `LED_PIN` at the top.
5. Upload.

On reset the strip glows a dim white while it calibrates. **Keep the room
reasonably quiet for that first second and a half** — that sample becomes the
noise floor.

## Modes

Press the mode button to cycle:

| Mode | Behaviour |
| --- | --- |
| **Energy wash** (default) | The whole loop takes one colour that slides from blue when quiet, through green and yellow, to red when loud. Brightness follows volume. |
| **VU mirror** | A bar grows outward in both directions from the front centre of the table, green at the centre through to red at the tips. The leading pixel dims proportionally, so the bar glides instead of stepping. |
| **Pulse** | A rainbow rotates around the loop, spinning faster when it's louder, and flashes to full brightness on each detected beat. This one reads best in the mirror — the reflections pull the hue into a tunnel. |

After 20 seconds of silence the table drifts into a slow ambient breathe, so it
still looks like a piece of furniture rather than switching off. Set
`ENABLE_IDLE_ANIMATION` to `0` to disable.

## Tuning

Turn the potentiometer to set sensitivity (roughly 0.5× to 4× gain). If that
isn't enough, the constants at the top of the sketch are the next place to look:

| Constant | Effect |
| --- | --- |
| `MAX_BRIGHTNESS` | Overall cap. Lower it to reduce heat and current draw. |
| `NOISE_MARGIN` | Raise if a quiet room still triggers the lights. |
| `ENV_RELEASE` | Lower for a longer, more languid fade after each hit. |
| `BEAT_DELTA` / `BEAT_MIN_LEVEL` | Raise if Pulse mode flashes on ambient noise. |
| `AGC_DECAY` | How fast the table re-sensitises after loud passages. |
| `IDLE_TIMEOUT_MS` | How long silence lasts before ambient mode. |

To watch what the sensor is actually doing, open the **Serial Plotter** at
**115200 baud**. The sketch prints the raw peak, the normalised level, the
smoothed envelope and the current AGC ceiling four times a second. Set
`ENABLE_SERIAL_DEBUG` to `0` once you're done.

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| Nothing lights up | Check the shared ground between the Arduino and the LED supply; confirm `LED_PIN` and that DIN is at the *input* end of the strip. |
| First pixel works, rest don't | Data is only reaching one LED — usually a bad joint just past the first pixel, or a dead LED. |
| Lights flicker or show wrong colours | Missing data-line resistor, missing capacitor, long unshielded data run, or an undersized supply. |
| Far end dimmer / tinted | Voltage drop. Inject power at the far end too. |
| Always on at full brightness | Calibration happened during noise. Reset in a quiet room, or raise `NOISE_MARGIN`. |
| Barely responds | Turn the pot up; check the ENVELOPE pin is on A0 (not GATE or AUDIO). |
| Randomly changing sensitivity | The pot isn't wired but `ENABLE_POT` is still `1`. |

## Build notes

The LED loop is mounted to a smaller frame that sits inside the table frame,
with the mirror behind it and the two-way film applied to the glass in front.
The depth between the mirror and the glass sets how deep the tunnel looks —
worth mocking up before gluing anything.

Apply the two-way film to the **inside** face of the glass, wet, and squeegee
from the centre out. The mirrored side faces out toward the viewer.

## Author

Camille Owens

## License

No license file yet. If you'd like others to be able to reuse this, adding one
(MIT is a common choice for hardware projects) would make that explicit.

## Sources

- [SparkFun](https://www.sparkfun.com/) — Sound Detector hookup guide
- [Adafruit NeoPixel Überguide](https://learn.adafruit.com/adafruit-neopixel-uberguide) — power, capacitor and resistor practice
