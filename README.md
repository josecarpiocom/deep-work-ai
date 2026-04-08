# Deep Work with AI

Una skill para Claude que convierte la IA en un sistema de pensamiento riguroso, no en un atajo.

En lugar de delegar el trabajo intelectual, este framework te obliga a pensar más y mejor: te entrevista, te contradice, te critica y te pule.

## ¿Qué hace?

Te guía por cinco fases de trabajo profundo, adaptables a cualquier dominio:

1. **Extracción** — La IA te entrevista para que articules qué piensas, qué sabes y qué no tienes claro antes de producir nada.
2. **Estructuración** — Propone una estructura y la peleas hasta que encaje con lo que ves en tu cabeza.
3. **Producción iterativa** — Genera contenido bloque a bloque. Tú decides qué se queda, qué se cambia y qué se tira.
4. **Revisión adversarial** — Un panel de críticos ataca tu trabajo desde distintos ángulos. Tú decides qué arreglar y qué defender.
5. **Pulido** — Detecta los "olores" típicos del trabajo generado por IA y los elimina.

## ¿Para qué dominios sirve?

El framework es el mismo. Lo que cambia son los críticos y los checklists de calidad:

- **Escritura** — Hemingway, Hitchcock, detector de voz, lector hostil
- **Estrategia** — Inversor escéptico, competidor, cliente, operador
- **Ingeniería** — Auditor de seguridad, mantenedor, tester de escala
- **Diseño** — Usuario impaciente, edge cases, accesibilidad
- **Educación** — Alumno perdido, experto, aprendiz práctico
- **Investigación** — Metodólogo, crítico de replicación, experto del campo
- **Toma de decisiones** — Abogado del diablo, minimizador de arrepentimiento, voz de stakeholders

## Estructura del repositorio

```
deep-work-ai/
├── SKILL.md                        # Framework principal (cinco fases)
├── references/
│   ├── reviewers.md                # ~30 perfiles de críticos por dominio
│   └── quality-checks.md           # Checklists de control de calidad por dominio
└── deep-work-ai.skill              # Archivo empaquetado listo para instalar
```

## Instalación

### Opción 1: Archivo .skill (la más fácil)
1. Descarga `deep-work-ai.skill`
2. Arrástralo a una conversación de Claude
3. Claude te preguntará si quieres instalarlo

### Opción 2: Manual
1. Clona este repositorio
2. Copia la carpeta `deep-work-ai/` (la que contiene `SKILL.md` y `references/`) a tu directorio de skills de Claude

## Uso

Una vez instalada, simplemente dile a Claude algo como:

- *"Ayúdame a pensar en profundidad sobre [tema]"*
- *"Necesito trabajar una estrategia para [proyecto]"*
- *"Quiero estructurar bien [idea/plan/documento]"*
- *"Vamos a trabajar esto con rigor"*

La skill se activará automáticamente y te guiará fase por fase.

## La filosofía detrás

> Cuando generar se vuelve barato, lo valioso cambia de sitio.
> Ya no está en producir. Está en el juicio, la selección y la capacidad de sostener una idea bajo presión.

Este sistema existe porque la IA tiene dos efectos posibles: atrofiarte o exigirte. La diferencia está en si la usas para evitar la fricción o para crear más fricción útil.

Inspirado por el artículo [Writing With AI is Harder Than You Think](https://every.to/napkin-math/writing-with-ai-is-harder-than-you-think) de Katie Parrott.

## Contribuciones

¿Tienes ideas para nuevos perfiles de críticos o checklists de calidad para dominios que no están cubiertos? Abre un issue o un PR.

## Licencia

MIT
