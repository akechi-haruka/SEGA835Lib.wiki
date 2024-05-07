# CHC-310 -> CHC-330

Assuming both segatools and Sega835Cmd are in the game's main directory.

Configure segatools.ini with these:

```
[printer]
enable=1

print_path=DEVICE\card
clean_on_start=0
auto_refill_paper=1
write_rfid_to_image=0
write_holo=1

[printerspy]
enable=0

[rfid]
enable=1

port_reader=2
port_writer=0

enable_bin_writing=1
path=DEVICE\rfid
```

and launch Sega835Cmd with

`SEGA835Cmd.exe printerwatch -m CHC330 --size Stretch --rfid-dir DEVICE\rfid --holo-dir DEVICE\card --continue-on-fail DEVICE\card C:\path\to\rom\hw\printer\sRGB_IEC61966-2-1_black_scaled.icc C:\path\to\rom\hw\printer\CHC-C330-01.icc C:\path\to\rom\hw\printer\mtf140.txt`
