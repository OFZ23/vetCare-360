# VetCare 360

Aplicación web para la gestión de una clínica veterinaria. Reúne en un solo lugar la información y las herramientas de clientes, veterinarios y administradores.

## Funcionalidades

- **Clientes:** gestión de mascotas, citas, compras y acceso al mercadito.
- **Veterinarios:** panel de trabajo, pacientes, citas e historias clínicas.
- **Administración:** panel general, inventario, ventas, clientes, usuarios y reportes.
- **Acceso por roles:** rutas protegidas para clientes, veterinarios y administradores.
- **Autenticación:** registro e inicio de sesión con Supabase; también se ofrece inicio con Google.
- **Sitio público:** página informativa de la clínica y sus servicios.

## Tecnologías

- React 18, TypeScript y Vite
- Tailwind CSS y componentes Radix UI/shadcn
- Supabase para autenticación y servicios de backend
- React Router y TanStack Query

## Requisitos

- Node.js y npm
- Un proyecto de Supabase configurado para la aplicación

## Instalación y ejecución local

1. Clona el repositorio e instala las dependencias:

   ```bash
   git clone https://github.com/OFZ23/vetCare-360.git
   cd vetCare-360
   npm ci
   ```

2. Configura la conexión con Supabase según lo requerido por `src/integrations/supabase/client.ts`. Para usar autenticación con Google, habilita y configura ese proveedor en Supabase.

3. Inicia el servidor de desarrollo:

   ```bash
   npm run dev
   ```

   Vite mostrará en la terminal la dirección local para abrir en el navegador.

> No publiques claves privadas ni credenciales de servicio. Usa únicamente la configuración pública necesaria en el cliente y mantén los secretos fuera del repositorio.

## Comandos disponibles

| Comando | Descripción |
| --- | --- |
| `npm run dev` | Inicia el servidor de desarrollo. |
| `npm run build` | Genera la compilación de producción en `dist/`. |
| `npm run build:dev` | Genera una compilación con configuración de desarrollo. |
| `npm run preview` | Previsualiza localmente la compilación. |
| `npm run lint` | Ejecuta ESLint. |
| `npm run deploy` | Compila y publica `dist/` con `gh-pages`. |

## Estructura principal

```text
src/
  components/       Componentes compartidos y de interfaz
  integrations/     Integración con Supabase
  pages/
    admin/          Vistas de administración
    client/         Vistas de clientes
    vet/            Vistas de veterinarios
supabase/
  functions/        Funciones Edge
  migrations/       SQL para la base de datos
```

La aplicación está desplegada/configurada para GitHub Pages mediante el comando `npm run deploy`. La publicación requiere que el repositorio y GitHub Pages estén configurados para servir la rama `gh-pages`.
