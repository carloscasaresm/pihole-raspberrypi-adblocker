# 🛡️ Bloqueador de anuncios a nivel de red con Raspberry Pi 4 y Pi-hole

Proyecto práctico de redes y administración básica de Linux cuyo objetivo es **bloquear anuncios y rastreadores a nivel DNS** (empezando por el móvil Android de mi madre) usando una Raspberry Pi 4 como servidor doméstico.

---

## 🎯 Motivación
Quería resolver un problema real en casa —eliminar la publicidad invasiva en webs y apps móviles— mientras aprendía desde cero cómo funciona un servidor Linux sin entorno gráfico (*headless*), el acceso por SSH y la resolución DNS en una red local.

---

## 🧰 Hardware y software utilizado
- **Hardware:** Raspberry Pi 4 + tarjeta microSD
- **Sistema Operativo:** Raspberry Pi OS Lite (64-bit, sin entorno gráfico para mínimo consumo)
- **Software:** Pi-hole (servidor DNS + panel web de administración)
- **Upstream DNS:** Cloudflare (DNSSEC)
- **Listas de bloqueo:** StevenBlack's Unified Hosts List + HaGeZi Multi Normal

---

## 🛠️ Proceso paso a paso

1. **Preparación del sistema (Headless):** Grabación de Raspberry Pi OS Lite (64-bit) con Raspberry Pi Imager preconfigurando usuario, Wi-Fi, nombre de equipo (`pihole`) y acceso **SSH**.
2. **Conexión por SSH y actualización:** Acceso remoto desde Windows PowerShell y actualización de paquetes con `sudo apt update && sudo apt upgrade -y`.
3. **Instalación de Pi-hole:** Configuración mediante el instalador oficial seleccionando la interfaz Wi-Fi (`wlan0`), Cloudflare como DNS upstream y el panel web de estadísticas.
4. **Reserva de IP estática (Static DHCP):** Configuración en el router para asociar la dirección MAC de la Raspberry Pi a una IP local fija, evitando que cambie tras un reinicio.
5. **Configuración en Android:** Asignación manual del DNS local de la Raspberry Pi en la red Wi-Fi del móvil (sin DNS secundario externo para evitar fugas de anuncios).
6. **Ampliación de listas:** Incorporación de la lista comunitaria *HaGeZi Multi Normal* y actualización de Gravity.

---

## 🧩 Problemas encontrados y cómo los resolví
- **Resolución mDNS (`.local`):** Al principio `ssh carlos@pihole.local` no resolvía el host en mi red. Lo diagnostiqué revisando la tabla ARP (`arp -a`) y localizando la IP privada de la Raspberry directamente en el panel del router.
- **Interfaz de red:** Al usar Wi-Fi en lugar de Ethernet, seleccioné explícitamente `wlan0` en el instalador de Pi-hole para que escuchara en la interfaz correcta.
- **Estabilidad tras reinicios:** Fijé la IP mediante *Static DHCP* por dirección MAC en el router para asegurar que el móvil nunca pierda conexión si se reinicia el router.

---

## 📊 Resultados iniciales
En las primeras pruebas de navegación y uso de apps en Android:
- **Consultas bloqueadas:** **38,9%** (1.362 de 3.504 peticiones bloqueadas)
- **Uso de memoria RAM en la Raspberry Pi 4:** **1,4%**

<img width="1901" height="863" alt="image" src="https://github.com/user-attachments/assets/2ac84763-e698-4b2a-b407-9420f5713c61" />

---

## 📚 Qué he aprendido con este proyecto
- Cómo funciona la resolución **DNS** y el bloqueo de anuncios a nivel de red.
- Administración básica de **Linux** por terminal (`apt`, `sudo`, tuberías `|`) y acceso remoto con **SSH**.
- Conceptos de redes locales: **IP privada vs. IP pública**, tabla **ARP**, direcciones **MAC** y **Static DHCP**.

