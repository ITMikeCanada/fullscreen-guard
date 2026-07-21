# Fullscreen Guard

**Stops fullscreen video from going black when you hover taskbar previews on Windows.**

Watching a movie on your TV or second monitor while you work? Every time you
hover a taskbar preview on your main screen, Windows blanks the fullscreen
video for a moment (a feature called Aero Peek). Fullscreen Guard tells
Windows to leave fullscreen windows alone: your video stays solid, and Peek
keeps working normally for everything else.

![Fullscreen Guard](media/screenshot.png)

## Get it

**[Microsoft Store — $2.99](https://apps.microsoft.com/detail/9NLQRCKLW00S)**

## How it works

- Watches for windows that go fullscreen on any monitor (`SetWinEventHook`)
- Tags them with the per-window DWM attribute `DWMWA_EXCLUDED_FROM_PEEK`
- Untags when they leave fullscreen
- Works with VLC, Netflix/YouTube in any browser, mpv, MPC-HC, PotPlayer,
  borderless games

Native code. ~0% CPU, a few MB of RAM, no admin rights, no internet access,
no data collection. Lives in the system tray; pause it any time.

## FAQ

**The screen still goes black when an app asks for admin permission.**
That's the UAC Secure Desktop: Windows switches the entire session to a
protected desktop no application is allowed to draw on. It's a deliberate
security feature and no app can prevent it, including this one.

## Privacy

Fullscreen Guard collects nothing. See [PRIVACY.md](PRIVACY.md).
