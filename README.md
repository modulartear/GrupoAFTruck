# Grupo AF · Plataforma de gestión

Aplicación de gestión de **AF Truck** y **AF Camiones** (Venado Tuerto, Santa Fe).

## Cómo está armada
- `index.html`: la aplicación (un solo archivo). Se publica en Vercel.
- **Supabase** (proyecto `xtdnsdelywjvqoekputh`): usuarios con contraseña, base de datos y permisos por rol.
- `supabase/migrations/001_base_inicial.sql`: tablas y permisos (ya aplicado).
- Función `admin-users`: permite al administrador crear y quitar usuarios desde la app.

## Roles
| Rol | Acceso |
|---|---|
| Administrador | Todo, incluida caja y gestión de usuarios |
| Resp. comercial | CRM, consultas, AF Camiones, semana, checklist (sin caja) |
| Resp. técnico | AF Truck, recepción, abonos, semana, checklist (sin caja) |
| Revendedor | Solo AF Camiones en lectura, sin datos internos |

Los permisos de datos se aplican en la base (RLS), no solo en pantalla.

## Ingreso
Usuario y contraseña. El administrador crea los usuarios desde la pestaña **Usuarios**.
Internamente cada usuario es `usuario@grupoaf.app` (no se envían mails).

## Notas
- La clave pública (anon) de Supabase dentro de `index.html` es pública por diseño; la seguridad la dan los permisos de la base.
- Recomendado: en Supabase, Authentication → Sign In / Providers, desactivar "Allow new users to sign up".
