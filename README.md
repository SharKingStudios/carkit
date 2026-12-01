<p align="center">
  <img src="./Renders/banner.png" alt="CarKit PCB render" width="100%" />
</p>

# CarKit – Because Your RC Car Needs a Brain

### Motor control, Bluetooth input, and power handling for DIY RC builds.

CarKit is an ESP32-C3 control board for custom RC cars. It combines two DC motor channels, a servo output, an external-ESC signal, Bluetooth gamepad support, power regulation, status LEDs, and a buzzer on one board.

It is intended to keep the electronics for a small custom vehicle in one place while leaving the chassis and control behavior open to experimentation.

I wanted a reusable controller for custom RC projects so I would not have to rebuild the same motor-control, power, and Bluetooth subsystems for every chassis.

CarKit brings those functions together so the rest of a project can focus on the mechanical design and the behavior of the vehicle.

> **Where this project is at:** The PCB, gerbers, firmware, and bill of materials are included in this repository.

## Renders

<p align="center">
  <img src="./Renders/topPCBRender.png" alt="Top PCB render" width="100%" />
  <img src="./Renders/bottomPCBRender.png" alt="Bottom PCB render" width="100%" />
  <img src="./Renders/sidePCBRender.png" alt="Side PCB render" width="100%" />
  <img src="./Renders/schematic.png" alt="Schematic render" width="100%" />
  <img src="./Renders/PCBRender.png" alt="PCB routing render" width="100%" />
</p>

## Hardware Specifications

| Specification | Details |
| :--- | :--- |
| Microcontroller | ESP32-C3-WROOM-02 |
| DC motor control | Two DRV8876 motor-driver channels with PWM and direction control |
| Additional outputs | One servo PWM output and one signal output for an external BLDC ESC |
| Connectivity | Bluetooth gamepad support, Wi-Fi debug interface, and USB-C |
| Power | USB-C, barrel jack, or screw-terminal input; LM2596 5 V buck and AMS1117 3.3 V LDO |
| Status hardware | Four SK6812 RGB LEDs, power LED, and piezo buzzer |
| Expansion | Extra GPIO broken out through two 2 x 3 SMT headers |

The complete bill of materials is available in [BOM.csv](./BOM.csv).

## Firmware

Firmware is in [`Firmware/`](./Firmware/). It uses Bluepad32 for Bluetooth gamepad input and supports car and tank drive modes, configurable motor directions, optional servo and ESC outputs, RGB feedback, a buzzer, and an optional Wi-Fi configuration page.

See the [firmware README](./Firmware/README.md) for the pin map, gamepad mapping, LED behavior, and setup details.

## Contributing

Have ideas? Want a new connector, mode, sample firmware, or want to roast the layout? Open an issue or submit a pull request with suggestions.

## Disclaimer

If you overvolt it or send 48 V into something that wanted 5 V, that's on you.

## License

This project is released under the [MIT License](./LICENSE).
