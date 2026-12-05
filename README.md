# goyaosk - on-screen keyboard for WinPE on the Galaxy Tab 3 Lite (goyawifi)

A touch keyboard for WinPE (Windows 8 / RT, ARM32) on the Samsung Galaxy Tab 3 Lite 7.0 Wi-Fi (SM-T110,
goyawifi) running [edk2-goyawifi](https://github.com/samsung-goya/edk2-goyawifi), modelled on
[rossaosk](https://github.com/notnoelchannel2/rossaosk). WinPE has no osk.exe or TabTip, so this small
Win32 program (no C runtime, ~14 KB) docks a keyboard at the bottom of the 1024x600 screen and types into the
window in front with `SendInput`.

- `goyaosk.exe /shell`: WinPE shell from `winpeshl.ini`; starts `cmd /k startnet.cmd` above the keyboard, never exits.
- `goyaosk.exe`: keyboard only, for whatever window is in front. `/probe` exits with 0x5050.
- Touch through Windows 8 pointer messages (goyatouch) or mouse clicks; the window never takes focus.
- Unicode characters for printable keys; real key presses for Ctrl, Esc, Tab, Enter, Home/End, Del, arrows.
- Sticky Shift and Ctrl; double-tap Shift = Caps lock. Backspace, Del and arrows repeat while held.
- `Hide` folds it into a "Keyboard" tab in the bottom-right corner (tap to restore); the console resizes.
- QuickEdit off in the console. Log: `goyaosk.log` next to `\sources\boot.wim` on the card.

## Download

[Releases](https://github.com/samsung-goya/goyaosk/releases) carry `goyaosk.exe` built by CI from the tagged
source. It is **not signed**: on Windows RT an unsigned image does not start, so either

- use the copy signed with the Goya test certificate from edk2-goyawifi (`signed-drivers` branch, or the
  `goya-drivers-signed` CI artifact), or
- sign it yourself (`bash build.sh --sign` signs with a throwaway certificate).

Either way the boot configuration needs `testsigning on`.

## Build

Linux or WSL: `bash build.sh` (needs clang, lld, llvm, mingw-w64-common) -> `out/goyaosk.exe`, ARM32 Thumb-2 for the
Cortex-A9 (no hardware divide; MulDiv instead), subsystem 6.02, load config (`loadcfg.c`; WinPE on ARM refuses
CRT-less images without one), `.pdata`. `bash build.sh --sign` also signs it locally (osslsigncode, openssl).

## Use on the tablet

edk2-goyawifi's `WinRT/winpe/make-goya-sd.cmd` installs it into boot.wim and writes `winpeshl.ini` when
`goyaosk.exe` is next to the script or in `..\drivers` (as in the goyawifi kit).

## License

MIT, see [LICENSE](LICENSE). History: started in edk2-goyawifi (`WinRT/goyaosk`), moved here with its history.
