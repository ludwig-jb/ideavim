<img src="src/main/resources/META-INF/pluginIcon.svg" width="80" height="80" alt="Icono de IdeaVim" align="left"/>

IdeaVim
===

[![Proyecto oficial de JetBrains][jb-official-svg]][jb-official]
[![Se aceptan contribuciones][contributions-welcome-svg]][contributions-welcome]
[![Descargas][plugin-downloads-svg]][plugin-repo]
[![Valoración][plugin-rating-svg]][plugin-repo]
[![Versión][plugin-version-svg]][plugin-repo]
[![Gitter][gitter-svg]][gitter]
[![codecov](https://codecov.io/gh/JetBrains/ideavim/branch/master/graph/badge.svg)](https://codecov.io/gh/JetBrains/ideavim)
[![Twitter][twitter-svg]][twitter]

IdeaVim es un motor de Vim para los IDE de JetBrains.

##### Contacto con el equipo de mantenimiento
* [Sistema de seguimiento de errores](https://youtrack.jetbrains.com/issues/VIM)
* [@IdeaVim](https://twitter.com/ideavim) en Twitter
* [Chat en Gitter](https://gitter.im/JetBrains/ideavim)
* [Canal de IdeaVim](https://jb.gg/bi6zp7) en el [servidor de Discord de JetBrains](https://discord.gg/jetbrains)

##### Recursos

* [Página del complemento](https://lp.jetbrains.com/ideavim/)
* [Complemento en JetBrains Marketplace](https://plugins.jetbrains.com/plugin/164-ideavim)
* [Registro de cambios](CHANGES.md)
* [Compilaciones de integración continua](https://ideavim.teamcity.com/)

#### Compatibilidad

IntelliJ IDEA, PyCharm, GoLand, CLion, PhpStorm, WebStorm, RubyMine, DataGrip, DataSpell, Rider, Cursive,
Android Studio y otros [IDE de JetBrains](https://www.jetbrains.com/ides/).

Instalación y configuración
------------

- Puedes instalar IdeaVim desde `Settings | Plugins`.
Consulta las [instrucciones detalladas](https://www.jetbrains.com/help/idea/managing-plugins.html#).

- Usa la opción de menú `Tools | Vim` para activar o desactivar Vim.

- Usa el archivo `~/.ideavimrc` como equivalente de `~/.vimrc` (consulta la sección [Archivos](#archivos)). También se admite el estándar XDG.

- Puedes resolver los conflictos entre atajos de teclado de varias formas:
     - En Linux y Windows, desde `File | Settings | Editor | Vim` y `File | Settings | Keymap`.
     - En macOS, desde `Preferences | Editor | Vim` y `Preferences | Keymap`.
     - En cualquier sistema, con las asignaciones de teclas habituales de Vim en `~/.ideavimrc`.

Acceso anticipado
-------------------

¿Quieres probar las nuevas funciones y correcciones? Únete al programa de acceso anticipado (EAP) para recibir las versiones del programa como actualizaciones.

1. Haz clic en el icono de IdeaVim <img src="src/main/resources/META-INF/pluginIcon_noBorders.svg" width="16" height="16" alt="Icono de IdeaVim"/>
en la barra de estado y selecciona `Early Access Program` | `Subscribe to EAP`.


También puedes suscribirte manualmente a las actualizaciones del EAP:

1. Abre `Settings | Plugins`.
2. Haz clic en el icono del engranaje :gear:, selecciona `Manage Plugin Repositories` y añade la siguiente URL:
```
https://plugins.jetbrains.com/plugins/eap/ideavim
```

Consulta el [registro de cambios](CHANGES.md) para ver la lista de funciones que aún no se han publicado.

Las versiones del EAP se diferencian de las versiones preliminares tradicionales.
En ocasiones, su calidad puede estar muy por debajo incluso de lo habitual en una versión beta.

Siempre puedes enviarnos tus comentarios por estos medios:
* [@IdeaVim](https://twitter.com/ideavim) en Twitter
* [Sistema de seguimiento de errores](https://youtrack.jetbrains.com/issues/VIM)


Resumen de las funciones de Vim compatibles
---------------------------------

Estos son algunos ejemplos de las funciones y los comandos de Vim que admite IdeaVim:

* Modos normal, de inserción, visual, de selección y otros
* Comandos de movimiento, eliminación, modificación, gestión de ventanas y otros
* Asignaciones de teclas
* Marcas, macros, dígrafos y registros
* Algunos [comandos `set`](https://github.com/JetBrains/ideavim/wiki/set-commands)
* Compatibilidad completa con las expresiones regulares de Vim para buscar y reemplazar texto
* Ayuda en línea de Vim
* Archivo de configuración `~/.ideavimrc`
* Vim Script, incluidas algunas [funciones integradas](vimscript-info/FUNCTIONS_INFO.MD)
* Complementos de IdeaVim

Consulta también:

* [Solicitudes de funciones e informes de errores con más votos](https://youtrack.jetbrains.com/issues/VIM?q=%23Unresolved+sort+by%3A+votes)

Archivos
-----

* `~/.ideavimrc`
    * Comandos de inicialización de Vim específicos de IdeaVim

<details>
<summary><strong>Ejemplo</strong> (haz clic para verlo)</summary>

```vim
""" Usar el espacio como tecla líder --------
let mapleader=" "

""" Complementos ----------------------------
set surround
set multiple-cursors
set commentary
set argtextobj
set easymotion
set textobj-entire
set ReplaceWithRegister

""" Configuración de los complementos -------
let g:argtextobj_pairs="[:],(:),<:>"

""" Configuración general -------------------
set showmode
set so=5
set incsearch
set nu

""" Configuración específica de IDEA --------
set ideajoin
set ideastatusicon=gray
set idearefactormode=keep

""" Asignaciones de teclas ------------------
map <leader>f <Plug>(easymotion-s)
map <leader>e <Plug>(easymotion-f)

map <leader>d <Action>(Debug)
map <leader>r <Action>(RenameElement)
map <leader>c <Action>(Stop)
map <leader>z <Action>(ToggleDistractionFreeMode)

map <leader>s <Action>(SelectInProjectView)
map <leader>a <Action>(Annotate)
map <leader>h <Action>(Vcs.ShowTabbedFileHistory)
map <S-Space> <Action>(GotoNextError)

map <leader>b <Action>(ToggleLineBreakpoint)
map <leader>o <Action>(FileStructurePopup)
```
</details>

<details>
<summary><strong>Opciones recomendadas</strong> (haz clic para verlas)</summary>

Estas son algunas de las opciones recomendadas en [defaults.vim](https://github.com/vim/vim/blob/master/runtime/defaults.vim):

```vim
" Mostrar unas líneas de contexto alrededor del cursor. Esto hace que el texto
" se desplace al hacer clic cerca del inicio o del final de la ventana.
set scrolloff=5

" Activar la búsqueda incremental.
set incsearch

" Usar Q para dar formato al texto en lugar de entrar en el modo Ex.
map Q gq
```
</details>


Puedes cargar tu archivo `~/.vimrc` desde `~/.ideavimrc` con este comando:

    source ~/.vimrc

Si cambias el valor de la opción `user.home` de la JVM, también cambiará el directorio donde IdeaVim busca el archivo `.ideavimrc`.
Por ejemplo, si usas `-Duser.home=/my/alternate/home`, IdeaVim cargará
`/my/alternate/home/.ideavimrc` en lugar de `~/.ideavimrc`.

También puedes definir los comandos de inicialización según el estándar [XDG](https://specifications.freedesktop.org/basedir-spec/basedir-spec-latest.html).
Para ello, guarda la configuración en el archivo `$XDG_CONFIG_HOME/ideavim/ideavimrc`.

Puedes especificar una ruta personalizada para el archivo `.ideavimrc` con la variable de entorno
`IDEA_VIM_CUSTOM_VIMRC`. Si la defines, IdeaVim usará esa ruta en lugar de las ubicaciones predeterminadas.


Complementos de IdeaVim
--------------------

Consulta [doc/IdeaVim Plugins.md](https://github.com/JetBrains/ideavim/wiki/IdeaVim-Plugins).

Ejecución de acciones del IDE
---------------------

IdeaVim permite listar y ejecutar cualquier acción del IDE mediante comandos Ex o asignaciones de teclas definidas con `:map`.

### Cómo ejecutar acciones
* `<Action>({action_id})`
    * Puedes usar la palabra clave especial `<Action>` en las asignaciones de teclas. Recuerda incluir los paréntesis.
    * Por ejemplo, con `map gh <Action>(ShowErrorDescription)`, al pulsar `gh` se muestra la descripción del error.
    * :warning: Las asignaciones a `<Action>` no funcionan con `noremap`.
      Si conoces algún caso en el que lo necesites, [cuéntanoslo](#contacto-con-el-equipo-de-mantenimiento).
* `:action {action_id}`
    * Ejecuta la acción identificada por `{action_id}` desde la línea de comandos Ex.
    * En las asignaciones de teclas, usa `<Action>` en lugar de `:action`.

### Cómo encontrar los identificadores de las acciones

* El comando `IdeaVim: track action IDs` de IntelliJ muestra los identificadores de las acciones que ejecutas.
  Puedes encontrarlo en «Search Everywhere» (pulsa `Shift` dos veces).

    <details>
        <summary><strong>Detalles de «Track action IDs»</strong> (haz clic para verlos)</summary>
        <picture>
            <source media="(prefers-color-scheme: dark)" srcset="assets/readme/track_action_dark.gif">
            <img src="assets/readme/track_action_light.gif" alt="Cómo consultar los identificadores de las acciones"/>
        </picture>
    </details>


* `:actionlist [pattern]`
    * Busca acciones del IDE por identificador o por un patrón de teclas (por ejemplo, `:actionlist extract` o `:actionlist <C-D`).

##### Ejemplos

```vim
" Asignar \r a la acción Reformat Code para dar formato al código
:map \r <Action>(ReformatCode)

" Asignar <leader>d para iniciar la depuración
:map <leader>d <Action>(Debug)

" Asignar \b para añadir o quitar un punto de interrupción en la línea actual
:map \b <Action>(ToggleLineBreakpoint)
```

##### Algunas acciones habituales

```
ShowHoverInfo - Documentación rápida y descripción del error
QuickImplementations - Definición rápida
```

Autocmd
----------

IdeaVim admite el comando `:autocmd` de Vim para ejecutar comandos cuando se producen eventos en el editor. Entre ellos se incluyen
`InsertEnter` y `InsertLeave`, los eventos de búfer (`BufEnter`, `BufLeave`, `BufRead`,
`BufNewFile`, `BufWritePre`, `BufWritePost`), los eventos de ventana (`WinEnter`, `WinLeave`),
los cambios de foco (`FocusGained`, `FocusLost`) y `FileType`. También se admiten todos los patrones glob
(`*`, `**`, `?`, `[abc]`, `{a,b}`) y los grupos de comandos automáticos (`augroup`).

```vim
autocmd BufWritePre *.py echo "saving python"
autocmd FileType python setlocal shiftwidth=4
```

Consulta [doc/autocmd.md](doc/autocmd.md) para ver la lista completa de eventos, el orden en que se activan y las particularidades de IntelliJ.


Vim Script
------------

IdeaVim puede ejecutar scripts personalizados escritos en Vim Script.
Actualmente se admiten todas las características del lenguaje, aunque aún faltan algunas funciones y opciones integradas.

También puede interesarte el [debate sobre Vim Script](https://github.com/JetBrains/ideavim/discussions/357).


### Opciones específicas del IDE

La llamada a `has('ide')` devuelve `1` si se ejecuta en IdeaVim y `0` si se ejecuta en Vim o Neovim.<br>
La opción `&ide` contiene el nombre y la edición de tu IDE, por ejemplo, «IntelliJ IDEA Ultimate Edition».<br>
Para consultar su valor en el IDE actual, ejecuta el comando `:echo &ide`.<br>
Para configurar cada IDE por separado, usa los operadores de comparación de expresiones regulares de Vim `=~?` (ignora las mayúsculas y minúsculas) y `=~#` (distingue entre mayúsculas y minúsculas).

**Ejemplo de configuración**

```vim
" Opciones y asignaciones de teclas compatibles con Vim e IdeaVim
set nu
set relativenumber

if has('ide')
  " Asignaciones y opciones exclusivas de IdeaVim
  map <leader>f <Action>(GotoFile)
  map <leader>g <Action>(FindInPath)
  map <leader>b <Action>(Switcher)

  if &ide =~? 'intellij idea'
    if &ide =~? 'community'
      " Asignaciones y opciones de IntelliJ IDEA Community Edition
    elseif &ide =~? 'ultimate'
      " Asignaciones y opciones de IntelliJ IDEA Ultimate Edition
    endif
  elseif &ide =~? 'pycharm'
    " Asignaciones y opciones específicas de PyCharm
  endif
else
  " Asignaciones para Vim y Neovim
  nnoremap <leader>f <cmd>Telescope find_files<cr>
endif
```

:gem: Cómo contribuir
------------

IdeaVim avanza gracias a las contribuciones de la comunidad :muscle:. ¡Hasta las más pequeñas cuentan!

Para empezar a colaborar en el proyecto, consulta la guía de contribución en [CONTRIBUTING.md](CONTRIBUTING.md).

😎 En 2025 lanzamos un programa de recompensas. Encontrarás los detalles en la guía.

Autores
-------

Consulta la lista de autores y colaboradores en [AUTHORS.md](AUTHORS.md).

Consejos y trucos para IdeaVim
-------

- Aprovecha las funciones de IntelliJ y Vim:
    - Usa `set ideajoin` para unir líneas con la función del IDE. Consulta los [ejemplos](https://jb.gg/f9zji9).
    - Asegúrate de que `ideaput` esté activado en `clipboard` para usar la función de pegado nativa de IntelliJ en Vim.
    - Sincroniza los marcadores de IntelliJ con las marcas globales de IdeaVim mediante `set ideamarks` (solo funciona con marcas en mayúsculas).
    - Descubre más [comandos Ex](https://github.com/JetBrains/ideavim/wiki/set-commands).

- Usa tu configuración de Vim en IdeaVim. Añade `source ~/.vimrc` a `~/.ideavimrc`.
- Controla el icono de la barra de estado con la [opción `ideastatusicon`](https://github.com/JetBrains/ideavim/wiki/set-commands).
- ¿Quieres saber cómo se comporta IdeaVim de forma predeterminada durante una refactorización? Consulta la [opción `idearefactormode`](https://github.com/JetBrains/ideavim/wiki/set-commands).

Curiosidades sobre Vim
-------

¡Hagamos una pausa para divertirnos un poco! Queremos compartir contigo algunas curiosidades que descubrimos durante el desarrollo.

- Los comandos `dd`, `yy` y `cc` no existen como tales. Por ejemplo, Vim interpreta `dd` como el comando `d` seguido del movimiento `d`, en vez de tratarlo como un comando independiente para borrar una línea.<br>
¡Pero en Vim no existe el movimiento `d`! Exacto. Por eso, para ciertos comandos, Vim comprueba si
[el comando coincide con el movimiento](https://github.com/vim/vim/blob/759d81549c1340185f0d92524c563bb37697ea88/src/normal.c#L6468) y, en ese caso, ejecuta el movimiento `_` en su lugar.<br>
El movimiento `_` se refiere a la línea actual y, curiosamente, ni siquiera aparece en la documentación de vi.
Así, `dd`, `yy` y otros comandos similares se convierten en `d_`, `y_`, etc.
Puedes verlo en el [código fuente](https://github.com/vim/vim/blob/759d81549c1340185f0d92524c563bb37697ea88/src/normal.c#L6502).

- `x`, `D` y `&` tampoco son comandos independientes. Son sinónimos de `dl`, `d$` y `:s\r`, respectivamente.
Consulta la [lista completa de sinónimos](https://github.com/vim/vim/blob/759d81549c1340185f0d92524c563bb37697ea88/src/normal.c#L5365).

- Puedes leer este [artículo sobre el funcionamiento de los modos en Vim e IdeaVim](https://github.com/JetBrains/ideavim/wiki/how-many-modes-does-vim-have).

- ¿Has usado alguna vez `U` después de `dd`? [Ni lo intentes](https://github.com/vim/vim/blob/759d81549c1340185f0d92524c563bb37697ea88/src/ops.c#L874).

- Muchas variables relacionadas con el modo visual empiezan con dos mayúsculas, como `VIsual_active`. Hay [más ejemplos en el código fuente](https://github.com/vim/vim/blob/master/src/normal.c#L17).
  Según [esta explicación](https://vi.stackexchange.com/a/42885/12441), se hizo así para evitar conflictos con X11.

- Otras [peculiaridades](https://github.com/vim/vim/blob/759d81549c1340185f0d92524c563bb37697ea88/src/ex_docmd.c#L1845) de vi:
    * `:3` salta a la línea 3.
    * `:3|...` muestra la línea 3.
    * `:|` muestra la línea actual.

- Vim Script no ignora los espacios en blanco antes de una coma. Por ejemplo, `F(a ,b)` produce el error E475.

- Una constante curiosa de [undolevels](https://vimhelp.org/options.txt.html#%27undolevels%27):
  > El valor local se establece en -123456 cuando se debe usar el valor global.

- ¡Vi, a diferencia de Vim, forma parte del estándar POSIX y [tiene su propia especificación](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/vi.html)! Al activar la compatibilidad con Vi mediante la opción `'compatible'`, Vim cumple en gran medida el estándar POSIX, aunque quedan algunas diferencias que se pueden ajustar con `'copoptions'`. La especificación describe el comportamiento de los comandos con más precisión que la documentación de usuario. Por ejemplo, indica en qué línea y columna queda el cursor tras ejecutar un comando. [Consulta `:help posix` para obtener más detalles](https://vimhelp.org/vi_diff.txt.html#posix).

- La documentación de Vim esconde muchas sorpresas. De vez en cuando encontramos alguna, y el usuario de GitHub mikesmithgh ha reunido [una amplia colección](https://github.com/mikesmithgh/vimpromptu).
  - Además de `:call err_teapot()`, que devuelve `E418: I'm a teapot`, existe `:call err_teapot(1)`, que devuelve `E503: Coffee is currently not available`. Por supuesto, ambos comandos también funcionan en IdeaVim.

- En el modo de inserción, todas las combinaciones con `Ctrl` tienen una función asignada salvo `Ctrl-B`. La documentación lo señala con el título **«CTRL-B in Insert mode gone»**. Ejecuta `:h i_CTRL-B-gone` en Vim para saber por qué se eliminó `Ctrl-B`.

Licencia
-------

IdeaVim se distribuye bajo la licencia MIT.

Los componentes de terceros y sus licencias se enumeran en [ThirdPartyLicenses.md](ThirdPartyLicenses.md).

Todas las versiones anteriores a la 2.0.0 se distribuyeron bajo los términos de la licencia GPL-2.0 o posterior.
El último commit antes del cambio a la licencia MIT fue 05852b07c6090ad40fde7d3cafe0b074604f7ac5.
Puedes leer más sobre el cambio de licencia en https://github.com/JetBrains/ideavim/discussions/543


<!-- Insignias -->
[jb-official]: https://confluence.jetbrains.com/display/ALL/JetBrains+on+GitHub
[jb-official-svg]: https://jb.gg/badges/official.svg

[plugin-repo]: https://plugins.jetbrains.com/plugin/164-ideavim
[plugin-downloads-svg]: http://img.shields.io/jetbrains/plugin/d/IdeaVIM
[plugin-rating-svg]: http://img.shields.io/jetbrains/plugin/r/rating/IdeaVIM
[plugin-version-svg]: https://img.shields.io/jetbrains/plugin/v/ideavim?label=version

[gitter-svg]: https://badges.gitter.im/JetBrains/ideavim.svg
[gitter]: https://gitter.im/JetBrains/ideavim?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge

[twitter]: https://twitter.com/ideavim
[twitter-svg]: https://img.shields.io/twitter/follow/ideavim?label=twitter%20%40ideavim

[contributions-welcome-svg]: http://img.shields.io/badge/contributions-welcome-brightgreen
[contributions-welcome]: https://github.com/JetBrains/ideavim/blob/master/CONTRIBUTING.md
