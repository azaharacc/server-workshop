# CONFIGURACIÓN SERVIDOR PORTABLE

29.11.25. Taller Einxs [L'intangible a les mans: com muntar una servidora web portàtil](https://einxs.cat/servidora-web-azahara-cerezo). Hangar (Barcelona)

18.10.25. Taller [Tecnologías mínimas - Cómo tener un servidor y conseguir energía](https://www.tabakalera.eus/es/tecnologias-minimas/). Medialab Tabakalera (Donosti)

## Índice
- [Materiales necesarios](#materiales-necesarios)
- [Configuración sistema operativo](#sistema-operativo)
- [Acceso local](#acceder-desde-red-local-con-ssh)
- [Acceso remoto](#exponer-el-servidor-acceso-remoto)
    
    · Redirección de puertos en el router
    
    · Túnel con ngrok
    
    · Utilizando Tor

- [Guardar red wifi](#guardar-datos-de-red-wifi)

## Materiales necesarios
- Raspberry Pi
- Tarjeta microSD (mínimo 16GB)
- Fuente de alimentación
- Ordenador o dispositivo externo para manejar conexiones ssh

(Opcional)
- Teclado y mouse USB
- Pantalla externa HDMI

## Sistema operativo

Instalación con [Raspberry Pi Imager](https://www.raspberrypi.com/software/).

Opciones de configuración: habilitar ssh, configurar wifi, añadir usuario y password.

Nota: para desactivar escritorio:

`sudo systemctl set-default multi-user.target`


## Abrir terminal

Opciones para móvil Android y iPhone:

[Juice SSH - Android](https://juicessh.com/)

[Shelly SSH - iPhone](https://apps.apple.com/es/app/shelly-ssh-client/id989642999)


## Acceder desde red local con ssh:

Acceder con ssh usuario@nombreraspberry.local

1. Configurar ip estática

Comprobar la ip del router:
```bash
ip route 
```

Editar la configuración de red:
```bash
sudo nano /etc/dhcpcd.conf
```
Añadir o modificar estas líneas (cambia 192.168.1.100 según la IP que devolvió ip route):
```bash
interface wlan0
static ip_address=192.168.1.100/24
static routers=192.168.1.1 
static domain_name_servers=192.168.1.1
```

Reiniciar raspberry: 
```bash
sudo reboot
```

Comprobar la ip: 
```bash
ip addr show wlan0
``` 
Conectarse por ip:
```bash
usuario@numerodeip
``` 

2. Instalar lighttpd
```bash
sudo apt install lighttpd -y
sudo systemctl enable lighttpd
sudo systemctl start lighttpd
sudo systemctl status lighttpd
```

3. Personalizar index.html
```bash
sudo nano /var/www/html/index.html
```

4. Probar la web
Abrir un navegador en la misma red y entrar a:
http://192.168.1.100
(o la dirección ip que hayamos configurado) 

Deberá aparecer el index.html que hemos personalizado.

## Exponer el servidor (acceso remoto)

### a) Redirección de puertos en el router
Tutorial recomendado: https://pimylifeup.com/raspberry-pi-port-forwarding/

- Los routers normalmente bloquean conexiones entrantes desde internet por seguridad.  
- **Redirección de puertos (port forwarding)** consiste en decirle al router:  
  > "Todo el tráfico que llegue a mi IP pública en el puerto X, redirígelo a la IP interna de mi Raspberry Pi en el puerto Y".

- Por ejemplo:
  - Tráfico entrante al puerto 80 (HTTP) de tu router → redirigido al puerto 80 de la Raspberry Pi.

#### Pasos generales

1. Acceder a la configuración de tu router (normalmente en `http://192.168.1.1` o similar).  
2. Buscar la sección **Port Forwarding / NAT / Virtual Server**.  
3. Añadir una regla:
   - Puerto externo: 80
   - IP interna: IP estática de la Raspberry Pi
   - Puerto interno: 80
   - Protocolo: TCP
4. Guardar los cambios y reiniciar el router si es necesario.
5. Comprobar desde otra red (por ejemplo con el móvil usando datos móviles) que tu IP pública más puerto 80 muestra tu web.

#### Consideraciones

- Tu IP pública puede cambiar si no tienes un contrato de IP fija.  
- Port forwarding **no funciona si estás detrás de CG-NAT**, muy común en conexiones de fibra o móvil.  
- Si expones tu Raspberry Pi directamente a internet mediante port forwarding, instalar Fail2Ban es muy recomendable para bloquear ataques automáticos y proteger el servidor.


### b) Túnel con servicio externo. Ejemplo con ngrok

1. Registrarse en Ngrok
- Crear una cuenta en [ngrok.com](https://ngrok.com) y conseguir tu **authtoken**.

2. Descargar e instalar Ngrok

3. Descargar el paquete:

```bash
wget https://bin.equinox.io/c/bNyj1mQVY4c/ngrok-v3-stable-linux-arm64.tgz
```
4. Descomprimir
```bash
tar -xvzf ngrok-v3-stable-linux-arm64.tgz
```
Nota: si es W 1.1 (o SO de 32): 
```bash
wget -O ngrok-armv6.tgz "https://bin.equinox.io/c/bNyj1mQVY4c/ngrok-v3-stable-linux-arm.tgz"
tar -xvzf ngrok-armv6.tgz
```

5. Mover el binario a /usr/local/bin:
```bash
sudo mv ngrok /usr/local/bin/
```

6. Verificar la versión instalada:
```bash
ngrok version
```

7. Configurar tu token de autenticación
```bash
ngrok config add-authtoken TU_AUTH_TOKEN
```

8. Abrir un túnel HTTP en el puerto 80
```bash
ngrok http 80
```

Esto expondrá tu servidor web de Raspberry Pi al exterior a través de Ngrok.

Comprobar url:
`curl http://localhost:4040/api/tunnels`

### Hacer consistente el acceso remoto
Cuando usamos Ngrok, la URL pública puede cambiar cada vez que reiniciamos el túnel.  
Para recibir la URL automáticamente, podemos usar un **bot de Telegram**.

1. Crear un bot en Telegram

- Abrir Telegram y buscar el usuario `@BotFather`.
- Enviar `/start` y luego `/newbot`.
- BotFather te dará un **token de tu bot**. Guárdalo, lo necesitarás para los comandos.

2. Enviar un mensaje a tu bot
- Abre una conversación con tu bot y envía cualquier mensaje.

3. Obtener tu `chat_id`
- Ejecuta el siguiente comando reemplazando `<TOKEN_DEL_BOT>` con el token que te dio BotFather:

```bash
curl -s https://api.telegram.org/bot<TOKEN_DEL_BOT>/getUpdates
```
El chat.id es el número que usarás para enviar mensajes desde tu script de notificación.

4. Script para levantar Ngrok al reinicio y notificar por Telegram
- Instalar `jq` (opcional pero recomendado):
```bash
sudo apt install jq -y
jq --version
```

- Crear el script:
```bash
sudo nano /usr/local/bin/ngrok-start-notify.sh
```

- Contenido del script:
```bash
#!/bin/bash
# Datos de tu bot de Telegram
sleep 30

TOKEN="xxx"
CHAT_ID="xxx"

# Ejecutar ngrok en segundo plano
/usr/local/bin/ngrok http 80 --log=stdout > /tmp/ngrok.log 2>&1 &

# Esperar hasta que la URL de ngrok esté disponible
MAX_WAIT=60   # segundos
SLEEP_INTERVAL=5
WAITED=0

while [ $WAITED -lt $MAX_WAIT ]; do
    URL=$(curl -s http://localhost:4040/api/tunnels | grep -o 'https://[0-9a-zA-Z.-]*\.ngrok-free\.dev')
    if [ -n "$URL" ]; then
        break
    fi
    sleep $SLEEP_INTERVAL
    WAITED=$((WAITED+SLEEP_INTERVAL))
done

# Enviar la URL por Telegram
if [ -n "$URL" ]; then
    MESSAGE="🔗 Servidor disponible en: $URL"
else
    MESSAGE="⚠️ No se detectó URL de ngrok después de $MAX_WAIT segundos"
fi

curl -s -X POST "https://api.telegram.org/bot${TOKEN}/sendMessage" \
  -d chat_id="${CHAT_ID}" \
  -d text="${MESSAGE}" > /dev/null

```

- Dar permisos de ejecución:
```bash
sudo chmod +x /usr/local/bin/ngrok-start-notify.sh
```

- Configurar cron para que se ejecute al reinicio:
```bash 
crontab -e
```
Añadir la línea al final:
```bash
@reboot /usr/local/bin/ngrok-start-notify.sh
```

Nota: si solo se quiere ejecutar automáticamente ngrok:
```bash
#!/bin/bash
# Esperar a que la red esté lista
sleep 30
# Arrancar ngrok en segundo plano
/usr/local/bin/ngrok http 80 --log=stdout > /tmp/ngrok.log 2>&1 &
```
Guardar y hacer cron:
```bash
sudo nano /usr/local/bin/ngrok-autostart.sh
sudo chmod +x /usr/local/bin/ngrok-autostart.sh
```
```bash
sudo crontab -e
```
```bash
@reboot /usr/local/bin/ngrok-autostart.sh
```

### c) Exponer el servidor mediante Tor

> Nota: Tor no es HTTPS, sino un protocolo anónimo de red. La dirección generada será un dominio `.onion`.

1. Instalar Tor en la Raspberry
```bash
sudo apt update
sudo apt install tor -y
```

2. Configurar el Hidden Service

```bash
sudo nano /etc/tor/torrc
```
Añadir al final del archivo:
```bash
## Hidden Service para Lighttpd/Apache
HiddenServiceDir /var/lib/tor/hidden_service/
HiddenServicePort 80 127.0.0.1:80
```

Explicación:

- HiddenServiceDir → carpeta donde Tor guardará la información del servicio (clave privada y dirección .onion).
- HiddenServicePort → redirige el tráfico entrante de Tor al puerto local de tu servidor web (Lighttpd o Apache).

3. Reiniciar Tor
```bash
sudo systemctl restart tor
```

4. Obtener la dirección .onion
```bash
sudo cat /var/lib/tor/hidden_service/hostname
```

5. Comprobar que Tor está corriendo de fondo:
```bash
sudo systemctl enable tor
sudo systemctl status tor
```


## GUARDAR DATOS DE RED WIFI

Para que la Raspberry se conecte automáticamente a otra red WiFi sin tener que usar monitor, teclado ni ssh inicial complejo:

`sudo nano /etc/wpa_supplicant/wpa_supplicant.conf`


```bash
country=ES
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
    ssid="NOMBRE_DE_TU_WIFI"
    psk="CONTRASEÑA_DE_TU_WIFI"
    key_mgmt=WPA-PSK
}

```