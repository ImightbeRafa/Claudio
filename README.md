# Sistema de Gestión de Negocio (Costa Rica)

Una aplicación web completa para la gestión de pequeños negocios, diseñada específicamente para el contexto de Costa Rica.

## Características Principales

*   **Gestión de Clientes**: Base de datos de clientes con información de contacto y ubicación (Provincias, Cantones, Distritos de CR).
*   **Inventario de Productos**: Control de stock, precios y costos.
*   **Pedidos y Facturación**: Creación de órdenes, cálculo de impuestos, descuentos y generación de facturas PDF (Vista de impresión).
*   **Control de Gastos**: Registro y categorización de gastos operativos.
*   **Dashboard Financiero**: Reportes de ingresos, gastos, utilidad neta y productos más vendidos.
*   **Configuración del Negocio**: Personalización de información de la empresa para las facturas.

## Tecnologías

*   **Framework**: Next.js 14+ (App Router)
*   **Lenguaje**: TypeScript
*   **Estilos**: Tailwind CSS + shadcn/ui
*   **Base de Datos**: Supabase (PostgreSQL)
*   **Autenticación**: Supabase Auth
*   **Gráficos**: Recharts

## Configuración e Instalación

1.  **Clonar el repositorio**:
    ```bash
    git clone <url-del-repo>
    cd negocio-cr
    ```

2.  **Instalar dependencias**:
    ```bash
    npm install
    ```

3.  **Configurar Variables de Entorno**:

    **Paso 1: Crear un proyecto en Supabase**
    - Ve a [https://supabase.com](https://supabase.com) y crea una cuenta (si no tienes una)
    - Haz clic en "New Project"
    - Completa el formulario:
      - Nombre del proyecto
      - Contraseña de la base de datos (guárdala en un lugar seguro)
      - Región (selecciona la más cercana a tus usuarios)
    - Espera a que el proyecto se cree (puede tomar unos minutos)

    **Paso 2: Obtener las variables de entorno**
    - Una vez que tu proyecto esté listo, ve al dashboard de Supabase
    - En el menú lateral, haz clic en **Settings** (⚙️)
    - Luego haz clic en **API** en el submenú
    - Aquí encontrarás:
      - **Project URL**: Esta es tu `NEXT_PUBLIC_SUPABASE_URL`
      - **anon/public key**: Esta es tu `NEXT_PUBLIC_SUPABASE_ANON_KEY`
    
    **Paso 3: Crear el archivo .env.local**
    - En la raíz del proyecto, crea un archivo llamado `.env.local`
    - Copia el contenido de `.env.example` y reemplaza los valores con los de tu proyecto:
    
    ```env
    NEXT_PUBLIC_SUPABASE_URL=https://tu-proyecto-ref.supabase.co
    NEXT_PUBLIC_SUPABASE_ANON_KEY=tu-clave-anonima-aqui
    ```
    
    ⚠️ **Importante**: El archivo `.env.local` está en `.gitignore` y no debe ser subido al repositorio.

    **Nota sobre Connection Strings**: Para esta aplicación Next.js, **NO necesitas** el connection string de PostgreSQL. La app usa la API REST de Supabase a través de `@supabase/ssr`, por lo que solo necesitas el URL y la anon key mencionados arriba.
    
    Si en el futuro necesitas el connection string para herramientas externas, migraciones, o acceso directo a la base de datos:
    - Selecciona **App Frameworks** (para Next.js)
    - Selecciona **Session Pooler** (recomendado para aplicaciones serverless y compatible con IPv4)
    - El connection string se generará automáticamente

4.  **Configurar Base de Datos**:
    
    **Paso 1: Abrir el SQL Editor en Supabase**
    - En el dashboard de Supabase, haz clic en **SQL Editor** en el menú lateral
    - Haz clic en **New Query** para crear una nueva consulta
    
    **Paso 2: Ejecutar el schema**
    - Abre el archivo `supabase/schema.sql` en tu editor de código
    - Copia todo el contenido del archivo (Ctrl+A, Ctrl+C)
    - Pega el contenido en el SQL Editor de Supabase
    - Haz clic en **Run** (o presiona Ctrl+Enter) para ejecutar el script
    
    **Paso 3: Verificar la ejecución**
    - Deberías ver un mensaje de éxito indicando que todas las tablas, políticas y funciones se crearon correctamente
    - Puedes verificar en el menú **Table Editor** que las siguientes tablas fueron creadas:
      - `clients`
      - `products`
      - `orders`
      - `order_items`
      - `payments`
      - `expenses`
      - `settings`
    
    ⚠️ **Nota**: Si encuentras algún error, asegúrate de que el script se ejecute completo. Algunos errores pueden aparecer si intentas ejecutar partes del script que ya existen.

5.  **Correr el servidor de desarrollo**:
    ```bash
    npm run dev
    ```

    Abre [http://localhost:3000](http://localhost:3000) en tu navegador.

## Estructura del Proyecto

*   `/src/app`: Rutas y páginas de la aplicación.
*   `/src/components`: Componentes de UI reutilizables.
*   `/src/actions`: Server Actions para interactuar con la base de datos.
*   `/src/lib`: Utilidades, validaciones (Zod) y configuración de clientes.
*   `/src/types`: Definiciones de tipos TypeScript.

## Despliegue

Esta aplicación está optimizada para ser desplegada en **Vercel**. Simplemente conecta tu repositorio de GitHub a Vercel y configura las variables de entorno.
