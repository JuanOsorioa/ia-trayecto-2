# Resumen de funciones y decisiones — Asistente del clan

## 1. Propósito y alcance
El **Asistente del clan** es una interfaz conversacional pensada para responder consultas rápidas (por ejemplo, recomendaciones de locales como Tierra Querida) con un flujo transparente, estados visuales claros y una vía directa de escalamiento humano.

## 2. Uso por varios usuarios
- **Aislamiento por sesión:** el diseño se plantea para que cada persona interactúe con su propio historial de conversación sin compartir respuestas ni estados de otros usuarios en la interfaz.
- **Estados explícitos de conversación:** se contemplan los estados `vacío`, `cargando`, `mensaje de usuario`, `respuesta del asistente` y `error`, de modo que múltiples visitantes entiendan qué está ocurriendo en cada momento.
- **Escalamiento humano:** se incluye el acceso `Hablar con un coach` como alternativa cuando el asistente no resuelve la necesidad o se requiere acompañamiento directo.

## 3. Aviso de uso de IA
- **Transparencia desde el encabezado:** el encabezado muestra de forma visible el aviso de que los mensajes son generados por inteligencia artificial y recomienda verificar la información importante.
- **Trazabilidad en respuestas:** las respuestas del asistente reservan un bloque de `Fuente` para enlazar el origen de la información cuando exista.

## 4. Medidas contra datos inventados (anti-alucinación)
- **Regla de abstención y error controlado:** cuando no hay certeza o no se dispone del dato, el flujo prioriza un mensaje de error/limitación en lugar de completar con suposiciones, ofreciendo contacto o verificación.
- **Restricción por prompt de sistema:** en la integración con el modelo se instruye responder en español, no inventar enlaces, precios ni locales, y remitir a fuentes oficiales o a un coach ante dudas.
- **Verificación humana:** el aviso superior y la cita de fuente actúan como recordatorio de validación antes de tomar decisiones.

## 5. Selección y conexión del modelo (OpenRouter + Lovable)
- **Modelo seleccionado:** `[Escribe aquí el ID exacto del modelo en OpenRouter, p. ej. openrouter/free o el modelo instruct elegido]`.
- **Criterios de elección:** `[Completa brevemente: costo/créditos, latencia, seguimiento de instrucciones en español y ventana de contexto frente a las alternativas comparadas]`.
- **Arquitectura y seguridad:** la interfaz publicada en Lovable consume el modelo a través de OpenRouter manteniendo la API key fuera del repositorio y del `.zip` (mediante variables de entorno/backend o configuración no versionada, con límite de gasto activo en la cuenta).

## 6. Estado del maquetado base
- Archivos incluidos en `maquetado/`: `index.html` y `styel.css` (se conserva el nombre `styel.css` tal como está enlazado en el HTML para evitar rutas rotas).