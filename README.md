# 💊 drugs-to-avoid-frontend

Frontend del proyecto Drugs to Avoid, desarrollado como parte del Grado en Ingeniería Informática.
## 🧾 Descripción

Interfaz de usuario construida con Angular para visualizar y gestionar información sobre medicamentos con balance riesgo-beneficio negativo. Incluye soporte para internacionalización.

<img width="1200 " height="800" alt="imagen1" src="https://github.com/user-attachments/assets/96ac00e8-8116-493b-a459-5e4d3a46a3e3" />

<img width="1200" height="800" alt="imagen2" src="https://github.com/user-attachments/assets/4990ed6e-22fb-49a0-b2e6-e124188021b3" />

<img width="1200" height="800" alt="imagen3" src="https://github.com/user-attachments/assets/89505230-5b9f-4aac-ba5f-598820f68bcc" />

<img width="600" height="800" alt="imagen4" src="https://github.com/user-attachments/assets/580b2dca-9811-4202-a476-d6f3e4eda4e3" />


## 📁 Estructura del proyecto

   - src/: Código fuente principal de la aplicación Angular.
   - angular.json: Configuración del proyecto Angular.
   - package.json: Dependencias y scripts del proyecto.

## 🛠 Requisitos

   - Node.js 14 o superior.
   - Angular CLI 12 o superior.

## 🚀 Ejecución

1. Clona el repositorio:
```
git clone https://github.com/megahelio/drugs-to-avoid-frontend.git
cd drugs-to-avoid-frontend
```
2. Instala las dependencias:
```
npm install
```
3. Ejecuta la aplicación:
```
ng serve
```
La aplicación estará disponible en http://localhost:4200.

## 📦 Despliegue con Apache (Windows)

Los binarios no se versionan en el repositorio:

1. Descarga **Apache httpd 2.4.60 Win64 (VS17)** de [Apache Lounge](https://www.apachelounge.com/download/)
   (fichero original: `httpd-2.4.60-240701-win64-VS17.zip`) y descomprímelo en `C:/Apache24`.
2. Copia la configuración de `distribuibles/Apache24/conf/` (`httpd.conf` y `extra/httpd-vhosts.conf`,
   con un *virtual host* por idioma: `es.dta.com` y `en.dta.com`).
3. Genera el build localizado con `ng build --localize` y copia `dist/angular-test-workspace/es-ES` y
   `dist/angular-test-workspace/en-US` en `C:/Apache24/htdocs/`.
