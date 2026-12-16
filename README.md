<img src="src/main/resources/META-INF/pluginIcon.svg" width="80" height="80" alt="unancha" align="left"/>

IdeaVim
===

[![JetBrains kikinpa rurasqan][jb-official-svg]][jb-official]
[![Yanapakuqkunata chaskiyku][contributions-welcome-svg]][contributions-welcome]
[![Uraykachisqakuna][plugin-downloads-svg]][plugin-repo]
[![Chaninchay][plugin-rating-svg]][plugin-repo]
[![Rikch'ay][plugin-version-svg]][plugin-repo]
[![Gitter][gitter-svg]][gitter]
[![codecov](https://codecov.io/gh/JetBrains/ideavim/branch/master/graph/badge.svg)](https://codecov.io/gh/JetBrains/ideavim)
[![Twitter][twitter-svg]][twitter]

IdeaVimqa JetBrains IDEkunapi Vim nisqata llamk'achinapaqmi.

<a id="contact-maintainers"></a>

##### IdeaVimta waqaychaqkunawan rimanaykipaq
* [Pantaykunata willanaykipaq](https://youtrack.jetbrains.com/issues/VIM)
* Twitterpi [@IdeaVim](https://twitter.com/ideavim)
* [Gitterpi rimay](https://gitter.im/JetBrains/ideavim)
* [JetBrains nisqap sirwiqninpi](https://discord.gg/jetbrains) [IdeaVimpa rimanakunan](https://jb.gg/bi6zp7)

##### Yanapakuq t'inkikuna

* [Yapanap qallariy p'anqan](https://lp.jetbrains.com/ideavim/)
* [Marketplacepi yapana](https://plugins.jetbrains.com/plugin/164-ideavim)
* [Hukchasqakuna](CHANGES.md)
* [Sapa kuti kodiguta hukllachaspa rurasqa musuq rikch'aykuna](https://ideavim.teamcity.com/)

#### Maykunapi llamk'an

IntelliJ IDEA, PyCharm, GoLand, CLion, PhpStorm, WebStorm, RubyMine, DataGrip, DataSpell, Rider, Cursive,
Android Studio, hinallataq wak [JetBrains IDEkunapi](https://www.jetbrains.com/ides/).

Churay hinaspa allichay
------------

- IdeaVimta churanaykipaq `Settings | Plugins` nisqaman riy.
[Imayna churanaykita](https://www.jetbrains.com/help/idea/managing-plugins.html#) ñawiriy.

- Vimta llamk'achinaykipaq utaq sayachinaykipaq menúpi `Tools | Vim` nisqata akllay.

- `~/.vimrc` khiputa hina `~/.ideavimrc` khiputa llamk'achiy ([aswanta yachay](#khipukuna)). XDG kamachiytapas qatiy atinki.

- Huk ñit'ina imaymana ruraykunaman t'inkisqa kaptinqa, kaykunawan allichay atinki.
     - Linuxpi Windowspipas `File | Settings | Editor | Vim` hinallataq `File | Settings | Keymap`
     - macOSpi `Preferences | Editor | Vim` hinallataq `Preferences | Keymap`
     - `~/.ideavimrc` khipupi Vimpa sapa kuti llamk'achisqan ñit'ina t'inkiykuna

Ñawpaqta malliy
-------------------

¿Musuq ruraykunata, allichasqakunatapas malliyta munankichu? Early Access Program nisqaman yaykuy,
chaymanta EAPpa musuq rikch'ayninkunata sapa musuqyachiypi chaskinaykipaq.

1. Imayna kasqanta rikuchiq siq'ipi IdeaVimpa unanchanta <img src="src/main/resources/META-INF/pluginIcon_noBorders.svg" width="16" height="16" alt="unancha"/> ñit'iy.
   Chaymanta `Early Access Program` | `Subscribe to EAP` nisqata akllay.


Kikiykipas kayhinata EAP musuqyachiykunata chaskinaykipaq qillqachikuwaq.

1. `Settings | Plugins` nisqata kichay.
2. Kiruyuq muyuta :gear: ñit'iy, `Manage Plugin Repositories` nisqata akllay, hinaspa kay URLta yapay.
```
https://plugins.jetbrains.com/plugins/eap/ideavim
```

Manaraq lluqsimuq musuq ruraykunata riqsinaykipaq [hukchasqakunata](CHANGES.md) qhaway.

EAPpa rikch'ayninkunataqa lluqsichinankupaq ñawpaqta mallinapaq qusqanku wak programakunamanta
sapaqchaymi allin. Yuyariy, wakin kutipiqa EAP rikch'aykuna
beta nisqakunamantapas aswan achka pantayniyuqmi kanman.

Munasqayki pachapi yuyayniykita kaykunapi willawayku.
* Twitterpi [@IdeaVim](https://twitter.com/ideavim)
* [Pantaykunata willanaykipaq](https://youtrack.jetbrains.com/issues/VIM)


Vimwan ima ruway atisqaykimanta pisillapi
---------------------------------

Kaykunam IdeaVimpi llamk'aq Vimpa wakin rurayninkuna, kamachiyninkunapas.

* Llamk'ay ñankuna (normal, qillqa yaykuchiy, rikuchiy, akllay, hukkunapas)
* Kuyunapaq, pichanapaq, hukchanapaq, t'uqukunawan llamk'anapaq kamachiykuna, hukkunapas
* Ñit'inakunata kamachiykunaman t'inkiy
* Unanchakuna, macrokuna, iskay ñit'inawan qillqasqa sanampakuna, registrokuna
* Wakin [set kamachiykuna](https://github.com/JetBrains/ideavim/wiki/set-commands)
* Maskanapaq, maskaspa rantichinapaqpas Vimpa llapa expresiones regulares nisqankuna
* Internetpi Vimpa yanapaynin
* Allichanapaq `~/.ideavimrc` khipu
* Vim Script, wakin [ukhunpiña kaq funcionkunawan](vimscript-info/FUNCTIONS_INFO.MD)
* IdeaVimpa yapanankuna

Kaytapas qhaway.

* [Aswan achka runakunaq mañakusqanku musuq ruraykuna, allichanapaq pantaykunapas](https://youtrack.jetbrains.com/issues/VIM?q=%23Unresolved+sort+by%3A+votes)

Khipukuna
-----

* `~/.ideavimrc`
    * IdeaVimllapaq Vim qallariy kamachiykuna

<details>
<summary><strong>Qhawachina</strong> (rikunaykipaq ñit'iy)</summary>

```vim
""" Ch'usaq ñit'inata leader hina churay ---
let mapleader=" "

""" Yapanakuna -----------------------------
set surround
set multiple-cursors
set commentary
set argtextobj
set easymotion
set textobj-entire
set ReplaceWithRegister

""" Yapanakunata allichay ------------------
let g:argtextobj_pairs="[:],(:),<:>"

""" Llapanpaq allichay ---------------------
set showmode
set so=5
set incsearch
set nu

""" IDEAllapaq allichay --------------------
set ideajoin
set ideastatusicon=gray
set idearefactormode=keep

""" Ñit'ina t'inkiykuna --------------------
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
<summary><strong>Akllanaykipaq yuyaychasqayku</strong> (rikunaykipaq ñit'iy)</summary>

[defaults.vim](https://github.com/vim/vim/blob/master/runtime/defaults.vim) khipumantapas kaykunata akllanaykita yuyaychayku.

```vim
" Cursorpa muyuriqninpi wakin siq'ikunata rikuchiy. T'uquq qallariyninpa
" utaq tukukuyninpa qayllanpi mauswan ñit'iptiykiqa qillqan kuyunqa.
set scrolloff=5

" Qillqachkaspa maskay.
set incsearch

" Ex ñanta ama llamk'achiychu. Qillqata allichanaykipaq Q ñit'iy.
map Q gq
```
</details>


Kay kamachiywan `~/.ideavimrc` khipumanta `~/.vimrc` khipuykita ñawiriy atinki.

    source ~/.vimrc

JVMpa `user.home` akllananta hukchaspaqa, maypichus IdeaVim `.ideavimrc` khipuykita
maskan chaytapas hukchanki. Kay hina, `-Duser.home=/my/alternate/home` nisqata
churaptiykiqa, IdeaVimqa `~/.ideavimrc` khipuq rantinpi
`/my/alternate/home/.ideavimrc` khiputa ñawirispa kamachiyninkunata ruran.

[XDG](https://specifications.freedesktop.org/basedir-spec/basedir-spec-latest.html) kamachiyta qatispapas qallariy kamachiykunata churay atinki.
Allichasqaykikunata `$XDG_CONFIG_HOME/ideavim/ideavimrc` khipupi waqaychay.

`IDEA_VIM_CUSTOM_VIMRC` nisqa muyuriq variablewanpas `.ideavimrc` khipuykiman
ñanta kikiyki akllay atinki. Chayna kaptinqa IdeaVimqa sapa kuti maskanan
chiqaskunap rantinpi chay ñanta qatin.


IdeaVimpa yapanankuna
--------------------

[doc/IdeaVim Plugins.md](https://github.com/JetBrains/ideavim/wiki/IdeaVim-Plugins) nisqata qhaway.

IDEpa rurayninkunata llamk'achiy
---------------------

IdeaVimqa IDEpa mayqin ruraynintapas yupachanapaq, llamk'achinapaqpas kamachiykunata yapan.
Ex kamachiykunata hina utaq `:map` nisqawan ñit'inakunaman t'inkispa llamk'achiy atinki.

### Ruraykunata llamk'achiy
* `<Action>({action_id})`
    * Ñit'inakunata t'inkinaykipaq `<Action>` nisqa simita llamk'achiy atinki. Ama paréntesiskunata qunqaychu.
    * Kay hina, `map gh <Action>(ShowErrorDescription)` nisqawan `gh` ñit'ispa pantaymanta willakuyta rikunki.
    * :warning: `<Action>` nisqaman t'inkiykunaqa `noremap` nisqawan mana llamk'anchu.
      Mayk'aqchus chayta munanki chayqa [willawayku](https://github.com/JetBrains/ideavim#contact-maintainers).
* `:action {action_id}`
    * `{action_id}` nisqawan rurayta llamk'achiy. Ex kamachiy siq'imanta llamk'an.
    * Ñit'inakunata t'inkispaqa ama `:action` nisqata llamk'achiychu. `<Action>` nisqata llamk'achiy.

### Ruraykunaq IDninkunata maskay

* IJpi `IdeaVim: track action IDs` kamachiyqa llamk'achisqa ruraykunaq IDninkunata rikuchin.
  "Search everywhere" nisqapi tariwaq (`shift` iskay kuti ñit'iy).

    <details>
        <summary><strong>"Track action IDs" nisqamanta</strong> (rikunaykipaq ñit'iy)</summary>
        <picture>
            <source media="(prefers-color-scheme: dark)" srcset="assets/readme/track_action_dark.gif">
        <img src="assets/readme/track_action_light.gif" alt="Ruraykunaq IDninkunata qatiy"/>
        </picture>
    </details>


* `:actionlist [pattern]`
    * IDEpa rurayninkunata IDman hina utaq ñit'ina t'inkiykunaman hina maskay (kay hina, `:actionlist extract`, `:actionlist <C-D`).

##### Qhawachinakuna

```vim
" \r nisqata Reformat Code rurayman t'inkiy
:map \r <Action>(ReformatCode)

" Pantay maskayta qallarinapaq <leader>d nisqata t'inkiy
:map <leader>d <Action>(Debug)

" Kunan siq'ipi sayana unancha churanapaq utaq qichunapaq \b nisqata t'inkiy
:map \b <Action>(ToggleLineBreakpoint)
```

##### Sapa kuti llamk'achisqa wakin ruraykuna

```
ShowHoverInfo - Utqaylla yanapakuyta, pantaymanta willakuytapas rikuchin
QuickImplementations - Imayna sut'inchasqa kasqanta utqaylla rikuchin
```

Autocmd
----------

Qillqana ukhupi imapas kaptin kamachiykuna kikinmanta rurakunankupaq IdeaVimpi Vimpa `:autocmd` nisqanta llamk'achiy atinki.
Kaykunawan llamk'an, `InsertEnter`/`InsertLeave`, bufferpi kaqkuna (`BufEnter`, `BufLeave`, `BufRead`,
`BufNewFile`, `BufWritePre`, `BufWritePost`), t'uqupi kaqkuna (`WinEnter`, `WinLeave`),
focota chaskiy utaq chinkachiy (`FocusGained`, `FocusLost`), hinallataq `FileType`. Llapa glob rikch'anakunatapas
(`*`, `**`, `?`, `[abc]`, `{a,b}`) augroup huñukunatapas llamk'achiy atinki.

```vim
autocmd BufWritePre *.py echo "saving python"
autocmd FileType python setlocal shiftwidth=4
```

Llapa susidiykunamanta, mayqinkunachus ñawpaqta susidin chaymanta, IntelliJpi ima sapaq kasqanmanta yachanaykipaq
[doc/autocmd.md](doc/autocmd.md) nisqata ñawiriy.


Vim Script
------------

IdeaVimqa Vim Script simipi kikiyki qillqasqayki scriptkunata llamk'achiyta atin.
Kunanqa chay simiq llapa rurayninkunam llamk'an. Ichaqa wakin ukhupiña kaq funcionkuna, akllanakunapas manaraqmi llamk'ankuchu.

Ichapas kay
[Vim Scriptmanta rimanakuypi](https://github.com/JetBrains/ideavim/discussions/357) yanapayta tariwaq.


### IDEllapaq akllanakuna

`has('ide')` funcionta waqyaptiykiqa IdeaVimpi `1` kutichin, Vim/NeoVimpiñataq `0` kutichin.
`&ide` akllanapiqa IDEykiq sutin, edicionninpas kachkan, kay hina, "IntelliJ IDEA Ultimate Edition".
Kunan llamk'achisqayki IDEpa chay chaninta yachanaykipaq `:echo &ide` kamachiyta ruray.
Sapa IDEpaq allichanaykipaq Vimpa regexp tupachiqninkunata llamk'achiy, `=~?` (hatun huch'uy sanampakunata mana sapaqchaspa) utaq `=~#` (sapaqchaspa).

**Imayna allichanaykipaq qhawachina**

```vim
" Vimpipas IdeaVimpipas llamk'aq akllanakuna, ñit'ina t'inkiykunapas
set nu
set relativenumber

if has('ide')
  " IdeaVimllapi kaq ñit'ina t'inkiykuna, akllanakunapas
  map <leader>f <Action>(GotoFile)
  map <leader>g <Action>(FindInPath)
  map <leader>b <Action>(Switcher)

  if &ide =~? 'intellij idea'
    if &ide =~? 'community'
      " IntelliJ IDEA Community Edition nisqapaq wakin ñit'ina t'inkiykuna, akllanakunapas
    elseif &ide =~? 'ultimate'
      " IntelliJ IDEA Ultimate Edition nisqapaq wakin ñit'ina t'inkiykuna, akllanakunapas
    endif
  elseif &ide =~? 'pycharm'
    " PyCharmllapaq ñit'ina t'inkiykuna, akllanakunapas
  endif
else
  " Vim/Neovimpaq wakin ñit'ina t'inkiykuna
  nnoremap <leader>f <cmd>Telescope find_files<cr>
endif
```

:gem: Yanapakuy
------------

Llapaq yanapayninwanmi IdeaVim ñawpaqman purin :muscle:. Huch'uy yanapaypas ancha chaninniyuqmi!

Ñuqaykuwan llamk'ayta qallarinaykipaq [CONTRIBUTING.md](CONTRIBUTING.md) khipupi yanapakuy pusayta ñawiriy.

😎 2025 watapi yanapakuqkunaman premio quyta qallarirqayku. Aswanta yachanaykipaq chay pusayta ñawiriy.

Ruraqkuna
-------

[AUTHORS.md](AUTHORS.md) khipupi
ruraqkunaq, yanapakuqkunaq sutinkunata tariwaq.

IdeaVimwan aswan allin llamk'anaykipaq yuyaychaykuna
-------

- IJpa Vimpa atiyninkunata kuska llamk'achiy.
    - IDEwan siq'ikunata huñunaykipaq `set ideajoin` nisqata churay. [Qhawachinakunata](https://jb.gg/f9zji9) qhaway.
    - Vimpi IJpa kikin k'askachinanta llamk'achinaykipaq `clipboard` nisqapi `ideaput` llamk'achkanchu chayta qhaway.
    - IJpa p'anqa unanchankunata IdeaVimpa llapanpaq unanchankunawan tupachinaykipaq `set ideamarks` nisqata churay (hatun sanampayuq unanchakunallawan llamk'an).
    - Wak [Ex kamachiykunatapas](https://github.com/JetBrains/ideavim/wiki/set-commands) qhaway.

- Vimpaq allichasqaykita IdeaVimpipas llamk'achiy. `~/.ideavimrc` khipupi `source ~/.vimrc` nisqata churay.
- Imayna kasqanta rikuchiq siq'ip unanchanta [`ideastatusicon` akllanawan](https://github.com/JetBrains/ideavim/wiki/set-commands) kamachiy.
- ¿Kodiguta wakmanta allichaptiyki imayna llamk'asqanta manachu riqsinki? [`idearefactormode` akllanata](https://github.com/JetBrains/ideavim/wiki/set-commands) qhaway.

Vimmanta wakin yachaykuna
-------

Kunanqa asillata samarisun, kusirikusun! IdeaVimta rurachkaspa wakin musphanapaq kaqkunata tarirqayku.
Chaykunata qammanpas willayta munayku.

- `dd`, `yy`, `cc` nisqa sapaq kamachiykunaqa manam kanchu. Kay hina, `dd` nisqaqa siq'ita pichanapaq
`d` kamachiyta `d` kuyuywan kuska llamk'achin.
¡Suyay, Vimpiqa `d` kuyuy mana kanchu! Chaynam. Chayraykum Vimqa wakin kamachiykunapaq
[kamachiywan kuyuywan kikin kasqanta](https://github.com/vim/vim/blob/759d81549c1340185f0d92524c563bb37697ea88/src/normal.c#L6468) qhawan.
Kikin kaptinqa chay kuyuypa rantinpi `_` kuyuyta ruran.
`_` nisqa kuyuyqa kunan siq'ita rikuchin. Vi yanapakuypipas manam chaymanta qillqasqachu.
Chaymi `dd`, `yy` hinallataq huk chayna kamachiykuna `d_`, `y_` nisqakunaman tikrakun.
[Kaypi](https://github.com/vim/vim/blob/759d81549c1340185f0d92524c563bb37697ea88/src/normal.c#L6502)
chayta yachachiq kodiguta tariwaq.

- `x`, `D`, `&` nisqakunapas manam sapaq kamachiykunachu. Sapa hukmi, chay siq'illapi, `dl`, `d$`, `:s\r` nisqawan kikillan.
[Kaypi](https://github.com/vim/vim/blob/759d81549c1340185f0d92524c563bb37697ea88/src/normal.c#L5365)
llapa kikillanta ruraq kamachiykunata tariwaq.

- Vimpi IdeaVimpipas imayna sapa llamk'ay ñan purisqanmanta [kay qillqata](https://github.com/JetBrains/ideavim/wiki/how-many-modes-does-vim-have) ñawiriy atinki.

- ¿Hayk'aqllapas `dd` qhipaman `U` nisqata llamk'achirqankichu? [Ama malliyllatapas malliychu](https://github.com/vim/vim/blob/759d81549c1340185f0d92524c563bb37697ea88/src/ops.c#L874).

- Rikuchiy ñanwan t'inkisqa achka variablekuna iskay hatun sanampawan qallarin, kay hina, `VIsual_active`. [Wakin qhawachinakuna](https://github.com/vim/vim/blob/master/src/normal.c#L17).
  [Kaypi](https://vi.stackexchange.com/a/42885/12441) ninkuhina, X11 nisqawan mana ch'aqwananpaq chaynata rurarqanku.

- Vi nisqamanta wak [musphanapaq kaqkuna](https://github.com/vim/vim/blob/759d81549c1340185f0d92524c563bb37697ea88/src/ex_docmd.c#L1845)
    * ":3"       kimsa ñiqin siq'iman p'itan
    * ":3|..."   kimsa ñiqin siq'ita rikuchin
    * ":|"       kunan siq'ita rikuchin

- Vim Scriptqa comaq ñawpaqninpi ch'usaq kaqta yupallantaq. `F(a ,b)` => E475.

- [undolevels](https://vimhelp.org/options.txt.html#%27undolevels%27) nisqapaq huk musphanapaq yupay
  > Llapanpaq chaniwan llamk'anapaqqa kayllapaq chanita -123456 nisqamanmi churana.

- Viqa POSIX kamachiymi, Vimqa manam. ¡Viqa [kikin sut'inchayninniyuqmi](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/vi.html)! `'compatible'` akllanawan Vi hina llamk'ananta akllaptiykiqa Vimqa yaqa llapa POSIX kamachiykunata qatin. Ichaqa wakin sapaq kaqkuna kanraqmi, chaykunata `'copoptions'` nisqawan hukchay atinki. Kay sut'inchayqa llamk'achiqkunapaq qillqamanta aswan chiqapta sapa kamachiy imayna llamk'asqanta willan. Kamachiyta ruraspa mayqin siq'ipi mayqin columnapi cursor qhipasqantapas willanmi. [Aswanta yachanaykipaq `:help posix` nisqata ñawiriy](https://vimhelp.org/vi_diff.txt.html#posix).

- Vimpa yanapakuq qillqankunapi achka pakasqa asichikuykuna kan. Wakin kutillapi taripuyku. GitHubpi mikesmithgh sutiyuq runataq [kaypi](https://github.com/mikesmithgh/vimpromptu) achkata huñusqa.
  - `:call err_teapot()` nisqaqa `E418: I'm a teapot` nisqata kutichin, `:call err_teapot(1)` nisqataq `E503: Coffee is currently not available` nisqata kutichin. ¡Imaynan mana, IdeaVimpipas iskayninmi llamk'an!

- Qillqa yaykuchiy ñanpiqa `Ctrl-B` nisqallam qispin, llapa wak `Ctrl` ñit'inakunaqa ruraykunaman t'inkisqañam.
  Yanapakuq qillqapiqa **“Qillqa yaykuchiy ñanpi CTRL-B chinkarun”** ninmi. Imaraykuchus `Ctrl-B` nisqata qichurqanku chayta yachanaykipaq Vimpi `:h i_CTRL-B-gone` nisqata waqyay.

Licencia
-------

IdeaVimqa MIT licencianiyuqmi.

Wak ruraqkunaq llamk'ayninkunata, licenciankunatapas [ThirdPartyLicenses.md](ThirdPartyLicenses.md) khipupi tariwaq.

2.0.0 ñawpaqta lluqsiq llapa rikch'aykunaqa GPL-2.0 utaq chaymanta qhipaman lluqsiq licenciaq kamachiyninkunawanmi lluqsirqanku.
MITman manaraq tikraspa qhipa kaq commitqa 05852b07c6090ad40fde7d3cafe0b074604f7ac5 karqan.
Licencia tikraymanta aswanta [kaypi](https://github.com/JetBrains/ideavim/discussions/543) ñawiriy atinki.


<!-- Unanchakuna -->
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
