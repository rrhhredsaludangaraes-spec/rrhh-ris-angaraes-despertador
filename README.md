# Robot despertador – panel RRHH RIS Angaraes

Render (plan gratuito) apaga la página https://rrhh-ris-angaraes.onrender.com/ cuando pasan unos
15 minutos sin visitas. La siguiente persona que entra tiene que esperar casi un minuto. Este robot
evita eso.

## Cómo funciona

- **Mantener activa la pagina** (`.github/workflows/despertador.yml`):
  - corre en GitHub Actions cada 10 minutos, las 24 horas, sin ninguna computadora encendida;
  - visita la página dos veces: al empezar y 5 minutos después;
  - si la página no responde, la ejecución queda en rojo y GitHub avisa por correo a la cuenta dueña del repositorio.
- **Mantener vivo el robot** (`.github/workflows/mantener_robot.yml`):
  - GitHub desactiva las tareas programadas de un repositorio que pasa 60 días sin cambios;
  - por eso, una vez por semana anota la fecha en `ultima_revision.txt`.

## Dónde está

- Repositorio **público** `rrhhredsaludangaraes-spec/rrhh-ris-angaraes-despertador`. En uno público los
  minutos de GitHub Actions son gratis; en uno privado, este robot gastaría más de los 2 000 minutos
  gratis al mes.
- Solo contiene estos archivos y la dirección de la página, que ya es pública. No tiene contraseñas
  ni datos del personal.
- Esta carpeta (`robot_despertador/` del sistema) es la copia de referencia. Si cambia algo aquí,
  cópielo también al repositorio del robot.

## Revisarlo, pausarlo o probarlo

- Ver si funciona: en el repositorio del robot, pestaña **Actions**. Cada ejecución en verde muestra
  las visitas con hora de Perú y la respuesta (HTTP 200).
- Probarlo a mano: Actions → «Mantener activa la pagina» → **Run workflow**.
- Pausarlo: Actions → «Mantener activa la pagina» → menú «…» → **Disable workflow**.

## A tener en cuenta

- GitHub a veces retrasa las tareas programadas unos minutos. Por eso cada ejecución visita la página
  dos veces.
- Render gratis da 750 horas al mes por espacio de trabajo. Tener la página encendida todo el mes usa
  unas 744 horas, siempre que no haya otro servicio gratis en el mismo espacio de Render.

© 2026 John Christian Chávez Barriga