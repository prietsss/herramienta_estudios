# Herramienta estudios

Herramienta para trackear los estudios y la organización personal: agenda, horario semanal, tareas, temporizador de estudio, estadísticas, documentos por asignatura y notas.

**Web:** https://prietsss.github.io/herramienta_estudios/

Es una sola página HTML, sin servidor. Los datos se guardan en el navegador y, si quieres, se sincronizan automáticamente con un **repositorio privado de GitHub** para tenerlos en todos tus dispositivos.

## Funciones

- **Hoy**: plan del día, avance semanal, accesos rápidos por asignatura y entregas próximas, además de:
  - **Escribe y ordena**: apuntas las cosas tal cual ("entrega SE martes 16h", "gym lunes y jueves a las 19:00") y las convierte en tareas, eventos, bloques semanales o hábitos.
  - **Top 3** del día, **hábitos**, **rachas**, **ejercicio** y **lectura**.
- **Año**: cuadrícula con un cuadro por día (estudio, hábitos, ejercicio o lectura) y rueda de áreas con nota del 1 al 10.
- **Calendario** con vista semanal (tipo Google Calendar) y mensual:
  - Arrastrar para mover, tirar del borde para cambiar la duración y arrastrar en un hueco para crear.
  - Bloques que se repiten cada semana o de un solo día. Al mover uno recurrente pregunta si es "solo este día" o "todas las semanas".
  - `Ctrl + arrastrar` copia un bloque; también hay botón **Duplicar**.
  - Grupos de calendarios (Universidad, Deportes, Trabajo, Otras, Eventos, Sesiones, Entregas) que se pueden mostrar u ocultar.
  - Paleta de colores de Google Calendar.
- **Horario semanal** con clases y otras actividades (trabajo, deporte…).
- **Asistencia a deporte**: marca "he ido" o "no he ido" en cada gimnasio o entrenamiento, desde Hoy o el calendario.
- **Tareas** con fecha y hora de entrega, prioridad, horas estimadas, documentos enlazados y tiempo dedicado.
- **Temporizador**: Pomodoro configurable o cronómetro. El tiempo se guarda en la asignatura y tarea elegidas.
- **Estadísticas**: horas por día y por asignatura, objetivos semanales y exportación a CSV.
- **Asignaturas**: documentos subidos, enlaces, carpetas, etiquetas y buscador. En la versión local, además, documentos vinculados a carpetas del ordenador.
- **Notas**: pruebas con su peso, nota necesaria para aprobar y media ponderada por ECTS.
- **Importar calendario de Moodle** (`.ics`): las entregas se convierten en tareas y el resto en eventos.
- Tema oscuro y claro, formato de 24 h y semana que empieza en lunes.

## Sincronización con GitHub

1. Crea un repositorio **privado** vacío para los datos, por ejemplo `herramienta_estudios_datos`.
2. Crea un **fine-grained token** en GitHub › Settings › Developer settings › Fine-grained tokens:
   - *Repository access*: solo el repositorio de datos.
   - *Permissions › Contents*: **Read and write**.
3. En la app, ve a **Ajustes › Sincronización con GitHub**, pon tu usuario, el repositorio y el token, y pulsa **Conectar**. Repítelo en cada dispositivo.

Cómo funciona:

- Cada cambio se sube a `data.json` del repo de datos a los pocos segundos.
- Al abrir la app o volver a la ventana, se descarga lo último.
- Los documentos subidos se guardan en `files/` del repo de datos (máximo unos 45 MB por archivo).
- Si dos dispositivos cambian datos a la vez, la app pregunta qué versión conservar.
- El token se guarda solo en el navegador de cada dispositivo. Este repositorio (el de la app) no contiene datos personales.

Sin sincronizar, también puedes mover los datos con **Ajustes › Exportar copia / Restaurar copia**.

## Como app en Linux (Omarchy)

`linux/AgendaEstudios.desktop` abre la web como app, en su propia ventana:

```bash
cp linux/AgendaEstudios.desktop ~/.local/share/applications/
mkdir -p ~/.local/share/icons
cp assets/icon.png ~/.local/share/icons/AgendaEstudios.png
```

Fuera de Omarchy, cambia `omarchy-launch-webapp` por `chromium --app=`.

## Versión local

Puedes abrir también `index.html` directamente desde el disco (`file://`). Con la misma sincronización tendrás los mismos datos que en la web. Además, en local funciona el botón **Vincular carpeta**, que enlaza documentos de tu ordenador sin copiarlos.

## Tipografías

Big Shoulders, Schibsted Grotesk y JetBrains Mono, incrustadas en `index.html` y publicadas bajo la SIL Open Font License 1.1.
