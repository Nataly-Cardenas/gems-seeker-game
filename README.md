# Gems Seeker: videojuego educativo con un árbol binario de búsqueda

**Español** · [English](README.en.md)

<p align="center">
  <img src="https://raw.githubusercontent.com/Nataly-Cardenas/Nataly-Cardenas/main/assets/proyectos/gems-seeker-game.svg" width="100%" alt="Gems Seeker, videojuego educativo"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python%203-0601AB?style=for-the-badge" alt="Python 3"/>
  <img src="https://img.shields.io/badge/Pygame-2044FA?style=for-the-badge" alt="Pygame"/>
  <a href="docs/Gems%20Seeker.pdf"><img src="https://img.shields.io/badge/Documento%20del%20proyecto-776EFE?style=for-the-badge" alt="Documento del proyecto"/></a>
</p>

Aventura 2D para niños y niñas en edad escolar: un pico minero recorre el bosque, recoge gemas, abre cofres y busca el portal de salida mientras esquiva enemigos.

Debajo del juego hay una estructura de datos: el inventario es un **árbol binario de búsqueda (BST) programado desde cero**, ordenado por el poder de cada gema. Casi todo lo que ocurre en la partida es una operación sobre ese árbol.

<p align="center">
  <img src="docs/captura-juego.png" width="80%" alt="Partida de Gems Seeker con gemas, cofres, un enemigo y el portal"/>
</p>

## Cómo se juega

1. **Recoge gemas.** Cada una tiene un número: su poder.
2. **Abre todos los cofres.** Cada cofre pide un poder; si no tienes esa gema, se usa la más cercana.
3. **Cuidado con los enemigos.** Si te atrapan, te quitan una gema.
4. **Cruza el portal.** Consume tu gema más poderosa.

| Tecla | Acción |
|---|---|
| `W` `A` `S` `D` o flechas | Moverse |
| `Espacio` | Evento sorpresa: trampa, gema especial o búsqueda |
| `I` / `P` / `O` | Ver el inventario en inorden, preorden o postorden |
| `R` | Empezar con un mapa nuevo |

## El árbol dentro del juego

| Operación del BST | En la partida |
|---|---|
| Inserción | Recoger una gema |
| Búsqueda | Comprobar si tienes la gema que pide un cofre |
| Eliminación | Gastar una gema o perderla en una trampa |
| Sucesor y predecesor | Elegir qué gema se lleva el enemigo si no tienes la que pide |
| Máximo | Pagar el paso por el portal |
| Recorridos | Mostrar el inventario |

## Ejecutarlo

Requiere Python 3.

```bash
git clone https://github.com/Nataly-Cardenas/gems-seeker-game.git
cd gems-seeker-game
pip install -r requirements.txt
python main.py
```

## Estructura

```
main.py          Pantallas, controles y bucle principal
core/            Árbol binario de búsqueda y nodo
game/            Mundo, jugador, gemas, cofres, enemigos y portal
assets/sprites/  Imágenes del juego
docs/            Documento del proyecto y capturas
```

## Autoras

- **Katherin Barrera** · [GitHub](https://github.com/KathBarrera)
- **Nátaly Cárdenas** · [GitHub](https://github.com/Nataly-Cardenas)
- **Valeria Florez** · [GitHub](https://github.com/valeriaflorezs)
- **Laura Rivera** · [GitHub](https://github.com/lauraformore)

Universidad del Norte. Asignatura: Estructura de Datos 2, 2025. Repositorio original: [valeriaflorezs/Gems_seeker](https://github.com/valeriaflorezs/Gems_seeker).
