# 🏨 Rendición Diaria — Sistema de Gestión Hotelera

Sistema web completo para el registro diario de ingresos, egresos y ocupación de hotel. Funciona 100% en el navegador, sin necesidad de servidor ni base de datos.

## ✨ Funcionalidades

### Rendición Diaria
- **Ingresos**: Tarjeta de crédito, débito, efectivo, transferencia bancaria
- **Link de Pago / Moneda Extranjera**: Carga con tipo de cambio automático (USD, BRL, ARS, EUR, GS)
- **Total automático** del día
- **Estado de caja**: Depositado / Pendiente / No aplica
- **Ocupación**: Habitaciones, personas, desayunos, check-in y check-out
- **Egresos dinámicos** con categorías (Operativo, Mantenimiento, Personal, Insumos, Servicios, etc.)
- **Navegación** entre días (anterior / siguiente)
- **Notas / Observaciones**

### Resumen Mensual
- **Métricas consolidadas** del mes por tipo de ingreso
- **Gráfico de barras**: Ingresos vs Egresos por día
- **Gráfico de torta**: Composición de ingresos por método de pago
- **Gráfico horizontal**: Egresos desglosados por categoría
- **Tabla detallada** por día con status de depósito
- **Tabla de egresos** por categoría con porcentajes
- **Exportar como imagen PNG** para compartir

### Metas Mensuales
- Configurar meta de ingresos por mes
- Barra de progreso en tiempo real
- Diferencia (cuánto falta o cuánto se superó)
- Historial de metas con comparativo de resultados

## 🚀 Deploy en GitHub Pages

1. Crear un repositorio en GitHub (puede ser privado)
2. Subir el archivo `index.html`
3. Ir a **Settings → Pages**
4. Seleccionar `main` branch y carpeta `/root`
5. GitHub Pages asigna una URL como: `https://tuusuario.github.io/nombre-repo/`

## 💾 Almacenamiento

Los datos se guardan en **localStorage** del navegador. Para hacer backup:
- Abre la consola del navegador (F12 → Console)
- Copia todos los datos: `copy(localStorage.getItem('hotel_rend_v2'))`
- Para restaurar: `localStorage.setItem('hotel_rend_v2', '<datos_copiados>')`

## 📱 Compatibilidad

- Chrome, Firefox, Safari, Edge (versiones modernas)
- Responsive en móvil y tablet
- No requiere conexión a internet después de cargar (excepto las fuentes de Google Fonts y Chart.js)

## 🛠 Tecnologías

- HTML5 / CSS3 / JavaScript vanilla
- [Chart.js](https://www.chartjs.org/) — gráficos
- [html2canvas](https://html2canvas.hertzen.com/) — exportar imagen
- Google Fonts — tipografía (Playfair Display + DM Sans)
- localStorage — persistencia de datos

---

*Desarrollado para gestión hotelera diaria*
