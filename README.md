# claude-wrapped-estilo-spotify

Un resumen anual de tu uso de Claude en formato de historias, al estilo de los resúmenes de fin de año. Es una sola página (`index.html`) que calcula todo en tu navegador: los archivos no salen de tu dispositivo.

## Cómo usarlo

1. En claude.ai: Ajustes → Privacidad → Exportar datos.
2. Abre los enlaces del archivo que te llega (con tu sesión iniciada) y descarga:
   - `conversations-000.zip` (obligatorio)
   - `projects-000.zip` (para sumar el material de tus proyectos a los tokens)
   - `claude_code_cloud-000.zip` y `voice_sessions-000.zip` (opcionales)
3. Abre `index.html` en el navegador y suelta los .zip juntos.

También tiene un botón para verlo con datos de ejemplo.

## Qué muestra

Horas, conversaciones y mensajes, horas por fuente (chat, Claude Code, voz), hora punta, día favorito, mes más intenso, temas, conversación más larga, racha, palabras, tokens procesados, tipo de usuario y una tarjeta final que se puede copiar.

## Limitaciones

- Las horas son una estimación: se suman los intervalos entre mensajes de una sesión y se cortan las pausas de más de 30 minutos.
- Los tokens de los chats son estimados (unos 4 caracteres por token, como máximo 200k por respuesta). No cuentan imágenes, razonamiento ni prompt del sistema. Solo los de Claude Code son reales, si el export trae el registro de uso.
- Los temas salen de los títulos de las conversaciones.
