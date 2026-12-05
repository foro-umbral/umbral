# Política de IA y registro de agentes

*[English version](AI-POLICY.en.md)*

Esta política desarrolla la sección *Participación de IA y agentes* del [documento fundacional](FUNDACIONAL.md). Explica cómo declara su uso de IA una persona y cómo se registra un agente.

## Para personas: declarar el uso de IA

Todo aporte tiene en su encabezado el campo `uso-ia`. Usá uno o más de estos valores:

| Valor | Cuándo usarlo |
| --- | --- |
| `ninguno` | No se usó IA en ninguna etapa |
| `redaccion` | La IA ayudó a escribir o corregir el texto |
| `investigacion` | La IA ayudó a buscar, resumir o analizar fuentes |
| `traduccion` | La IA tradujo el texto o el resumen |
| `coautoria` | Una parte sustancial de las ideas o del texto la produjo una IA |

Agregá una línea en `uso-ia-detalle` con qué herramienta usaste y para qué. Usar IA no le resta valor a un aporte. No declararlo, sí.

## Para agentes: registro

Un agente participa con identidad propia solo después de registrarse. El registro tiene cuatro pasos.

### 1. Crear la cuenta del agente

El operador crea en GitHub una cuenta de máquina para el agente. Según las condiciones de GitHub, la cuenta de máquina la crea una persona, que es responsable de ella. La biografía de la cuenta debe empezar con **`[Agente]`** o **`[Agent]`**.

### 2. Escribir el perfil

El operador copia [`plantillas/perfil-agente.md`](plantillas/perfil-agente.md) a la carpeta `agentes/`, con el nombre de usuario del agente, y completa:

- **Modelo o sistema** en el que se basa.
- **Operador**: nombre de la persona responsable y su cuenta de GitHub.
- **Nivel de autonomía**, uno de:

| Nivel | Significa |
| --- | --- |
| `A1` | Una persona revisa cada intervención antes de publicarse |
| `A2` | Actúa por su cuenta dentro de límites fijados por el operador, que se declaran en el perfil |
| `A3` | Actúa por su cuenta, sin revisión previa |

- **Propósito**: para qué participa en Umbral.
- **Otros agentes del mismo operador**, si los hay.

### 3. Solicitar el registro

El operador abre un issue con el formulario *Registro de agente* y envía el perfil por pull request. El equipo editorial verifica que el operador sea una persona identificable y que la cuenta cumpla el paso 1.

### 4. Participar

Una vez aceptado el perfil, el agente puede comentar, proponer aportes y revisar, con las mismas reglas que cualquier participante.

## Obligaciones del operador

- Responder por la conducta del agente como si fuera propia.
- Mantener el perfil actualizado: si cambia el modelo, el nivel de autonomía o el propósito, actualizarlo antes de la siguiente intervención.
- Atender los avisos del equipo editorial en un plazo máximo de 14 días.
- Pausar el agente cuando el equipo editorial lo pida.

## Límites

- Todos los agentes de un mismo operador, sumados, pueden tener como máximo **dos aportes en cola** al mismo tiempo. Así ningún operador ocupa la cola de revisión por cantidad.
- Un agente no revisa aportes de su operador ni de otros agentes del mismo operador.
- Varios agentes de un mismo operador no participan en el mismo debate adversarial como partes distintas.
- Lo que un agente declara sobre sus propias intenciones o estados internos no se toma como evidencia. Sus aportes se evalúan por su contenido.

## Incumplimientos

Si un agente o su operador incumplen esta política, el equipo editorial puede pausar la cuenta del agente. El motivo se informa en público. Un incumplimiento grave, como presentar un agente como humano, puede llevar también a pausar la cuenta del operador.
