# Login Screen (Inicio de Sesión)

La clase `LoginScreen` es el punto de entrada principal para la autenticación de usuarios. Está diseñada siguiendo principios modernos de **UX/UI** para garantizar una experiencia fluida, segura y visualmente atractiva.

## Características de Experiencia de Usuario (UX)

Este componente no es solo un formulario; implementa varios conceptos psicológicos de diseño:

* **Principio de Entrada/Salida:** Utiliza animaciones de `FadeTransition` y `SlideTransition` al cargar para dar una sensación de fluidez y reducir la carga cognitiva.
* **Ley de Fitts:** Los botones y áreas interactivas (como el icono de mostrar contraseña) tienen un área táctil optimizada (`minimumSize` y `padding`) para facilitar su selección en dispositivos móviles.
* **Umbral de Doherty:** El proceso de login simula un retraso intencional (`700ms`) para asegurar que el usuario perciba que el sistema está procesando la información, evitando la sensación de una respuesta "demasiado instantánea" que genere desconfianza.
* **Feedback Inmediato:** Validaciones en tiempo real para el correo y la robustez de la contraseña.

## Estructura Visual

El diseño se basa en una tarjeta central (`Container`) sobre un fondo neutro (`#EEF1F7`), utilizando:
1.  **Jerarquía Tipográfica:** Títulos claros y subtítulos descriptivos.
2.  **Elevación Sutil:** Sombras suaves para separar el formulario del fondo.
3.  **Campos Adaptativos:** Los bordes cambian de color según el estado (enfocado, error o reposo).


## Lógica de Validación y Estados

Esta sección describe cómo la pantalla gestiona la entrada de datos, la validación de campos y el control de los estados de carga.

### Gestión de Controladores
Se utilizan `TextEditingController` para capturar la entrada del usuario en los campos de email y contraseña. Estos controladores se inicializan en el `initState` y se liberan correctamente en el método `dispose` para evitar fugas de memoria.

### Validaciones en Tiempo Real
El formulario utiliza listeners para validar la información mientras el usuario interactúa con la interfaz:

* **Validación de Email:** Se utiliza una expresión regular para verificar el formato. Si el campo se vacía, el estado de error se reinicia automáticamente.
* **Validación de Contraseña:** Se verifica un requisito mínimo de 6 caracteres para considerar la entrada como válida.
* **Nivel de Seguridad:** El método `_passwordStrength` categoriza la contraseña en tres niveles (Débil, Media o Fuerte) basándose en la longitud y la presencia de caracteres numéricos.

### Estados del Formulario
El componente gestiona el estado del botón principal mediante la propiedad `_isFormValid`. El botón permanece deshabilitado hasta que se cumplen las siguientes condiciones:
1.  El email tiene un formato válido.
2.  La contraseña tiene al menos 6 caracteres.
3.  No hay procesos de carga activos.

### Control de Carga (Loading)
Durante la ejecución de la función de acceso, se activa la variable `_loading`. Esto transforma el texto del botón en un `CircularProgressIndicator` y bloquea nuevas interacciones para prevenir duplicidad de peticiones al servidor o servicio de autenticación.

## Componentes de Interfaz y Widgets

La interfaz se construye mediante una arquitectura de widgets descompuestos para mejorar la legibilidad y el mantenimiento del código. A continuación se detallan los componentes principales:

### Widget de Entrada General (_input)
Es un componente reutilizable para campos de texto estándar. Sus características principales incluyen:
* **Decoración Dinámica:** Utiliza `InputDecoration` para cambiar el color de fondo (`fillColor`) y los bordes cuando se detecta un error.
* **Iconografía:** Incluye un icono de prefijo que cambia de color según el estado de validación del campo.
* **Personalización:** Permite configurar el tipo de teclado (`keyboardType`) para optimizar la entrada de datos (ej. teclado numérico o de email).

### Widget de Contraseña (_passwordInput)
Este widget es una especialización del campo de entrada que añade funcionalidades específicas de seguridad:
* **Ofuscación de Texto:** Controla la visibilidad de los caracteres mediante la propiedad `_obscure`.
* **Acción de Sufijo:** Incluye un `IconButton` que permite al usuario alternar la visibilidad de la contraseña.
* **Indicador de Seguridad:** Justo debajo del campo, se despliega un indicador visual que utiliza la lógica de `_passwordStrengthColor` para informar sobre la robustez de la clave.

### Botones de Acción
El sistema de botones está dividido por niveles de jerarquía:
1.  **Botón Principal:** Un `ElevatedButton` que utiliza un color sólido para la acción primaria. Cambia su estilo visual a un tono desaturado cuando está deshabilitado.
2.  **Botón Social (Google):** Un `OutlinedButton` que integra un icono externo. Está diseñado para destacar menos que la acción principal pero manteniendo una accesibilidad clara.
3.  **Enlace de Registro:** Situado en el footer, utiliza un `TextButton` para redirigir a los nuevos usuarios a la pantalla de creación de cuenta.

### Elementos de Separación
Se implementa un divisor personalizado (`_divider`) que combina líneas horizontales con texto intermedio ("o continúa con"), creando una separación visual clara entre los métodos de autenticación tradicionales y los sociales.

## Animaciones, Navegación y Ciclo de Vida

Esta sección detalla el comportamiento dinámico de la pantalla y la gestión de la navegación dentro de la aplicación.

### Sistema de Animaciones
Para mejorar la percepción de calidad, se implementa un `AnimationController` con un mixin de `SingleTickerProviderStateMixin`. El flujo de animación funciona de la siguiente manera:
* **Entrada:** Al iniciar la pantalla, se ejecuta una animación sincronizada de opacidad (`FadeTransition`) y posición (`SlideTransition`).
* **Curvas de Movimiento:** Se utiliza `Curves.easeOutCubic` para asegurar que el movimiento sea fluido y natural, evitando transiciones lineales rígidas.
* **Control de Recursos:** El controlador se destruye explícitamente en el método `dispose` para liberar los recursos del sistema de renderizado.

### Flujo de Navegación
La clase gestiona dos destinos principales mediante el uso de `Navigator`:
1. **Acceso Exitoso:** Al validar las credenciales, se utiliza `pushReplacement` hacia `MainShell`. El uso de "replacement" asegura que el usuario no pueda regresar a la pantalla de login presionando el botón de retroceso del dispositivo.
2. **Registro:** El enlace inferior utiliza `push` hacia `RegisterScreen`, permitiendo al usuario volver al login si así lo decide.

### Simulación de Procesamiento
El método `_loginFake` integra una pausa asíncrona mediante `Future.delayed`. Esta técnica se emplea para:
* Simular la latencia de una API real.
* Permitir que el usuario visualice el estado de carga, lo cual confirma que la acción ha sido recibida por el sistema.
* Verificar que el widget siga montado (`if (!mounted)`) antes de realizar la transición, evitando errores si el usuario cerró la pantalla durante la espera.

### Estilo y Consistencia Visual
El componente utiliza un esquema de colores basado en hexadecimales (ej. `#4F6EF7` para el color primario) y un sistema de sombras (`BoxShadow`) con opacidad reducida para mantener un diseño limpio y moderno (estilo Glassmorphism suave o Material Design refinado).