# Publicar la tienda y mantenerla

Esta guía es para quien administra la infraestructura. Camila no la necesita:
ella solo usa el panel, y eso está explicado en [USAR-EL-PANEL.md](USAR-EL-PANEL.md).

---

## Dónde está todo, hoy

| Qué | Dónde |
|---|---|
| Tienda | <https://lume-beauty.pages.dev> |
| Panel | <https://lume-beauty.pages.dev/admin> |
| Cuenta de Cloudflare | licenciaturaiatp@gmail.com |
| Proyecto Pages | `lume-beauty` |
| Base D1 | `lume-beauty` — id `f60c52b8-9b51-4cab-808a-a0c2e88f6f12` |
| Fotos de productos | KV `lume-fotos` — id `7ba834bfc81d4dfda10e443a364d2097` |
| Tienda vieja en Render | <https://lume-beauty-tienda-web.onrender.com> — **en pie y desactualizada** |

El dominio propio todavía **no** apunta acá. Hasta que apunte, la dirección
que usa Camila es la de `pages.dev`.

Los pasos 1 y 2 de abajo ya están hechos. Quedan como referencia para rehacer
todo desde cero, o para montar una copia de prueba.

---

## Antes de empezar

Hace falta una cuenta gratuita de Cloudflare. **No la puedo crear yo:** necesita
un correo y una verificación que solo puede hacer una persona.

1. Entrar a <https://dash.cloudflare.com/sign-up> y crear la cuenta.
2. Confirmar el correo.

Con eso alcanza para todo lo que sigue, salvo las fotos. Ver más abajo.

---

## 1. Crear la base de datos

```bash
npx wrangler login                       # abre el navegador una sola vez
npx wrangler d1 create lume-beauty
```

El comando devuelve un `database_id`. **Copiarlo y pegarlo en `wrangler.toml`**,
reemplazando `PENDIENTE-PEGAR-EL-ID-QUE-DA-CLOUDFLARE`.

Después, cargar la estructura y el catálogo:

```bash
python -I scripts/migrar.py                                        # genera db/seed.sql
npx wrangler d1 execute lume-beauty --remote --file=db/schema.sql
npx wrangler d1 execute lume-beauty --remote --file=db/seed.sql
```

Comprobar que entró bien:

```bash
npx wrangler d1 execute lume-beauty --remote \
  --command "SELECT COUNT(*) AS productos FROM product"
```

Tienen que dar 20 productos.

---

## 2. Crear la cuenta de Camila

```bash
node scripts/crear-admin.mjs camila@sucorreo.com "Camila"
```

Pide la contraseña dos veces, sin mostrarla, y escribe `db/admin.sql`.

El comando imprime **un código de recuperación**. Aparece una sola vez: en la
base queda nada más que su resumen, así que no se puede volver a consultar.
Dárselo a Camila y que lo guarde donde guarda las cosas importantes. Es lo único
que le permite recuperar la contraseña sin ayuda.

```bash
npx wrangler d1 execute lume-beauty --remote --file=db/admin.sql
rm db/admin.sql          # contiene el resumen de una contraseña real
```

---

## 3. Las fotos

Las fotos que sube Camila van a **Workers KV**, no a R2.

R2 es el lugar más apropiado para archivos, pero hay que habilitarlo a mano
desde el panel de Cloudflare y puede pedir un medio de pago. Eso convierte una
tarea de Camila en un trámite de otra persona, que es justo lo que este panel
existe para evitar. KV viene encendido con el plan gratuito: no hay que
activar nada.

Para el catálogo alcanza de sobra: 1 GB de espacio, valores de hasta 25 MB
— el panel corta en 6 MB por foto — y las lecturas se cachean en el borde con
`immutable`, así que una foto muy vista casi no consume cuota.

```bash
npx wrangler kv namespace create lume-fotos     # ya hecho
```

**Si algún día conviene pasar a R2** — muchas fotos, o muy pesadas — se
habilita R2 en el panel, se crea el depósito y se descomentan las tres líneas
de `[[r2_buckets]]` en `wrangler.toml`. `functions/_lib/fotos.js` lo empieza a
usar solo, y las fotos viejas siguen saliendo de KV porque busca en los dos
lados. No hay que migrar nada ni romper ningún enlace.

**No usar la base de datos para guardar fotos.** D1 está pensado para datos
chicos: las imágenes la vuelven lenta y pesada de copiar.

### Lo que todavía no hace

Borrar un producto **no borra su foto**. Queda ocupando lugar sin que nadie la
use. Con 1 GB y fotos de 60 KB hacen falta unas 16.000 fotos huérfanas para
que importe, así que no corre apuro, pero conviene saberlo. Para ver qué hay
guardado:

```bash
npx wrangler kv key list --namespace-id 7ba834bfc81d4dfda10e443a364d2097 --remote
```

---

## 4. Publicar

```bash
node tests/correr.mjs                                   # todas en verde
npx wrangler pages deploy --project-name lume-beauty --branch main
```

**`--branch main` no es opcional.** Sin eso, wrangler usa el nombre de la rama
de git en la que estés, y cualquier nombre que no sea `main` publica una
*vista previa* en una dirección aparte en lugar de actualizar la tienda. Es un
error silencioso: el despliegue dice «Success» y la tienda sigue igual.

Cada despliegue imprime dos direcciones: una con un prefijo único, que es esa
versión sola y queda guardada para siempre, y <https://lume-beauty.pages.dev>,
que es la que ve la gente.

### Conectar el dominio

Si hay un dominio propio, se conecta desde el panel de Cloudflare, en
**Workers & Pages → lume-beauty → Custom domains**. HTTPS se configura solo.

### De dónde saca el catálogo la vitrina

La tienda pide `/api/catalog`, que lee la base. Eso es lo que hace que los
cambios del panel se vean al instante, sin publicar de nuevo.

`data/catalog.json` sigue en el repositorio como respaldo, pero **solo se usa
cuando la API no existe** — una copia estática del sitio, o el archivo abierto
a mano. Si la API existe y falla, la tienda muestra un aviso de que no pudo
cargar, y no cae al archivo: un catálogo viejo mostraría precios que ya no son
los que puso Camila, y es peor vender a un precio equivocado que avisar que la
tienda no carga.

Consecuencia práctica: `data/catalog.json` queda congelado en el estado que
tenía al migrar. No hay que mantenerlo al día ni editarlo a mano. La base es
la fuente de verdad.

### La tienda vieja sigue en pie, y eso ya hizo daño

El sitio de Render no se tocó para poder volver atrás si algo salía mal. El
costo de dejarlo encendido aparecio el 5 de diciembre de 2026: Camila cargó
dieciséis productos, los vio en su panel, abrió **esa** dirección y no vio
ninguno. No podía verlos: Render sirve `data/catalog.json`, que quedó
congelado en veinte productos y en los precios de la mudanza.

Las dos portadas muestran once productos y se parecen muchisimo, así que a
simple vista no se distingue cuál es cuál. La señal más rápida: si en la
portada aparece **Pure Seduction** o **Bio-Collagen Real Deep Mask**, es la
vieja — los dos están borrados desde hace semanas.

Dos cosas atacan el problema:

1. **La copia avisa.** Desde este commit, si la vitrina no encuentra
   `/api/catalog` y está servida desde un servidor, no muestra el catálogo
   viejo: dice que la dirección quedó vieja y manda a la de verdad. Abierta
   a mano desde el disco sigue funcionando como antes. **Esto recién tiene
   efecto en Render cuando `main` se actualice**, porque Render publica
   `main` y `main` todavía tiene el código anterior.
2. **`render.yaml` ya trae la redirección** de `/*` a la tienda nueva. Si el
   servicio se creó desde el panel de Render y no desde este blueprint, hay
   que copiarla a mano en *Redirects/Rewrites*.

Lo definitivo es apagar Render o redirigirlo, y apuntar ahí el enlace de
Instagram. Mientras haya dos direcciones vivas, esto vuelve a pasar.

---

## 5. Copias de seguridad

**Hacer una antes de cualquier cambio importante.**

```bash
npx wrangler d1 export lume-beauty --remote --output=respaldos/$(date +%F).sql
```

Conviene guardar esos archivos fuera de la computadora: un disco externa, o un
repositorio privado aparte. Una copia que vive en el mismo lugar que el original
no es una copia.

Cloudflare además guarda puntos de restauración automáticos de D1 durante los
últimos días, pero no conviene depender solo de eso.

### Restaurar

```bash
npx wrangler d1 execute lume-beauty --remote --file=respaldos/2026-11-08.sql
```

Si la base quedó inconsistente, es más seguro crear una base nueva, cargarle el
respaldo, cambiar el `database_id` en `wrangler.toml` y volver a publicar. Así
la base rota queda intacta por si hay que mirarla.

---

## 6. Volver a una versión anterior

**La página:** en Cloudflare, **Workers & Pages → lume-beauty → Deployments**,
cada publicación tiene un botón *Rollback*. Es inmediato y no toca la base.

**El código:**

```bash
git log --oneline            # buscar el commit que funcionaba
git revert <commit>          # revertir sin borrar historia
npx wrangler pages deploy
```

**Los datos:** restaurar desde un respaldo, como arriba.

Son tres cosas independientes a propósito: volver atrás la página no deshace un
cambio de precios, y restaurar la base no deshace un cambio de código.

---

## 7. Si Camila pierde la contraseña

Con el código de recuperación lo resuelve sola desde la pantalla de ingreso.

Si también perdió el código:

```bash
node scripts/crear-admin.mjs camila@sucorreo.com "Camila"
npx wrangler d1 execute lume-beauty --remote --file=db/admin.sql
rm db/admin.sql
```

Eso le pone una contraseña nueva, genera un código nuevo y cierra todas las
sesiones abiertas.

---

## 8. Qué vigilar

Los límites gratuitos de Cloudflare son holgados para esta tienda, pero conviene
saber cuáles son:

| | Límite gratuito | Uso esperado |
|---|---|---|
| Pedidos a la API | 100.000 por día | Muy lejos del límite |
| Escrituras en la base | 100.000 por día | Decenas por día |
| Lecturas en la base | 5.000.000 por día | Muy lejos del límite |
| Fotos guardadas (KV) | 1 GB | Unos pocos MB |
| Fotos subidas (KV) | 1.000 por día | Unas pocas por semana |
| Fotos vistas (KV) | 100.000 por día | Mucho menos: se cachean en el borde |

Si se superan, Cloudflare devuelve errores hasta la medianoche UTC; no cobra sin
aviso. Se ve en **Workers & Pages → lume-beauty → Metrics**.
