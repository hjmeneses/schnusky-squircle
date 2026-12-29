# Schnusky Squircle for OBS

*English below.*

Fuente para OBS Studio que dibuja un **squircle**: un rectángulo con esquinas de superelipse (|x|ⁿ + |y|ⁿ = 1), la forma de los íconos de iOS. Se dibuja en la GPU con una función de distancia, así que las orillas salen suavizadas a cualquier tamaño y escala.

<img src="images/squircle.png" alt="Cuatro squircles: curvatura 5, curvatura 2 (círculo), un rectángulo y uno solo con borde" width="900">

<sub>Curvatura 5 · curvatura 2 (círculo) · rectángulo con redondez 70 % · solo borde. / Curvature 5 · curvature 2 (circle) · rectangle at 70 % roundness · outline only.</sub>

- **Ancho** y **Alto** en pixeles.
- **Redondez de las esquinas** (0–100 %): radio como porcentaje de la mitad del lado corto. 100 % en un cuadrado da el squircle clásico.
- **Curvatura de las esquinas** (2–12): 2 = esquinas circulares (rectángulo redondeado normal); 4 a 5 = squircle; valores más altos se acercan a una esquina recta.
- **Color de relleno** y **color del borde**, ambos con transparencia. Con el relleno transparente queda solo el contorno.
- **Grosor del borde** (px), hacia adentro de la forma.

Sirve como máscara o forma para otros filtros, por ejemplo como fuente de forma de un efecto de vidrio.

**Estado:** versión 0.1.2, compilada para OBS 33. Probada en Windows y en Ubuntu 26.04 (WSL); el paquete de macOS sale del mismo código pero no se ha probado.

## Descarga e instalación

Descarga el último [release](https://github.com/hjmeneses/schnusky-squircle/releases/latest) (compilado para OBS 33):

- **Windows:** con OBS cerrado, descomprime el `.zip` en `C:\ProgramData\obs-studio\plugins`.
- **Ubuntu:** `sudo apt install ./squircle-<versión>-x86_64-linux-gnu.deb`.
- **macOS:** instala el `.pkg`.

En una escena: **+ → Squircle**.

## Compilar

Requiere CMake 3.28+ y Visual Studio 2022 con C++.

```powershell
cmake --preset windows-x64
cmake --build --preset windows-x64
cmake --install build_x64 --config RelWithDebInfo --prefix release
```

## macOS y Linux

El plugin se compila en CI para macOS y Ubuntu con cada cambio. Además, su efecto de GPU (`data/effects/squircle.effect`) se revisó sin abrir OBS con la misma traducción a GLSL que hace OBS en macOS y Linux, compilando el resultado con glslang (el compilador de referencia de OpenGL), y con el compilador de Direct3D: compila en los dos. También se probó en OBS 33 real. El efecto carga sin errores en OpenGL y en Direct3D en Windows, y en OpenGL con Mesa en Ubuntu 26.04 (WSL). En ese Ubuntu el plugin se instaló con el `.deb` de la release, OBS lo cargó y en las capturas se ve la forma. Falta probarlo en una Mac; si algo se ve distinto ahí, abre un issue.

En Linux, el `.deb` instala en `/usr`, donde busca plugins el OBS del PPA de Ubuntu (`ppa:obsproject/obs-studio`). El `.deb` de OBS que se publica en GitHub instala en `/usr/local` y no busca en `/usr`. Con ese OBS, enlaza `/usr/lib/x86_64-linux-gnu/obs-modules/plugins/squircle.so` en `/usr/local/lib/x86_64-linux-gnu/obs-modules/plugins/` y `/usr/share/obs/obs-modules/plugins/squircle` en `/usr/local/share/obs/obs-modules/plugins/`.

> **Nota:** hasta la versión 0.1.2, el `.deb` usa la carpeta anterior de OBS: en esas rutas, cambia `obs-modules/plugins` por `obs-plugins`. Las versiones siguientes usan la carpeta nueva y piden OBS 33 o más nuevo.

## Transparencia y uso de IA

Siguiendo las [directrices de recursos de OBS](https://obsproject.com/forum/resources/) y la [política de IA de OBS Studio](https://github.com/obsproject/obs-studio/blob/master/CONTRIBUTING.md#aimachine-learning-policy):

- **Asistencia de IA:** Este plugin se desarrolló con apoyo de asistentes de programación de IA para la implementación en C, el shader GPU de función de distancia, el CI multiplataforma y la documentación, bajo dirección, revisión y pruebas del autor.
- **Verificación y pruebas:** Compilado en CI para Windows, macOS y Ubuntu, y probado en vivo en OBS Studio 33 en Windows y en Ubuntu 26.04 (WSL) (el paquete de macOS sale del mismo código sin pruebas en hardware).

---

## English

An OBS Studio source that draws a **squircle**: a rectangle with superellipse corners (|x|ⁿ + |y|ⁿ = 1), the shape of iOS icons. It is drawn on the GPU with a distance function, so the edges come out anti-aliased at any size and scale.

<img src="images/squircle.png" alt="Four squircles: curvature 5, curvature 2 (circle), a rectangle and one with only a border" width="900">

<sub>Curvature 5 · curvature 2 (circle) · rectangle at 70 % roundness · outline only.</sub>

- **Width** and **Height** in pixels.
- **Corner roundness** (0–100 %): radius as a percentage of half the shorter side. 100 % on a square gives the classic squircle.
- **Corner curvature** (2–12): 2 = circular corners (a regular rounded rectangle); 4 to 5 = squircle; higher values get closer to a square corner.
- **Fill color** and **border color**, both with transparency. With a transparent fill only the outline is left.
- **Border width** (px), drawn inward.

It works as a mask or shape for other filters, for example as the shape source of a glass effect.

**Status:** version 0.1.2, built for OBS 33. Tested on Windows and on Ubuntu 26.04 (WSL); the macOS package is built from the same code but untested.

### Download and install

Download the latest [release](https://github.com/hjmeneses/schnusky-squircle/releases/latest) (built for OBS 33):

- **Windows:** with OBS closed, unzip the `.zip` into `C:\ProgramData\obs-studio\plugins`.
- **Ubuntu:** `sudo apt install ./squircle-<version>-x86_64-linux-gnu.deb`.
- **macOS:** install the `.pkg`.

In a scene: **+ → Squircle**.

### Build

Requires CMake 3.28+ and Visual Studio 2022 with C++.

```powershell
cmake --preset windows-x64
cmake --build --preset windows-x64
cmake --install build_x64 --config RelWithDebInfo --prefix release
```

### macOS and Linux

The plugin is built in CI for macOS and Ubuntu on every change. Its GPU effect (`data/effects/squircle.effect`) was also checked without opening OBS, using the same GLSL translation OBS performs on macOS and Linux and compiling the result with glslang (the OpenGL reference compiler), as well as with the Direct3D compiler: it compiles on both. It was also tried in real OBS 33. The effect loads without errors on OpenGL and Direct3D on Windows, and on OpenGL with Mesa on Ubuntu 26.04 (WSL). On that Ubuntu the plugin was installed from the release `.deb`, OBS loaded it, and the shape shows in the captures. It still needs a try on a Mac; if something looks different there, please open an issue.

On Linux, the `.deb` installs to `/usr`, where the OBS from the Ubuntu PPA (`ppa:obsproject/obs-studio`) looks for plugins. The OBS `.deb` published on GitHub installs to `/usr/local` and does not look in `/usr`. With that OBS, link `/usr/lib/x86_64-linux-gnu/obs-modules/plugins/squircle.so` into `/usr/local/lib/x86_64-linux-gnu/obs-modules/plugins/` and `/usr/share/obs/obs-modules/plugins/squircle` into `/usr/local/share/obs/obs-modules/plugins/`.

> **Note:** up to version 0.1.2, the `.deb` uses the previous OBS folder: in those paths, replace `obs-modules/plugins` with `obs-plugins`. Later versions use the new folder and require OBS 33 or newer.

### Development Transparency & AI Disclosure

In compliance with the [OBS Project Resource Guidelines](https://obsproject.com/forum/resources/) and the [OBS AI/Machine Learning Policy](https://github.com/obsproject/obs-studio/blob/master/CONTRIBUTING.md#aimachine-learning-policy):

- **AI Assistance:** This plugin was developed with the assistance of AI coding tools for C implementation, the GPU signed-distance shader, cross-platform CI, and documentation, under the author's direction, review, and testing.
- **Verification & Testing:** Built in CI for Windows, macOS, and Ubuntu, and tested live in OBS Studio 33 on Windows and on Ubuntu 26.04 (WSL) (the macOS package is built from the same code and untested on hardware).

## License

GPL-2.0, like the OBS plugin template it is based on.
