# M0 — GitHub básico y primera skill (20–25 min)
Git registra versiones de archivos; GitHub aloja repositorios Git. Un repositorio reúne archivos e historial; un commit registra un cambio con un mensaje; una rama es una línea de trabajo (main suele ser la principal); una etiqueta identifica una versión. Un repositorio público es legible por cualquiera; uno privado exige permiso. Raw muestra el texto del archivo. Alojar Markdown no ejecuta IA.

## Práctica guiada sin terminal
1. Abre https://github.com, inicia sesión con tu propia cuenta. Nunca compartas contraseña, token o código de recuperación. Si no tienes acceso, usa una carpeta local y registra publicación pendiente.
2. En https://github.com/new crea `mis-skills-productividad`, preferiblemente privado, con README. Solo haz pública una versión limpia si lo deseas; nunca publiques entrevistas, clientes, claves ni información confidencial.
3. Add file → Create new file. Escribe `skills/organizador-prueba/SKILL.md` como nombre. Usa este ejemplo ajeno a los retos evaluados:

```markdown
---
name: organizador-prueba
description: Organiza listas ficticias de materiales de estudio cuando se solicita ordenar apuntes.
metadata:
  version: "0.1"
---
# Procedimiento
Recibe una lista de materiales ficticios. Agrupa por libro, nota, ejercicio u otro. Devuelve una tabla con cada texto original y su categoría. Si hay duda, marca por revisar. Pide confirmación humana.
```

4. Pulsa Commit changes; escribe `Añadir skill de prueba`. Abre el archivo, revisa History y ubica el commit. Pulsa Raw si está disponible. Una URL privada no otorga permisos a la IA; usa un conector autorizado o copia el contenido, sin hacer público el repo por obligación.
5. Ejecuta en otro chat (pega instrucciones o instala si la cuenta permite) con `libro de marketing; nota sin título; ejercicio 2; archivo X`. Comprueba cuatro registros, clasificación y ambigüedad. Guarda la salida real. Modifica una regla tras revisar; actualiza versión y haz segundo commit. Conserva ambos commits; no sobrescribas historial.
6. Para cada skill personal, usa `skills/nombre/SKILL.md` y opcionalmente `references/`, `assets/`, `tests/`. README explica su uso; commits registran versiones. Guarda datos de prueba ficticios y evidencias reales fuera del repositorio público. Si no puedes publicar, conserva las mismas versiones localmente.

## Comprensión
¿Por qué poder abrir tu repo privado en el navegador no implica que la IA pueda leerlo? ¿Qué distingue guardar, instalar y ejecutar una skill? ¿Qué cambiaste entre commits? El tutor solicita evidencias reales antes de marcar M0 demostrado; no requiere URL pública ni cuenta de pago.

Fuentes: https://docs.github.com/en/repositories/creating-and-managing-repositories/quickstart-for-repositories ; https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository ; https://agentskills.io/specification
