# GRANJA 🐄

> Mini juego de granja virtual donde cuidas una vaca, recolectas leche y gestionas tus recursos.  
> Desarrollado como práctica académica para aprender el patrón **MVC** con **JavaFX**.

**Autoras:** María Rodríguez García · Antia Pardo Jiménez · Mara Delgado Ciruela

---

## 🎮 ¿De qué va?

Alimenta a tu vaca correctamente para recolectar leche, véndela en la tienda para conseguir monedas y usa esas monedas para comprar más alimento. ¡Gestiona bien tus recursos para mantener a tu vaca feliz y productiva!

**Configuración inicial:** 🥛 Leche: 0 · 🌾 Comida: 10 · 🪙 Monedas: 50

---

## 📋 Cómo jugar

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1 | Haz clic en **Alimentar Vaca** | Cada clic consume 1 comida y sube la barra de progreso |
| 2 | Llena la barra hasta 10 | Aparece "La vaca está lista para ser ordeñada" |
| 3 | Haz clic en **Recolectar Leche** | +1 leche, la barra se reinicia |
| 4 | Ve a la **Tienda** → vende leche | 1 leche = 10 monedas |
| 5 | Compra comida en la tienda | 1 moneda = 10 alimento |

> ⚠️ Si no tienes comida, aparecerá "Comida insuficiente" — ve a la tienda primero.

---

## 🛠️ Tecnologías

- **Java + JavaFX** — interfaz gráfica
- **Eclipse** — entorno de desarrollo
- **MySQL** — persistencia de datos
- **Patrón MVC** — arquitectura de la aplicación

---

## 💾 ¿Por qué MySQL?

Elegimos SQL como sistema de persistencia por la estructura relacional de los datos, nuestra experiencia previa con bases de datos durante el curso y las ventajas que ofrece en cuanto a integridad referencial, escalabilidad y seguridad.

---

> 📥 Este proyecto está en la rama `master`. Para descargarlo, asegúrate de estar en esa rama antes de pulsar *Download ZIP*.
