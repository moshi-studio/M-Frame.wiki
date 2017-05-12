## Estructura de directorios

Por default la estructura de directorios es la siguiente: 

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

El directorio `app` contiene el código principal de su aplicación. Este puede ser configurado de dos formas: 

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

Queda a su criterio decidir la [configuración]() de dicho directorio para tener una mejor organización de proyecto.

### Directorio Public

El directorio `public` contiene el archivo index.php, que es el punto de entrada para todas las solicitudes HTTP ingresan a la aplicación. También contiene el directorio `assets` que almacena imágenes, CSS, Javascript, etc. 

### Directorio Src

El directorio `src` contiene tres subdirectorios: `Core`, `Helpers` y `Vendors`. 

**Directorio Core**

Como su nombre lo indica, contiene las clases core que hacen funcionar a M Frame. 

**Directorio Helpers**

Por default es un directorio vacío en el cual se crearán nuevas clases, los Helpers, que no forman parte del core de M Frame, pero que pueden mejorarlo añadiendo nuevas características y posibilidades.

**Directorio Vendors**

El directorio `Vendors` contiene las dependencias de Composer.

## Archivos 

## Configuración

