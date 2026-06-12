# Sistema CRUD Videojuegos DUOC

Pequeña aplicación CLI en Python para gestionar una lista en memoria de videojuegos (CRUD).

**Descripción**
- Programa interactivo en la consola que permite agregar, listar, buscar, actualizar y eliminar videojuegos.
- Los datos se mantienen en memoria (lista de diccionarios) y no se persisten en disco.

**Requisitos**
- Python 3.x

**Instalación**
- No requiere dependencias externas. Clona o descarga el repositorio y ejecuta con Python.

**Uso**
- Ejecutar:

```bash
python main.py
```

- El menú presenta las opciones:
  - 1 Agregar videojuego
  - 2 Listar videojuegos
  - 3 Buscar videojuego
  - 4 Actualizar videojuego
  - 5 Eliminar videojuego
  - 6 Salir

**Funciones principales (ubicadas en funciones.py)**

- `agregar_videojuego(videojuegos)`
  - Solicita: ID (entero), nombre (texto), género (texto), precio (entero).
  - Validaciones: ID numérico y único; nombre/género no vacíos; precio entero y mayor a 0.
  - Agrega un diccionario con claves `id`, `nombre`, `genero`, `precio` a la lista.

- `listar_videojuegos(videojuegos)`
  - Muestra todos los videojuegos registrados o un mensaje si la lista está vacía.

- `buscar_videojuego(videojuegos)`
  - Busca por `id` e imprime los detalles si se encuentra.

- `actualizar_videojuego(videojuegos)`
  - Busca por `id` y permite actualizar `nombre`, `genero` y `precio` con las mismas validaciones.

- `eliminar_videojuego(videojuegos)`
  - Busca por `id` y elimina el elemento de la lista si existe.

**Estructura de datos**
- La lista `videojuegos` contiene elementos tipo diccionario:

```py
{
  "id": 1,
  "nombre": "Ejemplo",
  "genero": "Acción",
  "precio": 30000
}
```

**Ejemplo de sesión (resumido)**
1) Ejecutar `python main.py`.
2) Elegir `1` -> ingresar ID `1`, nombre `Zelda`, género `Aventura`, precio `50000`.
3) Elegir `2` -> se listará el videojuego agregado.
4) Elegir `3` -> buscar por ID `1` mostrará los detalles.
5) Elegir `4` -> actualizar campos; elegir `5` -> eliminar por ID.

**Notas**
- Los datos NO se guardan persistentemente; al cerrar el programa se pierden.
- Las entradas numéricas deben ser enteros; el programa valida y muestra mensajes de error en caso de entradas inválidas.

**Contribuciones**
- Mejoras sugeridas: persistencia en archivo/BD, manejo de precios decimales, validaciones adicionales.

**Licencia**
- Sin licencia especificada.
