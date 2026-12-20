# cpp-100-bugs

![C++](https://img.shields.io/badge/C%2B%2B-20%2F23-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Exercises](https://img.shields.io/badge/Exercises-100-2ea44f?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square)

Colección de 100 ejercicios prácticos de C++ moderno (C++20/C++23) numerados del `001` al `100`, diseñados para aprender desde los fundamentos hasta Programación Orientada a Objetos (POO) y características avanzadas mediante depuración y corrección de errores.

Cada programa contiene entre **1 y 3 errores intencionales** (compilación, lógica, gestión de memoria, *undefined behavior* o diseño) junto con comentarios guía y pistas breves para resolverlos de forma autónoma.

---

## Cómo funciona

1. Selecciona un ejercicio en orden secuencial (`001` -> `100`).
2. Lee el encabezado comentado dentro del archivo `.cpp` (objetivo, salida esperada, tipo de bug y pista).
3. Compila el archivo en Linux con los flags estrictos y sanitizers recomendados.
4. Corrige los errores hasta que compile sin advertencias y produzca el comportamiento esperado.
5. Consulta el archivo correspondiente en `soluciones/` solo después de resolverlo para comparar enfoques y entender la causa raíz del problema.

---

## Requisitos y compilación (Linux)

### Requisitos

- GCC (`g++ >= 11`) o Clang (`clang++ >= 13`) con soporte para C++20/C++23.
- `libasan` y `libubsan` (incluidos habitualmente con GCC/Clang en distribuciones Linux).

### Comando de compilación recomendado

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -fsanitize=address,undefined ejercicio.cpp -o ejercicio
./ejercicio
```

> **Nota:** Para ejercicios con errores de lógica o *undefined behavior* sutiles, AddressSanitizer y UndefinedBehaviorSanitizer te ayudarán a detectar accesos fuera de límites, fugas de memoria, *use-after-free* y desbordamientos en tiempo de ejecución.

---

## Estructura del repositorio

```text
cpp-100-bugs/
├── 01_fundamentos/            # 001–015
├── 02_funciones/              # 016–030
├── 03_contenedores_stl/       # 031–045
├── 04_punteros_y_memoria/     # 046–060
├── 05_structs_y_poo_basica/   # 061–075
├── 06_poo_avanzada/           # 076–088
├── 07_cpp_moderno/            # 089–100
├── soluciones/                # Código corregido y explicaciones
└── README.md
```

---

## Mapa de progresión

| Bloque | Rango | Temas principales | Estado |
| :--- | :--- | :--- | :--- |
| 01. Fundamentos | `001–015` | E/S, tipos de datos, desbordamiento, precedencia, condicionales, bucles | `[ ]` 0/15 |
| 02. Funciones | `016–030` | Sobrecarga, paso por valor/referencia, recursión, alcance | `[ ]` 0/15 |
| 03. Contenedores y STL | `031–045` | Arreglos, `std::string`, `std::vector`, iteradores, invalidación, algoritmos | `[ ]` 0/15 |
| 04. Punteros y Memoria | `046–060` | Punteros, referencias, aritmética, `new/delete`, fugas, *dangling*, UB | `[ ]` 0/15 |
| 05. Structs y POO Inicial | `061–075` | `struct`, `enum class`, encapsulación, constructores, `const`, `explicit`, `mutable` | `[ ]` 0/15 |
| 06. POO Avanzada | `076–088` | Herencia, polimorfismo, destructores virtuales, RAII, Rule of 3/5/0, *move semantics* | `[ ]` 0/13 |
| 07. C++ Moderno | `089–100` | Smart pointers, plantillas, concepts, lambdas, excepciones, concurrencia básica | `[ ]` 0/12 |

---

## Registro de progreso

Marca cada bloque conforme lo completes (`[ ]` -> `[x]`):

- [ ] **001–015:** Fundamentos
- [ ] **016–030:** Funciones y alcance
- [ ] **031–045:** Arreglos, `std::string` y `std::vector`
- [ ] **046–060:** Punteros, referencias y memoria dinámica
- [ ] **061–075:** Estructuras y POO inicial
- [ ] **076–088:** POO avanzada y RAII
- [ ] **089–100:** C++ moderno y concurrencia

---

## Uso rápido

```bash
git clone [https://github.com/TU-USUARIO/cpp-100-bugs.git](https://github.com/TU-USUARIO/cpp-100-bugs.git)
cd cpp-100-bugs
```

Reemplaza `TU-USUARIO` por tu usuario de GitHub.

---

## Licencia

Proyecto de uso libre con fines educativos y de práctica personal. (Aun en desarrollo.)
