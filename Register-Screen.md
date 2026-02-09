# Register Screen (Registro de Usuarios)

La clase `RegisterScreen` gestiona la creación de nuevas cuentas de usuario. Al igual que el acceso, está diseñada bajo principios de usabilidad para minimizar la tasa de abandono durante el proceso de registro.

### Principios de Diseño Aplicados
* **Reducción de Carga Cognitiva:** El formulario utiliza etiquetas claras y placeholders descriptivos para que el usuario sepa exactamente qué información proporcionar sin esfuerzo.
* **Affordance y Feedback:** Los campos cambian su estilo visual (colores y bordes) para indicar si la información es válida o requiere corrección antes de intentar enviar el formulario.
* **Jerarquía Visual:** Se utiliza un tamaño de fuente mayor para el título principal y un peso visual menor para el pie de página, guiando el ojo del usuario de arriba hacia abajo.

### Comportamiento de Entrada
El componente implementa una animación de entrada mediante un `AnimationController` con una duración de 500ms, combinando un desvanecimiento suave y un ligero desplazamiento vertical para generar una sensación de interfaz moderna y fluida.

## Lógica de Validación de Datos

Esta sección detalla los mecanismos de control aplicados a los datos introducidos por el usuario antes de procesar el registro.

### Campos Validados
El sistema monitorea tres entradas principales mediante listeners activos:
1.  **Nombre Completo:** Se requiere una longitud mínima de 2 caracteres para evitar entradas accidentales o excesivamente cortas.
2.  **Correo Electrónico:** Se valida mediante una expresión regular compleja que asegura la presencia de un nombre de usuario, el símbolo '@' y un dominio válido.
3.  **Contraseña:** Debe tener al menos 6 caracteres para ser aceptada por el sistema.

### Indicador de Robustez
El método `_passwordStrength` analiza la complejidad de la clave en tiempo real:
* **Débil:** Menos de 6 caracteres.
* **Media:** Entre 6 y 8 caracteres.
* **Fuerte:** 8 o más caracteres e incluye al menos un número.

### Integridad del Formulario
La propiedad `_isFormValid` actúa como el guardián final del estado, asegurando que el botón de registro permanezca bloqueado hasta que todas las condiciones lógicas (nombre, email y contraseña) se cumplan simultáneamente.

## Estructura de Widgets y Reutilización

El diseño se basa en una arquitectura de componentes modulares que facilitan el mantenimiento estético de la aplicación.

### Tarjeta de Autenticación
Todo el formulario está contenido dentro de un `Container` con decoración personalizada:
* **Bordes Redondeados:** Radio de 24 pixeles para un aspecto amigable.
* **Elevación:** Se utiliza una sombra (`BoxShadow`) con un desenfoque de 24 y una opacidad mínima (0.04) para crear profundidad sin ensuciar el diseño.

### Widgets de Entrada (_input y _passwordInput)
Se utilizan métodos de construcción privados para estandarizar los campos de texto:
* **PrefixIcon:** Ayuda a la identificación rápida del propósito del campo (persona, email o candado).
* **Fills Dinámicos:** El color de fondo del campo cambia a un tono rojizo suave cuando se detecta un error, alertando al usuario de forma no intrusiva.
* **Control de Visibilidad:** El campo de contraseña incluye un botón de alternancia para mostrar u ocultar los caracteres, mejorando la precisión del usuario al escribir.

### Footer de Navegación
El método `_footerLogin` proporciona una ruta de escape clara para usuarios que ya poseen una cuenta, utilizando un `Row` centrado con un `TextButton` optimizado para el toque.

## Acciones, Simulación y Navegación Final

Esta sección describe el proceso que ocurre una vez que el usuario decide enviar el formulario.

### Ejecución del Registro (_registerFake)
Al presionar el botón de "Crear cuenta", el sistema realiza las siguientes operaciones:
1.  **Activación de Estado:** Se establece `_loading` en true, lo que reemplaza el texto del botón por un indicador de progreso circular.
2.  **Retraso de Usuario:** Se implementa un retraso de 700ms (Umbral de Doherty) para dar feedback visual de que se está realizando una operación de red.
3.  **Seguridad de Montado:** Se verifica si el widget sigue en el árbol antes de proceder con la navegación para evitar errores de contexto.

### Navegación de Salida
A diferencia de otras transiciones, el registro exitoso utiliza `Navigator.pushAndRemoveUntil`. Este método es crítico por seguridad y flujo de usuario, ya que:
* Navega hacia la pantalla principal (`MainShell`).
* Elimina todas las rutas anteriores del stack (el usuario no puede volver atrás al formulario de registro una vez que ya ha creado su cuenta).

### Limpieza de Memoria
El método `dispose` libera los tres `TextEditingControllers` y el `AnimationController`, asegurando que el consumo de RAM de la aplicación se mantenga bajo y eficiente.