# Persevo: cómo obtener el APK (sin instalar nada en tu computador)

1. Crea una cuenta gratis en https://github.com y un repositorio nuevo (por ejemplo "persevo"), privado o público.
2. Sube TODO el contenido de esta carpeta al repositorio (botón "Add file" > "Upload files").
   Importante: debe subirse también la carpeta oculta ".github". Si no aparece al arrastrar,
   crea el archivo a mano: "Add file" > "Create new file", escribe la ruta
   .github/workflows/build.yml y pega el contenido de ese archivo.
3. Ve a la pestaña "Actions", elige "Construir APK" y pulsa "Run workflow".
4. Espera unos 5 a 10 minutos. Al terminar, entra a la ejecución y descarga "Persevo-APK" (es un .zip con app-debug.apk).
5. Pasa el APK al celular, ábrelo y permite "instalar apps de orígenes desconocidos" cuando Android lo pida.

Notas:
- Es un APK de depuración: sirve para instalarlo en tu celular, no para subirlo a Google Play.
- Los datos de la app instalada son independientes de los de la versión web. Para pasarlos:
  en la versión web usa Perfil > Exportar copia, y en la app instalada Perfil > Importar copia.
- Si la construcción falla, copia el mensaje de error de Actions y pégamelo para corregirlo.
