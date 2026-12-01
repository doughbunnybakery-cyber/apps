# Azure launcher

A PS2-era, Y2K-styled home screen launcher.

## Downloads

- [**Azure-launcher.apk**](https://github.com/doughbunnybakery-cyber/apps/raw/main/Azure-launcher.apk): Android TV boxes and BlueStacks. Sideload it, then press Home and pick *Azure*.
- [**Azure-launcher.exe**](https://github.com/doughbunnybakery-cyber/apps/raw/main/Azure-launcher.exe): Windows (portable, no install). Lists your Start Menu programs.
  Windows may warn that the file is unsigned: choose *More info → Run anyway*.

## Controls

Arrows to move, OK/Enter to open, hold OK/Enter (or Menu) for options, Back/Esc to go back.
On Windows: F11 toggles fullscreen, Ctrl+Q quits.

## Troubleshooting

- **Android / BlueStacks:** if the 3D background crashes the graphics driver, the launcher restarts
  in safe mode (static background) and shows why it closed. *System → Visual FX → Full* retries full effects.
- **Windows:** if the graphics driver fails, it relaunches with hardware acceleration off. If it still
  won't start, a log is written to `%APPDATA%\Azure\azure-log.txt`.
