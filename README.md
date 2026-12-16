<h1 align="center">Guía: Estilo Kali Linux en Ubuntu XFCE</h1>

<h4 align="center">🚧 Proyecto en construcción 🚧</h4>

## Pasos

- [1. Actualizar el sistema](#1-actualizar-el-sistema)
- [2. Tema GTK de Kali](#2-tema-gtk-de-kali)
- [3. Pack de iconos](#3-pack-de-iconos)
- [4. Fondo de pantalla](#4-fondo-de-pantalla)
- [5. Fuente del sistema](#5-fuente-del-sistema)
- [6. Compositor](#6-compositor)
- [7. Panel estilo Kali](#7-panel-estilo-kali)
- [8. Terminal estilo Kali](#8-terminal-estilo-kali)
- [9. Cursor](#9-cursor)
- [10. Solución: PPA de Flat-Remix roto](#10-solución-ppa-de-flat-remix-roto)
- [Resultado final](#resultado-final)
- [Licencia](#licencia)
- [Conclusión](#conclusión)

---

## 1. Actualizar el sistema

🧩 Actualiza los repositorios e instala las dependencias (necesitas permisos `sudo`):

```bash
sudo apt update
sudo apt install gnome-themes-extra gtk2-engines-murrine gtk2-engines-pixbuf sassc git
```

---

## 2. Tema GTK de Kali

🐧 Clona el tema desde la fuente oficial:

```bash
git clone https://gitlab.com/kalilinux/packages/kali-themes.git
cd kali-themes
```

Copia el tema GTK:

```bash
sudo cp -r share/themes/* /usr/share/themes/
```

Copia los iconos:

```bash
sudo cp -r share/icons/Flat-Remix-Blue-Dark /usr/share/icons/
```

Luego ve a **Configuración → Apariencia → Estilo** y selecciona **Kali-Dark**.

---

## 3. Pack de iconos

📦 Kali usa **Flat-Remix** en tono azul oscuro:

```bash
sudo add-apt-repository ppa:daniruiz/flat-remix
sudo apt update
sudo apt install flat-remix
```

Ve a **Configuración → Apariencia → Iconos** y selecciona **Flat-Remix-Blue-Dark**.

> ⚠️ Si el PPA da error, sigue el [paso 10](#10-solución-ppa-de-flat-remix-roto).

---

## 4. Fondo de pantalla

🖼️ Descarga el wallpaper oficial de Kali:

```bash
wget https://gitlab.com/kalilinux/packages/kali-wallpapers/-/raw/kali/master/legacy/kali-default-1920x1080.jpg -O ~/kali-wallpaper.jpg
```

Haz clic derecho en el escritorio → **Configuración del escritorio** y selecciona la imagen descargada.

---

## 5. Fuente del sistema

🔤 Kali usa **Cantarell** como fuente principal:

```bash
sudo apt install fonts-cantarell
```

En **Configuración → Apariencia → Fuentes**, pon:

- **Fuente predeterminada:** Cantarell Regular 11
- **Fuente monoespaciada:** Monospace Regular 10

---

## 6. Compositor

✨ Activa el compositor de XFCE para darle un aspecto más pulido (efectos y transparencia).

Ve a **Configuración → Ajustes del administrador de ventanas (Tweaks) → Compositor** y configura:

- ✅ Activar compositor
- ✅ Sombras activadas
- Transparencia en menús: ~90 %

---

## 7. Panel estilo Kali

🧭 Kali tiene el panel abajo, como un dock. Para replicarlo, haz clic derecho en el panel → **Panel → Preferencias del panel** y cambia:

- **Posición:** abajo
- **Altura:** 36 px
- **Fondo:** color sólido `#1a1a2e` o `#13111c`

---

## 8. Terminal estilo Kali

💻 Kali usa **Zsh** con una configuración especial. Instálalo y ponlo como shell por defecto:

```bash
sudo apt install zsh
chsh -s $(which zsh)
```

Instala **Oh My Zsh**:

```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

Edita `~/.zshrc` y cambia el tema:

```bash
ZSH_THEME="agnoster"
```

Para los colores de la terminal XFCE, ve a **Editar → Preferencias → Colores** y usa el esquema **Tango Dark** o importa el esquema de Kali.

---

## 9. Cursor

🖱️ Instala el tema de cursor Breeze:

```bash
sudo apt install breeze-cursor-theme
```

Ve a **Configuración → Mouse y panel táctil → Tema** y selecciona **Breeze**.

---

## 10. Solución: PPA de Flat-Remix roto

✅ Si el paso 3 falla, primero elimina el PPA roto:

```bash
sudo add-apt-repository --remove ppa:daniruiz/flat-remix
sudo apt update
```

Luego clona el repositorio oficial desde GitHub:

```bash
git clone https://github.com/daniruiz/flat-remix.git
cd flat-remix
```

Copia los iconos al sistema:

```bash
sudo cp -r Flat-Remix* /usr/share/icons/
```

Comprueba que quedaron instalados:

```bash
ls /usr/share/icons/ | grep Flat
```

---

## Resultado final

🎯 Así debería quedar:

| Elemento | Valor |
|----------|-------|
| Tema GTK | Kali-Dark |
| Iconos | Flat-Remix-Blue-Dark |
| Fuente | Cantarell 11 |
| Terminal | Zsh + Agnoster |
| Panel | Abajo, oscuro |
| Cursor | Breeze |

---

## Licencia

📜 **Creative Commons Attribution 4.0 International (CC BY 4.0)**

Eres libre de:

- **Compartir:** copiar y redistribuir el material.
- **Adaptar:** modificar y crear a partir del material.

Con la siguiente condición:

- **Atribución:** debes dar el crédito correspondiente.

Más información: <https://creativecommons.org/licenses/by/4.0/>

---

## Conclusión

🧠 Un breve resumen de los comandos que más he utilizado. Hice este README para tener a mano los comandos que puedo necesitar y recordarlos de forma rápida y sencilla.
