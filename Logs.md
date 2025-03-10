To access the last 50 Kwin logs, run
```
journalctl -t kwin_wayland | tail -n 50
```

To see new logs in real time as they're being reported, run
```
journalctl -t kwin_wayland -f
```

If you're running X11, replace `kwin_wayland` with `kwin_x11`.