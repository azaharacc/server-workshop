# CONFIGURACIÓ SERVIDOR PORTÀTIL

29.11.25. Taller Einxs [L'intangible a les mans: com muntar una servidora web portàtil](https://einxs.cat/servidora-web-azahara-cerezo). Hangar (Barcelona)

18.10.25. Taller [Tecnologías mínimas - Cómo tener un servidor y conseguir energía](https://www.tabakalera.eus/es/tecnologias-minimas/). Medialab Tabakalera (Donosti)



## Índex

- [Materials necessaris](#materials-necessaris)
- [Configuració sistema operatiu](#sistema-operatiu)
- [Accés local](#accedir-des-de-xarxa-local-amb-ssh)
- [Accés remot](#exposar-el-servidor-acces-remot)
    
    · Redirecció de ports al router
    · Túnel amb ngrok
    · Utilizant Tor

- [Guardar xarxa wifi](#desar-dades-de-xarxa-wifi)

## Materials necessaris

- Raspberry Pi
- Targeta microSD (mínim 16GB)
- Font d’alimentació
- Ordinador o dispositiu extern per gestionar connexions ssh

(Opcional)
- Teclat i ratolí USB
- Pantalla externa HDMI

## Sistema operatiu

 Instal·lació amb [Raspberry Pi Imager](https://www.raspberrypi.com/software/).

Opcions de configuració: habilitar ssh, configurar wifi, afegir usuari i contrasenya.

Nota: per desactivar l’escriptori:

`sudo systemctl set-default multi-user.target`

## Obrir terminal

Opcions per a mòbil Android i iPhone:


[Juice SSH - Android](https://juicessh.com/)

[Shelly SSH - iPhone](https://apps.apple.com/es/app/shelly-ssh-client/id989642999)

## Accedir des de la xarxa local amb ssh:

Accedir amb ssh usuari@nomraspberry.local

1. Configurar IP estàtica

Comprovar l’IP del router:
```bash
ip route 
```

Editar la configuració de xarxa:
```bash
sudo nano /etc/dhcpcd.conf
```

Afegir o modificar aquestes línies (canvia 192.168.1.100 segons la IP que ha retornat ip route):
```bash
interface wlan0
static ip_address=192.168.1.100/24
static routers=192.168.1.1 
static domain_name_servers=192.168.1.1
```


Reiniciar la Raspberry:
```bash
sudo reboot
```

Comprovar la IP:
```bash
ip addr show wlan0
``` 

Connectar-se per IP:
```bash
usuari@numerodeip
``` 


2. Instal·lar lighttpd
```bash
sudo apt install lighttpd -y
sudo systemctl enable lighttpd
sudo systemctl start lighttpd
sudo systemctl status lighttpd
```

3. Personalitzar index.html
```bash
sudo nano /var/www/html/index.html
```

Provar la web
Obrir un navegador dins la mateixa xarxa i entrar a:
http://192.168.1.100
(o la IP que hàgim configurat)

Ha d’aparèixer el fitxer index.html personalitzat.

## Exposar el servidor (accés remot)

### a)  Redirecció de ports al router

Tutorial recomanat: https://pimylifeup.com/raspberry-pi-port-forwarding/

- Els routers normalment bloquegen connexions entrants des d’internet per seguretat.
- **La redirecció de ports** (port forwarding) consisteix a dir-li al router:
    "Tot el trànsit que arribi a la meva IP pública pel port X, redirigeix-lo a la IP interna de la Raspberry Pi pel port Y".

- Per exemple:
    Trànsit entrant al port 80 (HTTP) del teu router → redirigit al port 80 de la Raspberry Pi.

#### Passos generals

1.  Accedir a la configuració del router (normalment `http://192.168.1.1` o similar).

2. Cercar la secció **Port Forwarding / NAT / Virtual Server**.

3. Afegir una regla:
- Port extern: 80
- IP interna: IP estàtica de la Raspberry Pi
- Port intern: 80
- Protocol: TCP

4. Guardar canvis i reiniciar el router si cal.
5. Comprovar des d’una altra xarxa (per exemple amb dades mòbils) que la IP pública + port 80 mostra la teva web.

#### Consideracions

- La IP pública pot canviar si no tens IP fixa.
- El port forwarding **no funciona si tens CG-NAT**, molt habitual a fibra i connexions mòbils.
- Si exposes la Raspberry Pi directament a internet, instal·lar Fail2Ban és molt recomanable per bloquejar atacs automàtics i protegir el servidor.

### b) Túnel amb servei extern. Exemple amb ngrok

1. Registrar-se a Ngrok
- Crear un compte a [ngrok.com](https://ngrok.com) i obtenir el teu authtoken.

2. Descarregar i instal·lar Ngrok

3. Descarregar el paquet:
```bash
wget https://bin.equinox.io/c/bNyj1mQVY4c/ngrok-v3-stable-linux-arm64.tgz
```

4. Descomprimir
```bash
tar -xvzf ngrok-v3-stable-linux-arm64.tgz
```

Nota: si és Raspberry Pi W 1.1 (o SO de 32 bits):
```bash
wget -O ngrok-armv6.tgz "https://bin.equinox.io/c/bNyj1mQVY4c/ngrok-v3-stable-linux-arm.tgz"
tar -xvzf ngrok-armv6.tgz
```

5. Moure l’executable a /usr/local/bin:
```bash
sudo mv ngrok /usr/local/bin/
```

6. Verificar la versió instal·lada:
```bash
ngrok version
```

7. Configurar authtoken:
```bash
ngrok config add-authtoken TU_AUTH_TOKEN
```

8. Obrir un túnel HTTP al port 80:
```bash
ngrok http 80
```

Això exposarà el servidor web de la Raspberry Pi cap a l’exterior a través de Ngrok.

Comprovar URL:
`curl http://localhost:4040/api/tunnels`

### Fer consistent l’accés remot

Quan utilitzem Ngrok, la URL pública pot canviar cada vegada que reiniciem el túnel o quan canviem de xarxa wifi.
Per rebre la URL automàticament, podem utilitzar un **bot de Telegram**.

1. Crear un bot

- Obre Telegram i cerca `@BotFather`.
- Escriu `/start` i després  `/newbot`.
- BotFather et donarà un token.

2. Enviar un missatge al bot
- Obre una conversa amb el teu bot i envia-li qualsevol missatge.

3. Obtenir el chat_id:
- Executa la següent ordre canviant `<TOKEN_DEL_BOT>`pel token que t'ha donat BotFather:
```bash
curl -s https://api.telegram.org/bot<TOKEN_DEL_BOT>/getUpdates
```
El chat.id és el número que utilitzaràs per enviar missatges des del teu script de notificació.

4. Script per arrencar Ngrok i enviar la URL per Telegram al reiniciar
- Instalar `jq` (opcional pero recomendado):
```bash
sudo apt install jq -y
jq --version
```

- Crear l'script:
```bash
sudo nano /usr/local/bin/ngrok-start-notify.sh
```

- Contingut de l'script:
```bash
#!/bin/bash
# Dades del teu bot de Telegram
sleep 30

TOKEN="xxx"
CHAT_ID="xxx"

# Executar ngrok en segon pla
/usr/local/bin/ngrok http 80 --log=stdout > /tmp/ngrok.log 2>&1 &

# Esperar fins que la URL de ngrok estigui disponible
MAX_WAIT=60   # segons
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

# Enviar la URL per Telegram
if [ -n "$URL" ]; then
    MESSAGE="🔗 Servidor disponible en: $URL"
else
    MESSAGE="⚠️ No se detectó URL de ngrok después de $MAX_WAIT segundos"
fi

curl -s -X POST "https://api.telegram.org/bot${TOKEN}/sendMessage" \
  -d chat_id="${CHAT_ID}" \
  -d text="${MESSAGE}" > /dev/null

```
- Donar permisos d'execució:
```bash
sudo chmod +x /usr/local/bin/ngrok-start-notify.sh
```

- Configurar cron perquè s'executi en reiniciar:
```bash 
crontab -e
```
Afegir la línia al final:
```bash
@reboot /usr/local/bin/ngrok-start-notify.sh
```

Nota: si només es vol executar automàticament ngrok:
```bash
#!/bin/bash
# Esperar a que la red esté lista
sleep 30
# Arrancar ngrok en segundo plano
/usr/local/bin/ngrok http 80 --log=stdout > /tmp/ngrok.log 2>&1 &
```

Guardar i programar el cron:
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

### c) Exposar el servidor mitjançant Tor

> Nota: Tor no és HTTPS, sinó un protocol anònim de xarxa. L'adreça generada serà un domini `.onion`.

1. Instal·lar Tor a la Raspberry:
```bash
sudo apt update
sudo apt install tor -y
```

2. Configurar Hidden Service:
```bash
sudo nano /etc/tor/torrc
```


Afegir al final de l'arxiu:
```bash
## Hidden Service para Lighttpd/Apache
HiddenServiceDir /var/lib/tor/hidden_service/
HiddenServicePort 80 127.0.0.1:80
```

Explicació:
- HiddenServiceDir → carpeta on Tor guardarà la informació del servei (clau privada i adreça .onion).
- HiddenServicePort → redirigeix el tràfic entrant de Tor al port local del teu servidor web (Lighttpd o Apache).

3. Reiniciar Tor:
```bash
sudo systemctl restart tor
```

4. Obtenir adreça .onion:
```bash
sudo cat /var/lib/tor/hidden_service/hostname
```

5. Comprovar que Tor està funcionant de fons:
```bash
sudo systemctl enable tor
sudo systemctl status tor
```

## DESAR DADES DE XARXA WIFI

Perquè la Raspberry es connecti automàticament a una altra xarxa sense monitor i teclat:

`sudo nano /etc/wpa_supplicant/wpa_supplicant.conf`

```bash
country=ES
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
    ssid="NOM_DE_LA_TEVA_WIFI"
    psk="CONTRASENYA_DE_LA_TEVA_WIFI"
    key_mgmt=WPA-PSK
}
```