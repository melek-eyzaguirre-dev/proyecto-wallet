# proyecto-wallet
Proyecto de Billetera Digital ,Correspondiente a Trabajo Final Modulo 02 -Java Full Stack Talento Digital
# Alke Wallet - Billetera Digital 💼

Este proyecto es el desarrollo de una aplicación web Front-end para una billetera digital, creada como parte de la evaluación del Módulo 2 de "Fundamentos del desarrollo Front-end".

## 🚀 Descripción del Proyecto
Alke Wallet permite a los usuarios administrar sus activos financieros de manera digital, segura y conveniente. El diseño está enfocado en la experiencia de usuario (UX) con una interfaz limpia y elegante.

## ✨ NUEVAS FUNCIONALIDADES IMPLEMENTADAS

### � Sistema de Múltiples Cuentas ⭐ NUEVO v4.0.0
- ✅ **Crear múltiples cuentas por usuario**
  - Tipos: Corriente, Ahorro, Inversión, Otra
  - Cada cuenta con nombre personalizado
  - Saldo independiente por cuenta
  - Transacciones separadas por cuenta

- ✅ **Transferir entre cuentas propias**
  - Checkbox especial en página de envío
  - Selector de cuenta destino
  - Sin comisiones entre tus cuentas
  - Transacciones registradas en ambas cuentas

- ✅ **Página de Gestión de Cuentas** (`accounts.html`)
  - Ver todas tus cuentas en tarjetas
  - Crear nuevas cuentas con modal
  - Cambiar cuenta activa con un clic
  - Indicador visual de cuenta activa
  - Saldo inicial opcional al crear

- ✅ **Selector de Cuenta en Dashboard**
  - Desplegable automático si tienes más de 1 cuenta
  - Muestra nombre y saldo de cada cuenta
  - Cambio instantáneo de cuenta activa
  - Recarga automática del dashboard

- ✅ **Badges de Cuenta en Transacciones**
  - Identificación visual de la cuenta en cada transacción
  - Tabla DEBE/HABER muestra cuenta asociada
  - Historial completo con filtro por cuenta

### 🆕 Sistema de Registro de Usuarios
- ✅ **Página de registro completa** (`register.html`)
- ✅ Validación de emails duplicados
- ✅ Validación de contraseñas (mínimo 6 caracteres)
- ✅ Confirmación de contraseña
- ✅ Almacenamiento persistente en **localStorage**
- ✅ Redirección automática al login tras registro exitoso
- ✅ Nuevo usuario con cuenta corriente por defecto

### � Sistema de Depósitos y Envíos FUNCIONAL
- ✅ **Página de Depósito** (`deposit.html`) - ¡AHORA FUNCIONA!
  - Formulario para agregar dinero a tu cuenta
  - Botones de montos rápidos ($10, $20, $50, $100, $500, $1000)
  - Selección de método de depósito
  - Actualización automática del saldo
  - Registro de transacciones con fecha/hora

- ✅ **Página de Envío** (`sendmoney.html`) - ¡AHORA FUNCIONA!
  - Formulario para enviar dinero a otros usuarios
  - Lista de contactos frecuentes para selección rápida
  - Botones de montos rápidos
  - Validación de saldo disponible
  - Validación de destinatarios existentes
  - Actualización automática en ambas cuentas (remitente y destinatario)

### 📊 Dashboard Mejorado con Módulos Nuevos

#### 🆕 Módulo DEBE y HABER (Contabilidad)
- ✅ **Tabla comparativa de gastos vs ingresos**
- ✅ **DEBE** (Gastos/Débitos) = Dinero que ENVÍAS → En ROJO
- ✅ **HABER** (Ingresos/Créditos) = Dinero que RECIBES → En VERDE
- ✅ **Balance Final** = HABER - DEBE
- ✅ Últimas 5 transacciones de cada tipo
- ✅ Totales calculados automáticamente

#### Otros Módulos del Dashboard
- ✅ **Módulo de Transacciones Recientes** (últimas 3 con fecha/hora)
- ✅ **Módulo de Contactos Frecuentes** (top 3 contactos)
- ✅ **Módulo de Cuentas por Pagar** (últimos pagos realizados)
- ✅ Botón de acceso rápido a Contactos
- ✅ Diseño moderno con tarjetas informativas

### 📈 Página de Transacciones Mejorada
- ✅ Historial completo con **fecha y hora exacta**
- ✅ **Filtros**: Todas / Recibidas / Enviadas
- ✅ **Resumen estadístico** (Total transacciones, Total recibido, Total enviado)
- ✅ Agrupación por fechas
- ✅ Iconos visuales por tipo de transacción
- ✅ Descripción de cada transacción
- ✅ Formato de moneda mejorado

### 👥 Página de Contactos Nueva
- ✅ Lista completa de contactos
- ✅ Avatares generados automáticamente
- ✅ Acceso directo para enviar dinero a cada contacto

## 🗂️ Estructura de Carpetas Actualizada
```
proyectoWallet/
├── index.html              # Landing page
├── login.html              # Inicio de sesión
├── register.html           # ⭐ Registro de usuarios
├── menu.html               # ⭐ MEJORADO - Dashboard con selector de cuentas
├── deposit.html            # ⭐ Depositar dinero (FUNCIONAL)
├── sendmoney.html          # ⭐ MEJORADO - Enviar + Transferir entre cuentas
├── transactions.html       # ⭐ Historial con badges de cuenta
├── contacts.html           # ⭐ Gestión de contactos
├── accounts.html           # ⭐ NUEVO v4.0 - Gestionar múltiples cuentas
├── transsactions.html      # (Archivo antiguo - deprecado)
├── css/
│   ├── bootstrap.min.css
│   ├── styles.css
│   └── sendmoney.html      # (Mal ubicado - usar el de raíz)
├── js/
│   └── script.js           # ⭐ ACTUALIZADO - Sistema de cuentas múltiples
├── assets/
│   └── images/
├── GUIA_DE_USO.md          # Guía general de usuario
└── MULTIPLES_CUENTAS.md    # ⭐ NUEVO - Guía de múltiples cuentas
```

## 🛠️ Tecnologías Utilizadas
* **HTML5:** Estructura semántica del sitio.
* **CSS3:** Estilos personalizados y diseño responsivo.
* **Bootstrap 5:** Framework para componentes y sistema de grillas (Navbar, Cards, Modales).
* **JavaScript (ES6+):** Lógica de negocio y validaciones.
* **jQuery 3.6:** Manipulación del DOM y animaciones suaves.
* **localStorage:** Persistencia de datos de usuarios.
* **sessionStorage:** Gestión de sesiones activas.

## 💾 ¿Dónde se almacenan los usuarios?

Los usuarios se almacenan en **localStorage del navegador** usando **JavaScript puro**:

```javascript
// Estructura de cada usuario
{
    email: 'usuario@email.com',
    password: '123456',
    name: 'Nombre Completo',
    balance: 0.00,
    contacts: [...],
    transactions: [
        {
            id: 1,
            type: 'receive' | 'send',
            amount: 100.00,
            from: 'Contacto',
            to: 'Contacto',
            date: '2026-01-12T14:30:00',  // ⭐ Con fecha/hora
            description: 'Descripción'
        }
    ]
}
```

**¿JavaScript o jQuery?**  
La aplicación usa **AMBOS**:
- **JavaScript puro**: Gestión de datos (arrays, objetos, localStorage, funciones)
- **jQuery**: Manipulación del DOM, eventos (submit, click), animaciones

## 📦 Funcionalidades Completas

1. **Sistema de Registro:**
   - Crear nuevos usuarios con validación completa
   - Verificación de emails únicos
   - Validación de contraseñas coincidentes
   - Almacenamiento persistente

2. **Login Seguro:**
   - Validación de credenciales desde localStorage
   - Usuarios demo: `usuario@alke.com` / `123456` o `maria@alke.com` / `password`
   - Gestión de sesión con sessionStorage

3. **Depositar Dinero:** ✨ NUEVO
   - Agregar dinero a tu cuenta
   - Montos rápidos predefinidos
   - Selección de método de depósito
   - Actualización automática del saldo
   - Registro de transacciones

4. **Enviar Dinero:** ✨ NUEVO
   - Transferir a otros usuarios registrados
   - Validación de saldo disponible
   - Selección rápida de contactos
   - Actualización en ambas cuentas
   - Prevención de envíos a sí mismo

5. **Dashboard Interactivo:**
   - Visualización de saldo con animaciones jQuery
   - **Tabla DEBE y HABER** (contabilidad)
   - Transacciones recientes con fecha/hora
   - Contactos frecuentes con avatares
   - Cuentas por pagar (pagos realizados)

6. **Historial de Transacciones:**
   - Vista completa con filtros
   - Agrupación por fechas
   - Resumen estadístico
   - Indicadores visuales por tipo

7. **Gestión de Contactos:**
   - Lista completa de contactos
   - Acceso rápido para enviar dinero
   - Avatares personalizados

8. **Diseño Responsive:**
   - Adaptable a móviles, tablets y escritorio
   - Bootstrap 5 + estilos personalizados

## 🚀 Instalación y Uso

1. Clona este repositorio o descarga el archivo `.zip`
2. Abre el archivo `index.html` en tu navegador web
3. Haz clic en **"Crear Cuenta"** para registrarte
4. O usa las credenciales de prueba:
   - Email: `usuario@alke.com` | Contraseña: `123456`
   - Email: `maria@alke.com` | Contraseña: `password`
5. Explora todas las funcionalidades del dashboard

## � Conceptos Contables: DEBE y HABER

La aplicación implementa un sistema de contabilidad básica con la tabla **DEBE y HABER**:

### ¿Qué es DEBE y HABER?

**DEBE (Débito)** 💸
- Representa el dinero que **SALE** de tu cuenta
- Incluye: pagos, envíos, compras, gastos
- Se muestra en **ROJO** (negativo)
- Disminuye tu saldo
- Ejemplos: "Envío a Juan -$50", "Compra -$30"

**HABER (Crédito)** 💰
- Representa el dinero que **ENTRA** a tu cuenta
- Incluye: depósitos, transferencias recibidas, ingresos
- Se muestra en **VERDE** (positivo)
- Aumenta tu saldo
- Ejemplos: "Depósito +$100", "Recibido de Ana +$200"

**Balance Final** = HABER - DEBE

### Ejemplo Práctico en la App:

```
┌─────────────────────────┬─────────────────────────┐
│  DEBE (Lo que Gastas)   │  HABER (Lo que Recibes) │
├─────────────────────────┼─────────────────────────┤
│ -$50.00  Envío a Juan   │ +$100.00  Depósito      │
│ -$30.00  Compra online  │ +$200.00  De Ana        │
│ -$25.00  Pago servicio  │ +$150.00  Transferencia │
├─────────────────────────┼─────────────────────────┤
│ Total: -$105.00         │ Total: +$450.00         │
└─────────────────────────┴─────────────────────────┘

Balance Final = $450.00 - $105.00 = $345.00 ✅ A TU FAVOR
```

Este módulo te permite ver de forma clara:
- ✅ Cuánto dinero has gastado (DEBE)
- ✅ Cuánto dinero has recibido (HABER)
- ✅ Tu balance neto (diferencia)

## 🐛 Problemas Resueltos

✅ **Sistema de registro de usuarios** - Completamente funcional  
✅ **Validación de creación de usuarios** - Con verificación de emails  
✅ **Páginas de Depositar y Enviar** - Creadas y funcionales  
✅ **Módulo de contactos** - Integrado en dashboard  
✅ **Módulo de transacciones con fecha/hora** - Implementado  
✅ **Tabla DEBE y HABER** - Sistema contable completo  
✅ **Persistencia de datos** - localStorage funcionando  

## �🔐 Nota de Seguridad

⚠️ **IMPORTANTE**: Esta es una aplicación de demostración educativa. En un entorno de producción:
- NO almacenar contraseñas en texto plano
- Usar hash seguro (bcrypt, Argon2)
- Implementar backend con API REST
- Usar base de datos real (PostgreSQL, MongoDB)
- Implementar autenticación con JWT
- Usar HTTPS obligatorio

## ✒️ Autores
* **Yulieta Eyzaguirre** - *Desarrollo y Diseño*

---

**Última actualización**: Enero 2026 | **Versión**: 4.0.0 🚀

---

## 🎯 Nuevas Funcionalidades v4.0.0

### ✨ Sistema de Múltiples Cuentas ⭐ NUEVO

1. **🏦 Múltiples Cuentas por Usuario**
   - Crea cuentas: Corriente, Ahorro, Inversión, Otra
   - Cada cuenta con su propio saldo y transacciones
   - Selector de cuenta activa en el dashboard

2. **🔄 Transferencias Entre Cuentas Propias**
   - Mueve dinero entre tus cuentas instantáneamente
   - Sin comisiones
   - Historial completo de movimientos

3. **📊 Gestión Visual de Cuentas**
   - Página dedicada "Mis Cuentas"
   - Tarjetas con información de cada cuenta
   - Cambio rápido de cuenta activa
   - Creación de nuevas cuentas con saldo inicial

4. **💰 Otras Funcionalidades**
   - Depositar Dinero
   - Enviar Dinero a otros usuarios
   - Tabla DEBE y HABER completa
   - Validaciones Completas
   - Persistencia Total (localStorage + sessionStorage)

📖 **[Ver Guía Completa de Múltiples Cuentas](MULTIPLES_CUENTAS.md)**

---

### Funcionalidades Anteriores (v3.0.0)

1. **💰 Depositar Dinero** - Agrega fondos a tu cuenta
2. **💸 Enviar Dinero** - Transfiere a otros usuarios
3. **📊 Tabla DEBE y HABER** - Sistema contable completo
4. **✅ Validaciones Completas** - Seguridad en todas las operaciones
5. **💾 Persistencia Total** - localStorage + sessionStorage

¡Ahora puedes gestionar múltiples cuentas y organizarte mejor! 🎉
