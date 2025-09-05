[docker-compose.yml]: docker-compose.yaml
[Home Assistant Portal]: http://ip_raspberry:8123
[Mosquitto]: #11-mosquitto

**Contenidos**

- [1. Docker Home Assistant](#1-docker-home-assistant)
    - [1.1. Mosquitto](#11-mosquitto)
    - [1.2. Govee MQTT](#12-govee-mqtt)
- [2. Ejecutar](#2-ejecutar)
- [3. Portal WEB](#3-portal-web)


# 1. Docker Home Assistant
Permite crear una instancia de **Home Assistant** mediante **Docker** en una **Raspberry Pi**


## 1.1. Mosquitto
***Mosquitto*** permite crear un servidor *MQTT* para poder controlar dispositivos mediante esta tecnología. Para configurar el servicio `mosquitto` correctamente es necesario seguir los siguientes pasos:

1. Crear y levantar los contenedores

    ```bash
    docker compose up -d
    ```

1. Ejecutar el siguiente comando para crear el usuario MQTT. Al ejecutarlo, le pedirá introducir la contraseña y su confirmación

    ```bash
    docker run --rm -it -v $(pwd)/mosquitto/config:/mosquitto/config eclipse-mosquitto mosquitto_passwd -c /mosquitto/config/passwd mosquitto_user
    ```

1. Detener los contenedores

    ```bash
    docker compose down
    ```


## 1.2. Govee MQTT
Permite integrar dispositivos de ***Govee*** mediante *MQTT*, mediante **LAN API** (si el dispositivo lo permite) o mediante la **nube**. Es necesario configurar el servicio [Mosquitto] para ello

- Se deben modificar las siguientes variables en el archivo [docker-compose.yml]:
    - `<goove_api_key>`: Clave API de Govee (solicitar mediante APP)
    - `<mqtt_broker_ip>`: IP de la Raspberry Pi o el dispositivo donde se ejecute
    - `<mqtt_user_password>`: Contraseña introducida en la configuración de ***Mosquitto***
    - Puede modificar otros valores que desee, como `GOVEE_TEMPERATURE_SCALE`,`TZ`...


# 2. Ejecutar

Ejecutar el comando después de configurar los servicios. Si solo se desea utilizar ***Home Assistant***, comente (mediante `#` al principio de la línea) o elimine los otros servicios en el archivo [docker-compose.yml]

```bash
docker compose up -d --build
```


# 3. Portal WEB

**Acceder** mediante un **navegador**: `http://<ip_raspberry>:8123` ([Home Assistant Portal])

Mediante el portal podrá crear una nueva instancia o añadir un ***Backup*** de *Home Assistant* para recuperar una instancia existente
