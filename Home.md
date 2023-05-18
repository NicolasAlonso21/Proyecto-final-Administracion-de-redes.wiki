Welcome to the Proyecto-final-Administracion-de-redes wiki!
# **_Integrantes_**
Nicolas David Rincon Canon

Nicolas Santiago Alonso Torres

Juan Pablo Mateus Pardo
# **_LINK VIDEO_**
https://unisabanaedu-my.sharepoint.com/:v:/g/personal/juanmatpa_unisabana_edu_co/EWMHzJAJRpJCqYcNGfKaXmEB2bsJLz_ElZ8rPnuTJAAv-w?email=nicolasalto%40unisabana.edu.co

# **_PARTE 1 (PROYECTO FINAL)_** 
1.	¿Qué es SDN?

SDN significa "Software-Defined Networking", que en español se traduce como "Redes Definidas por Software". Es un enfoque arquitectónico de la red que permite controlar de manera inteligente y centralizada las redes utilizando controladores basados en software o interfaces de programación de aplicaciones, en términos más simples se puede ver de la siguiente manera, normalmente en una oficina o casa hay dispositivos de red como lo son, computadoras, teléfonos, enrutadores etc., que tienen su propia “inteligencia” que le ayuda a tomar decisiones acerca de, como enviar y recibir datos.
Resulta que SDN, tiene un enfoque diferente, en lugar de tener está “inteligencia” en cada uno de los dispositivos de la red, se centraliza en un controlador basado en software. Este controlador actúa como el "cerebro" de la red y tiene una vista global de todos los dispositivos y conexiones en la red.


2.	¿Por qué es importante?
Las redes definidas por software, son importantes permiten un mejor dominio, de forma centralizada utilizando los controladores basados en software, haciendo más flexible y automática la gestión de red, con ayuda de sus interfaces de programación, permiten la creación de utilidades personalizadas facilitando la interacción con la red de forma más programática, gracias a esto SDN permite a las organizaciones adaptarse más rápida y eficiente a las necesidades empresariales, mejorando la eficiencia, versatilidad y seguridad en la gestión de redes.


3.	¿Cómo funcionan las redes definidas por software?
Las redes definidas por software (SDN) funcionan separando el plano de control (control plane) del plano de datos (data plane) en los dispositivos de red. En lugar de utilizar la lógica de control distribuida en cada dispositivo, SDN utiliza un controlador centralizado para administrar la lógica de control de toda la red.
El funcionamiento de SDN se puede describir de la siguiente manera:

**3.1 Controlador de software:**
El controlador de software actúa como el cerebro de la red. Es el componente centralizado que toma decisiones y controla el comportamiento de los dispositivos de red. Los controladores de software pueden ejecutarse en servidores dedicados o máquinas virtuales.

**3.2 Plano de control:**
El proceso de toma de decisiones ocurre en el plano de control de SDN. El controlador de software decide sobre el enrutamiento de paquetes, las políticas de seguridad y la gestión de los recursos de la red mediante algoritmos y políticas.

**3.3 Plano de datos:**
Los equipos de red, como conmutadores y enrutadores, constituyen el plano de datos en SDN. De acuerdo con las pautas dadas por el controlador del software, estos dispositivos son los encargados de transmitir los paquetes de datos. En SDN, los dispositivos de red se simplifican y, en su configuración más básica, se denominan "conmutadores" o "conmutadores".

**3.4 Comunicación entre el controlador y los dispositivos de red:**
A través de un protocolo como OpenFlow, el controlador de software puede comunicarse con los dispositivos de red. Con la ayuda de este protocolo, el controlador puede informarse hacia dispositivos de red para enviar y recibir comandos y actualizaciones de estado.

**3.5 Interfaces de programación de aplicaciones (API):**
SDN generalmente viene con una colección de API estándar de la industria que permiten el desarrollo de aplicaciones únicas que se comunican mediante programación con la red. Con la ayuda de estas API, los programadores pueden automatizar el control y la gestión de la red y, al mismo tiempo, personalizarla para cumplir requisitos particulares.


4.	¿Qué tipo de redes definidas por software existen?
Los diversos tipos de redes definidas por software (SDN) se pueden categorizar según el tipo de controladores utilizados o el punto de intervención de la capa de red, a continuación, se nombrarán algunos de los tipos de SDN más comunes, pero cabe mencionar que estos tipos no incluyen todo y que cada implementación puede ser distinta y personalizada para cumplir con los requisitos particulares de una empresa u organización.
**4.1 SDN centralizada:**
En este método, un controlador central solitario tiene control sobre toda la red. Tomar decisiones y dar órdenes a los dispositivos en red son responsabilidades del controlador.

**4.2 SDN basada en enrutadores:**
En este tipo de SDN, los enrutadores tradicionales son los principales dispositivos controlados por el controlador de software. El controlador toma decisiones de enrutamiento y configura los enrutadores para transmitir los paquetes según las políticas y reglas establecidas.

**4.3 SDN para centros de datos:**
Este tipo de SDN está orientado a la gestión y el control de redes en entornos de centros de datos. mejora la gestión de recursos y la automatización de redes en los centros de datos.

**4.4 SDN híbrida:**
Para satisfacer necesidades particulares, la SDN híbrida combina varias estrategias y componentes de SDN. Junto con enrutadores y conmutadores, también puede incluir una combinación de controladores centralizados y distribuidos.

**4.5 SDN distribuida:**
En contraste con la SDN centralizada, la SDN distribuida utiliza múltiples controladores distribuidos en la red. Cada controlador puede tomar decisiones localmente y tener control sobre un área particular de la red. Los controladores pueden comunicarse entre sí para intercambiar información y planificar acciones.


5.	¿Cuáles son las ventajas y limitaciones comparado al paradigma tradicional de redes?
SDN (Software Defined Networking) ofrece muchas ventajas sobre las redes tradicionales, como una mayor adaptabilidad, automatización, programabilidad, optimización de recursos y libertad creativa. Sin embargo, tienen algunas desventajas, incluida la dependencia de la infraestructura heredada, los problemas de privacidad y seguridad, la complejidad de la implementación y los problemas de escalabilidad en entornos grandes. Al decidir si adoptar SDN, es importante considerar cuidadosamente sus ventajas y desventajas, y qué tan bien se adapta a los objetivos y necesidades de la red y la organización.


# **_PROCEDIMIENTO PARTE 2 (PROYECTO FINAL)_**
## **_Primera Parte del proyecto 1: Mininet Primer_**

Para poder realizar el proyecto fue necesario seguir una serie de pasos para la correcta ejecución del trabajo asignado. La manera de proceder fue la siguiente:
1. Hacer la instalacion de Vagrant y VirtualBox; el VirtualBox es aquel que sirve como proveedor de niestra máquina virtual (VM).
2. Desoues es necesario ejecutar Vagrant SSH en el directorio, esto con el fin de poder establecer la conexión SSH dentro de la maquina virtual (VM).
3. Como paso a seguir es necesario comprobar que la instalación del Mininet haya sido correcta, esto se valida ejecutando "sudo mn --test pingall" en nuestra máquina virtual.
4. El comando "vagrant up" fue el paso a seguir para inicializar la máquina virtual (VM), tal y como se puede observar a continuación:

![Imagen de WhatsApp 2023-05-18 a las 10 15 58](https://github.com/NicolasAlonso21/Proyecto-final-Administracion-de-redes/assets/78219039/805ffac1-b215-44d7-97e1-26952d756333)

Imagen 1: Uso de comando "vagrant up"


5. El comando "vagrant ssh" nos permite administrar la VM, permitiendonos acceder a otro dispositivo a través de la red y ejecutar comandos en la maquina remota, esto lo podemos observar en la siguiente imagén:

![Imagen de WhatsApp 2023-05-18 a las 10 15 58](https://github.com/NicolasAlonso21/Proyecto-final-Administracion-de-redes/assets/78219039/0f101a80-2de7-4183-af29-2c1937176e45)

Imagen 2: Uso de comando "vagrant ssh".

Esto nos ayuda a acceder al shell de la VM y trabajar en ella directamente.

### **_TOPOLOGIA DE RED PROYECTO 1_**
![image](https://github.com/NicolasAlonso21/Proyecto-final-Administracion-de-redes/assets/78219039/e5a588dc-0a82-4926-9099-c79d0a81deb6)

Imagen 3: Topologia de red primera parte del proyecto.


En esta topología es posible encontrar una red en la cual hay una conexión directa de  Switch con 4 host.

### **_Creación de la topologia en mininet_**
* Topo = Es una clase para la topología en Mininet. 
* Mininet = Clase principal para administrar y configurar la red.
* DumpNodeConnections = Envia las conexiones hacia un conjunto de nodos terminales.
* def build (self) = Crear la topología en Mininet.
* self.addSwitch() = Agregar Switch.
* Self.addHost() = Agregar Host.
* Self.addlink(h#,s#) = En este se agrega un enlace bidireccional en Topo entre los Host y los Switch.
* net.start() = Inicia la topología de red.
* net.stop() = Detiene la topología de red.

Todos estos comandos fueron necesarios para poder crear y realizar la parte 1 del proyecto. Los comandos Topo, Mininet, DumpNodeConnection y CLI son aquellos que importan las clases que requeriamos para la elaboración del proyecto; los comandos self.addSwitch() y self.addHost() son los que nos ayudan a agregar los hosts y los switch para completar la topología definida en el taller y el comando self.addlink(h#,s#) es el que nos brinda la conxión entre el host y los switches.

Todo esto lo podemos observar en la siguiente imagen:
![Imagen de WhatsApp 2023-05-18 a las 10 26 12](https://github.com/NicolasAlonso21/Proyecto-final-Administracion-de-redes/assets/78219039/7a1a7f58-5426-4e48-99ca-6c04556307af)

Imagen 4: Configuracion topologia de red primera parte del proyecto.



Por Ultimo para verificar que el funcionamiento esta correcto utilizamos el comando "" esto con el fin dee corroborar su funcionamiento; tal y como se puede ver en la siguiente imagen:

![Imagen de WhatsApp 2023-05-18 a las 11 28 33](https://github.com/NicolasAlonso21/Proyecto-final-Administracion-de-redes/assets/78219039/58a9e7a2-477f-4998-a84e-c21ecd2d3ead)


Imagen 5: Uso comando sudo confirmar el funcionamiento.

## **_Segunda Parte del proyecto 1: SDN Controllers using POX_**
### **_TOPOLOGIA DE RED PROYECTO 1 PARTE 2_**

![image](https://github.com/NicolasAlonso21/Proyecto-final-Administracion-de-redes/assets/78219039/f3dfc46f-c33a-4faa-a5b6-45a634d2061c)

Imagen 6: Topologia de red segunda parte del Proyecto 1.

En este punto reutilizamos la topología de la parte 1, pero tocaba incluir un controlador por el cual podiamos configurar un Firewall para poder administrar el flujo de paquetes dentro de nuestra topología; esto teniendo en cuenta que h1 y h4 están en la misma subred y en una diferente de h2 y h3. La administración del flujo se puede detallar en la siguiente imagen: 

![image](https://github.com/NicolasAlonso21/Proyecto-final-Administracion-de-redes/assets/78219039/9a8ce820-5f9d-4dc4-9f32-e60e6edd3050)

Imagen 7:Tabla funcionamiento Firewall.

Por ultimo podemos ver la configuración realizada e implemantada en este proyecto el la siguiente imagen:

![Imagen de WhatsApp 2023-05-18 a las 11 31 21](https://github.com/NicolasAlonso21/Proyecto-final-Administracion-de-redes/assets/78219039/dc42a54a-c5f8-4254-a7da-762ef762f7aa)

Imagen 8: Configuraciones implemnetadas en el Firewall.



# **_RESULTADOS Y VERIFICACIÓN_**

![Imagen de WhatsApp 2023-05-18 a las 11 38 49](https://github.com/NicolasAlonso21/Proyecto-final-Administracion-de-redes/assets/78219039/9fef919a-3919-48ed-a776-de9f092ea299)
![Imagen de WhatsApp 2023-05-18 a las 11 39 06](https://github.com/NicolasAlonso21/Proyecto-final-Administracion-de-redes/assets/78219039/9b77cd33-bc5c-469f-a014-727abd75e6f3)


Imagen 9 y 10: Imagen validacion el flujo de red en la toplogia.
# **_CONCLUSIONES_**

Dado que la red empresarial implementada en Mininet, el comportamiento de la red se puede simular e imitar con precisión y realismo. Esto proporciona un entorno controlado para probar y verificar el comportamiento de la red y detectar posibles problemas. Iperf y pingall se utilizan para medir el rendimiento al verificar la conectividad de una red empresarial. Estos comandos demostraron ser herramientas útiles y validaron la adopción del paradigma SDN para redes empresariales.

# **_REFERENCIAS_**

"Section3-IntroMininet". courses.cs.washington.edu. https://courses.cs.washington.edu/courses/cse461/21sp/slides/Section3-IntroMininet.pdf (accedido el 18 de mayo de 2023).

"Documentation". GitHub. https://github.com/mininet/mininet/wiki/Documentation (accedido el 18 de mayo de 2023).

"Introduction to Mininet". GitHub. https://github.com/mininet/mininet/wiki/Introduction-to-Mininet#creating (accedido el 18 de mayo de 2023).

"Installing POX — POX Manual Current documentation". Site not found · GitHub Pages. https://noxrepo.github.io/pox-doc/html/#id97 (accedido el 18 de mayo de 2023).

"Create a Learning Switch". GitHub. https://github.com/mininet/openflow-tutorial/wiki/Create-a-Learning-Switch#Controller_Choice_POX_Python (accedido el 18 de mayo de 2023).

"Learning POX OpenFlow controller : Proactive approach". Denys Haryachyy. https://haryachyy.wordpress.com/2014/06/14/learning-pox-openflow-controller-proactive-approach/ (accedido el 18 de mayo de 2023).