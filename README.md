# Custom_MCU
Custom MCU built based on Onion datasheet

• Plan pinouts and select parts: Choose an MCU (such as an STM32, MSPM0, or ATtiny) that fits your I/O, memory, and voltage needs. Use built-in KiCad libraries or create a custom symbol and land pattern/footprint matching the datasheet.

• Build essential support circuits: Include voltage regulation, decoupling/bypass capacitors close to power pins, external crystals/oscillators if needed, reset/boot configuration pins, and a programming/debug header (such as SWD, UPDI, or a USB-to-UART bridge).

• Set design rules and constraints: Configure track width, spacing/clearance, via sizes, and layer stackup based on your PCB manufacturer's capabilities (keeping margins above minimum tolerances for reliability).

• Route and verify: Place components to keep high-speed/sensitive signals and decoupling loops short, use solid ground planes, and run Electrical Rules Check (ERC) in the schematic and Design Rules Check (DRC) in the layout before exporting Gerbers and drill files
