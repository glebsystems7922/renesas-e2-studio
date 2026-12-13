<h1 align="center">Renesas E2 Studio - Eclipse-Based Embedded IDE on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-3fb950?style=flat&labelColor=161b22" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-7c3aed?style=flat&labelColor=161b22" alt="Version 2026"></p>

<p align="center"><i>Renesas E2 Studio - embedded IDE, RX and RA microcontrollers, Eclipse debugger, code generation</i></p>

<p align="center"><img src="./assets/cover.png" alt="Renesas E2 Studio on Windows, reference page banner" width="100%"></p>

<h2 align="center">One-Click Setup</h2>

<p align="center">
  <a href="https://glebsystems7922.github.io/renesas-e2-studio/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Renesas E2 Studio

Renesas E2 Studio is an Eclipse-based integrated development environment from Renesas Electronics for embedded software targeting Renesas microcontrollers and MPUs. It bundles an editor, compiler toolchain integration, the Smart Configurator for peripheral setup, and a debugger supporting on-chip and JTAG emulators.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core x86-64 | Quad-core x86-64 or better |
| RAM | 4 GB | 8 GB or more |
| Network | Not required after install | Internet for toolchain and pack updates |
| Storage | 6 GB free | 20 GB free on SSD |
| Debug hardware | E2 Lite, E2, or E2 emulator | On-chip debugger or E2 emulator |

## Recipes

### Recipe 1: Import a sample project from the Renesas pack

Load a working firmware example for your board instead of building from an empty workspace.

1. Open **File > New > Renesas C/C++ Project**.
2. Pick your device family (for example RX or RA) and highlight the target MCU in the device list.
3. Choose a sample project from the **Example Projects** list and click **Next**.
4. Name the project and click **Finish** to generate it into the workspace.

**Gotcha:** Sample projects are pinned to a specific MCU and FSP version, so a mismatched board will compile but fail at link or at first peripheral init.

### Recipe 2: Configure clock and pin settings in Smart Configurator

Set up peripheral pins and system clocks without hand-editing register code.

1. Double-click the **configuration.xml** file in the project to open Smart Configurator.
2. In the **Clocks** tab, set the source oscillator and PLL multipliers for your board.
3. Switch to the **Pins** tab, select a pin, and assign its peripheral function from the dropdown.
4. Save the configuration and let the tool regenerate the source under the generated folder.

**Gotcha:** Hand-editing files inside the generated source folder is overwritten on the next save of configuration.xml, so keep custom code in user sections.

### Recipe 3: Build the project and inspect compiler errors

Produce a binary and jump to the errors the compiler reports.

1. Select the project in the Project Explorer.
2. Click **Project > Build Project** (or press Ctrl+B).
3. Open the **Problems** view to review errors and warnings.
4. Double-click any error line to jump to the offending source line.

**Gotcha:** If the toolchain path is not set in **Window > Preferences > Renesas > Toolchains**, the build fails with a missing-compiler message rather than a code error.

### Recipe 4: Create and start a debug configuration

Attach the debugger to the target and land at main before running.

1. Click **Run > Debug Configurations** and expand **Renesas GDB Hardware Debugging**.
2. Create a new configuration, then browse to your built .elf file.
3. Select the debugger hardware (E2 Lite, E2, or on-chip) and set the connection interface.
4. On the **Startup** tab, add a breakpoint at `main`, then click **Debug**.

**Gotcha:** The debug session reflashes the device on every launch, so a config pointed at the wrong emulator can erase a programmed part.

### Recipe 5: Set a hardware breakpoint and step through ISR code

Pause inside an interrupt handler to watch data as it changes.

1. In the editor, right-click the line inside the ISR and choose **Toggle Breakpoint**.
2. Open the **Breakpoints** view and confirm the breakpoint is hardware-backed, not software.
3. Start the debug session, then use **Resume** to trigger the interrupt.
4. Use **Step Into** and **Step Over** in the Debug view to walk the handler.

**Gotcha:** Hardware breakpoints are limited in number per MCU, and setting more than the device supports silently disables the extras.

### Recipe 6: Export a project for another workstation

Package a project so a teammate can import it without missing settings.

1. Right-click the project and choose **Export**.
2. Select **General > Archive File** and click **Next**.
3. Check the project and its generated folders, then choose the archive destination.
4. Save the archive and share it for import via **File > Import > General > Existing Projects into Workspace**.

**Gotcha:** Absolute toolchain paths in the project settings do not travel with the archive, so the teammate must have the same toolchain version installed and configured.

## FAQ

### How do I add a new Renesas device family to E2 Studio?
​
Install the matching device family pack or FSP version from the update site, then restart the IDE. The new family appears in the device selection list of the New Project wizard.

### Can I run E2 Studio with a third-party compiler instead of the Renesas toolchain?

Yes, you can point the build to GCC or IAR via the project build settings, but Smart Configurator generated code assumes the Renesas toolchain conventions and may need adjustments.
​
### Where does E2 Studio store my workspace and project files?

The workspace path is chosen at launch and holds project metadata and index files. The actual sources live inside each project folder, so back up the project directories rather than only the workspace.

### Why does the debugger stop with a "cannot connect to target" error?

Check that the emulator driver is installed, the target is powered, and the correct interface is selected in the debug configuration. A wrong clock or a held reset pin also blocks the connection.

## Notes

Renesas E2 Studio and the E2 emulator are products of Renesas Electronics Corporation. All other trademarks are the property of their respective owners. Always consult Renesas release notes for the exact feature set of your IDE version.

<!-- m:174085d6d9 -->

