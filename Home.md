Welcome to the Laboratorio 3 Wiki!

### By Juan Esteban Villalobos, Juan Sebastián Viracachá

## ARCHIVO 

[SOLUCIÓN PACKET TRACER](https://unisabanaedu-my.sharepoint.com/:u:/g/personal/juanvirsu_unisabana_edu_co/EWwEm8Clft9Oj9wEPvKyS8QB28sPAQEJqDlMTaSE9v-FIw?e=NBO4WB)

## VIDEO 
[VIDEO SOLUCIÓN](https://youtu.be/yx4aH-78In4)

# Procedimiento

Para la elaboración de este laboratorio se utilizó la topología de red empleada en el laboratorio 2 del segundo corte. Una vez montada la estructura, comenzamos a configurar el estándar SNMP para dar soporte de gestión de red en ambas intranet.

![Tabla Direccionamiento Lab Final](https://github.com/Juanes191/Laboratorio-3-Gestion-y-seguridad-en-redes/assets/93295902/e16d84b7-0989-4057-857c-418808a3d633)

Mantuvimos la configuración básica de los switches y router Cisco que se siguió en el laboratorio pasado a partir de la tabla de direccionamiento por lo que no hubo cambios en este aspecto.

![image](https://user-images.githubusercontent.com/94433515/230006986-f143a37b-aee9-4fe2-a48d-7d992d912236.png)

## * ¿Qué servicio se configuró para denegar el uso de SNMP a las demás VLANs?

Se configuró el servicio de ACLs en ambos routers de ambas intranets para denegarle el servicio SNMP en las respectivas VLANs como se puede ver en las siguientes imágenes:

En general el uso de ACLs se da como practica para la gestión de redes, ya que con estas tenemos la posibilidad de aumentar la seguridad y controlar el acceso a los recursos de la red, por lo que denegamos el acceso al servicio SNMP con ACLs para uno, mejorar la seguridad en la red y también evitar posibles amenazas de seguridad.

![ACLs Intranet BOG SNMP Deny](https://github.com/Juanes191/Laboratorio-3-Gestion-y-seguridad-en-redes/assets/93295902/0f0921b3-d10e-43d4-991a-08757dbbdd87)

![ACLs Intranet MAD SNMP Deny](https://github.com/Juanes191/Laboratorio-3-Gestion-y-seguridad-en-redes/assets/93295902/917f202e-9125-49c2-ac8e-2334ab4a607a)

## * ¿Para el soporte de comunicación segura entre intranets que servicio se configuró?

Se utilizaron distintos servicios de red para poder mantener una comunicación segura en nuestra topología de red entre intranets lo cuales fueron: EIGRP, OSPF, SNMP, TCP e IP. Ya que cada uno según sus respectivas funcionalidades nos generaban cierto grado de seguridad en la comunicación de la red.

EIGRP & OSPF: Ya que ambos protocolos nos ofrecen la autenticación que tienen de autenticación de clave compartida para garantizar que solo los dispositivos autorizados puedan participar en el enrutamiento.

SNMP: Ya que utiliza autenticación y encriptación para garantizar que solo los dispositivos autorizados puedan acceder y manipular la información de la red. Además, SNMP permite definir alertas de seguridad y eventos de gestión de red para detectar y responder rápidamente a posibles amenazas de seguridad.

TCP: Ya que tiene la funcionalidad de usar números de secuencia y de confirmación para garantizar que los paquetes se entreguen correctamente y en orden además de técnicas de control de congestión para evitar la sobrecarga de la red y mejorar la seguridad y el rendimiento de la red.

IP: Debido a que hace uso de encabezados de paquetes para identificar la fuente y el destino de los paquetes y para enrutarlos correctamente en la red.

En las siguientes imágenes se puede ver la validación de la configuración de estos protocolos o servicios dentro de los routers de nuestra topología de red:

![Servicios Configurados Comunicacion Segura 1](https://github.com/Juanes191/Laboratorio-3-Gestion-y-seguridad-en-redes/assets/93295902/1c3efeb7-0389-4cd9-a867-aaa5cce80a4c)

![Servicios Configurados Comunicacion Segura 1 1](https://github.com/Juanes191/Laboratorio-3-Gestion-y-seguridad-en-redes/assets/93295902/13532698-cd12-4243-ac4b-59934f53ced8)

![Servicios Configurados Comunicacion Segura 1 2](https://github.com/Juanes191/Laboratorio-3-Gestion-y-seguridad-en-redes/assets/93295902/83ed7035-2587-44c4-bba0-be4e0383a570)


## * Validación configuraciones y funcionamiento en la comunicación entre intranets

## En la primera imagen se ve el correcto funcionamiento de la comunicación de la intranet MAD a BOG:

![Validacion Comunicacion Intranet  MAD A BOG](https://github.com/Juanes191/Laboratorio-3-Gestion-y-seguridad-en-redes/assets/93295902/73a66742-c483-4973-8b5d-11f47b2ac393)

## * Validación conectividad entre PCs en cada intranet

### Conexión Misma VLAN en INTRANET BOG

![image](https://user-images.githubusercontent.com/94433515/229946277-abce087e-a145-4ec0-bf92-806687341f54.png)

### -Conexión INTER-VLANS en INTRANET BOG

![image](https://user-images.githubusercontent.com/94433515/229946426-7d1a3cd1-ada7-4163-acaf-72ef674af79b.png)

### -Conexión Misma VLAN en INTRANET MAD

![image](https://user-images.githubusercontent.com/94433515/229946696-ef7e712a-c647-43e7-8b1f-d4d67a79e2f9.png)

### -Conexión INTER-VLANS en INTRANET MAD

![image](https://user-images.githubusercontent.com/94433515/229946757-c55330bb-cc41-4261-82eb-354ad051924a.png)

## * Validacion ACLs configuradas en las intranets para permitir o denegar la pagina web en el servidor DMZ

![ACLs Intranet BOG](https://github.com/Juanes191/Laboratorio-3-Gestion-y-seguridad-en-redes/assets/93295902/151c5979-5386-4611-9c8a-8f43e0854299)

![ACLs Intranet MAD](https://github.com/Juanes191/Laboratorio-3-Gestion-y-seguridad-en-redes/assets/93295902/13537260-c850-49d2-98f2-38f5d3f23bfe)

## * Validacion servicio SNMP desde diferentes PCs pertenecientes a distintas VLANs e Intarnets: 


# Análisis y Resultados


**Conexión a la Pagina web**

![image](https://user-images.githubusercontent.com/94433515/230133767-95e644f3-8ade-46cd-85a8-efaeb6a35dcf.png)

**Conexión IPv4**

![image](https://user-images.githubusercontent.com/94433515/230135025-d3a602fe-4eea-43ea-8669-bb624cef0507.png)

A través de los mensajes PDU nos permite encontrar y verificar la conexión de red IPv4 en "INTERNET", confirmando de esta forma que existe funcionamiento interno de todas las partes/interfaces en nuestra red (INTRANET COL, SERVIDORES, INTERNET y INTRANET MAD).




Los servicios de red que manejamos en este proyecto fueron IPv6 e IPv4 los cuales ofrecen servicios similares, pero su gran diferencia es la cantidad de redes que pueden tener, ya que esta capacidad que tiene IPv6 supera con creces las de Ipv4 y esta fue creada para reemplazar IPv4 por lo que además de la capacidad también tiene otras ventajas basadas en los requerimientos de la red la cuales mencionaré a continuación:

1.Mayor seguridad: IPv6 tiene nuevas características para este aspecto de la seguridad, como la autenticación y la privacidad de las direcciones, lo cual permite proteger de maneras más adecuada la red de ataques y garantiza la integridad de los datos transmitidos.

2.Mayor eficiencia: Ipv6 maneja un enrutamiento más eficiente y simplificado por lo que mejora el rendimiento y reduce la carga en dispositivos de red en comparación con IPv4.

3.Soporte nativo para características multimedia: Ipv6 Esta característica en especial facilita la transmisión de contenido multimedia a través de internet sin la necesidad de configuraciones extra.

En este proyecto utilizamos dos protocolos de enrutamiento los cuales son EIGRP (Protocolo de vector distancia) y OSPF (protocolo de estado de enlace) que fueron los trabajados en clase y que basados en los requerimientos de red por parte de la topología presentada por nuestro profesor e igualmente sus propias características por parte de cada uno son de las mejores opciones en cuanto a protocolos de enrutamiento. A continuación explicaremos algunas de dichas características de ambos protocolos:

-EIGRP:Protocolo de enrutamiento que utiliza una tabla de enrutamiento para determinar la mejor ruta para cada destino en función de la distancia media en saltos del router, se utiliza en redes empresariales de tamaño mediano a grande.

 1. Convergencia: EIGRP tiene una convergencia muy rápida, lo cual acelera la propagación de la información de estado de la red e igualmente la red puede recuperarse rápidamente de cualquier interrupción o falla.

 2. Tolerancia a fallos: EIGRP tiene la capacidad de realizar equilibrio de carga y failover entre rutas, por lo que esto da paso a que tenga la red una mayor tolerancia a fallos y una mayor disponibilidad de la red.

 3. Soporte en redes grandes y complejas: Funciona muy bien en este tipo de redes empresariales y puede soportar miles de rutas.

-OSPF: Protocolo de enrutamiento que funciona mediante el intercambio de información sobre la topología de ka red ente los routers por medio de la difusión de paquetes de estado de enlace, se utiliza comúnmente en redes empresariales de gran tamaño.

 1. Flexibilidad: Al ser un protocolo de estado de enlace, lo que significa que cada router tiene una vista completa de la topología de red, lo que permite mayor flexibilidad a la configuración de políticas de enrutamiento y optimización de la ruta.

 2. Soporte para múltiples áreas: OSPF puede dividir la red en áreas, lo que permite una mayor escalabilidad y una mayor eficiencia en el intercambio de información de enrutamiento.

 3. Métricas ajustables: OSPF utiliza una métrica de costo que puede ser maleable para tener en cuenta otros factores como la congestión y la calidad del enlace.

Debido a que no teníamos a nuestra disposición el uso de un servidor DHCP el cual al configurarlo de manera básica los respectivos Pool nos asignaba fácilmente las respectivas IPS a nuestros dispositivos deseados por lo cual siguiendo nuestro caso tuvimos que buscar una forma en la cual asignar estas IPS en IPv6 y crear dichos pool sin el servidor por lo que logramos encontrar un método el cual es a través del DHCP "stateless" (SLAAC) que va de la mano con DHCPv6 que es perfecto, ya que en este laboratorio estamos trabajando en su mayoría con ipv6, este método funciona de forma conjunta con DHCPv6 esta se utiliza por medio de los routers para que se pueda autoconfigurarse una dirección IPv6 obteniendo a través de un mensaje Router Advertisement, él segmente de red y dirección IPv6 de Gateway por parte del Router.

De igual forma, se implemento Tunneling (o encapsulación), la cual es una técnica utilizada en redes de computadoras para enviar paquetes de datos de un protocolo dentro de otro protocolo. El objetivo principal del tunneling es permitir que los paquetes de datos viajen a través de una red que no es compatible con el protocolo original de los datos, en nuestro caso son datos o paquetes de una red IPv6 a una Red IPv4, configuramos un tunnel a traves de los routers ISP COL Y ISP MAD.

# LABORATORIO #3

## PC2 y PC5
![image](https://github.com/Juanes191/Laboratorio-3-Gestion-y-seguridad-en-redes/assets/94433515/9ad72bb2-fc27-4ed1-8d9f-bdd6f9116f14)
Inicialmente se realiza la acción con el modo Simulación activado
![image](https://github.com/Juanes191/Laboratorio-3-Gestion-y-seguridad-en-redes/assets/94433515/ad75daf4-df52-4422-b971-9d83cd5b6db5)
Se ejecuta unas cuantas veces y lo que hace es más mandar paquete dentro de la red haciendo una solicitud para finalmente mostrar como resultado la página WEB como se ve en la siguiente imagen:
![image](https://github.com/Juanes191/Laboratorio-3-Gestion-y-seguridad-en-redes/assets/94433515/964806ec-6a40-4410-8f62-afbdff7e940c)


## # Flujo bidireccional de mensajes SNMP 
### GET:
Se selecciona un PC que haga parte de una VLAN que tenga permisos y abren la pestaña MIB Browser, donde le mostraran la siguiente pantalla:
![image](https://github.com/Juanes191/Laboratorio-3-Gestion-y-seguridad-en-redes/assets/94433515/6a31557f-d216-4dee-98fa-f2dfca67170e)
Allí le aparecerá los dispositivos los cuales tiene acceso, cuando seleccione uno de ellos y presione el botón "GO" con la opción de operación Get, mostrará lo siguiente:
![image](https://github.com/Juanes191/Laboratorio-3-Gestion-y-seguridad-en-redes/assets/94433515/9f5a62e7-90ac-4cae-8c5d-9dbeed6d63a0)


### SET:


En el momento que reemplaza la opción Get por Set y oprima el botón GO le aparecerá la siguiente pestaña:

![image](https://github.com/Juanes191/Laboratorio-3-Gestion-y-seguridad-en-redes/assets/94433515/f5e0f2de-acd7-4785-a77b-cd2665ecb6e7)

Tendrá la opción de modificar o "Setear" la información, cuando oprima Ok y GO, la información se guardará para finalmente guardar la información realizando los cambios como se ve en pantalla:

![image](https://github.com/Juanes191/Laboratorio-3-Gestion-y-seguridad-en-redes/assets/94433515/d158d4be-fbc2-42d0-b6ca-8b4176e9e676)


![image](https://github.com/Juanes191/Laboratorio-3-Gestion-y-seguridad-en-redes/assets/94433515/5103d0bb-023b-400a-a483-16ea2798f353)


# Configuraciones


## Dispositivos Zona DMZ:

[SW_DMZ.txt](https://github.com/Juanes191/Laboratorio-3-Gestion-y-seguridad-en-redes/files/11470172/SW_DMZ.txt)

## Dispositivos Zona Intranet BOG:

[SW1_Intranet.txt](https://github.com/Juanes191/Laboratorio-3-Gestion-y-seguridad-en-redes/files/11470173/SW1_Intranet.txt)

[SW2_Intranet.txt](https://github.com/Juanes191/Laboratorio-3-Gestion-y-seguridad-en-redes/files/11470175/SW2_Intranet.txt)

[SW3_Intranet.txt](https://github.com/Juanes191/Laboratorio-3-Gestion-y-seguridad-en-redes/files/11470176/SW3_Intranet.txt)

## Dispositivos Zona Intranet MAD:

[SW_MultiLayer.txt](https://github.com/Juanes191/Laboratorio-3-Gestion-y-seguridad-en-redes/files/11470177/SW_MultiLayer.txt)

[SW5_Intranet.txt](https://github.com/Juanes191/Laboratorio-3-Gestion-y-seguridad-en-redes/files/11470179/SW5_Intranet.txt)

[SW6_Intranet.txt](https://github.com/Juanes191/Laboratorio-3-Gestion-y-seguridad-en-redes/files/11470180/SW6_Intranet.txt)

## Dispositivos Zona Internet & Routers:

[R1_BOG.txt](https://github.com/Juanes191/Laboratorio-3-Gestion-y-seguridad-en-redes/files/11470195/R1_BOG.txt)

[ISP_BOG.txt](https://github.com/Juanes191/Laboratorio-3-Gestion-y-seguridad-en-redes/files/11470196/ISP_BOG.txt)

[ISP_FL.txt](https://github.com/Juanes191/Laboratorio-3-Gestion-y-seguridad-en-redes/files/11470199/ISP_FL.txt)

[ISP_NET.txt](https://github.com/Juanes191/Laboratorio-3-Gestion-y-seguridad-en-redes/files/11470200/ISP_NET.txt)

[ISP_ESP.txt](https://github.com/Juanes191/Laboratorio-3-Gestion-y-seguridad-en-redes/files/11470201/ISP_ESP.txt)

[R2_ESP.txt](https://github.com/Juanes191/Laboratorio-3-Gestion-y-seguridad-en-redes/files/11470371/R2_ESP.txt)

# Conclusiones

Esta última práctica de laboratorio del semestre nos dio la oportunidad de poder poner en práctica los nuevos conceptos aprendidos estas últimas clases del corte donde vimos temas de protocolos de red más aplicados a temas de seguridad y en este laboratorio pusimos en práctica temas relacionados como lo es el uso del protocolo SNMP, uso de ACLs uso de IPSec e igualmente otros protocolos de red para la comunicación dentro de la topología de red los cuales tuvimos presente en el laboratorio pasado dentro de los cuales estaban EIGRP, OSPF y TCP. Además de que al estar en uso constante de los distintos dispositivos de red que ofrece Cisco y que debíamos implementar en este laboratorio género que reforzáramos nuestras habilidades con respecto al uso y configuración de estos mismos.

A lo largo de este laboratorio confrontamos distintos desafíos desde el inicio los cuales a partir de esfuerzo dedicación e indagación logramos dar soluciona a estos, debido a lo cual afianzamos más conocimiento y mejoramos nuestra comprensión de los temas trabajados e igualmente sentimos que nos abrió a temas más allá en nuestra vida laboral, ya que tendremos tanto desafíos de índole teórica/práctica como de índole personal o más de trabajo en equipo donde es muy importante el tema de la coordinación y el trabajo en equipo priorizando tener una buena comunicación y planificación de como desarrollar un proyecto para poder darle una buena visión de que camino seguir para dar solución o terminar un proyecto de la mejor manera manteniendo como objetivo la calidad del proyecto. En pocas palabras, el laboratorio fue una experiencia valiosa e importante para nuestro desarrollo profesional.

# Desafíos

Al momento de realizar la configuración de IPSec tuvimos muchos inconvenientes, ya que al indagar al respecto de como lograr configurar dicho protocolo no nos funcionaba esto lo pueden apreciar en la siguiente imagen donde se puede apreciar que tratábamos de implementar un comando para configurarlo y no nos aceptaba y decía que era un comando inválido.

![Desafio LAB 3 Redes](https://github.com/Juanes191/Laboratorio-3-Gestion-y-seguridad-en-redes/assets/93295902/795e9d02-16b8-4c12-a40a-54d2ee4d78ee)

Además del desafío previamente mencionado el iniciar con la topología de red del laboratorio anterior sin estar totalmente configurada de la manera adecuada, ya que no lo logramos hacer en la entrega pasada nos pasó factura en gasto de timepo, ya que teníamos que revisar que configuraciones estaban mal o no funcionaban y que faltaba para así poder dar inicio con las configuraciones y peticiones de este nuevo laboratorio por lo que nos dificultó bastante el poder dar solución a este tercer laboratorio.


# Acta de Reunión

‌5 de mayo 2023: Se reunieron Juan Esteban Y Juan Sebastián para revisar el trabajo y plantear el trabajo, donde decidimos trabajar de manera independiente para poder encontrar las fallas y faltas en las configuraciones del laboratorio anterior.

7 de mayo de 2023: Se reunieron Juan Esteban Y Juan Sebastián para avisar y poder comenzar a dar solución a las diferentes configuraciones en las que teníamos las respectivas fallas o problemas.

8 de mayo de 2023: Se reunieron Juan Esteban Y Juan Sebastián para dar inicio a lo pedido con respecto al laboratorio 3 ya teniendo solucionado los problemas de configuración de laboratorio pasado.

12 de mayo de 2023: Se reunieron Juan Esteban Y Juan Sebastián para tratar de solucionar un problema que se nos generó al tratar de configurar el protocolo de red IPSec.

13 de mayo de 2023: Se reunieron Juan Esteban Y Juan Sebastián para realizar el video y su respectiva wiki e igualmente dar solución al problema con IPSec.


## Roles ##

### **Juan Esteban Villalobos Clavijo:** Documento Packet Tracer-Wiki
### **Juan Sebastian Viracacha Suarez:** Documento Packet Tracer-Video


# Referencias


[1] Cisco Systems, Inc. (2011). IPv6 Address Types. Cisco Press. https://www.ciscopress.com/articles/article.asp?p=3004580&seqNum=5

[2] Juan M. Aranda. Cisco Switch - Basic configuration. Slides

[3] Lifeder, "Protocolos de Comunicación: Qué son, tipos y ejemplos," Lifeder. [Online]. Available: https://www.lifeder.com/protocolos-de-comunicacion/.

