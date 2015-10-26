Para instalar Jarvis Platform puede usar el comando composer create-project así:


```bash
composer create-project hechoenlaravel/jarvis-platform nombre-de-su-proyecto --prefer-dist --stability="dev"
```

Esto clonará el proyecto en su maquina e instalará las dependencias del mismo. Una vez el comando termine de correr, verifique que se halla copiado el archivo `.env-example` en `.env`. Si por algún motivo no se copió, por favor hágalo manualmente.

Una vez ya tenga el archivo `.env` coloque los datos de su base de datos y ambiente, corra las migraciones usando el siguiente comando.

```bash
php artisan migrate
```

Por último, corra el comando que instalará la plataforma:

```bash
php artisan jplatform:install
```

Cuando el comando termine podrá navegar en el explorador a su proyecto e ingresar con los siguientes datos.

> Usuario: admin@admin.com

> Contraseña: admin

La plataforma ha sido instalada! No olvide cambiar los datos del usuario administrador creado por el instalador. Feliz programación!

