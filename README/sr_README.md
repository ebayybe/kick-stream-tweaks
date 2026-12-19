<div align="center">

[English](https://github.com/ebayybe/kick-stream-tweaks/blob/main/README/en_README.md) · [العربية](https://github.com/ebayybe/kick-stream-tweaks/blob/main/README/ar_README.md) · [Беларуская](https://github.com/ebayybe/kick-stream-tweaks/blob/main/README/be_README.md) · [Български](https://github.com/ebayybe/kick-stream-tweaks/blob/main/README/bg_README.md) · [Čeština](https://github.com/ebayybe/kick-stream-tweaks/blob/main/README/cs_README.md) · [Dansk](https://github.com/ebayybe/kick-stream-tweaks/blob/main/README/da_README.md) · [Deutsch](https://github.com/ebayybe/kick-stream-tweaks/blob/main/README/de_README.md) · [Ελληνικά](https://github.com/ebayybe/kick-stream-tweaks/blob/main/README/el_README.md) · [Español](https://github.com/ebayybe/kick-stream-tweaks/blob/main/README/es_README.md) · [Suomi](https://github.com/ebayybe/kick-stream-tweaks/blob/main/README/fi_README.md) · [Français](https://github.com/ebayybe/kick-stream-tweaks/blob/main/README/fr_README.md) · [हिन्दी](https://github.com/ebayybe/kick-stream-tweaks/blob/main/README/hi_README.md) · [English (India)](https://github.com/ebayybe/kick-stream-tweaks/blob/main/README/en-in_README.md) · [Hrvatski](https://github.com/ebayybe/kick-stream-tweaks/blob/main/README/hr_README.md) · [Magyar](https://github.com/ebayybe/kick-stream-tweaks/blob/main/README/hu_README.md) · [Bahasa Indonesia](https://github.com/ebayybe/kick-stream-tweaks/blob/main/README/id_README.md) · [Italiano](https://github.com/ebayybe/kick-stream-tweaks/blob/main/README/it_README.md) · [日本語](https://github.com/ebayybe/kick-stream-tweaks/blob/main/README/ja_README.md) · [한국어](https://github.com/ebayybe/kick-stream-tweaks/blob/main/README/ko_README.md) · [Lietuvių](https://github.com/ebayybe/kick-stream-tweaks/blob/main/README/lt_README.md) · [Latviešu](https://github.com/ebayybe/kick-stream-tweaks/blob/main/README/lv_README.md) · [Македонски](https://github.com/ebayybe/kick-stream-tweaks/blob/main/README/mk_README.md) · [Монгол](https://github.com/ebayybe/kick-stream-tweaks/blob/main/README/mn_README.md) · [Bahasa Melayu](https://github.com/ebayybe/kick-stream-tweaks/blob/main/README/ms_README.md) · [Nederlands](https://github.com/ebayybe/kick-stream-tweaks/blob/main/README/nl_README.md) · [Norsk](https://github.com/ebayybe/kick-stream-tweaks/blob/main/README/no_README.md) · [Polski](https://github.com/ebayybe/kick-stream-tweaks/blob/main/README/pl_README.md) · [Português](https://github.com/ebayybe/kick-stream-tweaks/blob/main/README/pt_README.md) · [Română](https://github.com/ebayybe/kick-stream-tweaks/blob/main/README/ro_README.md) · [Русский](https://github.com/ebayybe/kick-stream-tweaks/blob/main/README/ru_README.md) · [Slovenčina](https://github.com/ebayybe/kick-stream-tweaks/blob/main/README/sk_README.md) · **Srpski** · [Svenska](https://github.com/ebayybe/kick-stream-tweaks/blob/main/README/sv_README.md) · [ไทย](https://github.com/ebayybe/kick-stream-tweaks/blob/main/README/th_README.md) · [Türkçe](https://github.com/ebayybe/kick-stream-tweaks/blob/main/README/tr_README.md) · [Tiếng Việt](https://github.com/ebayybe/kick-stream-tweaks/blob/main/README/vi_README.md) · [简体中文](https://github.com/ebayybe/kick-stream-tweaks/blob/main/README/zh-cn_README.md) · [繁體中文](https://github.com/ebayybe/kick-stream-tweaks/blob/main/README/zh-tw_README.md)

# Kick Stream Tweaks

**Ваш Кицк плејер, запамћен.** Квалитет, јачина звука и брзина се аутоматски враћају на сваки стрим, уз брзу, потпуно локализовану контролну таблу.

[![Kick Stream Tweaks preview](https://raw.githubusercontent.com/ebayybe/kick-stream-tweaks/main/Photo/kick-stream.png)](https://github.com/ebayybe/kick-stream-tweaks/blob/main/Photo/kick-stream.png)


[![Version](https://img.shields.io/badge/version-1.3.3-53fc18?style=flat-square)](https://github.com/ebayybe/kick-stream-tweaks/releases)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](./LICENSE)
[![Languages](https://img.shields.io/badge/languages-38-8a5cf6?style=flat-square)](#languages)
[![Userscript](https://img.shields.io/badge/Tampermonkey%20%7C%20Violentmonkey-supported-orange?style=flat-square)](#installation)

[Инсталирај](#installation) · [Карактеристике](#features) · [Мапа подешавања](#settings-map) · [Пречице](#shortcuts) · [Референца функције](https://github.com/ebayybe/kick-stream-tweaks/blob/main/docs/sr_FUNCTIONS.md) · [Цхангелог](https://github.com/ebayybe/kick-stream-tweaks/blob/main/CHANGELOG/sr_CHANGELOG.md) · [Издања](https://github.com/ebayybe/kick-stream-tweaks/releases)

</div>

<a id="features"></a>
## Карактеристике

- **Квалитет који остаје.** Одаберите квалитет уживо и ВОД једном; примењује се на сваки нови ток. Ако тачан квалитет недостаје, скрипта се враћа на следећи нижи (или на Ауто).
- **Јачина звука која остаје.** Јачина звука и искључивање звука се враћају по стриму, уз упозорење о јакој јачини звука и клизач уживо који остаје синхронизован са плејером.
- **Профили по каналу.** Отворите стрим, притисните **Сачувај овај канал** и тај канал ће запамтити свој квалитет, јачину, брзину и звук. Додајте групу и белешку, паузирајте сачувана подешавања или потпуно искључите канал из аутоматизације.
- **Брза унапред подешена подешавања.** Уштедите пропусни опсег, најбољи квалитет, тихо гледање и ВОД једним кликом.
- **Алатке.** Тајмер за спавање, приказ фокуса, поновна синхронизација плејера, контроле распореда страница (сакриј ћаскање, скупи леви мени) и безбедан режим који паузира све аутоматске промене.
- **Замрзни аларм.** Репродукује гласан аларм и приказује обавештење када се плејер замрзне или прикаже црни екран, чак и ако је картица минимизирана.
- **Дугме за брзо преузимање.** Плутајуће дугме које се може превући и које једним кликом преузима вашу награду. Четири дизајна, пет икона или сопствена слика, подесива величина и непрозирност.
- **Аутоматско преузимање награда.** Опционо: чека Кицк-ово обавештење о награди (или проверава распоред), тражи шта је доступно и поново затвара прозор (подразумевано искључено).
- **Тиха репродукција.** Утишава стрим без искључивања звука плејера, тако да наставља да се репродукује у картици у позадини. Подесите га глобално или по сачуваном каналу.
- **Упозорења.** Обавештења која можете да превучете, промените величину и искључите звук, плус опциони звучни ефекти са јачином звука по догађају.
- **Редизајниран интерфејс.** Груписана бочна трака, претрага подешавања, светле и тамне теме, боје нагласка, компактни режим, скалирање текста и висок контраст.
- **Анимације које контролишете.** Преглед уживо, три унапред подешена подешавања и одвојени ефекти отварања, лебдења и индикатора. Поштује системску поставку „смањи кретање“.
- **38 језика** са заставама. Интерфејс прати језик вашег претраживача при првом покретању и памти ваш избор након тога.
- **Приватно по дизајну.** Све остаје у вашем прегледачу. Нема телеметрије, нема мрежних захтева.

- **Početni ekran učitavanja.** Prikazuj ekran učitavanja u Kick stilu dok se skripta pokreće. Promena stupa na snagu pri sledećem potpunom učitavanju stranice. (Izgled).
- **Indikator učitavanja pri navigaciji.** Prikazuj tanku traku na vrhu tokom navigacije na Kicku ako prelaz traje duže od 500 ms. (Izgled).

<a id="installation"></a>
## Инсталација

1. Инсталирајте менаџер корисничких скрипти: [Tampermonkey](https://www.tampermonkey.net/) или [Violentmonkey](https://violentmonkey.github.io/).
2. Отвори [`kick-stream-tweaks.user.js`](https://github.com/ebayybe/kick-stream-tweaks/raw/main/kick-stream-tweaks.user.js) и потврдите инсталацију.
3. Отворите било који стрим на [kick.com](https://kick.com) и притисните **Ф2**.

Ажурирања испоручује ваш менаџер корисничких скрипти. Такође можете гледати [Releases](https://github.com/ebayybe/kick-stream-tweaks/releases) страница.

## Чување подешавања за канал

1. Отворите ток канала који желите да прилагодите.
2. Отворите панел (`F2`) и притисните **Сачувај овај канал** (на страници **Канали** или из наговештаја на страници **Репродукција**). Тренутни квалитет, јачина, брзина и подешавања звука се чувају за тај канал.
3. Фино их подесите у уређивачу испод дугмета. Они се аутоматски примењују сваки пут када отворите тај канал.

Користите прекидач **Примени сачувана подешавања на овом каналу** да паузирате профил без брисања или **Уклони** да бисте га избрисали. Сви сачувани канали су наведени под **Канали → Сачувани канали**, где можете да претражујете, сортирате, качите, групишете, додајете белешке, правите резервне копије и враћате их.

<a id="settings-map"></a>
## Мапа подешавања

| Група | Страница | Шта је унутра |
| --- | --- | --- |
| Плаиер | **Репродукција** | Унапред подешене поставке, квалитет уживо/ВОД, резервни, јачина звука, искључивање звука, упозорење о гласној јачини звука, брзина |
| Плаиер | **Канали** | Тренутни профил канала, сачувани канали, претрага, групе, белешке, резервна копија |
| Плаиер | **Алати** | Тајмер за спавање, изглед странице, награде за аутоматско преузимање, дугме за брзо преузимање, аларм за замрзавање, брзе акције, приказ фокуса |
| Алертс | **Обавештења** | Не узнемиравај, величина, трајање, непрозирност, позиција, историја |
| Алертс | **Звуци** | Главни прекидач и јачина звука, прекидач по догађају, јачина звука и преглед |
| Интерфејс | **Изглед** | Тема, стил панела, боја нагласка, густина, контраст, замућење, размера текста, језик |
| Интерфејс | **Анимације** | Преглед уживо, унапред подешена подешавања, ефекти отварања/лебдења/индикатора, брзина |
| Интерфејс | **Пречице** | Пречице менија и пречице за радњу |
| Систем | **Дијагностика** | Статус уживо, скенирање квалитета, провера конфликта, безбедни режим, евиденција акција |
| Систем | **Подаци и о** | Извоз, увоз, поништавање, ресетовање, враћање резервне копије, везе |

Сваки клизач такође реагује на точкић миша док га лебдите. Користите оквир за претрагу на врху панела да пронађете било које подешавање по имену. Претрага такође разуме енглеске називе, тако да функционише исто у свим језицима интерфејса, а тастери који су тамо откуцани никада не доспевају на страницу.

## Дугме за брзо полагање права

Омогућите га у **Алатке → Дугме за брзо полагање права на страници**. На стриму се појављује мало дугме:

- **Превуците** било где; његов положај се памти.
- **Кликните** на њега да бисте преузели своју награду (отвара прозор за награде, притисне *Преузми*, затвара прозор и враћа се у стрим).
- **светли и показује црвену тачку** када се појави обавештење о награди Кика. Укључите *Прикажи само када је награда доступна* да би остала скривена до краја времена.
- Одаберите **стил** (Орб, Пилл, Гласс, Флат), уграђену **икону** или **сопствену слику** (ПНГ, ЈПГ, ВебП, ГИФ или СВГ до 2 МБ; квадратне слике са провидном позадином изгледају најбоље), **величину** и **прозирност**. Преглед уживо приказује сваку промену.

Дугме је одвојено од *Аутоматско преузимање награда*, тако да можете тражити ручно, аутоматски или обоје.

<a id="shortcuts"></a>
## Пречице

| Акција | Подразумевано |
| --- | --- |
| Отворите / затворите панел | `F2` |
| Укључите обавештења | `Alt+N` |
| Укључи ћаскање | `Alt+C` |
| Пребаци леви мени | `Alt+S` |
|  | `Alt+F` |
| Ресетујте квалитет | `Alt+Q` |
| Вратите јачину звука | `Alt+V` |

Свака пречица може да се врати у **Пречице**. Везивања прате физички тастер, тако да раде на било ком распореду тастатуре.

<a id="languages"></a>
## Језици

арапски, белоруски, бугарски, кинески (поједностављени), кинески (традиционални), хрватски, чешки, дански, холандски, енглески, енглески (Индија), фински, француски, немачки, грчки, хинди, мађарски, индонежански, италијански, јапански, корејски, летонски, литвански, македонски, малајски, монголски, норвешки, пољски, руски, шведски, турски, шведски, руски, шведски, турски, шведски и вијетнамски.

## Решавање проблема

- **Квалитет није примењен.** Отворите **Дијагностику**, притисните *Освежи дијагностику* да бисте скенирали квалитете које Кицк нуди, а затим *Проверите изабрани квалитет*. Ако је канал искључен или је сигуран режим укључен, статусна линија то каже.
- **Награде се не преузимају.** Аутоматско полагање права је подразумевано искључено. Омогућите га у **Алатке → Награде** и покушајте са *Преузми одмах*. Ради само на каналима уживо, док је картица видљива и не куцате у ћаскању. У режиму *обавештења* скрипта реагује на Кицк-ов сопствени натпис за награду.
- **Тиха репродукција и звук.** Нечујна репродукција усмерава видео кроз аудио механизам прегледача са нултим појачањем. Ако сајт то блокира, панел вам то каже и нормалан звук остаје нетакнут.
- **Нешто се чудно понаша.** Покрените *Провери да ли постоје конфликти* или користите *Ресетуј одељак* на дотичној страници.
- **Подешавања изгледају погрешно након ажурирања.** Користите **Подаци и информације о → Опозови** или **Врати резервну копију**.
- **Пронашли сте грешку?** Притисните *Копирај дијагностику* и приложите је а [new issue](https://github.com/ebayybe/kick-stream-tweaks/issues).

## Приватност

Подешавања и профили канала се чувају у локалној меморији вашег претраживача на кицк.цом. Скрипта никада нигде не шаље податке и не захтева додатне дозволе (`@grant none`).

## Допринос

Проблеми и захтеви за повлачење су добродошли. Скрипта је једна самостална датотека, тако да није потребан корак прављења да бисте покушали да промените: уређивање `kick-stream-tweaks.user.js` и поново учитајте страницу.

## Лиценца

[MIT](./LICENSE)
