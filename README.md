# Grupo AF · Plataforma de gestión

Aplicación de gestión para **AF Truck** (servicios para vehículos pesados) y **AF Camiones** (consignación de camiones usados), Venado Tuerto, Santa Fe.

## Módulos
- **Panel:** metas del mes, resultado por unidad y alertas de control.
- **CRM:** tablero por etapas, historial de contactos.
- **Consultas:** registro de consultas (Messenger, Marketplace, Mercado Libre, etc.) y respuestas rápidas.
- **AF Truck:** órdenes de trabajo (tablero), ficha de recepción de unidad (pertenencias y control de 42 puntos), plan de abono mensual con aviso 3 días antes del vencimiento.
- **AF Camiones:** consignaciones (Publicado / Negociación / Vendido), hasta 6 fotos por camión, informe de stock.
- **Caja:** ingresos y egresos por unidad (solo administradores).
- **Semana, Puesta en marcha y Equipo:** tablero semanal, checklist del manual y roles.
- **Acceso de revendedores:** solo lectura de AF Camiones, sin datos internos.

## Estado actual
`index.html` es la aplicación completa en un solo archivo. Fue construida para ejecutarse dentro de Claude (artefactos publicados), donde usa:
- la base de datos compartida de la plataforma (`claude.use("db")`) para guardar los datos,
- el sistema de usuarios y permisos de la plataforma,
- descargas y carga de archivos de la plataforma.

Fuera de ese entorno, la app abre y guarda en el navegador (`localStorage`), pero **no** hay base compartida, roles ni acceso de revendedores.

## Próximo paso previsto
Migrar a **Next.js + Supabase + Vercel** con login propio, permisos por rol (RLS) y almacenamiento de fotos. Los datos actuales se pueden exportar con el botón "Copia de seguridad" de la app (archivo JSON) para importarlos.

## Nota
Los planes gratuitos de Vercel están pensados para uso no comercial: para uso del negocio revisar el plan Pro.
