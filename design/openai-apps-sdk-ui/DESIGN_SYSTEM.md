# OpenAI Apps SDK UI — design system extraído (uso general)

Borrador local, sin publicar. Medido de la fuente oficial el 2026-12-17:
https://github.com/openai/apps-sdk-ui, paquete `@openai/apps-sdk-ui`
v0.2.2, MIT © OpenAI, React 18/19 + Tailwind 4. Valores reproducidos
bajo MIT con este aviso; los SVG de iconos van incrustados en `preview-iconos.html` bajo MIT
con su aviso; ningún código de componente copiado fuera de eso.
La lista completa y exacta de tokens está en `tokens.json` (723
variables: 199 primitivas, 389 semánticas, 135 de componente) y en
`theme.css`. Aquí va lo que hay que saber para usarlo en cualquier sitio:
tarjetas, diagramas, selectores, gráficos y PNG.

## 1. Color

- **Grises** `--gray-0…1000` en 25 pasos, definidos con `light-dark()`:
  claro de `#ffffff` a `#0d0d0d`, oscuro invertido de `#0d0d0d` a
  `#ffffff`. El texto principal es `--gray-1000` (`#0d0d0d` claro,
  `#ffffff` oscuro); secundario `#5d5d5d`/`#afafaf`; terciario
  `#8f8f8f`/`#8f8f8f`.
- **Alfa** `--alpha-02…70`: negro en claro, blanco en oscuro, en pasos
  2/4/5/6/8/10/12/15/16/20/25/30/35/40/50/60/70 %. Bordes y fondos
  suaves salen de aquí, no de grises sólidos: borde sutil alfa 5/6 %,
  borde 10/12 %, borde fuerte 15/20 %.
- **Acentos** en rampas 25…1000 con variantes alfa: verde (`#04b84c`
  en 400), rojo (`#fa423e`), rosa (`#ff66ad`), naranja (`#fb6a22`),
  amarillo (`#ffc300`), púrpura (`#924ff7`) y azul (`#0285ff`).
- **Semánticos por color** (primary, secondary, success, danger,
  warning, info, discovery) × variante (soft, soft-alpha, surface,
  solid, outline, ghost) × estado (reposo, hover, active), cada uno con
  fondo, borde, texto y anillo. El primario sólido es casi negro en
  claro (`#181818`) y casi blanco en oscuro (`#f3f3f3`), texto inverso.
- **Anillo de foco** azul: `#0169cc` claro, `#0285ff` oscuro.
- **Superficies**: surface `#ffffff`/`#212121`, secondary
  `#f9f9f9`/`#181818`, tertiary `#f3f3f3`/`#131313`, elevated
  `#ffffff`/`#303030`, elevated-secondary `#f9f9f9`/`#414141`.
- **Deshabilitado**: fondo alfa 5 %, borde alfa 6 %, texto
  `#8f8f8f`/`#5d5d5d`.

## 2. Tipografía

- Sans del sistema: `ui-sans-serif, -apple-system, system-ui, "Segoe
  UI", "Noto Sans", Helvetica, Arial` + emoji. Mono: `ui-monospace,
  "SFMono-Regular", "SF Mono", Menlo, Monaco, Consolas…`. Sin fuente
  propia: el look ChatGPT es la fuente del sistema.
- Pesos: normal 400, medium 500, semibold 600, bold 700. El `strong`
  por defecto es semibold.
- Tracking: wide/normal/tight valen los tres `0em` en la fuente.
- Texto: 3xs 8/12, 2xs 10/14, xs 12/18, sm 14/20, md 16/24, lg 18/29
  (tamaño/interlineado px).
- Titulares semibold: xs 16/24, sm 18/26, md 20/26, lg 24/28, xl
  32/38, 2xl 36/42, 3xl 48/48, 4xl 60/60, 5xl 72/72.

## 3. Espaciado, tamaños, radios, sombras

- Espaciado base `--spacing: 0.25rem` (4px); todo múltiplo de 4.
- Controles: alturas 22/24/26/28/32/36/40/44/48px (3xs…3xl); gutters
  6/8/10/12/14/16px; fuente de control 12/14/16; icono de control
  14/16/18/20/22/24px.
- Radios: 2xs 2, xs 4, sm 6, md 8, lg 10, xl 12, 2xl 16, 3xl 20, 4xl
  24px, full 9999px. Tarjeta del ejemplo oficial: `rounded-2xl` = 16px.
  Composer de chat: radio 4xl = 24px. Menú y popover: xl = 12px.
  Alert: xl. Badge: 4/4/6px según tamaño.
- Sombras por elevación: 100 `0 1px 2px -1px`, 200 `0 2px 4px -1px`,
  300 `0 4px 8px -2px`, 400 `0 8px 16px -4px`, alfa negro 8/8/10/12 %
  en claro y 20/20/36/30 % en oscuro, con variantes strong ×1.25 y
  stronger ×1.6. Sombra de tarjeta (`--shadow`): `0 10px 15px -3px` +
  `0 4px 6px -4px` al 10 % claro / 20 % oscuro. Hairline 1px (0.5px en
  pantallas ≥150dpi), negro 8 % claro, blanco 10 % oscuro.
- Chat: ancho máximo 800px, gutter 20px, hilo 16px, composer 12px
  (compacto 8px), mensaje de usuario fondo alfa 5/8 %. Diálogo
  250–450px, padding interno 20px, fondo atenuado negro 30/50 %.
- Movimiento: transición básica 150ms ease; curvas enter
  `cubic-bezier(0.19,1,0.22,1)`, exit `(0.8,0,0.4,1)`, move
  `(0.65,0,0.35,1)`.

## 4. Componentes (29 en la fuente)

Alert, AppsSDKUIProvider, Avatar (+AvatarGroup), Badge, Button
(+ButtonLink), Checkbox, CodeBlock, DatePicker, DateRangePicker,
EmptyMessage, Icon, Image, Indicator (CircularProgress, LoadingDots,
LoadingIndicator), Input, Markdown, Menu, Popover, RadioGroup,
SegmentedControl, Select, SelectControl, ShimmerText, Slider, Switch,
TagInput, TextLink, Textarea, Tooltip (+CopyTooltip), Transition
(Animate, AnimateLayout, TransitionGroup, SlotTransitionGroup).

- **Variantes** de control: solid, soft, outline, ghost; colores
  semánticos primary/secondary/success/danger/warning/info/discovery
  según componente (Badge sin primary; Alert soft/outline; Input
  outline/soft; SelectControl con ghost).
- **Estados**: reposo, hover, active y disabled definidos por token
  para cada color×variante; foco con anillo azul; inválido en Input
  borde rojo `#e02e2a`/`#ba2623`.
- **Medidas de componente** (de variables-components): botón gap
  3/4/6px y peso medium; badge alturas 20/22/24px, gutters 5/6/8px,
  fuente 12/14/14 semibold; avatar 28px circular, grupo con recorte
  3px y solape −8px; switch pista 32×19px, pulgar 13px con offset 3px,
  checked `#181818` claro / `#0285ff` oscuro; slider pista
  `#dfdfdf`/`#414141`, rango `#767676`/`#8f8f8f`; segmented gap y
  gutter 2px, pulgar blanco/`#303030` con sombra `0 1px 4px -1px`
  20 %; menú gutter 6px, ítem padding 6×8px, fuente 14/20; input gaps
  4/6/8/10px.

## 5. Iconos (755 en la fuente)

- Inventario completo con nombre y viewBox en `tokens.json` (`icons`).
- Formato: SVG `width/height 1em`, `fill: currentColor`, viewBox
  `0 0 24 24` en 730 de 755 (12 en 18×18, 5 en 20×20, resto
  excepciones puntuales). El glifo se dibuja a 24 y escala con la
  fuente: en la tarjeta oficial los iconos de fila van a `size-4`
  (16px) y los de botón heredan el tamaño de icono de control
  (14–24px según tamaño de botón).
- Área táctil: la del control que lo contiene (alturas 22–48px); el
  icono solo no define hit area en la fuente.
- Hoja de contacto con los 755 glifos reales en
  `preview-iconos.html` (buscable, claro/oscuro, tamaño seleccionable;
  SVG incrustados bajo MIT con aviso en el archivo). Lista completa
  agrupada por uso en el apéndice. Para usarlos, importar de
  `@openai/apps-sdk-ui/components/Icon`.

## 6. Plantillas de tarjeta

El repo trae una plantilla oficial en su README: la reservation card
(ver `templates/`). Formato exacto: ancho máximo `max-w-sm` (384px),
radio 16px, borde `--color-border`, fondo surface, sombra `--shadow`,
padding 16px; cabecera con eyebrow 14px secundario + titular
heading-lg 24/28 semibold y Badge success a la derecha; filas de datos
14px con icono 16px + etiqueta medium secundaria y valor a la derecha,
gap-x 12px gap-y 8px; pie con borde superior sutil, padding-top 16px y
dos botones block (soft secondary y solid primary) con icono.
Las UI guidelines oficiales añaden: tarjeta inline de un solo
propósito, máximo dos acciones al pie (una primaria y una secundaria),
sin navegación profunda ni scroll interno, carruseles de 3–8 tarjetas.

## 7. Huecos que la fuente no da

- No hay componente Card, Carousel ni Chat en el paquete: la tarjeta
  es composición con tokens, como en la plantilla.
- Tracking siempre 0: no hay escala de letter-spacing real.
- Sin tokens de breakpoint en los CSS (se inyectan en PostCSS).
- La fuente no fija hit area mínima de icono suelto ni tamaño de
  tarjeta más allá del ejemplo `max-w-sm`.

## 8. Diagramas y gráficos (ampliación 2026-12-17)

**El paquete no trae componente de diagrama ni de chart.** Verificado
en la fuente v0.2.2: no hay Chart/Diagram/Graph en `src/components`;
solo iconos de gráfico (`Chart`, `BarChart`, `BarChartFilled`,
`ChartXAxis`, `ChartYAxis`, `Analytics`). Las UI guidelines oficiales
(developers.openai.com/plugins/concepts/ui-guidelines) tampoco dan un
patrón de chart: mencionan el «interactive diagram» como caso de
tarjeta inline con Expand y de fullscreen cuando necesita espacio.
Un diagrama en una tarjeta es, por tanto, **composición con tokens**:

- **Contenedor**: la tarjeta de §6 (máx 384px, radio 16, padding 16,
  borde alfa, sombra `--shadow`), eyebrow 14px secundario + título
  heading-sm 18/26 semibold, máximo dos acciones al pie; si es
  interactivo, acción «Ampliar» a fullscreen según guidelines.
- **Colores de serie**: los acentos 400 medidos, en este orden:
  azul `#0285ff`, verde `#04b84c`, naranja `#fb6a22`, púrpura
  `#924ff7`, rosa `#ff66ad`, amarillo `#ffc300`, rojo `#fa423e`.
  Rellenos suaves con la variante alfa de la misma rampa (a100–a300).
- **Líneas**: grosor 2px, extremos redondos; puntos 3.5px de radio en
  el color de la serie. **Barras**: radio 4px (radius-xs) en la
  esquina superior. **Áreas**: serie al 12–15 % de alfa.
- **Rejilla y ejes**: líneas horizontales alfa 8 %, eje base alfa
  25 %; etiquetas de eje 10px (texto 2xs) en color terciario;
  etiquetas de serie/leyenda 12px (xs) con muestra 10×10 radio 3px.
- **Nodos de flujo**: radio 12px (xl), borde alfa 15/20 %, fondo
  alfa 4–6 %, etiqueta 14px medium + detalle 12px secundario,
  padding 8×12px; flechas en color terciario, sin relleno.
- **Estados**: nodo/serie seleccionado con borde del acento y fondo
  alfa de su rampa; hover sube el alfa un paso; foco con anillo azul
  `#0169cc`/`#0285ff`; deshabilitado alfa 5 % como el resto.
- Plantilla en `templates/diagram-card.html` (flujo + chart, claro y
  oscuro) y objetos en `preview.html`. Es receta nuestra con tokens
  oficiales, no un componente de OpenAI: no inventar que existe.

## 9. Todos los componentes, por dentro (React)

Verificado en `src/components` de la fuente v0.2.2. Patrón general:
React 18/19 + Tailwind 4 para tokens/utilidades, **CSS Modules**
(`Componente.module.css`) para el aspecto, `clsx` para clases
condicionales y variables CSS inyectadas con `toCssVariables`.
Tipos compartidos en `src/types.ts`: `ControlSize`
3xs…3xl (22–48px), `Variant` solid/soft/outline/ghost,
`SemanticColor` primary/secondary/danger/success/warning/caution/
discovery/info, `Radius` 2xs…4xl/full. Importación por componente:
`import { Button } from "@openai/apps-sdk-ui/components/Button"`,
iconos de `@openai/apps-sdk-ui/components/Icon`, estilos con
`@import "@openai/apps-sdk-ui/css"`. Para cualquier proyecto: importar el paquete tal cual (MIT) o
reproducir con `theme.css` + estas recetas.

| Componente | Primitiva / base | Props y variantes clave |
|---|---|---|
| Alert | propio + CSS module | color semántico, variant solid/soft/outline, title, description, actions, actionsPlacement end/bottom, indicator |
| AppsSDKUIProvider | contexto React | linkComponent para TextLink/ButtonLink; sin aspecto |
| Avatar / AvatarGroup | propio | size px (28 def.), name, imageUrl, Icon, color, variant soft/solid, overflowCount; grupo stack start/end, solape −8px |
| Badge | propio | variant solid/soft/outline, size sm/md/lg (20/22/24px), pill, color sin primary |
| Button / ButtonLink / CopyButton | propio (`<button>`/link del provider) | color × variant solid/soft/outline/ghost, size ControlSize, iconSize, gutterSize, pill, block, uniform, selected, loading, disabled/disabledTone, opticallyAlign; CopyButton copyValue + estado copied |
| Checkbox | Radix Checkbox | checked/indeterminate, label, orientation left/right, disabled, required |
| CodeBlock | react-syntax-highlighter (Prism, ~20 lenguajes) | código + lenguaje, botón copiar |
| DatePicker | propio + Popover + luxon | value DateTime, min/max, clearable, variant/size del trigger (SelectControl), side/align del popover |
| DateRangePicker | propio + Popover + luxon | value DateRange, shortcuts, maxRangeDays, triggerStepperUnit month |
| EmptyMessage | propio | fill static/absolute/none, icono/título/descripción/acción |
| Icon | 755 SVG React | 1em, currentColor, viewBox 24 (ver §5 y apéndice) |
| Image | propio | aspect ratio, cover, alt |
| Indicator | propio | CircularProgress, LoadingDots, LoadingIndicator |
| Input | propio | variant outline/soft, size ControlSize, inválido borde rojo, opticallyAlign |
| Markdown | react-markdown + KaTeX | directivas, LaTeX, urlTransform |
| Menu | Radix DropdownMenu | ítems con indicador solid/ghost, indicatorPosition, gutter 6, ítem 6×8 |
| Popover | Radix Popover | side/align/offset, controlador propio, Esc stack |
| RadioGroup | Radix RadioGroup | valor, orientación, disabled |
| SegmentedControl | Radix ToggleGroup | size ControlSize, gap/gutter 2, pulgar con sombra |
| Select | Radix Popover + lista propia | opciones, búsqueda según caso, opticallyAlign |
| SelectControl | propio (trigger) | variant incl. ghost, size, dropdownIconType, pill |
| ShimmerText | propio | as p/span/h1…h6/div, brillo animado |
| Slider | Radix Slider | valor/rango, pista y rango por token |
| Switch | Radix Switch | checked, labelPosition start/end, pista 32×19 |
| TagInput | propio | etiquetas con borrado, input inline |
| TextLink | link del provider | color, subrayado al hover |
| Textarea | propio | size ControlSize, variant como Input |
| Tooltip / CopyTooltip | Radix Tooltip + Slot | gutterSize sm/md/lg; CopyTooltip con estado copiado |
| Transition | propio | Animate, AnimateLayout(+Group), TransitionGroup, SlotTransitionGroup; insertMethod append/prepend, dimension width/height |

Estados en todos los controles: reposo, hover, active, disabled y
foco con anillo, definidos por token color×variante en
`variables-semantic.css`; los Radix aportan teclado y ARIA.

## 10. Componentes que el paquete NO trae: composiciones

Ningún componente posible queda sin inventariar: o está arriba con
sus medidas, o aquí con su receta.

- **Card**: composición de §6 (plantilla oficial reservation card).
- **Carousel**: guidelines oficiales — 3–8 tarjetas, imagen siempre,
  título, metadatos máx 2–3 líneas, Badge opcional, un CTA por
  tarjeta; scroll horizontal de tarjetas Card.
- **Chat**: tokens de chat de la fuente — ancho máx 800px, gutter
  20px, hilo 16px, composer radio 24px (compacto 8px), mensaje de
  usuario alfa 5/8 %; burbujas y composer se componen con esos
  valores (objeto en preview).
- **Chart / diagrama**: receta de §8 y `templates/diagram-card.html`.
- **Fullscreen / PiP / inline**: no son componentes, son modos de
  presentación de las guidelines; la tarjeta inline lleva Expand si
  hay mapa o diagrama interactivo, fullscreen conserva el composer,
  PiP flota y puede actualizarse con el chat.
- **Tabla/lista de datos**: filas de la Card (14/20, icono 16,
  etiqueta medium secundaria, valor a la derecha) o Menu para
  acciones; no hay DataTable en el paquete.
- **Tabs**: no hay Tabs; el patrón equivalente es SegmentedControl
  (y las guidelines prohíben tabs dentro de una tarjeta inline).
- **Modal/diálogo**: Popover + tokens de diálogo (250–450px, padding
  20px, fondo atenuado negro 30/50 %); no hay Dialog en el paquete.

## 11. Diagramas como PNG (uso general)

Plantillas SVG autocontenidas en `templates/`, claro y oscuro, con
nodos, conexiones etiquetadas e iconos del set: diagrama de flujo
(carriles, decisión en rombo, bucle discontinuo de corrección),
arquitectura (servicios y flechas etiquetadas), arquitectura por
capas, selectores (segmented, menú, lista con check, radio,
checkbox, switch) y gráfico de barras (ejes, rejilla, valores,
leyenda). Flujo/arquitectura/barras son composición con tokens (no
hay componente en el paquete); los selectores sí son componentes del
paquete (Radix) reproducidos con sus medidas.

Render a PNG a alta resolución con CairoSVG (`scale=3` = triple del
viewBox), rsvg-convert, Inkscape o captura headless; procedimiento
exacto en el README. Ejemplos renderizados en la raíz:
`diagrama-flujo-*.png`, `diagrama-arquitectura-*.png`,
`diagrama-arquitectura-capas-*.png`, `selectores-*.png`,
`grafico-barras-*.png`.

## Apéndice: los 755 iconos, lista completa agrupada
La fuente no los agrupa (índice plano alfabético); la agrupación por uso es nuestra, por nombre. Hoja de contacto buscable con el glifo real en `preview-iconos.html` (SVG incrustados bajo MIT © OpenAI, aviso en el archivo). Importación: `import { Nombre } from "@openai/apps-sdk-ui/components/Icon"`. Glifo 1em × 1em, fill currentColor; viewBox 0 0 24 24 salvo excepciones anotadas en `tokens.json`.

### Flechas y navegación (77)

`ArrowBottomLeftSm`, `ArrowBottomRightSm`, `ArrowCurved`, `ArrowCurvedLeft`, `ArrowCurvedRight`, `ArrowCurvedRightXs`, `ArrowCurvedRightXs24px`, `ArrowDown`, `ArrowDownLg`, `ArrowDownSm`, `ArrowLeft`, `ArrowLeftLg`, `ArrowLeftSm`, `ArrowRight`, `ArrowRightLg`, `ArrowRightSm`, `ArrowRotateCcw`, `ArrowRotateCw`, `ArrowTopLeftSm`, `ArrowTopRightSm`, `ArrowUp`, `ArrowUpLg`, `ArrowUpRight`, `ArrowUpSm`, `Back10s`, `Back15s`, `BackLarge`, `BackSmall`, `BackToApp`, `BackgroundConversation`, `CaretDown`, `CaretLeft`, `CaretRight`, `CaretUp`, `ChevronDown`, `ChevronDownLg`, `ChevronDownMd`, `ChevronDownUp`, `ChevronDownVector`, `ChevronLeft`, `ChevronLeftLg`, `ChevronLeftMd`, `ChevronRight`, `ChevronRightAlt`, `ChevronRightLg`, `ChevronRightMd`, `ChevronSmallDown`, `ChevronSmallLeft`, `ChevronSmallRight`, `ChevronSmallUp`, `ChevronUp`, `ChevronUpDown`, `ChevronUpLg`, `ChevronUpMd`, `Collapse`, `CollapseLarge`, `CollapseLeft`, `CollapseLg`, `CollapseRight`, `CollapseSm`, `CollapseSmall`, `CompareArrows`, `DoubleChevronLeft`, `DoubleChevronRight`, `Expand`, `ExpandLarge`, `ExpandLg`, `ExpandMd`, `ExpandSm`, `ExpandSmall`, `Filter`, `Forward`, `Forward10s`, `Forward15s`, `HandBack`, `SidebarCollapseLeft`, `SidebarCollapseRight`

### Acciones y edición (104)

`AddMember`, `AddSources`, `AutoSuggestedEdits`, `BookClosed`, `ChatDashedCheckedTemp`, `Check`, `CheckCircle`, `CheckCircleDashed`, `CheckCircleFilled`, `CheckLg`, `CheckMd`, `ClappingBoardClosed`, `ClipboardCopy`, `CloseBold`, `ComposeCanvasEditStar`, `ComposeEditSquare`, `Copy`, `DeepSearchTelescope`, `Delete`, `DeleteAccount`, `Download`, `DownloadCircle`, `DownloadGifWatermark`, `DownloadSimple`, `DownloadVideo`, `DownloadVideoWatermark`, `Edit`, `EditAlt`, `EditDalleImage`, `EditPencil`, `EditStar`, `EditXs`, `EmojiAdd`, `EmojiRemove`, `EyeClosed`, `FileUpload`, `FolderPlus`, `FolderPlusAdd`, `FolderShared`, `FolderSharedOpen`, `GenerateSuggestedEdits`, `GlobeAltRealTimeSearch`, `GlobeOffRealTimeSearch`, `GlobeRealTimeSearch`, `MagnifyingGlassSearch`, `MagnifyingGlassSmSearch`, `MapsAddress`, `Minus`, `MinusCircle`, `MinusCircleFilled`, `NotebookCheck`, `NotebookPencil`, `Pencil`, `PencilSparkle`, `PencilSquare`, `Plus`, `Plus14px`, `PlusCircle`, `PlusCircleAdd`, `PlusCircleFilled`, `PlusComposer`, `PlusFilled`, `PlusLg`, `PlusLg18pxAdd`, `PlusSm12px`, `PlusSquareAdd`, `PullRequestClosed`, `RemoveForeverPermanently`, `RemoveRedEye`, `SavedFilledXs`, `SavedXs`, `Search`, `SearchConnector`, `SearchFeed`, `SearchXs`, `Settings`, `SettingsCircle`, `SettingsCog`, `SettingsSlider`, `SettingsWrench`, `Share`, `ShareChat`, `ShareScreen`, `ShareScreenFilled`, `ShareScreenOff`, `ShareScreenOffFilled`, `ShieldCheck`, `SparkleFilledPlus`, `SparklePlus`, `SquareCheckCheckboxChecked`, `SquareCheckFilledCheckboxCheckedFilled`, `SquareCheckboxUnchecked`, `SquarePlus`, `SquarePlusAlt`, `SuggestEdit`, `Trash`, `TrashRemove`, `Undo`, `UploadDocuments`, `UserAdd`, `WidgetAdd`, `X`, `XCircleCrossedClose`, `XCircleFilledCrossedClose`

### Media y reproducción (52)

`Camera`, `CameraFilledPhoto`, `CameraPhoto`, `FileAudio`, `FileImage`, `FileVideo`, `Headphones`, `ImageCaption`, `ImageSquare`, `ImageSquarePictureLibrary`, `ImageToText`, `ImageWide`, `ImageWideFilled`, `ImageWidePictureLibrary`, `Images`, `Mic`, `MicFilled`, `MicFilledOff`, `MicLgDictate`, `MicOff`, `Music`, `Pause`, `PauseCircle`, `PauseCircleFilled`, `PauseOutline`, `PauseSm`, `Play`, `PlayCircle`, `PlayCircleFilled`, `PlayOutline`, `PlaySm`, `PlayTriangle`, `Playground`, `Record`, `SoundOffSpeaker`, `SoundOnReadOutLoudSpeaker`, `SquareImage`, `Stop`, `StopCircle`, `StopCircleFilled`, `StopOutline`, `StopSm`, `StopStrokeMd`, `Stopwatch`, `Video`, `VideoCaption`, `VideoFilled`, `VideoFilledOff`, `VideoGrid`, `VideoList`, `VideoToText`, `Videos`

### Comunicación y personas (28)

`AtSign`, `Bell`, `BellFilled`, `Chat`, `ChatCompose`, `ChatDashedTemp`, `ChatTemporary`, `ChatTripleDots`, `Chats`, `Group`, `GroupFilled`, `Groups`, `Mail`, `Members`, `MembersFilled`, `NotificationBell`, `NotificationOffBell`, `Phone`, `PhoneMissed`, `PhoneRing`, `PhoneWaves`, `ResetChat`, `User`, `UserGpts`, `UserHeart`, `UserLock`, `UserVoice`, `Users`

### Archivos y datos (48)

`Analytics`, `ApiKey`, `ApiKeyAdmin`, `ApiKeyServiceAccount`, `ApiKeys`, `BarChart`, `BarChartFilled`, `Chart`, `ChartXAxis`, `ChartYAxis`, `Code`, `CodeSquareSlash`, `Document`, `Documentation`, `File`, `File3d`, `FileBlank`, `FileCode`, `FileDocument`, `FilePresentation`, `FileSpreadsheet`, `FileSpreedsheet`, `FileZip`, `Folder`, `FolderDocumentsFinder`, `FolderOpen`, `FolderStuffed`, `FolderUnshare`, `Folders`, `Key`, `Keyboard`, `KeyboardShortcut`, `Lock`, `LockKeyHole`, `MarkerCode`, `ShieldKey`, `ShieldLock`, `ShieldPerson`, `SquareCode`, `SquareFilledTableLegend`, `SquareTableLegend`, `TableCellFilled`, `TableCellsFilled`, `TableColumnFilled`, `TableFilled`, `TableRowFilled`, `Terminal`, `TerminalLg`

### Objetos y lugares (39)

`Book`, `BookBookmark`, `BookClock`, `BookOpen`, `BookWrench`, `Calendar`, `CalendarAlt`, `CalendarToday`, `Clock`, `Clock10s`, `Clock15s`, `Clock20s`, `Clock5s`, `ClockOff`, `EarthTravelWorld`, `Globe`, `GlobeFilled`, `GlobeSpin`, `Heart`, `HeartFilled`, `HeartFilledXs`, `HeartXs`, `Home`, `HomeAlt`, `MapPin`, `Maps`, `MapsDirections`, `Pin`, `PinFilled`, `PinWindow`, `ProductTag`, `QuickStart`, `RegenerateStar`, `ShoppingBag`, `Star`, `StarFilled`, `StartStrokeMd`, `Tag`, `Timer`

### Resto (407)

`Agent`, `AgentMode`, `AllGizmos`, `AllProductsExplore`, `AnalyzeData`, `Archive`, `Array`, `AspectRatio11`, `AspectRatio169`, `AspectRatio34`, `AspectRatio43`, `AspectRatio916`, `Assistant`, `Astronout`, `Atom`, `AutoPairApps`, `Autocomplete`, `AvatarFilledProfile`, `AvatarProfile`, `BalancingScale`, `Batch`, `Batches`, `Beta`, `Bills`, `Blend`, `BlendingCurveSharp`, `BlendingCurveSmooth`, `BlendingCurveSubtle`, `Bolt`, `Boolean`, `Brain`, `Branch`, `BranchAlt`, `Bug`, `BuilderProfileCard`, `BuildingWorkspace`, `Business`, `BusinessFilled`, `Cabinet`, `CaptionCcOff`, `CaptionCcOn`, `CaptionOff`, `CaptionOn`, `Card`, `Category`, `Certificate`, `Circle`, `CircleDashed`, `CircleQuestion`, `ClappingBoardOpen`, `Cleanup`, `Clear`, `Click`, `Clip`, `Clipboard`, `ColorTheme`, `Comment`, `Commit`, `Compare`, `Compass`, `Complete`, `ComposeDashedTemporary`, `Confetti`, `ConfettiParty`, `Connect`, `ConnectApps`, `ConnectedDynamicGpt`, `ConnectorsConnectedApps`, `CreditCard`, `Credits`, `Cube`, `Cursor`, `Customize`, `DarkMode`, `DataControls`, `Desktop`, `DiningEvents`, `DisabledCursor`, `Dock`, `DollarCircle`, `Dot`, `DotsHorizontal`, `DotsHorizontalCircle`, `DotsHorizontalMoreMenu`, `DotsVertical`, `DotsVerticalCircle`, `DotsVerticalMoreMenu`, `Dropdown`, `DropdownVector`, `Dumbbell`, `Education`, `Email`, `EmojiLists`, `EmojiSections`, `EmojiWords`, `EmptyCircle`, `EmptyCircleFilled`, `EnterLogin`, `Enum`, `Equal`, `Error`, `ExclamationMarkCircle`, `ExitLogout`, `Explore`, `ExploreSora`, `ExternalLink`, `Eye`, `EyeOff`, `FeaturedWreath`, `FineTuning`, `FistBump`, `Flag`, `Flash`, `Flask`, `FlaskFilled`, `Followup`, `Forum`, `Frozen`, `Function`, `Functions`, `Glasses`, `Go`, `GoFilled`, `Graduate`, `GraduationCap`, `Grid`, `GridAlt`, `Hamburger`, `HandFront`, `HandPeace`, `HandRaised`, `HandRaisedHey`, `HandWavingBye`, `HapticFeedback`, `Health`, `Help`, `History`, `HistoryOff`, `HistoryOn`, `Identity`, `IdentityMeSecure`, `Info`, `InfoCircle`, `Inkedin`, `Inpaint`, `InpaintRespond`, `Inspiration`, `InspirationFilled`, `Instagram`, `Interactiv`, `InternalKnowledge`, `InternalKnowledgeOptimizedForCircle`, `Invoice`, `Io`, `Jira`, `JumpToCaption`, `Kettlebell`, `Lab`, `Language`, `Latency`, `Lifesaver`, `LightMode`, `Lightbulb`, `Lightbulb20`, `Lightbulb22`, `Lightbulb22Filled`, `LightbulbGlow`, `Linear`, `Link`, `LinkDisabledBold`, `LinkExternalWebsite`, `LocalServices`, `Logout`, `Loop`, `LoopLong`, `LoopNormal`, `LoopShort`, `LoopXs`, `Lotus`, `Love`, `ManageHistory`, `MarkerData`, `MarkerMultiple`, `MarkerQuote`, `Mcp`, `MemoryFilledSm`, `MemoryOffRemember`, `MemoryOnRemember`, `MemoryWriteSm`, `Menu`, `MenuInverted`, `MenuSidebar`, `Menubar`, `Messaging`, `MinimizeDown`, `MinimizeLeft`, `MinimizeRight`, `MinimizeTop`, `Mobile`, `Moon`, `MoonSunSystem`, `MoreCircleMenuDots`, `MyGptProfileMe`, `Name`, `NewsPaper`, `NoTraining`, `Nodes`, `Notebook`, `NotebookNarrow`, `Notepad`, `Number`, `ObjectIcon`, `On`, `OpenLeft`, `OpenRight`, `OpenaiLogoBold`, `OpenaiLogoBoldBoundingBox`, `OpenaiLogoRegular`, `OpenaiLogoRegularBoundingBox`, `OpenaiLogoWebappVariable480`, `Operator`, `Order`, `PageBlank`, `Paid`, `Paperclip`, `PaperclipAttach`, `ParentControl`, `PastedText`, `Paw`, `Pens`, `PictureInPicture`, `Plane`, `PlantDesk`, `Plugin`, `PluginPuzzle`, `PopOutWindow`, `PresetDefault`, `PresetSelected`, `PrivacyIntern`, `ProDiamond`, `ProFilledDiamond`, `PullRequestDraft`, `PullRequestMerged`, `PullRequestOpen`, `Pulse`, `Question`, `QuestionMark`, `QuestionMarkCircle`, `Quote`, `QuoteReplyFilledQuoteXs`, `RadioSelected`, `ReadingLevel`, `Regenerate`, `RegenerateOff`, `Reload`, `RemixMild`, `RemixMildXs`, `RemixStrong`, `RemixSubtle`, `Reply`, `Report`, `Resend`, `Resolution1080p`, `Resolution360p`, `Resolution480p`, `Resolution720p`, `RestoreUntrash`, `Rewind`, `Robot`, `RobotHead`, `RobotHeadSad`, `Scales`, `Scissor`, `ScissorXs`, `ScreenPosition`, `SelectText`, `Shortcuts`, `Shuffle`, `Sidebar`, `SidebarFloatingLeft`, `SidebarFloatingOpenLeft`, `SidebarFloatingOpenRight`, `SidebarFloatingRight`, `SidebarLeft`, `SidebarMenuMobile`, `SidebarMenuMobileBadgeCutout`, `SidebarOpenLeft`, `SidebarOpenLeftAlt`, `SidebarOpenRight`, `SidebarOpenRightAlt`, `SidebarRight`, `SimpleRelax`, `SimpleSad`, `SimpleSmile`, `Skip`, `Sleep`, `Snapchat`, `Snorkle`, `Snowflake`, `SoraBasicPopcorn`, `SoraProDirector`, `SoundOffSimpleMute`, `Sparkle`, `SparkleDouble`, `Sparkles`, `SparklesFilled`, `Speak`, `SpeechToText`, `Speed`, `SpeedometerLatencySpeed`, `Spelling`, `Spin`, `SquareText`, `Stack`, `Status`, `Stethoscope`, `StickyNote`, `Storage`, `Storyboard`, `String`, `Studio`, `Stuff`, `StuffTools`, `SubscriptionPlan`, `Suitcase`, `SuitcaseFilledWorkBusiness`, `SuitcaseWorkBusiness`, `Sun`, `SystemMode`, `TBoneRaw`, `Tap`, `Tasks`, `Telescope`, `Terms`, `Text`, `TextLonger`, `TextPrompt`, `TextShorter`, `TextShorterConcise`, `TextToSpeech`, `ThumbDown`, `ThumbDownFilled`, `ThumbMixed`, `ThumbUp`, `ThumbUpFilled`, `ThumbnailLarge`, `ThumbnailMedium`, `ThumbnailSmall`, `Thumbs`, `Tiktok`, `Tools`, `ToolsSkills`, `Translate`, `Trending`, `TriangleExclamationErrorWarning`, `TriangleExclamationFilledErrorWarning`, `TrophyTop`, `TuningFork`, `Unarchive`, `Unlink`, `Unpin`, `Upgrade`, `UpgradePlan`, `Upscale`, `UpscaleXs`, `Usage`, `Variation2v2`, `VariationV21`, `VariationV31`, `VariationV32`, `VariationV33`, `VariationV41`, `VariationV42`, `VariationV43`, `VariationV44`, `VersionsV1`, `Voice`, `Voice4Bars`, `Voice5BarsSoundwave`, `VoiceBold`, `VoiceInputAreaMobileFilledVoiceXs`, `VoiceLight`, `Warning`, `WarningFilledWrapCenteredForCircle`, `WarningWrapCenteredForCircle`, `Wave`, `WebsiteNetwork`, `Wechat`, `Whatsapp`, `Whisk`, `WhisperAutoSubmit`, `Widget`, `WorkWithApps`, `Workspace`, `Wreath`, `WriteAlt`, `WriteAlt2`, `Writing`, `XCircle`, `XCircleFilled`, `XCrossed`, `XSquareCrossed`, `XSquareFilledCrossed`, `XXs`, `XXsCrossed`, `Youtube`, `Zendesk`
