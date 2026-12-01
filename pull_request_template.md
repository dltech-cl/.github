<!-- Plantilla de PR de la organización (PRO-DEV-001). Aplica a los repos que no tienen una propia.
     Completa cada sección; si no aplica, escribe «No aplica» y por qué. -->

## Qué cambia y por qué


## Tarea
Paperclip: <!-- p. ej. DLTAA-123. Sin tarea, explica el origen del cambio. -->

## Tipo de cambio
- [ ] Estándar (preaprobado y de bajo riesgo: documentación, dependencias menores, contenido)
- [ ] Normal (requiere revisión y aprobación antes de integrar)
- [ ] Urgente (corrige un incidente; se revisa después de integrar y se registra la causa)

## Pruebas realizadas
<!-- Comandos ejecutados y resultado; capturas si cambia la interfaz. «Compila» no es una prueba. -->

## Plan de reversa
<!-- Cómo se deshace: revert del commit, versión anterior del Worker/Pages, migración inversa, etc. -->

## Datos personales y seguridad
- [ ] El cambio **no** incluye datos personales, de clientes ni secretos (claves, tokens, `.env`).
- [ ] Trata datos personales: se describe el dato, la finalidad y la base legal (Ley 19.628 / 21.719).
- [ ] Requiere revisión de seguridad (autenticación, permisos, criptografía, exposición pública, Access, DNS).

## Despliegue
- [ ] No despliega.
- [ ] Despliega desde `main` después de integrar, con el commit registrado (no desde una rama).
