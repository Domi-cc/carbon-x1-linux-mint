# ThinkPad X1 Carbon Gen 14 unter Linux Mint

Setup-Skript für ein ThinkPad X1 Carbon Gen 14 (Intel Panther Lake) mit Linux Mint 22.x Cinnamon. Auf einer frischen Installation friert die Session nach dem Login ein, außerdem fehlt der Ton. Das Skript behebt beides (Boot-Parameter für den xe-Treiber, aktueller HWE-Kernel ab 7.0) und ergänzt aktuelle SOF-Audio-Firmware, Firmware-Updates über LVFS, power-profiles-daemon und eine korrekte Skalierung für die Wayland-Session.

Getestet mit:

- ThinkPad X1 Carbon Gen 14, Machine Type 21V7CTO1WW, OLED-Panel Samsung ATNA40HQ09
- Linux Mint 22.3 Cinnamon (Basis Ubuntu 24.04)
- HWE-Kernel 7.0.0-44 (Sound läuft); mit HWE 6.17 gab es nur den Dummy Output
- sof-bin 2025.12.2
- Stand: Dezember 2026

## Hintergrund

### Display

Das Samsung-OLED-Panel beherrscht PSR (Panel Self Refresh) und Panel Replay. Beides ist im xe-Treiber für Panther Lake noch nicht sauber: mit PSR friert die Session direkt nach dem Login ein (schwarzer Bildschirm, Maus tot), mit Panel Replay bleiben nach Idle-Phasen Reste des alten Frames im Bild stehen. `xe.enable_psr=0` allein reicht nicht, weil dann stillschweigend Panel Replay einspringt. Beide Parameter müssen aus. `enable_dc` und `enable_fbc` sind nicht nötig, das wurde einzeln gegengeprüft. Ermittelt wurde das alles unter Kernel 6.17. Unter 7.0 bleiben beide Parameter gesetzt; ob es dort auch ohne sie geht, ist nicht erneut getestet.

### Audio

Die Cirrus-Codecs hängen am SoundWire-Bus. Dem HWE-Kernel 6.17 fehlte die ACPI-Match-Tabelle für diese Konfiguration, es gab nur den Dummy Output. Frühere Versionen des Skripts haben deshalb Ubuntus OEM-Kernel `linux-oem-24.04d` installiert. Ab HWE-Kernel 7.0 läuft der Sound mit dem regulären Kernel. `linux-oem-24.04d` ist seit Ende November 2026 ohnehin nur noch ein Verweis auf `linux-generic-hwe-24.04` und zieht keinen eigenen OEM-Kernel mehr nach. Das Skript stellt daher nur noch sicher, dass der HWE-Kernel aktuell ist.

### Wayland

Unter Cinnamon on Wayland meldet Muffin die `xdg_output`-Größe im physischen Layout-Modus falsch, Firefox rendert deshalb mit Scale 1 und ist unscharf. Der logische Layout-Modus über `experimental-features` behebt das. Electron-Anwendungen wie VS Code sind in der Wayland-Session davon unabhängig weiterhin nicht brauchbar, X11 bleibt daher die Standard-Session.

## Was das Skript macht

1. Trägt `xe.enable_psr=0 xe.enable_panel_replay=0` in `/etc/default/grub` ein und führt `update-grub` aus. Die Originaldatei wird beim ersten Lauf nach `/etc/default/grub.orig` gesichert, ein vorhandenes Backup wird nicht überschrieben.
2. Installiert bzw. aktualisiert den HWE-Kernel (`linux-generic-hwe-24.04` samt Headern) und meldet, ob ein Kernel ab 7.0 installiert ist. Den Standardeintrag im GRUB-Menü fasst das Skript nicht an, Mint startet ohnehin den neuesten Kernel.
3. Lädt sof-bin 2025.12.2 von GitHub und installiert die Firmware per `make install` nach `/lib/firmware/intel/`. Das geschieht an der Paketverwaltung vorbei und überschreibt Dateien aus `firmware-sof-signed`; ein späteres Update dieses Pakets kann sie wieder ersetzen. Anschließend wird das initramfs aller installierten Kernel neu gebaut.
4. Stellt sicher, dass fwupd installiert ist, aktualisiert die LVFS-Metadaten und listet verfügbare Firmware-Updates auf. Installiert wird nichts.
5. Installiert und aktiviert power-profiles-daemon.
6. Setzt für den ausführenden Benutzer `org.cinnamon.muffin experimental-features` auf `['scale-monitor-framebuffer']` (logischer Layout-Modus, ein vorhandener Wert wird ersetzt). Wirkt nur in der Wayland-Session, auf X11 nicht.

Mit `--with-xfce` wird zusätzlich XFCE als Fallback-Desktop installiert (`xfce4`, `xfce4-goodies`, `xfce4-power-manager`).

Das Skript lässt sich mehrfach ausführen: Boot-Parameter werden nur einmal eingetragen, Pakete nur bei Bedarf installiert oder aktualisiert. Die SOF-Firmware wird bei jedem Lauf neu installiert. Bricht das Skript ab, bleiben die bereits ausgeführten Schritte wirksam.

## Umstieg von einer früheren Version

Bis Dezember 2026 hat das Skript den OEM-Kernel 6.17 installiert und per `GRUB_DEFAULT=saved` fest als Standard gesetzt. Damit startet auch nach Kernel-Updates weiter der alte 6.17er. Ein erneuter Lauf der aktuellen Version räumt das auf: Zeigt der gespeicherte Eintrag auf einen `-oem`-Kernel, stellt das Skript auf `GRUB_DEFAULT=0` um und löscht den Eintrag, danach startet wieder der neueste Kernel. Die Parameter `xe.enable_dc=0` und `xe.enable_fbc=0` aus noch älteren Versionen werden ebenfalls entfernt.

Die alten OEM-Kernel bleiben installiert und im GRUB-Menü wählbar. Wer sie nicht mehr braucht, entfernt sie über die Aktualisierungsverwaltung (Ansicht › Linux-Kernel). Das Paket `linux-oem-24.04d` kann bleiben, es zieht inzwischen nur den HWE-Kernel nach.

## Voraussetzungen

- Linux Mint 22.x Cinnamon mit HWE-Kernel. Gedacht für eine frische Installation; auf einem bereits eingerichteten System vorher `/etc/default/grub` ansehen, das Skript erwartet die Standardzeile `GRUB_CMDLINE_LINUX_DEFAULT="…"`.
- Internetverbindung (Paketquellen, sof-bin von GitHub, LVFS-Metadaten)
- Benutzer mit sudo-Rechten (das Skript nicht als root starten)
- `make`, `wget`, `tar`, `dmidecode` und `gsettings` sind auf Linux Mint vorinstalliert

## Verwendung

```bash
git clone https://github.com/Domi-cc/carbon-x1-linux-mint.git
cd carbon-x1-linux-mint
./install.sh               # Standard-Setup
./install.sh --with-xfce   # zusätzlich XFCE
sudo reboot
```

Meldet sich das Gerät per DMI nicht als X1 Carbon, fragt das Skript vor dem Start nach, ob es trotzdem weitermachen soll (`j` zum Fortfahren). Andere X1-Carbon-Generationen werden dabei nicht unterschieden. `./install.sh --help` gibt den Kommentarblock am Anfang des Skripts aus, dort stehen die Hintergrundinformationen noch einmal ausführlicher.

Für andere Panther-Lake-Geräte: Die xe-Parameter aus Schritt 1 sind nicht Lenovo-spezifisch und lassen sich auch von Hand setzen (in `/etc/default/grub` an `GRUB_CMDLINE_LINUX_DEFAULT` anhängen, danach `sudo update-grub`). Ob der Sound dort mit Kernel 7.0 läuft, hängt von der Codec-Konfiguration ab und ist ungetestet.

## Nach dem Neustart

Mint startet den neuesten installierten Kernel, nach dem Skript also 7.0 oder neuer. In der Cinnamon-Session (X11) sollten Display und Audio laufen. Beim allerersten Login fehlt gelegentlich das Panel, ein zweiter Neustart behebt das.

Kontrolle:

```bash
uname -r              # 7.0 oder neuer, endet auf -generic
cat /proc/cmdline     # enthält enable_psr=0 enable_panel_replay=0
aplay -l              # listet mehr als nur HDMI-Geräte
sudo head -2 /sys/kernel/debug/dri/0000:00:02.0/eDP-1/i915_psr_status   # PSR mode: disabled
```

Firmware-Updates werden vom Skript nur angezeigt, nicht installiert:

```bash
sudo fwupdmgr update
```

## Wenn etwas nicht funktioniert

GRUB-Menü einblenden: Mint versteckt das Bootmenü. Direkt nach dem Lenovo-Logo `Esc` drücken oder `Shift` gedrückt halten, dann „Advanced options“ öffnen. Dort lassen sich alle installierten Kernel manuell starten.

Alter Kernel gestartet: Zeigt `uname -r` eine Version unter 7.0 oder einen `-oem`-Kernel, steht in `/etc/default/grub` vermutlich noch `GRUB_DEFAULT=saved` mit einem alten gespeicherten Eintrag. Das Skript stellt das nur um, wenn der Eintrag auf einen OEM-Kernel zeigt. Sonst `GRUB_DEFAULT=0` von Hand eintragen und `sudo update-grub` ausführen. Hat das Skript in Schritt 2 gewarnt, dass kein Kernel ab 7.0 installiert ist, zuerst `sudo apt update && sudo apt install linux-generic-hwe-24.04` prüfen.

Session friert weiterhin ein: Mit `cat /proc/cmdline` prüfen, ob beide `xe.`-Parameter ankommen. Falls nicht, im GRUB-Menü mit `e` die Kernelzeile bearbeiten und die Parameter für diesen Start von Hand anhängen.

GRUB-Konfiguration zurücksetzen:

```bash
sudo cp /etc/default/grub.orig /etc/default/grub
sudo update-grub
```

## Bewusst nicht enthalten

- kisak-mesa-PPA: Mesa 26.x ändert auf Panther Lake nichts an den Artefakten.
- Firefox-Einstellungen (`about:config`): profilabhängig, kein Systemsetup.

## Lizenz

Apache License 2.0, siehe [LICENSE](LICENSE).
