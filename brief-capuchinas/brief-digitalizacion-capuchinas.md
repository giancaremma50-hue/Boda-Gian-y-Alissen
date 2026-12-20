# Encargo: digitalizar el Monumento Las Capuchinas y la mesa de la boda

**Para:** una IA o persona experta en 3D, render o imagen generada.
**De parte de:** Gian & Alissen · boda el 12 de febrero de 2027 · Antigua Guatemala.
**Uso final:** una página web en el celular. Los invitados escanean un QR en la entrada, buscan su nombre y la cámara "vuela" desde la entrada hasta una vista aérea del salón, donde se ilumina su mesa y su silla.

Este encargo solo pide el lugar y la mesa. La página, el buscador y la animación ya existen y los integra otra persona. Por eso los formatos de la sección 5 son obligatorios: si llegan de otra forma, no se pueden usar.

---

## 1. Qué hace falta

| # | Entregable | Prioridad |
|---|---|---|
| A | **Modelo 3D del salón vacío, sin mesas** (opción recomendada) **o** una imagen aérea cenital del salón vacío | Obligatorio |
| B | **Mesa de la boda**, rectangular y redonda, con sus 8 sillas, como modelo 3D o como imágenes cenitales con fondo transparente | Obligatorio |
| C | Una vista en perspectiva desde la entrada mirando al altar, con el salón vacío | Obligatorio si se entrega imagen; no hace falta si se entrega el 3D |
| D | Video vertical del "vuelo": desde la entrada hasta la vista aérea completa | Opcional |

**Importante:** el salón se entrega **sin mesas**. Las mesas se colocan después por código, porque la distribución todavía puede cambiar y hay que poder moverlas sin volver a renderizar.

---

## 2. El lugar (referencias)

**Nombre:** Monumento Las Capuchinas (iglesia del antiguo convento de las Capuchinas), Antigua Guatemala. Es la nave de una iglesia colonial del siglo XVIII en ruinas, restaurada como espacio para eventos.

**Fotos de referencia** (carpeta `fotos/`, el número es el inicio del nombre del archivo):
1. Vista desde el coro hacia el altar, con eventos y mesas de mantel negro y flores (la que más se parece al montaje de la boda).
2. Vista desde el coro con el salón vacío y la tarima del altar.
3. Vista desde el coro, salón vacío, con luz cálida.
4. Vista a nivel de piso desde la entrada hacia el altar.
5. Vista desde el altar hacia la entrada: portón de madera y balcón del coro.
6. Vista lateral desde arriba, con los nichos y las bancas.
7. Montaje de otro evento con mesas rectangulares de mantel blanco (solo como referencia de acomodo y escala).

**Lo que tiene que verse igual que en las fotos:**
- **Planta:** una sola nave larga y rectangular. El altar queda en un extremo y la entrada, con el coro elevado encima, en el otro.
- **Muros:** cantera y repello de cal, desgastados, en tonos hueso, arena y gris cálido. Tienen manchas, grietas y partes donde se ve el ladrillo. Llevan cornisas molduradas a media altura.
- **Pilastras:** estriadas y de cantera, entre cada nicho.
- **Nichos laterales:** arcos de medio punto en ambos muros, de poca profundidad, cada uno con una **banca de madera** empotrada. Cuéntenlos en las fotos y respeten esa cantidad.
- **Bóvedas y domos:** arcos torales de ladrillo y bóvedas en parte abiertas, cubiertas con una **estructura metálica y vidrio** (tragaluces). Desde arriba, esa luz cae sobre el piso en "charcos" de luz.
- **Piso:** **barro cocido**, ladrillo rojizo en patrón de petatillo o hileras, con desgaste y variación de tono.
- **Altar:** al fondo hay una **tarima** baja de color oscuro (gris verdoso) y dos puertas de madera oscura en el muro del fondo.
- **Entrada:** un portón de madera doble bajo el **balcón del coro**, que tiene un barandal.

**Medidas:** no tenemos medidas oficiales. Estímenlas a partir de las fotos; la proporción de la nave se ve de alrededor de **1 de ancho por 3 a 3.5 de largo**. Si el lugar o el planner nos dan medidas reales, se las pasamos.

---

## 3. La mesa de la boda

> **Esta sección la llenan los novios** antes de mandar el encargo. Las líneas en blanco son para completar.

- **Formas:** rectangular para 8 personas (3 sillas por lado largo y 1 en cada cabecera) y redonda para 8 personas.
- **Medidas de la mesa rectangular:** ______ (por ejemplo 2.40 × 0.90 m)
- **Diámetro de la mesa redonda:** ______ (por ejemplo 1.50 m)
- **Mantel (color, tela, caída):** ______
- **Camino de mesa:** ______
- **Centro de mesa (flores, colores, altura, velas):** ______
- **Platos base, cubiertos, copas:** ______
- **Servilleta y cómo va doblada:** ______
- **Sillas (modelo, color, cojín):** ______
- **Fotos o referencias de la mesa:** adjuntar.

Referencia de ambiente: la vestimenta de la boda es **formal en negro**, y la papelería usa tonos papel (#e9e4d6), verde botella (#1f4a37) y dorado suave (#c8a96e).

---

## 4. Estilo visual

- **Lo que se busca:** que el invitado reconozca el lugar de inmediato. Puede ser **fotorrealista** o **ilustración arquitectónica de alta calidad** (acuarela o render pintado), pero **todo el paquete en el mismo estilo**.
- **Hora y luz:** ______ (elegir una: tarde dorada / noche con velas y luces cálidas). Si es de noche: luz cálida de 2700 K, velas en los centros de mesa y los muros iluminados de abajo hacia arriba.
- **La luz tiene que ser la misma en todo:** misma dirección, misma temperatura y mismas sombras en el salón y en las mesas, para que al juntarlos no se note el empalme.
- **Sin personas, sin logos, sin texto** dentro de las imágenes.

---

## 5. Formatos de entrega (obligatorio)

### Opción 1 · Modelo 3D (recomendada)

Con un modelo 3D, la cámara de la página puede volar a cualquier mesa con perspectiva real.

- **Formato:** `.glb` (glTF 2.0) con texturas incluidas.
- **Peso:** **menos de 15 MB en total**, porque se abre con datos móviles. Usar compresión Draco o Meshopt y texturas WebP o KTX2 de máximo 2048 px.
- **Geometría:** liviana para celular, menos de 250 000 triángulos en total.
- **Iluminación horneada:** luz y sombras **horneadas en las texturas** (lightmaps o baked AO). El celular no debe calcular luces en tiempo real.
- **Escala y ejes:** escala real en metros, eje **Y hacia arriba**. El origen (0,0,0) va **en el piso, al centro del portón de entrada**. El altar queda en la dirección **−Z**.
- **Objetos separados y con nombre**, para que la página los pueda manejar:
  - `salon`: el lugar completo, sin mesas.
  - `techo`: bóvedas, domos y estructura de vidrio, separado para poder ocultarlo en la vista aérea.
  - `mesa_rect` y `mesa_redonda`: cada mesa con su mantel y centro, **sin sillas**, con el origen al centro de la mesa a nivel del piso.
  - `silla`: una sola silla con el origen al centro del asiento a nivel del piso, para reutilizarla en todas las mesas.
- **Además, entregar:** 3 capturas del modelo, una cenital, una desde la entrada y una de una mesa de cerca, para revisarlo sin abrirlo.

### Opción 2 · Imágenes (si no se puede hacer en 3D)

| Archivo | Qué es | Formato y tamaño |
|---|---|---|
| `salon-cenital.webp` (y `.png`) | El salón **vacío** visto **exactamente desde arriba**, en **vista ortográfica**, sin perspectiva: los muros se ven como franjas rectas y paralelas. Sin techo, para que se vea el piso, con los charcos de luz de los domos. | 3000 × 10000 px aprox., respetando la proporción real. Indicar **cuántos píxeles son 1 metro**. |
| `salon-entrada.webp` | Vista en perspectiva **desde el balcón del coro** mirando hacia el altar, salón vacío y con el mismo estilo y luz. | 1440 × 2560 px (vertical) |
| `mesa-rect.png` | Mesa rectangular con sus 8 sillas, **cenital ortográfica**, **fondo transparente**, a la **misma escala en píxeles por metro** que el salón. | PNG con transparencia |
| `mesa-redonda.png` | Igual, para la mesa redonda. | PNG con transparencia |
| `mesa-rect-sin-sillas.png`, `mesa-redonda-sin-sillas.png` y `silla.png` | Las mismas mesas sin sillas, y una silla sola vista desde arriba, para poder marcar la silla de cada invitado. | PNG con transparencia, misma escala |

Las sombras de mesas y sillas van **dentro del PNG**, suaves y en la misma dirección que la luz del salón.

### Video del vuelo (opcional, para cualquiera de las dos opciones)

- **Formato:** `vuelo.mp4`, H.264, **1080 × 1920 vertical**, 6 a 8 segundos, 30 fps, **sin audio**, menos de 8 MB.
- **Movimiento:** la cámara empieza a la altura del coro mirando al altar y sube suavemente hasta quedar justo encima del salón.
- **El último cuadro tiene que coincidir con `salon-cenital`** (mismo encuadre, misma luz). Así el video se funde con el plano interactivo sin que se note el corte.
- **Salón vacío, sin mesas.**
- **Además, entregar:** el **último cuadro** como imagen aparte, `vuelo-ultimo-cuadro.png`.

---

## 6. Revisión antes de entregar

- [ ] Se reconoce Las Capuchinas comparando con las fotos: nichos, pilastras, piso de barro, altar con tarima y portón con coro.
- [ ] El salón está **vacío**, sin mesas, sin personas y sin texto.
- [ ] Todo tiene la misma luz y el mismo estilo.
- [ ] La vista cenital es **ortográfica**, de verdad desde arriba.
- [ ] Está indicada la escala en píxeles por metro, o el modelo está en metros.
- [ ] Mesas y salón están a la misma escala.
- [ ] Los archivos tienen los nombres y pesos de la sección 5.
- [ ] Los objetos del modelo 3D tienen los nombres pedidos.

## 7. Preguntas

Si algo de las fotos no se entiende (cuántos nichos hay, dónde están las puertas, la altura del coro), pregunten antes de inventar. Es mejor una pregunta que una iglesia que no se parece.
