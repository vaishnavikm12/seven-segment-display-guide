# Seven-segment display guide

A seven-segment display forms each decimal digit by lighting a subset of bars. This guide connects the segment labels to the patterns a program needs to generate.

[Open the project report](Seven_Segment_Display_Project.pdf) · PDF

## Segment positions

```text
   a
  ───
f│   │b
  ─g─
e│   │c
  ───
   d
```

| Digit | Illuminated segments | What changes |
| --- | --- | --- |
| 1 | b, c | Only the right edge lights up |
| 7 | a, b, c | Add the top bar to 1 |
| 0 | a, b, c, d, e, f | All outer bars light up |
| 8 | a, b, c, d, e, f, g | Add the centre bar to 0 |

The table describes which segments glow. The electrical level required to light each segment depends on whether the display is common-anode or common-cathode.

[See the Arduino counter and pin assignments](https://github.com/vaishnavikm12/seven-segment-display-counter)

---

[Explore my other projects](https://github.com/vaishnavikm12/vaishnavikm12#readme)
