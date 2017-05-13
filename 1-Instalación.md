## Requisitos

`PHP 5.4` o mayor y [Composer](https://getcomposer.org/).

## Instalación vía Composer

Use [Composer](https://getcomposer.org/) para realizar la instalación:

```bash
$ composer create-project moshi-studio/m-frame myproject
```

el comando anterior creará un directorio llamado `myproject`. 

**Nota**: `myproject` puede ser cambiado por el nombre de su proyecto.

## Instalación vía descarga de archivos

Descargue los [archivos](https://github.com/Moshi-Studio/M-Frame/archive/master.zip) y descomprimalos en su Document Root. Acceda al directorio `myproject` y ejecute:

```bash
$ composer install
```

## Servidor local

Cuando trabaje de forma local puede hacer uso del `built-in PHP server`. Acceda al directorio `myproject` y ejecute:

```bash
$ php -S localhost:8000 -t public/ server.php
```

para comprobar que la instalación fue exitosa debe poder navegar entre los siguientes links: 

* <http://localhost:8000>
* <http://localhost:8000/subpage>

o si desea configurar un servidor de producción/desarrollo puede hacerlo con [Apache](https://github.com/Moshi-Studio/M-Frame/wiki/1.-Instalaci%C3%B3n#configuraci%C3%B3n-de-servidor-apache) o [Nginx](https://github.com/Moshi-Studio/M-Frame/wiki/1.-Instalaci%C3%B3n#configuraci%C3%B3n-de-servidor-nginx). 

## Configuración de servidor Apache

Para que el `Router` funcione se necesita tener `mod_rewrite` instalado y crear un archivo `.htaccess` en el directorio `public`.  

```bash
RewriteEngine on
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^(.*)\?*$ index.php?__route__=/$1 [L,QSA]
```

Configuraciones comúnmente usadas con servidores Apache: 

* Accediendo por URL <http://localhost/myproject/public> en servidor local (pasos para [configuración]()).
* Crear Virtual Host en servidor local o desarrollo/producción apuntando Document Root al directorio `public`.
* Apuntar dominio al directorio `public` en servidor desarrollo/producción. 

## Configuración de servidor Nginx 

Para que el `Router` funcione se necesita tener `HttpRewriteModule` instalado y debe especificar lo siguiente dentro de la configuración de su servidor.

```
if (!-e $request_filename) {
  rewrite ^(.*) /index.php?__route__=$1 last;
}
```