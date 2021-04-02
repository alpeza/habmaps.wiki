
# Consola de administración

La consola de administración está protegida por usuario password. Estos se modifican en 
la sección ui del yaml de configuración.

```yaml
  ...
        ui:
          users:
            - admin: admin
```

# MQTT

### Seguridad

El broker de mqtt viene configurado con autenticación. Por defecto
esta es usuario: `habmaps` passwoord: `root`.

Para generar una nueva password podemos proceder del siguente modo.

1.- Accedemos al contenedor de mqtt con

```bash
docker exec -it mosquitto /bin/sh
```

2.- Generamos un nuevo usuario password

```bash
mosquitto_passwd -c /mosquitto/config/mosquitto.passwd <usuario>
```

3.- Informamos en la consola de administración
estas nuevas credenciales.

4.- Rearrancamos los siguientes jobs en el panel de operaciones:
- `mqttlist`
