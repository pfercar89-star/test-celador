# Hoja de ruta: de app gratis a app de pago

Plan acordado el 9/12/2026 para cuando se decida cobrar por Xiro Celador (marca Xiro Dixital).
Ahora la app es gratis y está publicada con GitHub Pages desde un repositorio público.
**No se empieza ninguna fase sin el «vale» del dueño.**

## Dónde estamos (9/12/2026)

- **Fase actual:** ninguna empezada. La app es gratis y se usa para estudiar.
- **Siguiente paso:** fase 0 (probar con compañeros y compañeras).
- **Decidido:** empezar cobrando con bonos prepago por días (transferencia o Bizum) y códigos de un solo uso;
  pasarela de pago solo si se superan unos 30–50 clientes. El repositorio pasa a privado en la fase 1, no antes.
- **Pendiente en la app (no depende de cobrar):** cuando salga la plantilla definitiva del examen de celador del
  Sergas del 14/11/2026, añadir ese examen junto con el de INGESA 2026 y la Ley 3/2026 de salud de Galicia.
  La revisión mensual avisa.

## Lo que ya está claro

- **El contenido es propio.** Las preguntas y el temario se hicieron a partir de exámenes oficiales y de las
  leyes, sin material de academias. Las explicaciones y los puntos conflictivos también son propios. Los exámenes
  oficiales son documentos públicos.
- **Guardar pruebas de autoría:** los archivos originales, los PDF de leyes y exámenes usados, y el historial de
  GitHub, que guarda la fecha de cada cambio.
- **Hoy, con el repositorio público,** cualquiera puede ver y copiar el código y las preguntas, pero nadie puede
  cambiar la app. Sin licencia, legalmente todos los derechos son del autor.

## Fase 0 · Probar antes de gastar (gratis)

1. Dar el enlace gratis a 5–10 compañeros o compañeras de oposición durante un mes.
2. Que manden sus notas con errores (botón «📝 Añadir nota» → «Copiar mis notas») y corregirlos.
3. Preguntarles si pagarían y cuánto.
4. Ir a una gestoría: alta de autónomo (tarifa plana, comprobar la cifra del año), IVA e IRPF.

**Seguir solo si la respuesta es buena.**

## Fase 1 · Repositorio privado y dirección nueva (gratis)

1. Guardar una copia de seguridad del progreso en la app actual.
2. Publicar la app en **Cloudflare Pages** (gratis y funciona con repositorios privados). Dirección prevista:
   `xiro-celador.pages.dev`, o un dominio propio.
3. Abrir la dirección nueva y recuperar la copia de seguridad: el progreso se guarda por dirección web, así que
   no pasa solo.
4. Poner el repositorio en privado. La dirección vieja de GitHub Pages deja de funcionar.

Alternativa: GitHub Pro (unos 4 $/mes), que mantiene la dirección actual.

## Fase 2 · Cuentas y preguntas protegidas

- Cuentas de usuario (correo y contraseña) con **Supabase**, que ya se usa en Xiro Flota.
- Las preguntas, el temario y los puntos conflictivos pasan a la base de datos. Solo los ve quien tiene acceso.
  Ahora el archivo `preguntas.js` se descarga entero al abrir la web, así que hoy no están protegidas.
- El progreso, el repaso y las notas se guardan en la nube, para no perderlos al cambiar de móvil.
- Pasar el progreso guardado en el navegador a la cuenta la primera vez que se entra.

## Fase 3 · Cobro

**Para empezar (pocos clientes): cobro manual, sin pasarela.**
- Transferencia mensual, o Bizum para comercios del banco: el Bizum de particular no está pensado para cobrar a
  clientes. Otra opción es la domiciliación (recibo SEPA), con autorización firmada y comisión del banco por recibo.
- Sin comisiones, pero todo es a mano: comprobar los pagos, hacer una factura por cada uno y declarar el IVA cada
  trimestre (modelo 303, normalmente con la gestoría). Con transferencia, más gente se olvida de pagar.
- **Acceso por días (bono prepago), elegido el 9/12/2026:** se paga por adelantado y se dan días. Ejemplo: 3 € = 30
  días, 6 € = 60 días. Idea de precios: 30 días 4 €, 90 días 10 €, «hasta el examen» 25 €. Se decide tras la fase 0.
  - Pantalla solo para el dueño con botones «+30 días», «+60 días»… por usuario.
  - Mejor aún, **códigos de un solo uso** (p. ej. `XC30-7K2P`): el dueño los genera, los manda por WhatsApp al
    cobrar y el usuario los canjea en la app.
  - La app muestra hasta cuándo dura el acceso, avisa unos días antes y bloquea la parte de pago al caducar. No hay
    que perseguir a nadie: solo comprobar que el pago llegó antes de dar los días o el código.

**Al crecer (a partir de unos 30–50 clientes): pasarela de pago.**
- Plataforma recomendada: **Lemon Squeezy** o **Paddle**. Hacen de vendedor oficial, gestionan el IVA de cada
  venta y emiten las facturas al cliente. Comisión de alrededor del 5 % más unos céntimos por venta (comprobar
  la tarifa actual). Stripe es más barato, pero el IVA y las facturas serían cosa nuestra.
- Precio orientativo (comparar antes con la competencia): 5–9 €/mes, o un pago único por convocatoria de
  25–40 €. Referencia: PreparaOposiciones, 6,66–12,90 €/mes.
- Una parte gratis para probar, por ejemplo un tema o 50 preguntas, y el resto de pago.

## Fase 4 · Textos legales (antes de cobrar el primer euro)

- Aviso legal (LSSI), política de privacidad (RGPD), condiciones de uso y de venta, y política de cookies si
  se usan.
- Aviso claro: la app no garantiza aprobar y puede contener errores. Hay que corregirlos en cuanto se avisen.
- Aviso de derechos: «© Xiro Dixital. Todos los derechos reservados».
- Recomendado: consulta a un abogado o a la gestoría sobre estos textos y sobre el uso de exámenes oficiales.
- Opcional: registrar la marca en la OEPM.

## Lo que hace única a la app (para venderla)

- Hecha solo para el celador del Sergas, con explicaciones sencillas.
- Puntos conflictivos con sus fuentes oficiales.
- Exámenes oficiales de varios servicios de salud, sin las preguntas propias de cada comunidad.
- Repaso espaciado de fallos, «Mi progreso», notas por pregunta y revisión mensual de cambios en las leyes.
- Mercado: unas 7.800 personas se presentaron al examen de celador del Sergas de 2026.
