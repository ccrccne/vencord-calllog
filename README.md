# CallLog

<p align="center"><a href="https://ccrccne.github.io/mochicord/"><img src="https://raw.githubusercontent.com/ccrccne/mochicord/main/web/banner.png" width="720" alt="Mochicord: tus plugins, en los dos Discord"></a></p>

> **CallLog viene incluido en [Mochicord](https://ccrccne.github.io/mochicord/)**, mi propio programa de plugins para el Discord normal y Discord Phoenix. Lo activas con un botón, junto a mis otros plugins y cientos más. La descarga estará muy pronto en [su página](https://ccrccne.github.io/mochicord/).

Anota quién entra y sale de las llamadas de tus servidores aunque tú no estés en ellas: a qué hora, cuánto tiempo se quedó, si transmitió pantalla, prendió la cámara o se silenció, y qué sonidos del panel usó.

Todo está en una pestaña **Llamadas** dentro de **Amigos**, junto a *En línea*, *Todos* y *Añadir amigo*.

Plugin para **Vencord**.

![Nube entra a la llamada y transmite, Tomi entra y sale enseguida, y todo queda anotado](images/calllog.gif)

<sub>Demostración con nombres y fotos inventados.</sub>

## Índice
1. [Cómo se usa](#cómo-se-usa)
2. [Qué anota](#qué-anota)
3. [Limitaciones](#limitaciones)
4. [Requisitos](#requisitos)
5. [Instalación paso a paso](#instalación-paso-a-paso)
6. [Activar el plugin](#activar-el-plugin)
7. [Actualizar](#actualizar)
8. [Desinstalar](#desinstalar)
9. [Problemas frecuentes](#problemas-frecuentes)
10. [Estructura del repositorio](#estructura-del-repositorio)
11. [Aviso](#aviso)

## Cómo se usa
![Pestaña Llamadas con quién está en llamada, el tiempo de cada persona y la lista de lo que pasó](images/calllog.png)

1. Ve a **Amigos** y abre la pestaña **Llamadas**.
2. Arriba están los servidores que se anotan. Al principio son los servidores que creaste tú. Con **+ Añadir servidor** sumas otros y con la **×** los quitas.
3. Si quieres, marca **Avisarme cuando alguien entre a una llamada** para que te salga un aviso en pantalla.

En la pestaña ves:
- **Ahora en llamada:** quién está en cada canal de voz en este momento, desde qué hora y si está transmitiendo, con cámara, silenciado o ensordecido.
- **Tiempo en llamada:** cuánto tiempo estuvo cada persona y cuántas veces entró, en el rango que elijas (**Hoy**, **Ayer**, **7 días** o **Todo**).
- **La lista:** todo lo que pasó, de lo más nuevo a lo más viejo, con la hora exacta. Con **Buscar persona…** ves solo lo de una persona.

El número rojo en la pestaña indica cuántas entradas nuevas hubo desde la última vez que la abriste. Al hacer clic en una foto o un nombre se abre el perfil de esa persona.

## Qué anota
| Qué pasó | Cómo se ve |
|---|---|
| Alguien entra a un canal de voz | 🟢 entró a 🔊 General |
| Alguien sale | 🔴 salió de 🔊 General · estuvo 45 min (13:10 – 13:55) |
| Entra y sale en menos de 15 segundos | se marca como **visita rápida** |
| Se cambia de canal | 🔀 se cambió de 🔊 General a 🔊 Jugando |
| Transmite pantalla, prende la cámara, se silencia o se ensordece | ⚙️ empezó a transmitir su pantalla |
| Un moderador lo silencia o lo ensordece | 🛡️ un moderador lo silenció |
| Usa un sonido del panel | 🔊 usó el sonido 👏 aplausos, con botón **▶ escuchar** |
| Reacciona con un emoji en la llamada | ✨ reaccionó con 🎉 |
| Discord estuvo cerrado | 💤 Discord estuvo cerrado de 02:10 a 09:30 |

Al abrir Discord, el plugin revisa quién está en llamada en ese momento. Si alguien entró mientras Discord estaba cerrado, lo anota como "ya estaba en … al abrir Discord" y su tiempo lleva **~** porque la hora no es exacta.

El registro se guarda en tu PC durante 60 días (hasta 8000 entradas). Con **Vaciar registro** lo borras.

## Limitaciones
- **Solo con Discord abierto.** Mientras Discord está cerrado no llega nada, por eso aparece la fila 💤 con ese rato.
- **Los sonidos y reacciones solo cuando estás en esa llamada.** Discord solo los envía a quien está dentro.
- **Empieza a anotar desde que lo instalas.** Lo que pasó antes no se puede recuperar.
- **Solo la aplicación de escritorio.** Vencord no funciona en la app del móvil.

## Requisitos
- Windows, macOS o Linux con la aplicación de escritorio de Discord instalada.
- [Node.js LTS](https://nodejs.org) (versión 20 o superior).
- [Git](https://git-scm.com).
- pnpm (se instala con un comando, ver más abajo).
- Conexión a internet para descargar las dependencias (unos 200 MB).

## Instalación paso a paso
Los plugins propios no están en el instalador oficial de Vencord. Van compilados dentro de Vencord, así que hay que descargar su código fuente, añadir este plugin y volver a compilar. Los ajustes y los plugins que ya tengas no se pierden.

Si ya instalaste otro plugin propio (por ejemplo [LastSeen](https://github.com/ccrccne/vencord-lastseen), [VoiceLog](https://github.com/ccrccne/vencord-voicelog), [ImageToGif](https://github.com/ccrccne/vencord-imagetogif), [PeopleSearch](https://github.com/ccrccne/vencord-peoplesearch), [NameHistory](https://github.com/ccrccne/vencord-namehistory) o [WordAlerts](https://github.com/ccrccne/vencord-wordalerts)), ya tienes Vencord descargado: salta al paso 4.

Los comandos son para Windows (PowerShell). En macOS y Linux son los mismos, salvo la instalación de Node y Git.

### 1. Instalar Node.js y Git
En Windows, con winget:
```bash
winget install OpenJS.NodeJS.LTS Git.Git
```
Cierra la terminal y ábrela de nuevo para que reconozca los programas. Comprueba que funcionan:
```bash
node -v
git --version
```

### 2. Instalar pnpm
```bash
npm i -g pnpm
```

### 3. Descargar Vencord
```bash
git clone https://github.com/Vendicated/Vencord.git
cd Vencord
```

### 4. Descargar este plugin y copiarlo
Descarga este repositorio (botón verde **Code → Download ZIP**, o con `git clone https://github.com/ccrccne/vencord-calllog.git`).

Copia la carpeta `callLog` dentro de `Vencord/src/userplugins/`. Si la carpeta `userplugins` no existe, créala. Debe quedar así:
```
Vencord/
└── src/
    └── userplugins/
        └── callLog/
            ├── index.tsx
            ├── styles.css
            └── tracker.ts
```

### 5. Instalar dependencias y compilar
Dentro de la carpeta `Vencord`:
```bash
pnpm install
pnpm build
```
`pnpm install` tarda unos minutos la primera vez. Si aparecen avisos amarillos (`WARN`) sobre la versión de pnpm o la velocidad de descarga, no son errores.

### 6. Inyectar en Discord
Cierra Discord por completo, incluido el icono de la bandeja del sistema, y ejecuta:
```bash
pnpm inject
```
Es interactivo: te muestra tus instalaciones de Discord y eliges la que quieras con las flechas y Enter. Cuando termine, abre Discord.

## Activar el plugin
1. En Discord, abre **Ajustes de usuario**.
2. En la sección **Vencord Settings**, entra en **Plugins**.
3. Escribe `CallLog` en el buscador.
4. Activa el interruptor.

En **Amigos** aparece la pestaña **Llamadas**.

## Actualizar
Dentro de la carpeta `Vencord`:
```bash
git pull
pnpm install
pnpm build
pnpm inject
```
Para actualizar solo este plugin, vuelve a copiar la carpeta `callLog` a `src/userplugins/` antes de compilar. Como el plugin va compilado dentro de Vencord, hay que repetir la compilación cada vez que Vencord se actualice. El registro no se pierde al actualizar.

## Desinstalar
- **Solo el plugin:** desactívalo en Ajustes → Vencord → Plugins. Si quieres borrarlo del todo, elimina `src/userplugins/callLog`, compila (`pnpm build`) e inyecta de nuevo.
- **Todo Vencord:** con Discord cerrado, ejecuta en la carpeta de Vencord:
  ```bash
  pnpm uninject
  ```

## Problemas frecuentes
- **`node`, `git` o `pnpm` no se reconoce:** cierra y abre la terminal tras instalarlos. Si sigue igual, reinicia el equipo.
- **No aparece la pestaña Llamadas:** comprueba que la carpeta está en `src/userplugins/callLog/`, que ejecutaste `pnpm build` después de copiarla, que volviste a ejecutar `pnpm inject` y que el plugin está activado.
- **No me sale el aviso en pantalla:** marca **Avisarme cuando alguien entre a una llamada** en la pestaña. Si Discord está minimizado, Windows tiene que permitir las notificaciones de Discord.
- **Error de compilación en `pnpm build`:** Vencord cambia con frecuencia. Si una actualización rompe el plugin, abre un *issue* con el mensaje de error.

## Estructura del repositorio
```
vencord-calllog/
├── callLog/
│   ├── index.tsx    # plugin para Vencord (eventos y pestaña Llamadas)
│   ├── styles.css   # estilos de la pestaña
│   └── tracker.ts   # anota entradas, salidas y tiempos
├── images/          # capturas y GIF de demostración
└── README.md
```

## Aviso
Los mods de cliente como Vencord van contra los Términos de Servicio de Discord. En la práctica rara vez se sanciona su uso, pero el riesgo existe. Este plugin solo lee lo que tu Discord ya recibe, lo guarda en tu PC y no automatiza ninguna acción. Úsalo bajo tu propia responsabilidad.

Autor: **cancercocaine** (Discord) · [ccrccne](https://github.com/ccrccne) (GitHub)
