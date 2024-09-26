# Desplegando la aplicación web Text-To-Graph con Gunicorn y Nginx

Esta guía te guiará a través de los pasos para desplegar la aplicación web Text-To-Graph utilizando Gunicorn como un servidor HTTP WSGI y Nginx como un proxy inverso.

## Prerrequisitos

- Un servidor que ejecute Ubuntu 18.04 o superior.
- Python 3.6 o superior instalado.
- Pip instalado.
- Git instalado.

## Paso 1: Clonar el Repositorio

Clona el repositorio de la aplicación web Text-To-Graph en tu servidor:

```sh
git clone https://github.com/diegoavendano1998/Text-To-Graph-Web-App.git
cd Text-To-Graph-Web-App
```


## Paso 2: Configura un Entorno Virtual e Instala las Dependencias

Crea un entorno virtual e instala las dependencias del proyecto:
```sh
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## Paso 3: Instala Gunicorn
Mientras aún estás en el entorno virtual, instala Gunicorn:
```sh
pip install gunicorn
```

## Paso 4: Prueba Gunicorn
Puedes probar si Gunicorn es capaz de servir la aplicación:
```sh
gunicorn -w 3 app:app
```
La opción -w 3 significa iniciar 3 procesos de trabajo. Debes ajustar este valor en función de los recursos de tu servidor. El argumento app:app significa que el módulo de la aplicación es app.py y la variable de la aplicación dentro del módulo es app.


## Paso 5: Instala y Configura Nginx
Instala Nginx:
```sh
sudo apt-get install nginx
```
Crea un nuevo archivo de configuración de bloque de servidor Nginx:
```sh
sudo nano /etc/nginx/sites-available/text-to-graph-web-app
``` 
Añade la siguiente configuración:
```sh
server {
    listen 80;
    server_name tu_dominio_o_IP;

    location / {
        include proxy_params;
        proxy_pass http://unix:/tmp/text-to-graph-web-app.sock;
    }
}
```
Reemplaza tu_dominio_o_IP con el nombre de dominio o la dirección IP de tu servidor.

Habilita el bloque de servidor Nginx:
```sh
sudo ln -s /etc/nginx/sites-available/text-to-graph-web-app /etc/nginx/sites-enabled/
``` 
Prueba la configuración de Nginx:
```sh
sudo nginx -t
``` 
Si la configuración es correcta, reinicia Nginx:
```sh
sudo systemctl restart nginx
``` 
## Paso 6: Crea un Archivo de Servicio systemd para Gunicorn
Crea un archivo de servicio systemd para Gunicorn:
```sh
sudo nano /etc/systemd/system/text-to-graph-web-app.service
``` 
Añade la siguiente configuración:
```sh
[Unit]
Description=Instancia de Gunicorn para servir la aplicación web Text-To-Graph
After=network.target

[Service]
User=tuusuario
Group=www-data
WorkingDirectory=/ruta/a/tu/app
Environment="PATH=/ruta/a/tu/app/venv/bin"
ExecStart=/ruta/a/tu/app/venv/bin/gunicorn -w 3 app:app -b unix:/tmp/text-to-graph-web-app.sock

[Install]
WantedBy=multi-user.target
``` 
Reemplaza tuusuario con tu nombre de usuario y /ruta/a/tu/app con la ruta a tu aplicación.

Inicia el servicio Gunicorn y habilítalo para que se inicie en el arranque:
```sh
sudo systemctl start text-to-graph-web-app
sudo systemctl enable text-to-graph-web-app
```
## Paso 7: Finalizar el Despliegue
En este punto, tu aplicación debería ser accesible en el nombre de dominio o la dirección IP de tu servidor. Si encuentras algún problema, revisa los registros de errores de Gunicorn y Nginx:
```sh
sudo journalctl -u text-to-graph-web-app
sudo tail -f /var/log/nginx/error.log
```

Recuerda configurar tu firewall para permitir el tráfico HTTP. Si estás utilizando ufw, puedes hacer esto con el siguiente comando:
```sh
sudo ufw allow 'Nginx Full'
```
¡Eso es todo! Tu aplicación web Text-To-Graph ahora está desplegada con Gunicorn y Nginx.





