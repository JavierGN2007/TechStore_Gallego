# TechStore (Odoo)

- **Empresa:** TechStore - Gallego
- **Módulos:** Punto de venta, Inventario, Fabricación y Facturación (Odoo Community)

## Capturas

### 1. Productos importados en el PdV
![Productos importados en el PdV](capturas/productos.png)

### 2. Ticket de la devolución
![Ticket de la devolución](capturas/devolucion.png)

### 3. Sesión del PdV cerrada
![Sesión del PdV cerrada](capturas/cerrada.png)

### 4. LdM del PC Oficina con su ruta
![Componentes del PC Oficina con su ruta](capturas/componentes.png)
![Operaciones del PC Oficina con su ruta](capturas/operaciones.png)

### 5. Orden de producción en estado Hecho
![Orden de producción en estado Hecho](capturas/oficina.png)

### 6. Informe Estructura y costo
![Informe Estructura y costo](capturas/estructura.png)

## Parte C · Preguntas de reflexión

1. **¿Por qué la devolución se hace en el frontend del PdV y no en el backend?**  
Porque el frontend mantiene la sesión de caja en tiempo real, registra el reembolso en el turno activo y genera el movimiento asociado al pedido sin desajustar el cierre.

2. **Si faltan componentes para fabricar, ¿qué módulos intervienen hasta tener el PC a la venta en la tienda?**  
Intervienen Inventario (control de stock y entradas), Compras si se reponen componentes a proveedores, Fabricación (consumo y montaje) y Punto de venta para la venta final.

3. **¿Qué aporta usar una ruta con centros de trabajo frente a fabricar sin ruta?**  
Permite dividir el montaje en etapas, asignar tiempos y capacidad por taller, imputar costes de mano de obra o maquinaria y detectar cuellos de botella.
