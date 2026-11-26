# Neutralización de Objetivos Hostiles por Reconocimiento de Armas de Fuego y Fusión Sensorial en el Borde

**Área:** Visión por Computador, Inteligencia Artificial Aplicada, Redes de Sensores Desplegables y Seguridad Defensiva  
**Estado:** Propuesta Técnica y Protocolo de Investigación Aplicada (Fase de Diseño y Validación Experimental)

---

## 1. Resumen Ejecutivo y Delimitación Operativa

Este repositorio documenta la propuesta técnica, la arquitectura modular y el protocolo de pruebas para un sistema automatizado de visión por computador orientado a la detección en tiempo real de armas de fuego y la activación controlada de alertas tempranas o medidas de contención en entornos críticos.

### Definición Operativa de "Neutralización"
Para evitar ambigüedades técnicas, éticas o legales, **neutralización** se define estrictamente como:

> *La interrupción, disuasión o limitación oportuna de la capacidad de un agresor para ejecutar una acción hostil armada, mediante mecanismos controlados de alerta temprana, aislamiento perimetral o contención no letal supervisada, protegiendo la integridad de terceros y evitando falsos positivos.*

El sistema **no** contempla acciones letales autónomas; su función es aportar detección temprana, corroboración multisensorial y trazabilidad previa a la decisión humana.

---

## 2. Justificación, Estado del Arte y Alcance Metodológico

* **Problema:** La videovigilancia tradicional depende de supervisión humana continua, expuesta a fatiga, latencia y errores bajo presión.
* **Respaldo previo:** La detección de objetos en tiempo real con redes neuronales convolucionales (como la familia YOLO) y procesamiento en el borde (*Edge Computing*) cuenta con antecedentes amplios en seguridad perimetral, visión industrial y sistemas críticos.
* **Validez y límites de los datos iniciales:** Las observaciones, métricas objetivo y simulaciones iniciales se apoyan en **datasets públicos en internet** y literatura técnica existente. Esto aporta una línea base reproducible para evaluar algoritmos y arquitectura, pero **no sustituye** las pruebas físicas en entornos controlados ni las validaciones de campo.

---

## 3. Objetivos

### Objetivo General
Desarrollar y validar un prototipo de software y hardware integrado capaz de detectar armas de fuego en video en vivo con precisión objetivo **$>95\%\text{ mAP}_{50}$**, corroborar señales auxiliares y emitir respuestas de control supervisadas.

### Objetivos Específicos
1. Entrenar y optimizar un modelo de detección de objetos para ejecución en *Edge Computing*.
2. Mantener una latencia de inferencia **$<30\text{ ms}$ por fotograma** ($\text{FPS} \ge 30$).
3. Implementar comunicaciones cifradas para alertas prioritarias y comandos de contención.
4. Diseñar y probar en banco experimental un módulo de nodos sensores desplegables y mecanismos de contención acotada.

---

## 4. Arquitectura Tecnológica

### 4.1. Núcleo Base Operativo (Core)

| Módulo | Tecnología Principal | Función |
| :--- | :--- | :--- |
| **Adquisición** | RTSP / Cámaras IP HD | Recepción y decodificación de flujos de video multicanal en tiempo real. |
| **Inferencia** | PyTorch / YOLOv8 Custom | Detección y clasificación de patrones geométricos de armas cortas y largas en el borde. |
| **Respuesta** | API REST / MQTT / Relés de Control | Emisión de alertas críticas, bloqueo de accesos y activación de protocolos físicos o de software. |

### 4.2. Módulo Experimental de I+D (Sujeto a Validación Controlada)

* **Nodos Sensores Desplegables ("Boyas de Datos") + Dron:** Despliegue puntual de micro-nodos pasivos de bajo peso y frenado controlado (carcasa absorbente y retransmisión de datos) para mejorar cercanía de lectura y enlace de red en la zona de incidencia. A diferencia de cargas explosivas o munición, son dispositivos pasivos de **solo lectura y telemetría**, sin cargas energéticas ni dispersión indiscriminada. El alcance acústico/aéreo y la lectura de materiales se tratan como variables experimentales a medir en prueba.
* **Hipótesis de Contención / Actuación Física Acotada:** Evaluación en laboratorio (sin sujetos humanos ni entornos abiertos) sobre acoplamiento o pulsos disuasorios dirigidos, verificando impedancia, dispersión y seguridad eléctrica para no afectar a personas no involucradas.

---

## 5. Áreas de Especialización y Pruebas Más Allá de la Simulación

Para pasar de simulaciones con datos públicos a evidencia física verificable, se requieren pruebas coordinadas en:

* **Visión por Computador e IA:** Pruebas en escenarios físicos con réplicas inertes, oclusiones, cambios de iluminación y reducción de falsos positivos.
* **Sistemas Embebidos y *Edge Computing*:** Pruebas de estrés continuo midiendo latencia ($<30\text{ ms}$), $\text{FPS} \ge 30$, consumo y estabilidad térmica.
* **Redes y Telecomunicaciones:** Pruebas de latencia, pérdida de paquetes y resiliencia de enlaces RTSP, MQTT y nodos desplegables.
* **Ingeniería Mecánica / Robótica:** Pruebas de caída controlada, energía de impacto, resistencia de carcasa y enlace post-despliegue.
* **Ingeniería Eléctrica y Bioingeniería:** Pruebas en banco aislado con maniquíes instrumentados (*phantoms*) para medir campos, corrientes y dispersión.
* **Factores Humanos (*Human-in-the-Loop*):** Simulacros con operadores para medir tiempos de respuesta y tasas de error bajo presión.

---

## 6. Consideraciones Éticas, Seguridad y Gobernanza

* **Validación Humana Obligatoria (*Human-in-the-Loop*):** Ninguna respuesta física o crítica se ejecuta de forma autónoma sin confirmación de un operador autorizado, reduciendo el impacto de falsos positivos.
* **Controles de Gobernanza Rigurosos:** Delimitación estricta de entornos autorizados, políticas de acceso, supervisión normativa y responsabilidades claras.
* **Cifrado de Extremo a Extremo (E2EE):** Protección criptográfica de video, telemetría y comandos de control (TLS / autenticación mutua).
* **Bitácoras de Auditoría Inmutables:** Registro íntegro y verificable de detecciones, confianza del modelo, validaciones humanas y acciones ejecutadas.
* **Comportamiento *Fail-Safe*:** Ante fallos de red, energía o hardware, el sistema pasa a estado seguro sin activar respuestas por defecto.

---

## 7. Viabilidad y Conclusiones

* **Viabilidad Técnica:** **Alta** para el núcleo de visión en el borde y alertas cifradas con hardware adecuado y buen entrenamiento; **media/experimental** para nodos sensores desplegables pasivos; **condicionada a I+D y pruebas de laboratorio** para lectura remota compleja de materiales y actuación eléctrica acotada.
* **Viabilidad Operativa y Ética:** Viable como sistema de apoyo a la decisión, alerta temprana y contención supervisada en entornos controlados, siempre que se mantengan la validación humana, la trazabilidad y la protección de terceros.
* **Conclusión:** El proyecto es viable de forma incremental: consolidar primero el *pipeline* de detección y comunicaciones seguras sobre bases públicas y avanzar después hacia pruebas físicas controladas por módulo.
