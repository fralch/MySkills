# MySkills

Repositorio de skills personalizados para agentes de IA.

## Descripción

Colección de habilidades especializadas que dotan al agente de instrucciones específicas para asistir en distintas tareas de desarrollo.

## Skills Disponibles

### expo-local-build

**Compilación local de APKs para Expo (Windows)**

Skill especializado que asiste al agente en la compilación local de archivos APK/AAB para proyectos React Native Expo, sin depender de EAS Build en la nube.

**Cuándo se activa:**
- El usuario pregunta cómo compilar su app de Expo en local
- El usuario quiere generar un `.apk` o `.aab`
- Errores relacionados con `JAVA_HOME`, `ANDROID_HOME` o SDK
- Fallos en el `prebuild` de Expo

**Incluye:**
- Verificación del entorno (Node.js, JDK 17, Android SDK)
- Configuración de variables de entorno en PowerShell
- Comandos para prebuild y compilación con Gradle
- Guía de resolución de problemas comunes

## Agregar un nuevo skill

Los skills se definen en archivos `.md` con formato YAML frontmatter:

```yaml
---
name: "nombre-del-skill"
description: "Descripción breve de qué hace el skill"
---
```

## Uso

El agente de IA carga estos skills automáticamente según la tarea a realizar.