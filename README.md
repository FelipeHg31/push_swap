<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=180&section=header&text=push_swap&fontSize=60&fontColor=ffffff&animation=fadeIn&fontAlignY=38" width="100%" alt="push_swap" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&duration=2500&pause=700&color=2F81F7&center=true&vCenter=true&width=500&lines=Dos+pilas.+Once+movimientos.;Ordenar+con+el+menor+coste+posible;42+Madrid+%7C+C" alt="Dos pilas, once movimientos" />

</div>

## 📖 Descripción

Programa en C que ordena una lista de enteros usando dos pilas (`a` y `b`) y un conjunto limitado de movimientos. Imprime por la salida estándar la secuencia de operaciones que deja `a` ordenada, con el menor número arriba, y `b` vacía.

Incluye el **bonus `checker`**, que ejecuta una lista de movimientos y comprueba si realmente ordenan la pila.

## 🔀 Movimientos

| Movimiento | Acción |
|---|---|
| `sa` / `sb` | Intercambia los dos primeros elementos de `a` / `b` |
| `ss` | `sa` y `sb` a la vez |
| `pa` | Pasa el primer elemento de `b` a `a` |
| `pb` | Pasa el primer elemento de `a` a `b` |
| `ra` / `rb` | Rota hacia arriba: el primero pasa al final |
| `rr` | `ra` y `rb` a la vez |
| `rra` / `rrb` | Rota hacia abajo: el último pasa al principio |
| `rrr` | `rra` y `rrb` a la vez |

## ⚙️ Compilación

```bash
make          # compila push_swap
make bonus    # compila checker
make clean    # borra los objetos
make fclean   # borra objetos y ejecutables
make re       # recompila desde cero
```

## 🚀 Uso

### push_swap

```bash
$ ./push_swap 2 1 3
sa
```

### checker (bonus)

Recibe la pila como argumentos y lee los movimientos por la entrada estándar, uno por línea. Al escribirlos a mano, termina con `Ctrl + D`.

```bash
$ printf "sa\n" | ./checker 2 1 3
OK
$ printf "ra\n" | ./checker 3 2 1
KO
```

| Salida | Significado |
|---|---|
| `OK` | `a` queda ordenada y `b` vacía |
| `KO` | La pila no queda ordenada o `b` no está vacía |
| `Error` | Argumentos o movimientos no válidos (duplicados, no enteros, fuera de rango) |

## 🧪 Pruebas (bash)

```bash
ARG=$(shuf -i 1-10000 -n 100 | tr '\n' ' ')

./push_swap $ARG | ./checker $ARG    # debe mostrar OK
./push_swap $ARG | wc -l             # número de movimiento
valgrind --leak-check=full ./push_swap $ARG
```

## 🎯 Límites para la puntuación máxima

| Elementos | Movimientos |
|---|---|
| 3 | ≤ 3 |
| 5 | ≤ 12 |
| 100 | < 700 |
| 500 | < 5500 |

## 🧠 Algoritmo

> **Pendiente:** describe aquí tu estrategia (radix, turco, por bloques...) y los resultados que obtienes con 100 y 500 elementos.

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=90&section=footer" width="100%" alt="" />
