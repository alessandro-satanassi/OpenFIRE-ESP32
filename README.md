# OpenFIRE ESP32

[English](#english) · [Italiano](#italiano)

<a id="english"></a>

## English

OpenFIRE ESP32 is the firmware and configuration ecosystem for the lightgun, the dongle and the pedal on supported ESP32-S3 boards, and for the video scope and its Scope Dongle on ESP32-C5 boards. This repository hosts the [central hub](https://alessandro-satanassi.github.io/OpenFIRE-ESP32/?lang=en).

- [Web Flasher](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebFlasher/?lang=en): install or update Lightgun, Dongle, Pedal, Scope and Scope Dongle firmware. Select the exact board and memory variant. One lightgun image supports DFRobot/Wii, PAJ7025R2 and PAJ7025R3; select the camera afterwards in the WebApp. **Base Update** keeps your settings; **Clean Install** erases all settings and calibrations.
- [Configuration WebApp](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=en): use Chrome or Edge on a computer and connect the lightgun's USB serial port or its paired dongle. The page opens the WebApp made for the firmware installed in the gun.
- [Tools and downloads](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-Tools/?lang=en): utilities and downloads, including the compatible desktop App and the [OpenFIRE Scope Daemon](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-Tools/?lang=en#scope-daemon), the PC program that sends the game video to the scopes.
- Hardware: [PICON-AS](https://alessandro-satanassi.github.io/OpenFIRE-PICON-AS-ESP32/?lang=en), the reference lightgun · [OpenFIRE-Scope-3D](https://github.com/alessandro-satanassi/OpenFIRE-Scope-3D#-english), the 3D enclosure of the scope.
- [Firmware and user guides](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32#english-version) · [Wiki](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/wiki/Home_EN) · [Getting Started](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32#getting-started) · [Common Problems](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/blob/main/lightgun/src/README.md#common-problems)

For offline configuration, hold **B** at lightgun startup for about **2 seconds**. Join **OpenFIRE_Config**, accept using the network without Internet, then open **http://openfire.local/** or **http://192.168.4.1/** in your normal browser. With USB NCM on a supported computer, use **http://192.168.7.1/**. Save and restart normally afterwards.

Hold **Trigger + A** at startup for about **2 seconds** to prepare the gun for firmware flashing through its own USB OTG port. For a blank board or recovery, use its physical BOOT/RESET procedure.

When upgrading from 6.2.1, a clean installation is recommended: note your settings first, then configure and calibrate again. Use the same release for gun, dongle, pedal, scope and Scope Dongle. Configuration Apps for earlier firmware do not work with the new protocol.

---

<a id="italiano"></a>

## Italiano

OpenFIRE ESP32 è l'ecosistema firmware e di configurazione per lightgun, dongle e pedale su schede ESP32-S3 supportate, e per il mirino video e il suo Scope Dongle su schede ESP32-C5. Questo repository ospita l'[hub centrale](https://alessandro-satanassi.github.io/OpenFIRE-ESP32/?lang=it).

- [Web Flasher](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebFlasher/?lang=it): installa o aggiorna il firmware di Lightgun, Dongle, Pedal, Scope e Scope Dongle. Seleziona la scheda e la variante di memoria esatte. Una sola immagine lightgun supporta DFRobot/Wii, PAJ7025R2 e PAJ7025R3; la telecamera si sceglie poi nella WebApp. **Aggiornamento Base** conserva le impostazioni; **Installazione Pulita** elimina tutte le impostazioni e calibrazioni.
- [WebApp di configurazione](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=it): usa Chrome o Edge su computer e collega la seriale USB della lightgun o del suo dongle associato. La pagina apre la WebApp fatta per il firmware installato nella pistola.
- [Tools e download](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-Tools/?lang=it): utilità e download, tra cui l'App desktop compatibile e l'[OpenFIRE Scope Daemon](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-Tools/?lang=it#scope-daemon), il programma per PC che manda il video del gioco ai mirini.
- Hardware: [PICON-AS](https://alessandro-satanassi.github.io/OpenFIRE-PICON-AS-ESP32/?lang=it), la lightgun di riferimento · [OpenFIRE-Scope-3D](https://github.com/alessandro-satanassi/OpenFIRE-Scope-3D#-italiano), l'involucro 3D del mirino.
- [Firmware e guide utente](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32#versione-italiana) · [Wiki](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/wiki/Home_IT) · [Primi passi](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32#primi-passi) · [Problemi comuni](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/blob/main/lightgun/src/README.md#problemi-comuni-italiano)

Per la configurazione offline tieni premuto **B** all'avvio della lightgun per circa **2 secondi**. Collegati a **OpenFIRE_Config**, accetta di usare la rete senza Internet, poi apri **http://openfire.local/** oppure **http://192.168.4.1/** nel browser normale. Con USB NCM su un computer supportato usa **http://192.168.7.1/**. Al termine salva e riavvia normalmente.

Tieni premuti **Grilletto + A** all'avvio per circa **2 secondi** per predisporre la pistola al flashing tramite la propria porta USB OTG. Per una scheda vuota o il recupero usa la procedura BOOT/RESET fisica.

Passando dalla 6.2.1 è consigliata un'installazione pulita: annota prima le impostazioni, poi configura e calibra nuovamente. Usa la stessa release per pistola, dongle, pedale, mirino e Scope Dongle. Le App di configurazione dei firmware precedenti non funzionano con il nuovo protocollo.

## Shooting Gallery — game / gioco

### English

The home page has an **OpenFIRE Shooting Gallery** panel. The desktop version for Windows, Linux and macOS is on [itch.io](https://alessandro-satanassi.itch.io/openfire-shootinggallery), and the web version also opens from itch.io: this repository holds only the preview image (`images/shooting-gallery-preview.png`).

### Italiano

La home ha il pannello **OpenFIRE Shooting Gallery**. La versione desktop per Windows, Linux e macOS è su [itch.io](https://alessandro-satanassi.itch.io/openfire-shootinggallery), e anche la versione web si apre da itch.io: questo repository contiene solo l'immagine di anteprima (`images/shooting-gallery-preview.png`).
