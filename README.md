# TUG — A Tugboat-Shaped PCB

## 1. What Is It?

I designed a two-layer PCB for a small desktop tugboat. I wanted to hide the electronics inside the hull but keep one part of the boat interactive. I chose the red chimney as the button. A press on the chimney switches the two lights in the front window on or off.

![3D preview of the blue TUG board with a compass at the bow and the Nano at the stern](images/PCB_3D_Overview.png)

*Figure 1. The PCB in the 3D viewer of JLCEDA Pro. The bow is on the left and the stern is on the right.*

The board measures **98 × 50 mm** and follows the rounded outline of the hull. I left the bow free of components and drew a compass rose there in white silkscreen. The push button sits near the middle, and a 5 V Nano-compatible module with an ATmega328P occupies the stern.

## 2. What Does It Do?

### From a press to a change in light

The Nano gets power through its USB-C port. With the sketch below, the lights start on. The first press turns them off, and the next press turns them back on. Holding the chimney down counts as one press.

1. **The chimney presses `SW1`.** The switch is 9.5 mm closer to the bow than the center of the chimney. I offset the pushrod by that distance so it can reach the switch through the deck.
2. **The Nano reads the press on `D2`.** With the switch open, the 10 kΩ resistor `R2` pulls `D2` to ground. Pressing `SW1` connects `D2` to 5 V, so the input changes from `LOW` to `HIGH`.
3. **The program switches `D11`.** It waits until the input has been stable for 30 ms to filter out contact bounce. Each new press reverses the output state. Releasing the button prepares it for the next press.

![Schematic showing the Nano, the LED branch on D11, the switch on D2 and the two headers](images/Schematic.png)

*Figure 2. The upper branch drives the indicator. The lower branch reads the button.*

### One indicator and two cabin lights

The PCB carries one red indicator, `LED1`. It connects to `D11` through a 499 Ω resistor, `R1`. This gives me a way to check the button and program before connecting the cabin lights.

The two “eyes” are separate 3 mm warm-white LEDs that fit into the blue acrylic window. They share the `D11` signal from `J1`, so they light up together with the indicator. Each eye has its **own 1.5 kΩ series resistor** between `D11` and the LED anode. Both cathodes connect to ground. The middle 5 V pin on `J1` stays unused.

![Top view of TUG with J2 above the Nano, J1 below it and SW1 to the left](images/PCB-Top-View.png)

*Figure 3. With USB-C on the right, the square pad at the right end of each header is pin 1.*

| Header | Pin 1 | Pin 2 | Pin 3 | Purpose |
| --- | --- | --- | --- | --- |
| `J1` | D11 | 5 V | GND | Both cabin lights use pins 1 and 3 |
| `J2` | A0 | 5 V | GND | Available for an analog sensor |

<details>
<summary>Arduino sketch for the chimney button and lights</summary>

```cpp
const int buttonPin = 2;
const int lightPin = 11;
const unsigned long debounceMs = 30;

int lastReading = LOW;
int stableState = LOW;
unsigned long lastChange = 0;
bool lightsOn = true;

void setup() {
  pinMode(buttonPin, INPUT);  // R2 pulls D2 low when SW1 is open.
  pinMode(lightPin, OUTPUT);
  digitalWrite(lightPin, HIGH);
  stableState = lastReading = digitalRead(buttonPin);
  lastChange = millis();
}

void loop() {
  const unsigned long now = millis();
  const int reading = digitalRead(buttonPin);

  if (reading != lastReading) {
    lastReading = reading;
    lastChange = now;
  }

  if (reading != stableState && now - lastChange >= debounceMs) {
    stableState = reading;
    if (stableState == HIGH) {
      lightsOn = !lightsOn;
      digitalWrite(lightPin, lightsOn ? HIGH : LOW);
    }
  }
}
```

</details>

## 3. How Was It Made?

### Moving USB-C to the stern

In my first layout, the USB cable came out of the side of the boat. After feedback from my instructor, I rotated the Nano by 90° and moved it to the center of the stern. The cable can now run straight out of the back, leaving both sides of the hull clear.

![Stern view showing the USB-C connector centered between the two rear mounting holes](images/PCB-Usb-C-View.png)

*Figure 4. The USB-C connector belongs to the Nano module. Its position determines where the opening goes in the hull.*

### Routing the board

I drew the schematic and routed the board in **JLCEDA Pro (嘉立创 EDA 专业版)**. I placed four M3 mounting holes to match the posts inside the hull, 64 mm apart along the boat and 36 mm apart across it.

![PCB layout with red top-layer traces, blue bottom copper and the compass silkscreen](images/PCB-Layout.png)

*Figure 5. The switch sits between the bow artwork and the Nano. The two headers flank the module.*

I routed the button, light and analog signals on the top layer. The bottom layer carries 5 V to the switch and both headers. I filled the remaining bottom area with a ground plane.

![Bottom view of the PCB showing the power traces and the solder pads for the Nano, switch and headers](images/PCB-Bottom-View.png)

*Figure 6. The underside shows the two rows of Nano pins and the four mounting holes.*

### Preparing the enclosure

I split the enclosure into three colors for PLA printing. The deck clips into the hull, the cabin clips into the deck, and the blue vent inserts clip into the cabin walls. I drew the front window separately for laser cutting from **1.5 mm blue acrylic**. The window measures **28.45 × 16.80 mm**, with the two light holes 11.6 mm apart.

In Bambu Studio, I added supports under the curved hull, the cabin roof and the rim of the chimney button. When I checked the first layer, I noticed that only one end of each thin red lifebuoy band appeared in the preview. My next step is to re-slice those eight pieces and check that each arc is complete before printing. I still need to check the fit of the printed parts and test the circuit on the assembled boat.

## 4. Project Files

- [JLCEDA Pro project](models/TUG_MODEL.epro2) — schematic and PCB layout. The 3D preview uses external STEP models stored in the local component library.
- Blue acrylic window — [DXF](models/Case_Blue_Window.dxf) or [SVG](models/Case_Blue_Window.svg), both at 1:1 scale

| Color | Parts | Model | Bambu Studio slice |
| --- | --- | --- | --- |
| Blue | Hull and two vent inserts | [STL](models/3D_Print_Case_Blue.stl) | [3MF](models/3D_Print_Case_Blue.gcode.3mf) |
| White | Deck, cabin and two lifebuoys | [STL](models/3D_Print_Case_White.stl) | [3MF](models/3D_Print_Case_White.gcode.3mf) |
| Red | Chimney button and eight lifebuoy bands | [STL](models/3D_Print_Case_Red.stl) | [3MF to revise](models/3D_Print_Case_Red.gcode.3mf) |

The sliced files use a **Bambu Lab H2D with a 0.4 mm nozzle**. All three currently use the white PLA profile assigned to filament 1. Check the filament mapping for each color before printing.
