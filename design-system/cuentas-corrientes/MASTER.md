# Cuentas Corrientes RS — Design System

**Producto:** Cuentas Corrientes
**Marca:** Rincón Software
**Cliente:** CPN María Paula Ferreyra
**Repositorio:** CuentasCorrientes (ASP.NET Core MVC · Razor · Bootstrap 5.3.8)
**Documento:** fuente de verdad visual. Cualquier pantalla nueva debe reutilizar estos tokens y componentes.

---

## 1. Auditoría técnica

### Stack real detectado

- ASP.NET Core MVC (`net11.0`), Razor Views, Areas de Identity.
- Bootstrap 5.3.8 y Bootstrap Icons 1.13.1 por CDN.
- jQuery 3.7 + jQuery Validation Unobtrusive.
- Entity Framework Core, SQL Server/PostgreSQL/SQLite según configuración.
- Mercado Pago (suscripciones y webhook con firma).
- Una única hoja propia (`site.css`, 449 líneas) y `invoice.css` para impresión.

### Inventario de pantallas auditadas

| Área | Vistas | Observación |
|---|---|---|
| Inicio | `Home/Index` | Solo mostraba el logo. Sin datos reales de dashboard. |
| Clientes | `Client/Index`, `_ClientTable`, `_Create`, `_Edit`, `Details` | Tabla funcional; estilos locales con acento verde/teal ajeno a la marca. Formularios sin secciones ni ayudas. |
| Cuentas corrientes | `Shared/CurrentAccount/Index`, `_Create`, `_Edit`, `_CurrentAccountTable` | `CurrentAccountController.Index` no resolvía vista (no existe `Views/CurrentAccount/Index.cshtml`). Se corrigió la ruta de vista sin cambiar la URL. |
| Movimientos | `Movements/Index`, `_MovementTable`, `_Create`, `Invoice` | Tabla con columnas desalineadas (celda de comprobante sin encabezado). Se corrigió solo la presentación. |
| Balance | `Balance/Index`, `_BalanceTable` | Filtros año/mes, exportación XLS e impresión existentes. |
| Suscripción | `MercadoPagoSubscriptions/Index` | Estados de Mercado Pago se mostraban en inglés y sin semántica visual. |
| Administración | `Admin/ListUsers`, `ListRoles`, `EditUser`, `EditRole`, `CreateRole`, `EditUsersInRole`, `ManageUserClaims` | Textos en inglés, tarjetas genéricas, acciones inconsistentes. |
| Identity | Login, Register, Reset, Confirm, Manage (perfil, email, contraseña) | Layout estándar de Identity, textos en inglés, sin identidad de marca. |
| Impresión | `Invoice.cshtml`, `_headerPrint`, `_FooterGeneric`, `invoice.css` | Funciona; se aisló del nuevo shell y se mejoró la legibilidad A4. |

### Restricciones respetadas

- No se modificaron modelos, migraciones, validaciones, antiforgery, autorización por roles ni la integración de Mercado Pago.
- No se cambiaron rutas ni contratos de acciones. Solo se corrigió la resolución de la vista de `CurrentAccount/Index` y `GetCurrentAccountsByClientId`.
- Se conservaron los `id`, `name`, `asp-for`, formularios y endpoints que usan `Client.js`, `CurrentAccount.js`, `Movements.js` y `Users.js`.
- Se conservaron paginación, ordenamiento, modales AJAX, exportación XLS e impresión.

---

## 2. UI UX Pro Max — uso verificado

Skill localizada e instalada en `C:/Users/Pablo/.agents/skills/ui-ux-pro-max/`.

Comandos ejecutados:

```bash
python ".../search.py" "financial accounting admin dashboard B2B SaaS data-dense" \
  --design-system -p "Cuentas Corrientes RS" --variance 3 --motion 3 --density 8

python ".../search.py" "data table sorting pagination empty state" --domain ux
python ".../search.py" "inline validation error message form field" --domain ux
python ".../search.py" "financial dashboard accounting invoice" --domain product
python ".../search.py" "admin dashboard sidebar navigation keyboard" --domain ux
```

### Recomendaciones recuperadas y decisión

| Recomendación de la skill | Decisión en este producto |
|---|---|
| Estilo **Minimalism & Swiss Style** / **Data-Dense Dashboard** | Adoptado: grilla clara, jerarquía tipográfica, densidad de dashboard, sin decoración. |
| Producto **Financial Dashboard / Invoice & Billing** | Adoptado: importes monoespaciados, debe/haber diferenciados, foco en saldo. |
| Fondo oscuro + acentos verdes | **Descartado**: la marca Rincón Software exige área de trabajo clara y navegación azul noche. Identidad de marca > recomendación genérica. |
| Tipografía Fira Sans / Fira Code | **Descartado**: la marca define Manrope + DM Mono. |
| Tablas: scroll horizontal contenido, no romper viewport | Adoptado con `.table-shell` y `.table-responsive`. |
| Empty states con mensaje y acción | Adoptado en clientes, cuentas, movimientos, balance, suscripción y administración. |
| Errores inline + resumen focusable, `aria-describedby`, `role=alert` | Adoptado en formularios. |
| Sidebar con estado activo, skip link, foco visible, navegación por teclado | Adoptado. |
| Motion sutil 150–300 ms y `prefers-reduced-motion` | Adoptado; sin GSAP ni librerías nuevas. |

### Desviaciones documentadas

La skill propone un dashboard oscuro y tipografía Fira. Se priorizó la identidad de Rincón Software (paleta navy/cyan, fondo claro, Manrope/DM Mono) tal como pidió el brief. La estructura, densidad, accesibilidad y patrones de interacción sí provienen de la skill.

---

## 3. Identidad y tokens

### Paleta base (marca)

| Token | Valor | Uso |
|---|---|---|
| `--rs-navy` | `#07182B` | Sidebar, hero del dashboard, texto sobre claro. |
| `--rs-deep-blue` | `#132B45` | Texto principal, encabezados de tabla. |
| `--rs-primary` | `#1D5FBF` | Acción primaria, foco, enlaces. |
| `--rs-cyan` | `#0B87A8` | Acento secundario, iconografía de contexto. |
| `--rs-cyan-light` | `#67E9FF` | Acento sobre navy, indicador activo. |
| `--rs-bg` | `#F5F9FD` | Fondo del área de trabajo. |
| `--rs-surface` | `#FFFFFF` | Tarjetas, tablas, modales. |
| `--rs-text` | `#132B45` | Texto principal. |
| `--rs-muted` | `#64748B` | Texto secundario. |
| `--rs-success` | `#15803D` | Saldo a favor / estado activo. |
| `--rs-danger` | `#DC2626` | Deuda / error / eliminación. |
| `--rs-border` | `#E2EAF2` | Bordes y separadores. |

### Tipografía

- **Manrope** (400/500/600/700/800): interfaz, títulos, navegación.
- **DM Mono** (400/500): importes, saldos, CUIT, fechas, identificadores.
- Base 15 px, línea 1.55. Títulos `clamp()` para responsive.

### Escalas

- Espaciado: 4 → 48 px (`--space-*`).
- Radios: 6 px controles, 10 px tarjetas, 14 px contenedores, `999px` badges.
- Sombras: dos niveles muy discretos, nunca decorativas.
- Alturas de control: 40 px compacto, 44 px táctil, 48 px CTA principal.
- Iconos: Bootstrap Icons, 1 rem base, sin emojis.

---

## 4. Arquitectura CSS

```
wwwroot/css/
  design-tokens.css   variables, escala, overrides de Bootstrap
  layout.css          shell, sidebar, header, contenido, footer, responsive, print
  components.css      botones, tablas, formularios, badges, modales, toasts, empty states
  pages.css           dashboard, clientes, movimientos, balance, suscripción, admin, identity
  site.css            legado mínimo, utilidades y reglas de impresión globales
  invoice.css         documento imprimible
```

Regla: ninguna vista declara hexadecimales. Todo color sale de tokens.

---

## 5. Componentes reutilizables

Clases CSS canónicas:

- `page-header`, `page-title`, `page-eyebrow`, `page-subtitle`, `page-actions`.
- `surface-card`, `section-card`, `card-head`.
- `table-shell`, `data-table`, `table-toolbar`.
- `status-badge` + `--success`, `--warning`, `--danger`, `--info`, `--neutral`.
- `search-bar`, `filter-bar`.
- `empty-state`, `loading-state`.
- `form-section`, `form-label`, `field-help`, `field-error`.
- `modal` con clases `.app-modal`.
- `toast` universal existente, reestilado.
- `stat-card` (reservado para cuando exista una fuente real de métricas).

No se crearon parciales nuevos para evitar duplicar markup; los componentes se aplican por clases consistentes en todas las vistas.

---

## 6. Navegación y permisos

| Grupo | Ítem | Ruta | Roles |
|---|---|---|---|
| Inicio | Inicio | `Home/Index` | Autenticados |
| Operaciones | Clientes | `Client/Index` | Usuario, Administrador, SuperUser |
| Operaciones | Cuentas corrientes | `CurrentAccount/Index` | Usuario, Administrador, SuperUser |
| Operaciones | Balance | `Balance/Index` | Administrador |
| Gestión | Suscripción | `MercadoPagoSubscriptions/Index` | Administrador, SuperUser |
| Gestión | Tipos de cliente | `ClientType/Index` | Administrador, SuperUser |
| Administración | Usuarios | `Admin/ListUsers` | SuperUser |
| Administración | Roles | `Admin/ListRoles` | SuperUser |

**Movimientos** no se agregó al sidebar global: `Movements/Index` requiere `id` de cuenta corriente y no existe un endpoint independiente. Se accede desde Cuentas corrientes o desde el detalle del cliente, como en el flujo actual. Inventar un ítem global habría producido un enlace roto, en contra del brief.

---

## 7. Accesibilidad

- Skip link al contenido principal.
- Focus visible de 2 px en todos los controles, incluidos links de navegación.
- Sidebar con `aria-label`, `aria-current="page"`, `aria-expanded` en toggles.
- Menú móvil con cierre por `Esc` y backdrop.
- Contraste AA: texto principal sobre blanco y sobre navy; cyan claro reservado a acentos sobre navy.
- No se depende solo del color: débitos llevan signo y columna; estados llevan texto además del badge.
- Errores con `role="alert"`, `aria-live` y texto junto al campo.
- Tablas con `caption` visualmente oculto o encabezados claros.
- `prefers-reduced-motion` desactiva transiciones no esenciales.
- Áreas táctiles de 40–44 px en acciones principales.

---

## 8. Impresión

- `sidebar`, `header`, `footer`, botones y toasts usan `no-print`.
- `@media print` resetea márgenes del shell y del contenido.
- Comprobante: A4, encabezado institucional, detalle y total legibles en blanco y negro.
- Balance: conserva filtros fuera de impresión y tabla completa.
- No se modificaron cálculos ni datos impresos.

---

## 9. Fuentes de datos del dashboard

`HomeController.Index` no expone clientes, saldos ni actividad. Para no mostrar cifras ficticias, el dashboard muestra:

- Bienvenida y contexto del sistema.
- Accesos directos reales según rol.
- Descripción de módulos existentes.
- Estado de la sesión y del entorno de trabajo.

**Pendiente funcional documentado (no implementado):** para mostrar KPIs reales (cantidad de clientes, saldo consolidado, últimos movimientos) hace falta ampliar `HomeController` y consultar los servicios existentes. Es una ampliación funcional, no estética, y quedó fuera de este rediseño.

---

## 10. Verificación realizada

- `dotnet build CuentasCorrientes.csproj -v q`: compilación correcta, 0 errores.
- Rutas públicas verificadas con HTTP: `/`, login, registro, recuperación y confirmación responden 200; las rutas protegidas redirigen a login (302).
- Flujo de recuperación probado de punta a punta con un correo inexistente: redirige a `ForgotPasswordConfirmation` sin revelar si la cuenta existe.
- Capturas reales con Chrome headless en 375, 768 y 1440 px de login, registro y recuperación; y del shell autenticado en 375, 768, 1024 y 1440 px.
- Sin errores de consola en las páginas revisadas y sin desborde horizontal de página. Se corrigió un desborde provocado por etiquetas `.visually-hidden` absolutas dentro de tablas, contenido ahora por `position: relative` en `.table-shell`.
- En 1024 px la tabla ancha conserva scroll horizontal interno; es el comportamiento previsto para no comprimir columnas ni ocultar datos.
- JavaScript validado con `node --check`; llaves CSS balanceadas en las seis hojas.

### Limitaciones de la verificación

No se inició sesión con un usuario real, por lo que las pantallas autenticadas con datos (Clientes, Cuentas corrientes, Movimientos, Balance, Administración) se validaron por compilación y revisión estática, no con capturas de datos reales. El shell autenticado se revisó con una vista previa estática sobre las mismas hojas de estilo. La revisión visual con datos reales queda recomendada como paso de aceptación.
