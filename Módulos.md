Jarvis Platform utiliza [Pingpong Modules](https://sky.pingpong-labs.com/docs/2.1/modules) para manejar una estructura modular. La ventaja de esto es que podemos crear módulos para la aplicación y compartirlos entre instalaciones.

Por defecto Jarvis Platform trae un módulo de usuarios y permisos que explicaremos en otra sección.

## Creando Módulos.

Lo mas recomendable para crear un módulo es hacerlo como paquete a parte de la instalación, esto hace que sea más fácil de mantener y transportar entre instalaciones. Usando la documentación de Pingpong Modules podemos ver que tenemos un comando para crear el módulo.

```bash
php artisan module:make blog
```

Esto creará todo el scafold del módulo blog.

![](https://goo.gl/photos/f4onubwBh3anycL6A)