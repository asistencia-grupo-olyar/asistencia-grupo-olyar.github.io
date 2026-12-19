# Asistencia Laboral

App para el celular con la que los empleados de Grupo Olyar marcan su entrada y su salida del trabajo.

**Link de la app:** https://asistencia-grupo-olyar.github.io/

## Qué hace

**Empleado**
- Marca entrada y salida con un botón. La hora la pone el sistema, no el celular.
- La app toma la ubicación solo en el momento de marcar y controla que esté en su puesto de trabajo, o en su casa si tiene home office.
- Ve sus horas del día, de la semana y del mes, y el historial de los últimos 30 días.
- Puede avisar que no va a ir (enfermedad, trámite, problema familiar u otro).
- No puede cargar, cambiar ni borrar marcas.

**Administrador**
- **Hoy:** quién está trabajando, quién no marcó y quién marcó fuera del puesto.
- **Empleados:** puesto, jornada, días que trabaja, home office, rol, fecha de alta y baja.
- **Ausencias:** vacaciones, licencias, enfermedad, feriados y avisos de inasistencia para aprobar o rechazar.
- **Puestos:** lugares de trabajo, con dirección y radio en metros.
- **Reportes:** horas, faltas y ausencias de cada mes, con exportación a CSV para Excel.

## Instalar en el celular

No se baja de Google Play ni de App Store: se instala desde el navegador.

- **Android:** abrí el link en **Chrome** → menú **⋮** → **Agregar a pantalla de inicio** o **Instalar app**. Puede tardar unos minutos en aparecer.
- **iPhone:** abrí el link en **Safari** → **Compartir** → **Agregar a pantalla de inicio**.

Después, abrí siempre la app desde el ícono.

## Cómo está hecha

- Una app web (PWA) en HTML y JavaScript, sin servidor propio, publicada con **GitHub Pages**.
- Los datos (usuarios, marcas, ausencias y puestos) están en **Supabase**, con permisos por usuario: cada empleado ve solo lo suyo y el administrador ve todo.
- Los usuarios los crea el administrador. Nadie puede registrarse solo.

## Archivos

| Archivo | Para qué sirve |
| --- | --- |
| `index.html` | La app completa |
| `supabase.js` | Librería para conectarse a Supabase |
| `sw.js` | Permite instalar la app y que abra aunque no haya señal |
| `manifest.json` | Nombre, colores e íconos de la app instalada |
| `icon-192.png`, `icon-512.png` | Íconos |

## Actualizar la app

1. En este repo, tocá **Add file → Upload files**.
2. Arrastrá los archivos nuevos (se reemplazan los que tienen el mismo nombre).
3. Tocá **Commit changes**.
4. En 1 o 2 minutos está publicada. Los celulares se actualizan solos la próxima vez que abren la app.

Los cambios en la base de datos se hacen aparte, desde Supabase.

## Documentación

Hay un manual para el empleado, uno para el administrador y uno con las instrucciones SQL. No están en este repo porque es público: pedíselos al administrador.
