# solucion-parcial-2-ada

# Estructuras de Datos y Algoritmos

Repositorio de ejercicios de hacker rank para parcial 2 de la asignatura de Análisis y Diseño de Algoritmos.

## Contenido

### Trees

Ejercicios relacionados con árboles binarios de búsqueda y sus recorridos.

| Ejercicio | Lenguaje |
|---|---|
| Postorder Traversal | C++ |
| Preorder Traversal | Java 8 |

## Requisitos

Para ejecutar los programas se necesitan los siguientes compiladores:

- **C++:** g++ (MinGW en Windows).
- **Java:** JDK 8 o superior.

## Cómo ejecutar los programas

Los siguientes comandos se ejecutan desde la carpeta raíz del repositorio.

### 1. Postorder Traversal (C++)

Este ejercicio implementa el recorrido postorden de un árbol binario de búsqueda.

El recorrido visita primero el subárbol izquierdo, después el derecho y finalmente la raíz.

**Compilar:**

```bash
g++ Trees/PostorderTraversal.cpp -o postorder.exe
```

**Ejecutar en Windows:**

```bash
.\postorder.exe
```

El programa solicita la cantidad de nodos y sus respectivos valores, luego de insertarlos expresa el resultado.

### 2. Preorder Traversal (Java 8)

Este ejercicio implementa el recorrido preorden de un árbol binario de búsqueda.

El recorrido visita primero la raíz, después el subárbol izquierdo y finalmente el derecho.

**Compilar:**

```bash
javac Trees/PreorderTraversal.java
```

**Ejecutar:**

```bash
java -cp Trees Solution
```

El programa solicita la cantidad de nodos y sus respectivos valores, luego de insertarlos expresa el resultado.

## Ejemplo de entrada

Para ambos ejercicios se pueden utilizar los siguientes datos:

```text
6
1
2
5
3
6
4
```

## Autores

Jhenyl Abraham Ybañez Montilla - 2418114
Nerie Vasquez Diaz - 2519638

