<h1 align="center">Guía: Estilo Kali Linux en Ubuntu XFCE</h1>

## Pasos
- [Primer](#primer)
- [Segundo](#segundo)
- [Tercero](#tercero)
- [Cuarto](#cuarto)
- [Quinto](#quinto)
- [Seis](#seis)
- [Siete](#siete)
- [Ocho](#ocho)
- [Nueve](#nueve)
- [Dies](#dies)
- [Licencia](#licencia)
- [Conclusión](#conclusión)
<h4 align="center">
🚧 Proyecto en construcción 🚧
</h4>
---
🪟
##  Primer
## 🧩 Actualice con apt update, en terminal 
### Con permisos sudo 
```bash
Primer paso: 
 sudo apt update
sudo apt install gnome-themes-extra gtk2-engines-murrine gtk2-engines-pixbuf sassc git
```
---
🐧
## Segundo
### 2 .Paso 
## Clonar el tema de Kali (Fuente oficial)
```bash
git clone https://gitlab.com/kalilinux/packages/kali-themes.git
cd kali-themes
```
## Copiar el tema GTK
```bash
sudo cp -r  cp -r themes/ /usr/share/themes/ 
```
## Copiar iconos
```bash
sudo cp -r kali-themes/share/icons/Flat-Remix-Blue-Dark /usr/share/icons/
```
### Luego en Configuración → Apariencia → Estilo, selecciona Kali-Dark.
---
🪟
## Tercero
## 📦 Pack de Iconos
### Kali usa Flat-Remix en tono azul oscuro:
```bash
bashsudo add-apt-repository ppa:daniruiz/flat-remix
```
##
```bash
sudo apt update
sudo apt install flat-remix
```
### En Configuración → Apariencia → Iconos, selecciona Flat-Remix-Blue-Dark.
---
🍎
##  Cuarto
## 💬 Fondo de pantalla oficial de Kali 
### Descargar wallpaper oficial
```bash
wget https://gitlab.com/kalilinux/packages/kali-wallpapers/-/raw/kali/master/legacy/kali-default-1920x1080.jpg -O ~/kali-wallpaper.jpg
```
### Clic derecho en el escritorio → Configuración del escritorio → selecciona la imagen descargada.
---
⚙️
##  Quinto
### 📡 Fuente del sistema
##  Kali usa Cantarell como fuente principal:
```bash
sudo apt install fonts-cantarell
```
## En Configuración → Apariencia → Fuentes, pon:
### Fuente predeterminada: Cantarell Regular 11
## Fuente monoespaciada: Monospace Regular 10
---
## Seis
### 📦 Compositor (efectos y transparencia)
## Activa el compositor de XFCE para dar el aspecto más pulido:
```bash
Configuración → Ajustes del administrador de ventanas (Tweaks) → Compositor
✅ Activar compositor
Sombras activadas
Transparencia en menús: ~90%
```
---
## Siete
### Panel estilo Kali
## Kali tiene el panel abajo con un dock. Para replicarlo:
```bash
Clic derecho en el panel → Panel → Preferencias del panel
Cambia la posición a abajo
Altura: 36px
Fondo: color sólido #1a1a2e o #13111c
```
---
## Ocho
### Terminal estilo Kali
## Kali usa Zsh con una config especial
```bash
sudo apt install zsh
chsh -s $(which zsh)
```
### Instalar Oh My Zsh
```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```
### En el tema de Oh My Zsh, edita ~/.zshrc y pon:
```bash
ZSH_THEME="agnoster"
```
### Para los colores de la terminal XFCE, ve a Editar → Preferencias → Colores y usa el esquema Tango Dark o importa el esquema de Kali.
---
## Nueve
### Cursor
```bash
sudo apt install breeze-cursor-theme
```
## En Configuración → Mouse y Panel táctil → Tema, selecciona Breeze.
```bash
Resultado final esperado 🎯
ElementoValorTema GTKKali-DarkÍconosFlat-Remix-Blue-DarkFuenteCantarell 11TerminalZsh + AgnosterPanelAbajo, oscuroCursorBreeze
```
---
## Diez
### ✅ Solucion
## Primero, elimina el PPA roto:
```bash
sudo add-apt-repository --remove ppa:daniruiz/flat-remix
sudo apt update
```
## Luego, descarga e instala directamente desde GitHub:
## Clonar el repositorio oficial
```bash
git clone https://github.com/daniruiz/flat-remix.git
cd flat-remix
```
## Copiar los iconos al sistema
```bash
sudo cp -r Flat-Remix* /usr/share/icons/
```
## Verifica que quedaron instalados:
```bash
bashls /usr/share/icons/ | grep Flat
```
---
📜
## Licencia
Creative Commons Attribution 4.0 International (CC BY 4.0)
You are free to:
- Share
- Adapt
- Redistribute
Under the following terms:
- Attribution — You must give appropriate credit.
https://creativecommons.org/licenses/by/4.0/
---
🧠
## Conclusión
Un breve resumen de los comandos que mas se pueden y que he utilizado, realizo este readme para tener mas cerca los comandos que puedo necesitar tener a mano y recordarlos de forma rapida y sencilla.