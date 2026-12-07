# El Entrenamiento del Coloso

Aplicación web progresiva (PWA) en español, con estética de fantasía épica azul. Primera versión funcional, local-first.

## Ejecutar localmente

Se necesita servir la carpeta mediante HTTP (no abrir `index.html` directamente):

```bash
python3 -m http.server 8000
```

Abrir `http://localhost:8000`.

## Publicar en GitHub Pages

1. Crear un repositorio público llamado `el-entrenamiento-del-coloso`.
2. Subir el contenido completo de esta carpeta a la raíz del repositorio.
3. En GitHub: **Settings → Pages → Deploy from a branch → main → /(root)**.
4. Esperar la URL publicada y abrirla en Safari.
5. En iPhone: **Compartir → Añadir a pantalla de inicio**.

## Funciones incluidas

- Panel de progreso de 365 días y misiones diarias.
- Objetivo configurable de 3, 4 o 5 sesiones semanales.
- Registro manual de ejercicios y dictado por voz cuando el navegador lo soporta.
- Series, repeticiones, peso, RIR y músculos seleccionados.
- Historial de sesiones y mapa muscular basado en series directas registradas.
- Evaluaciones corporales e historial de medidas.
- Registro de alimentos, calorías y macronutrientes.
- Cerbero Felino con XP, reserva ficticia de puntos y etapas visuales.
- Exportación e importación JSON, almacenamiento local y funcionamiento offline básico.

## Limitaciones importantes de esta versión

- Los datos se guardan en el navegador/dispositivo. No hay sincronización en la nube todavía. Exporta respaldos regularmente.
- El dictado usa Web Speech API y depende del navegador, permisos, idioma y conexión; Safari puede tener limitaciones. También puedes usar el dictado nativo del teclado del iPhone.
- El mapa muscular refleja únicamente los músculos que el usuario asigna al ejercicio. No pretende medir activación muscular ni fatiga fisiológica.
- No se incluyen todavía fotos corporales, análisis automático de imágenes, sincronización multi-dispositivo, notificaciones ni un catálogo biomecánico avanzado.
- Las etapas y recompensas del personaje son mecánicas de juego iniciales; las evoluciones visuales mensuales se deben ampliar.

## Seguridad de datos

El almacenamiento usa una clave versionada (`coloso_data_v1`) y las importaciones validan la estructura básica antes de reemplazar los datos. Antes de una actualización que cambie el esquema, crear una migración explícita y conservar compatibilidad con versiones anteriores.
