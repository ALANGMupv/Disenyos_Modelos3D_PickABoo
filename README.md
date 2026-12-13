# Diseños y modelos 3D de Pick A Boo

Archivos fuente de arte de Pick A Boo: bocetos, escenas de Maya, texturas y las exportaciones que luego usamos en Unity ([PickABoo_AR](https://github.com/ALANGMupv/PickABoo_AR) y [PickABoo_VR](https://github.com/ALANGMupv/PickABoo_VR)).

## Contenido

| Carpeta | Qué contiene |
|---|---|
| `Diseños/` | Bocetos del fantasma, la furgoneta y el logo (Affinity `.af` + `.jpg`), pantallas del juego en baja y alta fidelidad (PDF) e image targets para imprimir. |
| `Modelos/` | Fantasma y Boorgoneta: escenas de Maya (`.mb`), proyectos de Substance Painter (`.spp`) y exportaciones `.fbx`. |
| `Entornos/` | Bosque para RA (versión normal y agrandada), entorno del teléfono con sus texturas, la entrada de la casa y el sótano del boss final (`Sotano/`, a escala real de VR: en Unity se importa con escala 1). Cada entorno tiene una subcarpeta `Unity/` con el `.fbx` y las texturas listas para importar. |
| `animaciones/` | Escenas animadas del tráiler (oficina, carretera y casa), storyboard y modelos auxiliares. |

## Herramientas

- Autodesk Maya para modelado y animación
- Adobe Substance 3D Painter para las texturas
- Affinity para los diseños 2D

## Cómo trabajar

- Los `.fbx` para Unity se exportan dentro de la carpeta `Unity/` de cada entorno, o junto al `.mb` en el caso de los modelos.
- Las texturas de cada escena de Maya van en su carpeta `sourceimages`/`textures`, al lado del `.mb`. Si una textura no carga al abrir la escena, revisa la ruta en el Hypershade. En los entornos con `workspace.mel` las rutas son relativas: usa antes *File > Set Project* y elige la carpeta del entorno.
- Ramas: `main` para lo entregado, `develop` para el trabajo en curso y una rama por tarea (`feature/...`), que se integra en `develop`.

## Equipo

[ALANGMupv](https://github.com/ALANGMupv) · [exby04](https://github.com/exby04) · [GreysyBurgos](https://github.com/GreysyBurgos) · [NereaAguilar](https://github.com/NereaAguilar) · [rigg-ops](https://github.com/rigg-ops)
