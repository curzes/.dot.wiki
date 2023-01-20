Se till att användaren är med i användargruppen adbusers

```
sudo usermod -aG adbusers <namn>
```
Bekräfta att din användare är med i användargruppen

```
groups <namn>
```

Gå in i telefonens inställningar aktiverar debug-mode och aktivera USB-felsökning. Koppla in telefonen i datorn med USB-kabeln, och välj USB-inställningen "PTP". Nu borde mobilen hittas med kommandot:

```
adb devices
```

Med följande kommandot kommer du in i mobilens skal.

```
adb shell
```
Starta om adb-servern
```
adb kill-server
adb start-server
```

Lista alla paket som är installerade. Lista alla paket som är inaktiverade:
```
pm list packages

pm list packages -d
```

Avinstallera ett program:
```
pm disable-user --user 0 <package name> (ex: com.android.chrome)

pm uninstall --user 0 <package name> (ex: com.android.chrome)
```

Om du inte vet vad namnet är på ett paket kör följande kommando och klicka på programet. Avsluta körningen och kolla igenom det som outputas, du kommer att se något i stil med ex: "org.videolan.vlc". Det är namnet på VLC mediaspelare. 

```
logcat|grep cmp
```

