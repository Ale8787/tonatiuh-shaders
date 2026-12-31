# Tonatiuh Shaders

**Un shader para Minecraft Java con cielo vivo, estaciones del año, pasto y nieve en 3D, y un agujero negro en el End.**

![Un agujero negro sobre el End](fotos/end.jpg)

> **⚠ Fase beta.** Ya se puede jugar, pero todavía falta parte de la optimización y algunos arreglos. Puedes encontrar errores o FPS bajos; irá mejorando con cada versión.

> **🎮 Hecho para Minecraft Java 26.3.** No se ha probado en versiones anteriores ni posteriores, así que ahí podría fallar.

### [⬇ Descargar la última versión](https://github.com/Ale8787/tonatiuh-shaders/releases/latest)

## Videos

Toca una imagen para ver el video completo con sonido.

| El End | Agua, pasto, otoño y nieve |
|---|---|
| [![Video del End](fotos/video1.webp)](https://ale8787.github.io/tonatiuh-shaders/#video1) | [![Video del mundo normal](fotos/video2.webp)](https://ale8787.github.io/tonatiuh-shaders/#video2) |

## Fotos

| | |
|---|---|
| ![Pradera de día](fotos/pradera.jpg) | ![Aldea de noche con auroras](fotos/aldea_noche.jpg) |
| ![Aldea de día con pasto 3D](fotos/aldea_dia.jpg) | ![Cueva con menas que brillan](fotos/cueva.jpg) |
| ![El Nether](fotos/nether.jpg) | ![El End](fotos/end.jpg) |

*Tomadas dentro del juego.*

## Qué incluye

- **Cielo:** nubes con volumen, auroras, cometas, estrellas y vía láctea.
- **Noche:** polvo estelar, nebulosas, estrellas fugaces, grietas dimensionales y pilares de luz.
- **Estaciones:** primavera, verano, otoño e invierno, según los días del mundo.
- **Pasto 3D:** se mueve con el viento y se aparta cuando pasas.
- **Nieve 3D:** te hundes en ella y dejas surcos y huellas.
- **Agua:** reflejos, ondas y estela de la barca.
- **Frío en la cámara:** la escarcha crece en las orillas y la armadura te protege de ella.
- **Nether:** ambiente propio por bioma, humo, vapor, polvo cósmico y portal animado.
- **End:** agujero negro en 3D que curva el cielo a su alrededor, y pilares de luz en las torres que se apagan al romper el cristal.
- **Luz de colores:** antorchas, menas y lava iluminan con su propio color.
- **Luz en la mano:** antorchas, linternas y demás objetos que dan luz alumbran mientras los llevas.
- **Contorno del bloque** con el color que elijas (opcional).
- **Filtros de color** opcionales y un menú en español (de España y de Latinoamérica) e inglés.

## Qué necesitas

- **Minecraft Java 26.3** con **Fabric, Sodium e Iris 1.11.7**. Es la única combinación probada: no se ha probado en versiones anteriores ni posteriores de Minecraft, ni con OptiFine.
- **Tarjeta gráfica con OpenGL 4.3 y teselado.** No funciona en Mac.

| Perfil | FPS medidos* | Tarjeta sugerida para unos 60 FPS** | RAM |
|---|---|---|---|
| Bajo | 76 a 174 | GTX 1650 | 8 GB, mejor 16 |
| Medio | 58 a 118 | RTX 3050 | 16 GB |
| Alto | 45 a 101 | RTX 3060 o RX 6600 XT | 16 GB |

\* Medidos con la v1.1; los efectos nuevos de la v1.2 cuestan unos pocos FPS de noche y en el End. En una laptop con RTX 3050 de 6 GB y Ryzen 5 6600H, a 1920x1080 y distancia de 16 chunks. El primer número es el lugar más pesado que se midió y el segundo, el Nether.
\*\* Estimación: solo se ha probado en esa laptop. No se recomienda sin tarjeta dedicada.

## Recomendado para que te vaya mejor

No es obligatorio, pero ayuda a tener más FPS:

- **Un modpack de optimización**, por ejemplo [Keo Optimized](https://modrinth.com/modpack/keo-optimized). Elige su versión para **26.3** y revisa que tengas Iris 1.11.7. Es el que se usa para probar Tonatiuh.
- **Faster Iris Shadow Mapper**, que acelera las sombras. **Iris ya lo trae incluido desde la 1.11.2**, así que con Iris 1.11.7 no tienes que instalar nada más.

*Son proyectos de otros autores, sin relación con Tonatiuh.*

## Perfiles

- **Alto** (predeterminado): todos los efectos.
- **Medio:** se ve casi igual, con pasto y nieve 3D. Quita el relieve profundo, las sombras de las nubes y del pasto, el aire caliente y el vapor del Nether.
- **Bajo:** además quita pasto y nieve 3D, luz de colores, rebote de luz, rayos de sol, desenfoque, gotas en la cámara y huellas.
- **Personalizado:** aparece solo cuando cambias cualquier opción.

Se eligen en **Configuración del Shader Pack → Perfil**. Al elegir uno se reemplazan todos los ajustes.

## Instalación

1. Instala [Iris](https://www.irisshaders.dev/) con Sodium.
2. Descarga `Tonatiuh_Shaders.zip` desde [la última versión](https://github.com/Ale8787/tonatiuh-shaders/releases/latest). **No lo descomprimas.**
3. En Minecraft: **Opciones → Gráficos → Shader Packs → Abrir carpeta de Shader Packs** y copia ahí el zip.
4. Elige `Tonatiuh_Shaders.zip` y pulsa **Aplicar**.

## ¿Encontraste un error?

Cuéntalo en [Issues](https://github.com/Ale8787/tonatiuh-shaders/issues) con una captura, tu tarjeta gráfica y tus versiones de Minecraft e Iris.

## Permisos y créditos

Creado por **Alex (Ale8787)**. Es gratis y puedes mostrarlo en videos, directos y capturas.

**Puedes modificarlo y publicar tu versión** si pones este crédito en un lugar visible:

> Basado en Tonatiuh Shaders, creado por Alex (Ale8787)
> https://github.com/Ale8787/tonatiuh-shaders

Además, usa otro nombre, di qué cambiaste, conserva la licencia y ofrécela gratis. No se permite venderlo ni volver a subir el original sin cambios. Detalles en [LICENCIA.txt](LICENCIA.txt).

---

**English:** **Beta:** playable, but some optimization and fixes are still pending. Tonatiuh is a shader pack for Minecraft Java 26.3 (Fabric + Sodium + Iris 1.11.7) with seasons, 3D grass and snow, auroras and a black hole in the End. Download the zip from [Releases](https://github.com/Ale8787/tonatiuh-shaders/releases/latest), drop it unopened into your `shaderpacks` folder and select it in Iris. Pick Low, Medium or High (default) under Profile. Menus are available in English. It has not been tested on earlier or later Minecraft versions. For better FPS, an optimization modpack such as [Keo Optimized](https://modrinth.com/modpack/keo-optimized) (26.3 version) is recommended; Faster Iris Shadow Mapper is already built into Iris since 1.11.2. macOS is not supported. You may publish modified versions if you credit Tonatiuh Shaders by Alex (Ale8787), use a different name and keep them free; see [LICENCIA.txt](LICENCIA.txt).

*Proyecto no oficial. No está afiliado con Mojang ni Microsoft.*
