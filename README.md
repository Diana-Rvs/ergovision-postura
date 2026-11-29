# ErgoVision: Detector de Postura Ergonómica en Tiempo Real

Sistema web basado en **Visión Computacional** que evalúa la ergonomía postural de usuarios frente a la computadora mediante la cámara web, detectando inclinación lateral de hombros y encorvamiento cervical en tiempo real.

## Objetivo de Desarrollo Sostenible (ODS) Asociado
Este proyecto está vinculado de manera expresa al **ODS 3: Salud y Bienestar** (*Garantizar una vida sana y promover el bienestar para todos en todas las edades*), aportando a la **Meta 3.4** mediante la prevención temprana de trastornos musculoesqueléticos y fatiga postural en entornos de estudio y trabajo digital.

## Fundamento Técnico
- **Modelo de IA:** MediaPipe Pose (detección de 33 puntos clave anatómicos en tiempo real).
- **Métricas calculadas:**
  1. **Ángulo de inclinación de hombros:** Calculado mediante arcotangente ($\text{atan2}$) entre los puntos clave `11` y `12`.
  2. **Relación cervical-hombros:** Proporción normalizada entre la altura de la nariz (`0`) y el eje medio de los hombros para detectar adelantamiento o caída de cabeza sin importar la distancia a la cámara.
