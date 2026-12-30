![Portada de Granja: la vaca delante del granero y la tienda](docs/capturas/portada.webp)

<p align="center">
  <img alt="Java" src="https://img.shields.io/badge/Java-c9471b?logo=openjdk&logoColor=white">
  <img alt="JavaFX" src="https://img.shields.io/badge/JavaFX-c9471b">
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-c9471b?logo=mysql&logoColor=white">
  <img alt="Eclipse" src="https://img.shields.io/badge/Eclipse-c9471b?logo=eclipseide&logoColor=white">
  <img alt="Primero de DAM" src="https://img.shields.io/badge/cosecha-1º_DAM-f59a2e">
</p>

# 🐄 Granja

**Le das de comer a una vaca, la ordeñas, vendes la leche y compras más comida para la vaca. La economía circular era esto.**

> [!NOTE]
> 🌱 **Primeros pinitos.** Hicimos este juego en primero de DAM, cuando JavaFX era magia negra y conseguir que un botón hiciera «mu» se celebraba como un lanzamiento de la NASA. Se queda aquí tal cual: todo el mundo empieza por alguna vaca.

## 👀 Así se ve

| 🏡 La granja | 🌾 A comer |
|:---:|:---:|
| ![La granja al empezar, con diez de comida y cincuenta monedas](docs/capturas/inicio.webp) | ![La barra azul sube con cada ración](docs/capturas/comiendo.webp) |
| **🥛 Lista para ordeñar** | **🛒 La tienda** |
| ![La barra llena y el botón de recolectar leche](docs/capturas/lista.webp) | ![La tienda, atendida por la propia vaca](docs/capturas/tienda.webp) |

Sí, la dependienta de la tienda es la vaca. No hicimos preguntas.

## 🎮 Cómo se juega

Empiezas con **10 de comida**, **50 monedas** y una vaca que te mira fijamente.

1. **Alimentar Vaca.** Cada clic gasta 1 de comida y llena un poco la barra.
2. A las 10 raciones, la vaca está lista. **Recolectar Leche** te da 1 de leche y un «mu» de agradecimiento.
3. En la **Tienda**, 1 de leche son 10 monedas y 1 moneda son 10 de comida.
4. Vuelta a empezar. La vaca no se cansa nunca; tú, ya veremos.

También hay música de fondo y, por suerte, un botón para quitarla.

## 🧠 Lo que aprendimos

- **Modelo, vista y controlador**: qué va en cada sitio y qué pasa cuando no va.
- **JavaFX** con FXML, CSS y sonido.
- **Guardar la partida en MySQL**, para que la vaca no pierda la memoria al cerrar.
- **Javadoc**: el código está documentado entero, como mandaba el profesorado.

<details>
<summary>🛠️ Cómo arrancarlo</summary>

<br>

El código está en la rama [`master`](../../tree/master); también está en `GRANJAFX.zip`. Hace falta Java, el SDK de JavaFX y MySQL.

1. Crea la base de datos:

   ```sql
   CREATE DATABASE granja;
   USE granja;
   CREATE TABLE inventario (id INT PRIMARY KEY, leche INT, alimento INT, monedas INT);
   INSERT INTO inventario VALUES (1, 0, 10, 50);
   ```

2. Pon tu usuario y tu contraseña de MySQL en `src/modelo/BaseDatos.java`.
3. Los fondos de `src/vista/estilos.css` apuntan a una carpeta del ordenador donde se programó (pinitos, decíamos). Cambia esas rutas por la tuya.
4. Abre el proyecto en Eclipse y ejecuta `modelo.Main`.

El diagrama de clases está en [UML_GRANJA.pdf](UML_GRANJA.pdf).

</details>

## 👩‍🌾 Las granjeras

**María Rodríguez García** · **Antia Pardo Jiménez** · **Mara Delgado Ciruela**

*Ninguna vaca sufrió daños durante el desarrollo. Nosotras, alguno.*
