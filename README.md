# Programa mensual de reuniones

Página única (`index.html`) para armar el programa de reuniones de la congregación.
Tiene dos pestañas, para el mismo mes:

- **Tareas mecánicas**: Audio & Video, Micrófono, Plataforma y Acomodadores.
- **Lectores y Presidentes**: presidente y lector de cada reunión de fin de semana.
  Cada nombre puede tener marcados **P** (presidencia) y/o **L** (lectura).

## Uso

Abrir la página y usar los botones del panel «Compartir y respaldar»:

- **Compartir link**: manda la dirección del programa para abrirlo en otro dispositivo.
- **Guardar copia** / **Restaurar copia**: respaldo en `.json` de los datos.

Los datos se guardan en el navegador de cada dispositivo (`localStorage`); no se
sincronizan entre personas ni se envían a ningún servidor.

El día de fin de semana es compartido: si se cambia en una pestaña, cambia en las dos.
Cada pestaña descarga su propio JPG («Descargar JPG» usa la pestaña activa).

## Estructura

```
index.html   Programa completo (HTML + CSS + JS en un solo archivo)
```

## Actualizar el sitio

1. Reemplazar `index.html` por la versión nueva.
2. Subir el cambio al repositorio (rama `main`).

GitHub Pages publica automáticamente la versión nueva en 1–2 minutos.
