# Firebase Studio

This is a NextJS starter in Firebase Studio.

To get started, take a look at src/app/page.tsx.

## Cómo Desplegar en cPanel

Desplegar una aplicación Next.js (como esta) en cPanel requiere un entorno de Node.js. A diferencia de los sitios web estáticos o de PHP, no basta con simplemente copiar los archivos a la carpeta `public_html`.

Aquí tienes una guía general. Los pasos exactos pueden variar según tu proveedor de hosting.

### Método Recomendado: Usando la Aplicación de Node.js en cPanel

Este método es el ideal porque permite que todas las funcionalidades de Next.js (como el renderizado en el servidor) funcionen correctamente.

1.  **Subir los Archivos del Proyecto**:
    *   Comprime todos los archivos de tu proyecto en un archivo `.zip`.
    *   Sube el archivo `.zip` a tu cPanel usando el "Administrador de Archivos" y extráelo en una carpeta, por ejemplo, `my-next-app`.

2.  **Configurar la Aplicación Node.js**:
    *   En tu cPanel, busca y abre la opción "Setup Node.js App" (o similar).
    *   Haz clic en "Create Application".
    *   **Application Root**: Establece la ruta a la carpeta donde extrajiste los archivos (ej. `/home/youruser/my-next-app`).
    *   **Application URL**: Elige el dominio o subdominio donde quieres que se vea tu web.
    *   **Application Startup File**: Este campo a menudo se puede dejar en blanco. El comando de inicio se gestiona en el siguiente paso.
    *   Asegúrate de seleccionar la versión de Node.js correcta (se recomienda 18.x o superior).

3.  **Instalar Dependencias y Construir la Aplicación**:
    *   Una vez creada la aplicación en cPanel, verás una sección para ejecutar comandos.
    *   Haz clic en "Run NPM Install" para instalar todas las dependencias listadas en tu `package.json`.
    *   A continuación, necesitas construir tu aplicación para producción. En la sección para ejecutar scripts, busca o añade el comando `build` (que corresponde a `npm run build` en tu `package.json`) y ejecútalo.

4.  **Iniciar la Aplicación**:
    *   El comando para iniciar tu aplicación es `npm start`. La interfaz de "Setup Node.js App" debería tener un botón de "Start" o "Restart". Al hacer clic, se ejecutará el comando `npm start` definido en tu `package.json`.

### ¿Y si mi cPanel no tiene "Setup Node.js App"?

Si tu hosting no ofrece soporte para Node.js, no podrás desplegar esta aplicación Next.js directamente con todas sus funcionalidades. En ese caso, deberías considerar un proveedor de hosting especializado en Node.js o plataformas de despliegue modernas como Vercel (los creadores de Next.js) o Firebase App Hosting, que están optimizadas para este tipo de proyectos.
