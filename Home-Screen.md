# HomeScreen (Pantalla Principal)

La clase `HomeScreen` es el núcleo de la experiencia de usuario tras el inicio de sesión, actúa como un catálogo dinámico de productos diseñado bajo una arquitectura que prioriza la velocidad de carga percibida, la gestión eficiente de datos con Provider y una interfaz moderna basada en Slivers.

## Características de Experiencia de Usuario (UX)

Este componente aplica estrategias avanzadas para que la navegación se sienta nativa y de alta calidad:

* **Esqueletos de Carga (Skeleton Screens):** En lugar de mostrar un círculo de carga vacío la app muestra estructuras grises que imitan la forma de las tarjetas de productos. Esto reduce la ansiedad del usuario al anticipar dónde aparecerá el contenido.
* **Umbral de Doherty (Carga Visual):** Implementa un `Timer` de 500ms para la carga inicial. Esto asegura que los elementos visuales no "parpadeen" demasiado rápido asi dando tiempo al ojo humano para procesar la transición de la carga al contenido real.
* **Pull-to-Refresh:** Utiliza `RefreshIndicator` para permitir que el usuario actualice el catálogo deslizando hacia abajo un patrón estándar en apps de alto nivel.
* **Física de Rebote:** Se configura `BouncingScrollPhysics` para dar esa sensación elástica característica de iOS mejorando la tactilidad general de la interfaz.

---

## Estructura Visual y Diseño

La pantalla utiliza una arquitectura de Slivers dentro de un `CustomScrollView` lo que permite un desplazamiento fluido y coordinado de diferentes secciones:

* **HomeSliverAppBar:** Un encabezado que puede contraerse o expandirse según el scroll manteniendo las acciones principales siempre al alcance.
* **Banner Promocional:** Un contenedor con gradientes dinámicos que se adaptan al modo claro o oscuro sirviendo como punto de enfoque visual (`SliverToBoxAdapter`).
* **Grid de Productos Adaptativo:** Un diseño de rejilla (`SliverGrid`) de dos columnas con una proporción de aspecto de **0.85**, optimizada para mostrar tanto la imagen del producto como su información relevante sin cortes.
* **Modo Oscuro Nativo:** Los colores de fondo (`0xff0F1115`) y de las tarjetas se ajustan automáticamente mediante la detección de `Theme.of(context).brightness`.

---

## Lógica de Datos y Estado (Provider)

La gestión de la información se delega al `ProductProvider` separando la interfaz de la lógica de negocio:

* **Carga Post-Renderizado:** Se utiliza `WidgetsBinding.instance.addPostFrameCallback`. Esto garantiza que la petición de productos se dispare justo después de que la pantalla se dibuje por primera vez asi evitando bloqueos en la interfaz.
* **Sincronización con Provider:** Mediante `context.watch<ProductProvider>()` la pantalla se suscribe a los cambios, Si el proveedor añade un producto o cambia un precio la `HomeScreen` se actualiza sola sin necesidad de recargar todo.
* **Gestión de Errores:** Si la carga falla se muestra un banner de error visualmente integrado (`Icons.error_outline_rounded`) con tonos cálidos para no alarmar al usuario permitiéndole reintentar la carga.
* **Estado Vacío (Empty State):** Si no hay productos disponibles se despliega una ilustración iconográfica (`Icons.inventory_2_outlined`) con instrucciones claras para el usuario ("Agrega tu primer producto").

---

## Componentes Técnicos Clave

### 1. El Sistema de Skeleton (Carga)

El método `_buildProductGrid` detecta el estado `showSkeleton`, si es verdadero se genera una lista de 6 tarjetas genéricas con animaciones de color base (`Colors.grey`), simulando la estructura final de los productos.

### 2. Navegación al Detalle

Cada `ProductCard` es interactiva, al detectar un `onTap` usa `Navigator.push` para enviar al usuario a la pantalla de detalle (`ProductDetailScreen`) pasando el objeto `product` completo como parámetro para evitar consultas repetidas.

### 3. Optimización de Memoria

Aunque es un `StatefulWidget` la lógica pesada reside en el `Provider`, la pantalla solo mantiene el estado local necesario para la carga inicial (`_initialLoading`) y la clave global del refresco asegurando un rendimiento ligero.

---