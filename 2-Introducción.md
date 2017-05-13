## Estructura del directorio

Por default la estructura del directorio es la siguiente: 

```bash
myproject/
├── app/
│   ├── Controller/
│   ├── Model/
│   ├── View/
│   └── Router.php
├── public/
│   ├── assets/
│   └── index.php
├── src/
│   ├── Core/
│   ├── Helpers/
│   ├── Vendors/
│   ├── Boot.php
│   └── Config-Sample.ini
├── composer.json
└── server.php

```

### Directorio App 

El directorio `app` contiene el código principal de su aplicación separado en los subdirectorios `Controller`, `Model` y `View`. Este puede ser [configurado](https://github.com/Moshi-Studio/M-Frame/wiki/2-Introducci%C3%B3n#configuraci%C3%B3n) con alguna de las siguientes formas posibles: 

1. Con solo una aplicación (default):

 ```bash
myproject/
├── app/
│   ├── Controller/
│   ├── Model/
│   ├── View/
│   └── Router.php
├── public/
└── src/
```

2. Con varias aplicaciones (opcional):

 ```bash
myproject/
├── app/
│   ├── Admin/
│   │   ├── Controller/
│   │   ├── Model/
│   │   └── View/
│   ├── Web/
│   │   ├── Controller/
│   │   ├── Model/
│   │   └── View/
│   ├── Api/
│   │   ├── Controller/
│   │   └── Model/
│   └── Router.php
├── public/
└── src/
```

También contiene el archivo `Router.php` con todas las definiciones de rutas para su aplicación. 

### Directorio Public

El directorio `public` contiene el archivo `index.php`, que es el punto de entrada para todas las solicitudes HTTP que recibe la aplicación, y el directorio `assets` que almacena imágenes, CSS, Javascript, etc. 

### Directorio Src

El directorio `src` contiene los subdirectorios `Core` donde se encuentran las clases core de M Frame, `Helpers` donde se crean clases que no forman parte del core pero que pueden mejorarlo añadiendo nuevas características y `Vendors` que contiene las dependencias de Composer.

También se encuentran los archivos `Boot.php` donde se inicializa toda la configuración de M Frame y `Config-Sample.ini` el archivo de configuración de entorno. 

## Configuración

Una vez realizada la instalación de M Frame debe decidir por alguna de las dos [configuraciones](https://github.com/Moshi-Studio/M-Frame/wiki/2-Introducci%C3%B3n#directorio-app) disponibles para aplicaciones.

### Configuración para una sola aplicación

### Configuración para varias aplicaciones

### Configuración del entorno con Config.ini 

## Nomenclatura