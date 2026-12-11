# FINANZAS-APP# 💰 Finanzas App (PWA)

Aplicación web progresiva (**PWA**) de finanzas personales diseñada con enfoque *mobile-first* para controlar ingresos, gastos, ahorros, presupuestos y deudas directamente desde el celular, sin servidores externos y con total privacidad.

🔗 **Demo en vivo:** [https://wilfredo01-art.github.io/FINANZAS-APP/](https://wilfredo01-art.github.io/FINANZAS-APP/)

---

## ✨ Características principales

### 📊 Dashboard y control del ciclo financiero
* **Saldo Disponible real:** Calcula automáticamente `Ingresos - Gastos - Ahorros`.
* **Disponible diario (*Safe-to-spend*):** Divide tu saldo libre entre los días restantes de tu ciclo actual para saber cuánto puedes gastar hoy sin descuadrarte.
* **Día de corte personalizable (1–31):** Ajusta el inicio de tu mes financiero a tu fecha real de pago (día 1, 15, 25, 30 o cualquier día).
* **Modo privacidad:** Oculta todos los montos (`$ •••••`) con un toque desde la barra superior.

### ⚡ Registro sin fricción
* **Botones Quick-Add (1 toque):** Registra gastos frecuentes (café, transporte, almuerzo, antojos) en un segundo, con opción de **Deshacer** y gestión completa de plantillas.
* **Guardar y agregar otro:** Registra varios movimientos seguidos sin cerrar el formulario.
* **Recurrentes inteligentes:** Configura ingresos y gastos fijos con frecuencia **Semanal**, **Quincenal** o **Mensual** y confírmalos, edítalos u omítelos en un toque cuando llegue la fecha.

### 🎯 Presupuestos, análisis y deudas
* **Topes híbridos (`$` o `%`):** Define límites mensuales por categoría en monto fijo o como porcentaje automático de tus ingresos del mes, con alertas visuales al superar el 80% o el 100%.
* **Visualización dinámica:** Gráfico de dona por categorías, seguimiento dedicado de **Gastos hormiga** y comparativa **Efectivo vs. Digital**.
* **Módulo de Deudas:** Administra créditos y préstamos (`Addi`, `Sistecrédito`, `Banco / Tarjeta`, `Personal`, `Otro`) con alertas de vencimiento, barras de progreso y botón **Registrar abono** conectado automáticamente al Dashboard y al historial.

### 📱 Navegación y respaldo de datos
* **Interfaz móvil:** Barra de navegación inferior con 4 pestañas (**Inicio**, **Movimientos**, **Plan** y **Deudas**) y menú lateral (`☰`) para configuraciones.
* **Buscador y filtros:** Filtra el historial en tiempo real por nota, categoría, tipo o medio de pago.
* **100% local y privado:** Los datos se almacenan exclusivamente en el `localStorage` de tu dispositivo.
* **Puente con Excel y copias de seguridad:** Exporta tus movimientos a **Excel (`.csv`)** y guarda o restaura todos tus datos mediante **Respaldo `.json`**.

---

## 🛠️ Tecnologías utilizadas

* **HTML5** y **JavaScript (Vanilla)** en un único archivo autocontenido (`index.html`).
* **Tailwind CSS** (vía CDN) con soporte para modo oscuro y modo claro.
* **Chart.js** (vía CDN) para gráficos interactivos.
* **Web Storage API (`localStorage`)** para persistencia local sin base de datos externa.

---

## 📲 Cómo instalarla en tu celular

1. Abre el enlace en tu navegador móvil:  
   `https://wilfredo01-art.github.io/FINANZAS-APP/`
2. **En Android (Chrome):** Toca el menú (`⋮`) en la esquina superior derecha y selecciona **"Agregar a la pantalla principal"** o **"Instalar aplicación"**.
3. **En iOS (Safari):** Toca el botón **Compartir** y selecciona **"Agregar a inicio"**.

---

## 💻 Uso local

No requiere instalación de dependencias ni compilación:

```bash
git clone [https://github.com/Wilfredo01-art/FINANZAS-APP.git](https://github.com/Wilfredo01-art/FINANZAS-APP.git)
cd FINANZAS-APP
