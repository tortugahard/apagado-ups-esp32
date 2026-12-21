# Apagado automático por corte de luz con ESP32

**[English below](#automatic-power-outage-shutdown-with-an-esp32)**

Mi UPS tiene puerto RS232, pero no responde: ni con NUT ni con el software del fabricante. Este proyecto apaga mis servidores en orden cuando se corta la luz, les corta la alimentación y los vuelve a encender cuando la red es estable, con un ESP32, ESPHome y Home Assistant.

▶️ **Video:** [Mi UPS no se comunica, así que un ESP32 apaga mis servidores](https://youtu.be/KCRgcNUznHE)
📺 [YouTube](https://www.youtube.com/@TortugaHard) · 📷 [Instagram](https://www.instagram.com/tortugahard/) · 🌐 [tortugahard.com](https://tortugahard.com)

> ⚠️ **Antes de usarlo.** Se entrega sin garantía y lo usas bajo tu responsabilidad. Está probado en una sola instalación, la mía: adáptalo y pruébalo en la tuya antes de confiarle tus equipos o tus datos. El montaje trabaja con tensión de red: **los trabajos eléctricos los tiene que hacer alguien capacitado. Ante la duda, un electricista matriculado.**

## Cómo funciona

1. **Detecta el corte** con una votación de 2 sobre 3: un cargador USB enchufado a la red, la potencia de entrada de la UPS y el ping a dos equipos sin respaldo.
2. **Apaga en orden:** Home Assistant apaga primero Unraid y después Proxmox. Como Home Assistant corre en Proxmox, se apaga con él.
3. **El ESP32 sigue solo.** Corta cada equipo únicamente si no hay red y si el equipo está realmente apagado (lo sabe por los 5 V de su fuente). Si un equipo no se apagó a tiempo, no lo corta.
4. **Reenciende:** con 15 minutos de red estable, devuelve la energía de a un equipo por vez.

Los equipos van al contacto **normalmente cerrado** de los relés: si el ESP32 falla, siguen alimentados.

## Archivos

| Archivo | Qué es |
| --- | --- |
| `esphome/apagado-unraid-proxmox.yaml` | Configuración del ESP32 |
| `esphome/secrets.yaml.example` | Claves que tienes que completar |
| `home-assistant/apagado_ups.yaml` | *Package* con ayudantes, comandos, avisos y automatizaciones |
| `home-assistant/secrets.yaml.example` | Token de Proxmox |

El esquema de la electrónica se agregará más adelante. Mientras tanto, estas son las conexiones:

| Desde | Hasta | Notas |
| --- | --- | --- |
| Cargador USB, +5 V | 4K7 → GPIO34 | Cargador enchufado directo a la red, fuera de la UPS |
| GPIO34 | 6K8 → GND | Deja unos 3 V en el pin |
| Cargador USB, GND | GND del ESP32 | Masa común |
| 5 V Molex/SATA de Unraid, Proxmox y PC | 1 kΩ → entradas 1, 2 y 3 del PC817 | Resistencia junto al conector, dentro del gabinete |
| Salidas 1, 2 y 3 del PC817 | GPIO32, GPIO33 y GPIO13 | Equipo encendido = pin en bajo |
| GPIO26, GPIO27 y GPIO25 | Relés de Unraid, Proxmox y PC | Relés de 3 V alimentados a 3,3 V |

## Instalación

1. **ESP32:** copia el YAML a ESPHome, crea tu `secrets.yaml` a partir del ejemplo e instala.
2. **Home Assistant:** copia `apagado_ups.yaml` a `/config/packages/` y activa los *packages* en `configuration.yaml`:
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
3. **Reemplaza** las entidades, las IP, la clave SSH y el nombre del teléfono. La lista está al principio del archivo.
4. **Unraid:** crea una clave SSH solo para esto y limítala a un único comando en `authorized_keys`. Así, aunque alguien la obtenga, solo puede apagar el servidor:
   ```
   command="/usr/local/sbin/powerdown",no-port-forwarding,no-X11-forwarding,no-agent-forwarding,no-pty ssh-ed25519 AAAA... home-assistant
   ```
5. **Proxmox:** crea un usuario y un token con un rol que tenga solo `Sys.PowerMgmt` sobre `/nodes/NOMBRE_DEL_NODO`.
6. **BIOS:** activa "Restore on AC Power Loss" en los equipos que tienen que arrancar solos.

## Qué ajustar

| Parámetro | Valor inicial | Dónde | Para qué |
| --- | --- | --- | --- |
| Umbral de entrada de la UPS | 20 W | Automatización | Por debajo de este valor, la UPS está sin entrada |
| Duración del corte | 20 s | Automatización | Ignora los microcortes |
| Espera a Unraid | 15 min | Automatización | Si no se apagó en ese tiempo, no se corta |
| Límite apagado Proxmox | 10 min | Home Assistant | Igual, para Proxmox |
| Red estable para reencender | 15 min | Home Assistant | Evita arrancar con la red inestable |
| Corte de reencendido | 60 s | Home Assistant | Segundos sin energía para que el equipo arranque al volver |
| `espera_entre_equipos` | 10 s | YAML del ESP32 | Auméntala si un equipo necesita que el anterior ya esté listo |

Mide cuánto tardan **tus** equipos en apagarse y cuánto dura **tu** batería antes de definir los tiempos.

## Cómo probarlo

1. Activa **Apagado UPS - modo prueba**: recorre la secuencia con tiempos cortos y no apaga ningún servidor.
2. Desenchufa el cargador y simula una segunda señal de corte.
3. Al terminar, llama a la acción `esphome.apagado_unraid_proxmox_cancelar_secuencia` y **desactiva el modo prueba. Si queda activado, los servidores no se apagan en un corte real.**
4. Recién después, haz una prueba real, con copias de seguridad al día.

## Límites conocidos

- **El medidor de entrada puede mentir.** Si se alimenta antes de la UPS, se apaga con el corte y Home Assistant puede seguir mostrando el último valor. Por eso el corte de red se decide con dos señales de tres.
- **UPS sin entrada con red presente:** los servidores se apagan, pero el ESP32 no los corta ni los reenciende, porque para él la red nunca se fue. Hay que encenderlos a mano. Pero si el medidor se queda congelado con la red presente (por ejemplo, si salta el termomagnético de la UPS), el apagado no se dispara.
- **El canal de la PC** está listo en el ESP32, pero la automatización publicada no lo usa.

## Licencia

[MIT](LICENSE). Puedes usarlo, modificarlo y compartirlo conservando el aviso de autoría. Si te sirvió, cuéntalo en los comentarios del video.

---

# Automatic power-outage shutdown with an ESP32

My UPS has an RS232 port, but it won't respond: not to NUT, not to the vendor's software. This project shuts my servers down in order when power goes out, cuts their supply and powers them back on once mains is stable, using an ESP32, ESPHome and Home Assistant.

▶️ **Video (Spanish, English subtitles):** [My UPS won't talk, so an ESP32 shuts down my servers](https://youtu.be/KCRgcNUznHE)

> ⚠️ **Before you use it.** Provided without warranty, use it at your own risk. It has been tested on a single installation, mine: adapt it and test it on yours before trusting it with your equipment or data. The build involves mains voltage: **electrical work must be done by a qualified person.**

## How it works

1. **Detects the outage** with a 2-out-of-3 vote: a USB charger plugged into mains, the UPS input power, and pings to two devices without backup.
2. **Shuts down in order:** Home Assistant shuts down Unraid first, then Proxmox. Home Assistant runs on Proxmox, so it goes down with it.
3. **The ESP32 carries on alone.** It cuts each machine only if mains is gone and the machine is really off (it reads the 5 V rail of its power supply). If a machine did not shut down in time, it is not cut.
4. **Powers back on:** after 15 minutes of stable mains, one machine at a time.

Machines are wired to the **normally closed** relay contacts: if the ESP32 dies, they stay powered.

## Files

| File | What it is |
| --- | --- |
| `esphome/apagado-unraid-proxmox.yaml` | ESP32 configuration |
| `esphome/secrets.yaml.example` | Secrets you have to fill in |
| `home-assistant/apagado_ups.yaml` | Package with helpers, commands, notifications and automations |
| `home-assistant/secrets.yaml.example` | Proxmox token |

The schematic will be added later. Meanwhile, these are the connections:

| From | To | Notes |
| --- | --- | --- |
| USB charger, +5 V | 4K7 → GPIO34 | Charger plugged straight into mains, outside the UPS |
| GPIO34 | 6K8 → GND | Leaves about 3 V at the pin |
| USB charger, GND | ESP32 GND | Common ground |
| 5 V Molex/SATA from Unraid, Proxmox and PC | 1 kΩ → PC817 inputs 1, 2 and 3 | Resistor next to the plug, inside the case |
| PC817 outputs 1, 2 and 3 | GPIO32, GPIO33 and GPIO13 | Machine on = pin low |
| GPIO26, GPIO27 and GPIO25 | Unraid, Proxmox and PC relays | 3 V relays powered from 3.3 V |

## Installation

1. **ESP32:** copy the YAML into ESPHome, create your `secrets.yaml` from the example and install.
2. **Home Assistant:** copy `apagado_ups.yaml` to `/config/packages/` and enable packages in `configuration.yaml` (see the snippet above).
3. **Replace** the entities, IP addresses, SSH key and phone name. The list is at the top of the file.
4. **Unraid:** create an SSH key just for this and restrict it to a single command in `authorized_keys` (see above). Even if someone gets the key, all they can do is shut the server down.
5. **Proxmox:** create a user and a token with a role that only has `Sys.PowerMgmt` on `/nodes/YOUR_NODE`.
6. **BIOS:** enable "Restore on AC Power Loss" on the machines that must boot by themselves.

## What to adjust

| Parameter | Default | Where | Purpose |
| --- | --- | --- | --- |
| UPS input threshold | 20 W | Automation | Below this value the UPS has no input |
| Outage duration | 20 s | Automation | Ignores short dips |
| Wait for Unraid | 15 min | Automation | If it is not off by then, it is not cut |
| Límite apagado Proxmox | 10 min | Home Assistant | Same, for Proxmox |
| Red estable para reencender | 15 min | Home Assistant | Avoids booting on unstable mains |
| Corte de reencendido | 60 s | Home Assistant | Seconds without power so the machine boots when it returns |
| `espera_entre_equipos` | 10 s | ESP32 YAML | Increase it if a machine needs the previous one ready |

Measure how long **your** machines take to shut down and how long **your** battery lasts before setting the timings.

## How to test it

1. Turn on **Apagado UPS - modo prueba** (test mode): it runs the sequence with short timings and shuts down no server.
2. Unplug the charger and simulate a second outage signal.
3. When done, call the `esphome.apagado_unraid_proxmox_cancelar_secuencia` action and **turn test mode off. If you leave it on, the servers will not shut down in a real outage.**
4. Only then run a real test, with up-to-date backups.

## Known limitations

- **The input meter can lie.** If it is powered from before the UPS, it dies with the outage and Home Assistant may keep showing the last value. That is why a mains outage needs two signals out of three.
- **UPS without input while mains is present:** the servers shut down, but the ESP32 neither cuts them nor powers them back on, because for it mains never left. They have to be turned on by hand. But if the meter freezes while mains is present (for example, if the UPS breaker trips), the shutdown is not triggered.
- **The PC channel** is ready on the ESP32, but the published automation does not use it.

## License

[MIT](LICENSE). Use it, modify it and share it, keeping the copyright notice. If it helped you, let me know in the video comments.
