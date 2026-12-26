# Programa mensual de reuniones

Página única (`index.html`) para armar el programa de reuniones de la congregación.
Tiene dos pestañas, para el mismo mes:

- **Tareas mecánicas**: Audio & Video, Micrófono, Plataforma y Acomodadores.
- **Lectores y Presidentes**: presidente y lector de cada reunión de fin de semana.
  Cada nombre puede tener marcados **P** (presidencia) y **L** (lectura).

## Uso

Abrir la página y usar los botones del panel «Compartir y respaldar»:

- **Compartir link**: manda la dirección del programa para abrirlo en otro dispositivo.
- **Guardar copia** / **Restaurar copia**: respaldo en `.json` de los datos.

Los datos se guardan en el navegador de cada dispositivo (`localStorage`) y también en
una base de datos compartida (Firebase Firestore), así que los cambios los ven todos
los que tengan el link, en tiempo real.

El día de fin de semana es compartido: si se cambia en una pestaña, cambia en las dos.
Cada pestaña descarga su propio JPG («Descargar JPG» usa la pestaña activa).

## Automatización

El botón rojo **AUTOMATIZAR** aparece en las dos pestañas y cada vez que se pulsa
vuelve a generar el mes con otra combinación:

- **Tareas mecánicas**: reparte los puestos rotando entre las semanas y los meses.
- **Presidentes y Lectores**: usa a todos los nombres habilitados antes de repetir,
  rotando entre meses. Primero elige a quienes menos participaron en ese papel en los
  demás meses; a igualdad, desempata una semilla que cambia en cada pulsación, así
  que pulsar de nuevo AUTOMATIZAR da otra combinación u orden. En una misma reunión,
  quien preside no queda como lector. Las filas con textos especiales que no están en
  la lista (por ejemplo «Asamblea Regional») se conservan.

En **Presidentes y Lectores**, «Descargar JPG» abre un cuadro para elegir entre 1, 2 o
3 meses en una misma imagen (apilados, cada uno con su encabezado). Se pueden elegir
el mes actual y los posteriores; los meses con nombres cargados se marcan con un punto
verde.

## Validaciones y reglas de asignación

Al asignar manualmente un nombre a una tarea, la app avisa (y no permite) lo siguiente:

- **Nadie repite dos tareas el mismo día**, excepto la combinación permitida
  **presidente + micrófono del fin de semana**.
- **Nunca un lector puede tener micrófono** (ni al revés). Si intentás poner de
  micrófonista a alguien que ya tiene lectura ese día, aparece un cartel de aviso y la
  asignación no se guarda.
- Estas reglas aplican tanto a las tareas mecánicas (Audio, Micrófono, Plataforma,
  Acomodadores) como a Presidentes y Lectores del fin de semana.

## Estructura

```
index.html   Programa completo (HTML + CSS + JS en un solo archivo)
```

## Actualizar el sitio

1. Reemplazar `index.html` por la versión nueva.
2. Subir el cambio al repositorio (rama `main`).

GitHub Pages publica automáticamente la versión nueva en 1–2 minutos.

## Sincronización en la nube (Firebase)

La app usa el proyecto de Firebase **`programa-reuniones-app`** (Firestore, base
`(default)`, región `southamerica-east1`). Todos los datos del programa viven en un
solo documento:

```
programas/default   ->   { data: { ...estado del programa... }, updatedAt: timestamp }
```

- Al abrir la página se escucha ese documento con `onSnapshot`: cualquier cambio
  hecho en otro dispositivo se aplica al instante, sin recargar.
- Mientras se escribe o se cambia un dato, los cambios se suben solos (con un
  pequeño retraso para no escribir en cada tecla).
- Si no hay internet, la app sigue trabajando con `localStorage`; al reconectar se
  envía lo que haya quedado pendiente.
- El mes y la pestaña que cada uno está mirando son locales de cada dispositivo.
- Si dos personas editan a la vez, prevalece el último cambio guardado.

La configuración está al principio del script de `index.html` (`FIREBASE_CONFIG`,
`REMOTE_COLLECTION`, `REMOTE_DOC_ID`). Las claves de Firebase para web son públicas:
están pensadas para ir en el navegador. La seguridad depende de las reglas de
Firestore, que permiten leer y escribir únicamente el documento `programas/default`:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /programas/{docId} {
      allow read: if docId == 'default';
      allow create, update: if docId == 'default'
        && request.resource.data.keys().hasOnly(['data', 'updatedAt'])
        && request.resource.data.keys().hasAll(['data', 'updatedAt'])
        && request.resource.data.data is map
        && request.resource.data.updatedAt is timestamp;
      allow delete: if false;
    }
    match /{document=**} {
      allow read, write: if false;
    }
  }
}
```

Con esas reglas, cualquiera que tenga el link puede leer y modificar el programa;
el resto del proyecto queda cerrado.
