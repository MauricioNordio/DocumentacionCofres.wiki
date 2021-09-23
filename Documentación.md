# Diseño y construcción de cofres para el proyecto de investigación con Alumnos 2020

## Contexto del desarrollo
#### La necesidad del trabajo surge en el marco del proyecto de investigación con alumnos llevado a cabo por el III-LIDI, en la línea de investigación de desarrollo de juegos educativos utilizando interacción tangible, para participar en la Expo Ciencia y Tecnología de la Facultad de Informática de la UNLP.
#### Uno de los pilares del proyecto era el diseñar y desarrollar una aplicación basada interacción tangible y que involucrara un ambiente inmersivo, para ser puesta a prueba y luego utilizada en el CIyTT de la Facultad de Informática. La temática elegida para la aplicación fueron los orígenes de las ciencias de la computación, para mostrar la vida y relación entre algunos de los personajes de la misma, junto con la importancia de sus aportes.
#### El desafío del desarrollo estaba enfocado en lograr que los jugadores (o usuarios de la aplicación) pudieran interactuar de manera no cotidiana o convencional con la historia que se iría mostrando, y que la forma de utilización tenga varios focos (Ver imagen 1): como una mesa de interacción tangible, varias proyecciones en las paredes del ambiente, cofres con objetos que permitieran ir desandando la historia de la computación, de una forma no lineal, contemplando desafíos y logros, y motivando a la parte lúdica de los jugadores incluyendo pequeños juegos que hacen alusión a diferentes momentos icónicos de la historia de la computación.
### Imagen 1 - Vista del entorno inmersivo
![](https://lh3.googleusercontent.com/fife/AAWUweWZeLmCDXkoU4E5f8zW7BfmG-DigbOpcEZzvSsxP6GnliWgumkDV_Lv4DPBlvoDumLftkQRSbLrMSeEf2tVZQe1a5LWLCysvVQxxehZeJua2vmpKCBDwwVEBepsoyLuh80RQmLZIOiFWiiNwKP8PL8qTyHCBo77EzDYwAnrP1rcCw8JU1BLd_ngAEtXyAEPpCVEWE_4LdPs4Rd0HoFyC7hBDWkuoZaaloimn9NaHx7CJJGtgFkkRKkDahP6upPzl69NUvD-uak08WYXH-xbZ-ZCisWc5NTTJ9tPf6DgGFSectYBkr-P9HvWzSf3tm6gbIHO4x0yQoq-_yBeJ8aIYt11a2t4dWfeDaNuWRF8ovWBlSkPZuqCMPZfZCsMLc1yy3WAC0_oiCpq7KTEtj_yt8CDgpm9K2nNiBtJv2X8A8Hilq7T9zYwUdqnL8dCMDkJSsk2NpMaNPmGboq45BFP__TIrp8i_KhQHDhYpjVtPo8yb2-ZCTUt2VAwEkKKROxLet7ZuRznBQ_9MHPCr0W1Vt48DqPNVdBhSdgsAvLNTLosdFxv0zd-r1QJ2ksZFEjqdHeA-y8hT0lmfnQeIVYrpRMjCKwz8qeZTKOwyjq8PzaVBkpKFDITATo8GUShSvYJX_JvySUgVcuAeKykpoWceoJ-t3PUmcpj3bjmccnbFYk6rSaVjQMaNoFT5zpuavGla9ZokHZZTFfvtQuhJbraU9ArXzKrwz4DHw=w1366-h602-ft)

#### La aplicación necesita contar con 3 cofres que contendrán diferentes objetos (Ver imagen 2), agrupados con un sentido específico para el desarrollo de la historia, y que sean capaces de comunicarse con la aplicación central (un programa de computadora desarrollado en Java) para coordinar su funcionamiento en relación a las acciones del usuario. Además tenían que tener la posibilidad de "abrirse solos", es decir, que permanezcan cerrados hasta que sea el momento para cada cofre de permitirle al usuario utilizar sus objetos, que su apertura sea sin ser manipulada por el usuario, y que tenga la capacidad de reconocer si el usuario había retirado o no todos los objetos de su interior, respondiendo con un feedback visual ante dicho evento.

### Imagen 2 - Vista de los 3 cofres del proyecto
![](https://lh3.googleusercontent.com/fife/AAWUweUV5bK4nN2K0IBzLHNyDNmJAxwYZrB990sSom18TnkO0e16yeI6KT242zjV6n6g8lRdMjrKp-hDExW3GV6LAKEYMELPPFktX3rGOddYsWu1Q5l1tSZVYzA3H2G5H4eOnGqQud7fsSwtLoqowgcJzsF23m2_CI1YSl8sU67FTWdjx_twYAhTAIXogzRL1406kkk1IucZy0JNaB6q3WazOFzhZfsvNm6zRrYHnoiXWkPji64f0s9cIR5lixKQdGTVXYinVEm6k6lI9929fsitzHthzEZ-i1pwUqxYYxyvCfwwFGB5FT0-4J2bLcQD48Zi9OfQUM2RSZ3l0Axbaq8xJPOxYt1tJ0-aDfZxJ2YV9xY7y60SdhbOtz1u-NHfwlo-9WmdtPTQEsvhYcYqfdFpDWzVC4XyDnT0tzqRby3xT0s9N56Y0MyhMc77nJYpiNnjj-nQ3JOE4wLJYj5Fix-TR3Y6k8ICMNxT93gMNUH73uzfSvACjq9h4oKKUMrF7ETbFdtVu00FEGdHmMj_6hWgoy5uhEYIX-yCC__3f7X4TgJrx83PCs2gnnkayu2oqNnhrQrBX8WKDuWVDALbfkfyL4hHjBp0lu8Cfn_YyFkIXdXCoFP1W0sjgjCZDE1UGiRnsnu0C-Rny3BYvX2pkiZkaMaXKZeWG9S24cuLwOYJvCoOQRdOUcloMAWXFjhrgZLsyggNqtVj8P2iC5IQuScpary0MXraUkhjqg=w1366-h602-ft)
#### Las tareas como Personal de Apoyo estuvieron avocadas al diseño, construcción y puesta en funcionamientos de estos cofres, incluyendo todas las etapas necesarias como el diseño y montaje de la electrónica para utilizar los diferentes componentes, la lógica de programación para otorgarle la inteligencia requerida a los cofres, el diseño y la implementación de la red de comunicación para sincronizar los cofres con la aplicación de escritorio, las pruebas de uso, calibración y ajustes, etc.

## Sistema adaptación de la estructura

#### En una primera etapa del diseño se estudió la posibilidad de producir, utilizando una impresora 3D, un cofre a medida de las necesidades de la aplicación, que sea capaz de abrirse electro-mecánicamente y que tenga la posibilidad de almacenar y detectar objetos en su interior.
#### Se desarrolló un pequeño prototipo a escala ([Video 1](https://photos.app.goo.gl/fJX2yi9HQv4fdJC36)) que permitió evaluar alternativas sobre la utilización de un servomotor (Ver imagen 3) para la apertura de la tapa, asistido por un sistema brazo-palanca, que convirtiera el torque del servo en un desplazamiento mecánico de rotación, con relación a un eje de giro o pivote. Las primeras pruebas de apertura mecánica del prototipo se realizaron utilizando un sensor de proximidad (Ver imagen 4), para lograr poner el foco del desarrollo en un diseño de apertura satisfactorio, estable, y reproducible a tamaño y cantidad superiores.

### Imagen 3 - Servomotor
![](https://lh3.googleusercontent.com/KjJQj1-Hddry7_Myo9tk4pos_5Yz6QNKUndfMRZ_cKYlqDcy4nz_aA2Ew3Nn46SYDcUxNDNUKduZErj5uS6t_gIy-UZx47HeblRIaVb7Jt5O5J0IkG1iInqp_3W68gQUqI90DfiOOf-Id1POZ4-6G8ozQqgFwSpTYJReQz2IDCgqmL5FMzvN4bxIOISkKntEs9PHcZTFJN3-RjeF7yl0UppdKTRI5oW8CNp1dwJ_DDKCaw0_CEVKYiU7exYCnCz9BWVgoF6DQ_LcylzKMlJJr4lr_1L8gc3IUBGqQIkR-yI5uw5tiiAR164kaZ6LRPkctjc7qhCTvhK4-wBIM-hRq9-xmiJM-S-qwB8jfi__4F9hh1fSUkMEugFTd_gtaJBaQM1WPoIEgUp1uOSv3rSGqz4CzPoBYhhBgZeiAnCxW5JQ8JDj-caCQB0DG-0yt0f-ZELsR-NzDlBr6HFFIXtInDKBAk0MrYRAOH0RNYxjNHQ1HV7dAtGCvRwy4S4UZGHytD2M6d-lTu2RkwMkdYR4lxVhLGMCl5hSG_qJk4FqRdZV_cO0TO5G6ZfY1Arx2UaUA_JVbu5pYixe6TXTpQ25_wMM9FM92seU95GwBdMoIwTf4tdkokruO73HR3AmZ2I-nhSwHJk3dDb9XVd4qXcryHejy_FbLnKuN7Dz4k7__X659zakEdhxLiXpbx32CsIoqJ3UJUqlzCnLJyx_a8rr17I=w452-h602-no?authuser=0)




### Imagen 4 - Sensor de proximidad
![](https://lh3.googleusercontent.com/JUiRWNeb1dl7YWTgyI-_1YykOroIIYKhuz9v9_0m4KSBLpiGccVSj4WhrrBtwixVQRCwR-GVAxM6PjZGvVxQpiuDI2jJg9dTDze4LjTyd98ONbky0gowBGdMwnd2iWNp23S1Ydx-FMu8BCq1mibTnQpqSR2xioTNVYwcTM-VoZDTezu3JDGEAsJXym2NASaNGvZp_3JTXWN-0-5REFRYukJ76r5bba7fGfsyRerfnURxEn3din8g2l1o_a20k_wUh72R0pSzddS3c_87WpoEHPMiryGwePgy-T6gCNY9blcz6x9YwKxaP10NQ8_hnk5lAMSBRRkX1e2bl7kV3deUlxtXV8hN2Mh2_lPCk1EbPd9RBuzpYVPnCWL7mEv10O4vWSM-kEGQ90JaMv8T44xtXU987j04bCNdypfNxbXqU23A0O90Kgl9xYF_czHM6-DgkBCd-KaXYkce-doDL2MqwT4FwQIuuyz_a9Vn0dW8FU-PB8yn89JTGfZJWZW-Wgr3mHAk04pZmkBl1T2TZbX1-CUbjGHCeFL5pQlteaB6pIzhY8r2TN_Ha3JHlD5DIewPAuyGmby1yst1focW0m6k4wPB_WWm7Jug4VaXV0AY5YR908hEESvM6qwjFsaNUwZqorUPezpzedr2A5Ca3ljQ99kVEyJ6NyyWIT2VMqsTNrR9XUs9a10cxKi9-3B3OgYH_glZpqD9qfpDyaeJU_43oVo=w452-h602-no?authuser=0)

#### Una vez superado el estudio de viabilidad en la construcción de los cofres requeridos, se optó por buscar y adaptar un diseño 3D que permitiera imprimir un cofre del volumen suficiente para obtener la preponderancia visual esperada, ser capaz de contener en su interior otros objetos de la aplicación, y por sobre todo, que pueda articularse eléctricamente su apertura de tapa. Se comenzó a desarrollar un prototipo del tamaño real (Ver imagen 5), pero se terminó descartando la idea porque surgieron diferentes inconvenientes como que el peso de la tapa que era excesivo para el torque de los servomotores, el tiempo de impresión de un cofre completo llevaba varios días de tarea continua, los costos de materia primera (filamento) escapaban al presupuesto disponible, la articulación y fijación de las diferentes partes de un cofre eran complejas y demoraban notoriamente la continuidad del desarrollo.

### Imagen 5 - Prototipo de cofre de tamaño real
![](https://lh3.googleusercontent.com/OMgiDgabAhik2VgpWczs2dIyaFNaMp5YYSDpRSC-zaGEUSpq6hgXYmgauraXbe8ixVjXFXag4qsvsqYwKnA0CK-ZBKgWHzUZ5h6GN4yDnRlCtxB6rXPCi5o0K0RcyYDeCwyPqVg-gVA1nuKt1ShihraOKtH4VvTp3pJH6vp1iAE4Q4j_goTHXdqyXhFwD9qw5cJPu9wM03senTf6ddIiVXWLL0_bGEn1D98ICdh1_zJ31HPMeRgc2xbG3zb9-nAbfLqwONQrd192F4O-FotdCWajL7uGvkTqVEXuOhEes9fTSmMJFJ3eIe1Fz8ocxQlOgJC6nFKxmpGI0kcmNPjER8dbK6t7FAr3quQFD1ewst8v-96zxLQyE-d4yVE90iirH6sRLFZooet8ao7LZcMWZ1CDUa_SpZC8hGy9XJrOTUdCKx5ClURVaLUgNjZWaxwgkZ6fYw--gz2vFXQ_il6eJlFaPdclbhV2H9CDWAcJfyKBXtAo_VXrkXCOsF-0Ftltn_XomYVvC2c24z7avviIdsrISqeircduEnBY92i_BO8i3_QUHDQcifs2B1em3NAsrTrfPH1sui1-fl0P7gdW_SKNSEONmv4yT4zsa6jLxwvj1ANkNgwXwkqTGAhZXYJHdWEgCQyBVM_ALxGffb5AqEwCHxYokn5IW3vGRMVVIHBhgQc88MdrYw0RU2yklZdoTTWdd74z2vedmNFRuL5uJ_c=w803-h602-no?authuser=0)
#### Como alternativa se compraron cofres construidos en Mdf ([Video 2](https://photos.app.goo.gl/5ihFPxpVhap5oe2q9)) y se los adaptó para poder satisfacer las necesidades del proyecto:
###### - Se diseñó e imprimió para cada cofre una caja de plástico capaz de contener la electrónica (Ver imagen 6).
###### - Se diseñó y colocó un brazo articulado de dimensiones específicas para el cofre obtenido.
###### - Se colocó en la parte interior de la tapa un panel con leds que le brindan un feedback al usuario durante la interacción con el cofre.
###### - Se le colocó en el interior un sensor de proximidad para detectar el momento en el que cofre quedara vacío (es decir que el jugador retiró todos los objetos del cofre para utilizarlos durante la experiencia). 
###### - Se cableó la electrónica de forma tal que no representara un riesgo al funcionamiento del cofre ni a la integridad del usuario.

### Imagen 6 - Caja para colocar la electrónica
![](https://lh3.googleusercontent.com/GYj_H-jYlbBM3MEVkGWLmnxKB6xbeMXOPzm817ejjmQdgBM2nQVQ58JjkuvG3FjCBPKuXaVxIUKn6LK7I09NjwzfijKOyCU6OcA6uXgJ2y8uniIDoW_COLQnbXXEgNWs0j3TksxW68-3eDI5DdI3-bw7a32nR5c__sqsLjZRSvZg2Mq3lcfq2Os_geRAgDvXcqX7Qhb9z60GM5D0Poj3TqP5ZN0oGtE02F8qwj1iyR2khAJSzqc0UO54nbajGUvw8RbpAXAC128dteSdLaxC-CtgkxxdRmDar7NlAMEhAmG5X0WFViGuTbcDBKjFFvIlNi6bKB5_5bEvjK_AJQQeZY_X5Y4DToQykmVFSGr4G2LvcKP4RD4p48KlX-9Vwk6CJLD8AuIYGX-6uYU_lKGY1viEHJoBaxKaiYh8zN6_4Rv7D6iU_S4CdwrON4ksjI2BaE-OPknxzRlu3bY_XDgyIDPepENEnU5ZyJV-iNv9RoyqLtvl9-3XprwUYNcXYvRQ07SJY3wBqVqGBc5U-X3OjocaR-93XKa82yI050BZhY1mm4hlU5u-XB6yMVYNi13OCbOS_ueQFKt2nGqJGha2k8KYHM-t0xLzGXRTlK6WBWyqpP5rEAXvjkb969y9qOJyKxGiJUKOUzI8Jaxike1_xxZLrNL1woZgUkX9NywvfA5FgtUAqnoiVrdQ7_gVYxDYBNV_tnY0xZg_ywr3HAFDO5s=w1071-h602-no?authuser=0)



## Sistema de comunicación con la aplicación
#### La necesidad en la comunicación entre los diferentes cofres y la aplicación de computadora debía cumplir con varios requerimientos: 
 ###### -Ser asincrónica: los mensajes se transmiten en momentos específicos de la experiencia con la aplicación, y el evento disparador siempre es la interacción del usuario con el programa de computadora.
 ###### -Ser estable: No era posible para el desarrollo de la experiencia que algún mensaje no sea transmitido correctamente, por lo que era necesario contar con un sistema que permita tener un mecanismo de control para garantizar un envío satisfactorio en un período de tiempo corto, y además contar con un protocolo de confirmación de recepción de los mismos (un ack). 
 ###### -Ser a distancia: Mayor a 2m entre dos usuarios de la red. Alineado con el objetivo de logar un ambiente inmersivo, en que el usuario pueda interactuar con diferentes objetos del entorno de forma natural y aumentar computacionalmente dichas interacciones.
 ######  -Que permita transmitir en duplex (bidireccionalmente): Hay varios objetivos asociados con este requerimiento como poder confirmar una recepción satisfactoria, establecer una topología de red descentralizada (en un único punto o actor de la red), poder utilizar una red no cableada existente en el área de prueba de la aplicación, retransmitir un mensaje a otro usuario de la red, etc.
 ###### -Tener un tiempo de respuesta corto (en el orden de milisegundos): Con el objetivo que el desarrollo de la experiencia sea fluida para el usuario, desde que se genera el evento hasta que ocurre una acción en el ambiente inmersivo.
 ###### -Permitir a un usuario de la red recuperarse de una eventual desconexión: debido a que la forma de alimentar eléctricamente a los cofres se realizaría utilizando powerbanks para celulares o baterías de 9v.
 
#### Por las necesidades mencionadas anteriormente se optó por generar una red WiFi, dado que además brindaba la posibilidad de otros beneficios como tener un protocolo de red de referencia para el desarrollo; compatibilidad con otros dispositivos de uso genérico como routers, modems  WiFi, teléfonos celulares, etc.; permitir desarrollar o incorporar el uso de softwares para el monitoreo del estado de la red durante el uso de la aplicación, por citar algunos.

#### Basados en los resultados del análisis anterior se determinó la utilización del microcontrolador Esp8266, integrado a una placa de desarrollo denominada Nodemcu8266 (Ver imagen 7) la que permitía, además de resolver los requerimientos de red, gestionar el desarrollo para el resto de los requerimientos electrónicos de los cofres, todo adaptado en un único hardware y con un solo desarrollo de software donde podían convivir la lógica de mensajes de red y la de control de los cofres.


### Imagen 7 - NodeMcu-8266
![](https://lh3.googleusercontent.com/1l2rHzgP7Zl-UlUe9VB5rx-8viNKrYq4jLg88gIUqbVoCsAm_Jt2Xf9f3zMqljNEU6iGc6ZyR_L7-ACUyhHXn1fSVy2N7hiN2ZYI1cUXkZ7KTBbhbnJ6MQL7SBxIXdgbaR5QXVWOukPEn_2XHelV0iofkjOrAqgvya6cePpZa3qZ7K6Cdx6juSbze5j6o1dHAlk2UGZ-MtCw6R1h8x19KoCr6Hi0Mq0F5lS1f69doJJEdIeXTcATby_ECOV0swbXxx2dup56tCbcl9uppv8MQOyyA3DV2tOzhvaUx7cNWQEGpSQHPHHSEFAXVYPzxY72AcqY4JpW6b2raB9SIpSkA93hrMndhDjsDfRvKYXGZNxJhAtRqUrORZjyvrWHkxd0C9a7XQ9baiaUC__Q2NdT9jvOqPET7blnFE1Y_2MiRBnt9L9pXA4NEBgLFLnfMyNGMZ4TcJKPIfFiWkXjSsnklsiF2kbyReS3fw35DK7ebxTPJF8t8ga98uSt1nTnT3KQO9RCMKB4LJpSQYksbKogyciktzszhTCPquUzxXrggSmdAXZKIMEfnYlJqYxuVunw7Y5Y9aczu7Ztvh82_ql4gYVTAlWP6O2k4TCkLJJfccgdi60G1cES_QWT-CEFU9OOAgYZyqJaKywQFKLLLlbVxu96Oq_GlfLFRzpYk8wkdDgPsFQbj1D7ieJHACNr6__CvdXBaEpw7K_RqGv8h96izEE=w452-h602-no?authuser=0)

## Sistema de apertura de tapa
#### El objetivo que se perseguía en esta etapa era darle la impresión al usuario de la aplicación que un cofre "se abría solo" producto de sus acciones en el ambiente inmersivo. Para lograr ésto, la aplicación de escritorio enviaba por WiFi un mensaje de apertura de tapa a un cofre específico según el momento de la experiencia, y el Nodemcu (receptor del mensaje) luego de decodificar el aviso, era el encargado de orquestar la electrónica para brindarle la ilusión al usuario.
#### Las acciones que se desencadenaban eran las siguientes:
###### - Recibir el mensaje de apertura
###### - Responder a la aplicación de escritorio sobre la correctitud en la comunicación.
###### - Encender el panel de leds del interior del cofre.
###### - Accionar el servomotor para lograr la apertura de la tapa.
###### - Iniciar un ciclo de muestreo con el sensor de proximidad para determinar si el cofre era vaciado por el usuario del a aplicación.

#### Lo primero que se realizó fue calcular el peso máximo de tapa que podría levantar el servomotor, ayudado por un sistema brazo-palanca (Ver imagen 8). Se contaban con servos de 4kg de torque que debían suplir la necesidad de lograr una apertura de tapa de aproximadamente 85° partiendo de su estado de reposo (un cofre cerrado). Basados en diferentes cálculos matemáticos y ensayos se optó por integrar al servomotor un sistema de doble brazo-palanca fijado un extremo a la base del cofre, y en el otro extremo al servomotor, que estaría fijado además a un punto de la tapa. 
#### La calibración del giro del servomotor también necesitó de un estudio de varias horas y con varios ensayos asociados, debido a que los servomotores son capaces de girar 360°, pero la tapa del cofre no podía girar más allá de los 85° desde su estado de reposo. Además, por cuestiones estéticas y ergonómicas (Ver imagen 9), la posición final donde fue fijado el servomotor, cambiaba la relación entre los ejes de giro para la tapa y para el servo, por lo que a su vez, también variaban la relación de fuerza y el grado de revolución de cada parte del sistema.
#### Una vez relacionados los sistemas de revoluciones de la tapa del cofre y el servo, se ajustó la configuración en el software para que el estado de reposo (ángulo inicial) del servomotor no provoque un daño a los componentes del cofre ni produjera un desperfecto de sí mismo. y además se calculó el grado máximo al que debía girar para obtener la apertura de tapa requerida.



### Imagen 8 - Diseño del brazo-palanca
![](https://lh3.googleusercontent.com/-Hj8KmORE86I1yvr2a-hxJLEbfgv_C1RF8t-sXF0fBSEPudHBQJgGUhpNXGyywx90_gPWY8FY8GTGi3eWb8CS48o0H3eeuWKHvUdmkl1V5eCHFsPScOlAwaCvtvcVJiv6fVoey_4KJFK9XE1tpQHiGK4EZQIHS3tnkgK4v9tWAVl0XkejYnUGrs1TQhklSR29Es9NZ7HhHsoPdwTozRAwMi5PEmaP9LdJbRjOGM9FI4Py8jegBRh3OQoXdC5BjNDDCrFlaN_oyLbRW8grLvCCg0Gvg3AqylhjrtPp2g-L8i2oacYZPh8Po0Eaa3_n_qxkl5hYsvShafcfsIIMfv2oVqh4wt2g9jEwaZ7hlvtIvrII3SRSl3C-6goqJ-OJML-zomI-XHGfnJof54piFQs6hF0PmGD2eOWiFwNjbkmOotmYmSZyPWweRDwK65SjUjh-efqBIPuhWk4gq4tHXoiDa36eHT87BRDco7PcKf745YAtxCX36AwyyqT_58lV2pPhEovbYGDq8VaU-Q6kAllzvYwC_dEH1lQhK2WMrGwpz-4OF7DVyam-TxF4yzABEcJt66jyCs6QRgLjvCJdvpJwoELlg5FSFvSZbbrdv_KBvRGnlV8cExnvyg3lPkJXzIMHCNORIH4FG7BJOPsK3oB7jwGp62iFgxI8xOkax2Snf6O9n2wV20EhKlH2DEygWq1EI-ofexzrMBjbhdY-DCNPtg=w339-h602-no?authuser=0)


### Imagen 9 - Servomotor y sistema brazo-palanca colocados
![](https://lh3.googleusercontent.com/3-55cQi__B_C_JOPwokPuG4nisk-YEIN8Ej7-vmyKjs6k0-JEcEOazr9uBosRiFk-LseB4MG70ir_trtRZCgc4TElcAAzfb78FCwqTBj5Agc59vGp_jthT82JLWKbWpGzb0H44uTY8tCqHBWetDAQzQS26MmCLuJtCTXIiypaSb3N6bDWGynq1YwvJzCFVF8i5T21iIt6x2UbEmxvl9gIIK_d9AePokYz49EzEOXywW1myo0bCguGYL41k7LGPDqZlxbVN0MpivxGHICggLen3AXDC4fViL4oRz_tpR7WOZeJNZL60TOZF-dt3Yg5ryaYeuL6jneT_RWrvGAnzbJH0ZpN5wyHmpKOVSmSHphX0mJb1zf6oo_7toRTiG1Qu_vePP-Ey1narWzlxMapLgtvk9rXglfaohReQzQhBn0SgWXskb2_Cyj6c665ozDo6lWF_tLN9ioB8tCumPIb428EzzK1JtLGOavL_xxKbPXd9yhsgKXRKZwbBy9hzmXm6tKcEdXsTSy5C4MOtxS3TZY0Zt-Pm5di1XB25isDwNY61nH8V6w-XQXxKcGwJOTFJ_7ueplmc_TMwxExGOeQajyjhdxKDWmUiMpdpuly_INdYuqYmi82jrGLWE1X17z908iP_aKmvrCHqsV6o-h1R88f1wcwRGWynxnSNuVU5d_V1aExnIMOTY-bK0DsLZAiwmjPpBhe9I4nzFnMlBqNdRL-K4=w451-h602-no?authuser=0)



## Sistema de detección de objetos
#### La necesidad de establecer si había objetos dentro del cofre, era que el mismo debía "desactivarse" para el usuario de la aplicación una vez que ya no tuviese más nada que aportar al desarrollo de la experiencia, invitando al usuario a poner el foco de sus acciones en otros objetos y eventos ocurridos en el ambiente inmersivo. 
#### En la etapa de diseño se simplificó esta tarea a determinar por proximidad, si dentro del cofre existía algún objeto que estuviese más cerca que "la pared de enfrente" a la ubicación del sensor encargado de realizar esta tarea; y en caso de ser así, debía mantenerse el muestreo de distancia hasta que ésto dejase de ocurrir, y determinar así que el usuario había retirado todos los objetos del cofre. 
#### Se eligió utilizar para esta tarea un sensor de ultrasonido por varios motivos: 
###### - Ser económico.
###### - Ser compatible con los Nodemcu.
###### - Ser compatible con el Ide de Arduino utilizado para desarrollar el código fuente de los cofres.
###### - Tener una librería disponible que facilitaba su incorporación.
###### - La simplicidad que otorgaba para analizar los resultados muestreados. 
#### Por lo mencionado anteriormente los desafíos estaban en determinar cuales eran las distancias máxima y mínima que podían muestrearse con el sensor colocado dentro del cofre; y a qué profundidad debía colocarse para tener una buena calidad de datos durante el muestreo, y la capacidad de detectar la presencia de objetos de diferentes tamaños dentro del cofre.
#### La adaptación de este dispositivo en la etapa del proyecto fue relativamente simple y no requirió de un mayor esfuerzo, las características técnicas del mismo permitieron un rápido ajuste e integración en la construcción del cofre, y permitiendo analizar, cuál debía ser la mejor forma de conectarlo al resto del a electrónica para que los cables no molesten ni comprometan el uso durante la experiencia.


## Sistema de feedback al usuario
#### El objetivo de esta etapa era generar en el usuario la sensación de que el cofre "se desactivaba" una vez que no tuviese nada más que ofrecer a la continuidad de la aplicación. Para lograr este efecto, nos apoyamos en el recurso visual, buscando mantener iluminado el cofre mientras tuviese objetos dentro, de manera que resalte del resto de los elementos del ambiente inmersivo y que invite al usuario a explorarlo. Cabe destacar en este punto, que la apertura no manipulada del cofre se realiza con las luces interiores encendidas, para captar la atención del usuario desde un primer momento, y que mientras tuviera una interacción pendiente, las luces se mantendrían encendidas.
#### Para llevara cabo esta tarea se utilizaron leds  denominados "neopixel" (Ver imagen 10), que entre sus propiedades se destacan:
###### - Ser rgb.
###### - Tener una profundidad de color de 24bits o "true color".
###### - Ser multiplexables, por lo que reducen la cantidad de puertos de conexión necesarios en el microcontrolador.
###### - Tener 256 niveles de brillo configurables.
###### - Permitir cambios de ajuste de color, brillo, estado de encendido, durante el funcionamiento de los mismos.
###### - Permitir combinaciones de leds encendidos y apagados específicas (no predeterminadas de fábrica).
###### - Generar una red de leds de a lo sumo 255 componentes con una sola línea de conexión.
###### - Poder tratar a la tira de leds como un arreglo unidimensional (un vector) dentro el código fuente del programa y acceder a un índice determinado, iterar sobre la estructura, etc.

### Imagen 10 - Neopixel Leds
![](https://lh3.googleusercontent.com/8NfNHMMeo4yR9KEMar_nMayW0d_IudHohePRFC-rDOFRJ9lKIw2bTZHBbwaQRflKYLKZ8r0ulBCIZtmimQeNi9W2kff8jo5mod5mR2N7h0Bzbm-mz7R0KmPQc33x8p4Ao4v-rbp9e6H7f7EXYAjLcWwehBPnxLLrZ148nPDzGZl4RYSCiPsrRVKZMqbvfwUvh3VsSE5Tlqqu7Iu32mKS2OLA28oHya6t8PEnZhdZs19bsqrOQAgUrZZmWLm-Z6dGWN9YOLUVRMP6pzKvpIxdz2_iq7p-k7Sn6TFQfWQahF2UEVrn77agkJd95S2K2aspDdBYjwmrsR7JEcvuWrT6hLgZZWYyyUUyWnu9Eu05tWnZ50T9bgkdpZ2uWhtoPKYRTPnqsVLps4Uulq5SksfI2BABnzWCbS9VmHjl5OWa38ft8Q0vewjzuwT76clOazibIqWcg9z-J1yRRB1L-0nwis-PF-eDZeFd7mIghqamu4aN2p6ZzUcaXC1uNzxOFkLG7Sklu5Tp1Wn9XrRmsf1HLceEdSeaBdObF7kn1PSax7gK2kp_a1jhTVPJtgDzS691GUZ6m4kMNXCNWfvdkv1HdfkRkoPb33DE6fwn3dOm5U6mOwuW53NNCxPvn0VzBahLXSuBjiM035AKs7JApILbAz6nVIlNS1eispcjVToO5XACMMbeFBU2V8qR6qzjR25T8leQk9C02t7Sx141aYABo5s=w452-h602-no?authuser=0)


#### A la ductilidad de configuración de los leds utilizados, hay que sumarle la librería que está disponible para el Ide de Arduino, con la cual establecer configuraciones durante la ejecución del sistema electrónico resulta muy simple, y con solo algunas líneas de código se pudo lograr el algoritmo necesario para acoplar la funcionalidad al montaje del sistema embebido desarrollado.
