<div align="center">
  <img src="velmaro-view.png" width="112" alt="Velmaro View logo">
  <h1>Velmaro View</h1>
  <p><b>Фотографии, графика и PDF. Один быстрый, минималистичный просмотрщик.</b><br>One fast, minimalist viewer for photos, graphics and PDF.</p>
  <h2><a href="https://github.com/1Ponomar/Velmaro-View/releases/download/v2.4.8/VelmaroView-2.4.8-Setup-x64.exe">⬇ Скачать Velmaro View 2.4.8 для Windows</a></h2>
  <p><b>Windows 10 / 11 x64</b> · <b>113,09 МБ</b> · <b>20 языков</b> · Бесплатно для личного использования<br><a href="https://github.com/1Ponomar/Velmaro-View/releases/tag/v2.4.8">Что нового / Changelog</a> · <a href="#форматы-файлов">Форматы / Formats</a> · <a href="#технологии-и-декодеры">Технологии / Technology</a></p>
</div>

## Обзор / At a glance

| 495 | 15 | 12 | 20 |
|:---:|:---:|:---:|:---:|
| Расширений подтверждены на образцах | Форматов экспорта | Изображений в сравнении | Языков интерфейса |

Velmaro View создан для быстрого просмотра изображений без тяжёлого каталога и лишних элементов интерфейса. Откройте файл из Проводника, пролистайте соседние изображения, увеличьте детали, сравните несколько вариантов или откройте многостраничный PDF.

**Главные инструменты:** быстрый просмотр фото, RAW и PDF · GIF с покадровым управлением · сравнение до 12 изображений · пипетка и история цветов · экспорт, поворот и отражение.

## Интерфейс в действии / Live interface

Все изображения ниже сняты в работающей версии 2.4.8 на реальном рабочем столе Windows 11. Показаны разные обои из личной коллекции, а не сгенерированные макеты. Клик по снимку открывает его крупнее.

### Два режима просмотра

| Полноэкранный просмотр | Компактное окно |
|:---:|:---:|
| [![Полноэкранный просмотр с миниатюрами](screenshots/live-fullscreen-248.jpg)](screenshots/live-fullscreen-248.jpg) | [![Компактное окно поверх обоев рабочего стола Windows 11](screenshots/live-compact-248.jpg)](screenshots/live-compact-248.jpg) |
| Метаданные, навигация, лента миниатюр с автоскрытием | Прозрачное окружение, скруглённые углы, свободный размер окна |

### Всё под рукой

<table>
<tr><th>Настройки · ☰</th><th>Контекстное меню · ПКМ</th></tr>
<tr><td align="center"><a href="screenshots/live-settings-248.png"><img src="screenshots/live-settings-248.png" width="355" alt="Меню настроек: режим окна, слайд-шоу, печать, язык, обновления"></a></td><td align="center"><a href="screenshots/live-tools-248.png"><img src="screenshots/live-tools-248.png" width="300" alt="Контекстное меню: пипетка, сравнение, поворот, отражение и экспорт"></a></td></tr>
<tr><td>Режим просмотра, слайд-шоу, печать, свойства файла, 20 языков, проверка обновлений.</td><td>Пипетка, сравнение, копирование, поворот, отражение, сохранение в 15 форматах.</td></tr>
</table>

### Пипетка и история палитры

<a href="screenshots/live-palette-248.png"><img src="screenshots/live-palette-248.png" width="735" alt="Пипетка: координаты пикселя, RGB, HEX, HSL, HSV, CMYK и история выбранных цветов"></a>

Нажмите `I`, выберите цвет на изображении, скопируйте HEX или используйте историю палитры. Значения и координаты пикселя отображаются прямо поверх изображения.

### Покадровое управление GIF

<a href="screenshots/live-gif-248.png"><img src="screenshots/live-gif-248.png" width="520" alt="GIF: пауза, повтор, предыдущий и следующий кадр, шкала и номер кадра"></a>

Воспроизведение, пауза, перемотка и переход к конкретному кадру. На снимке — кадр 32 из 82.

### Сравнение изображений

<a href="screenshots/live-comparison-248.jpg"><img src="screenshots/live-comparison-248.jpg" width="780" alt="Два изображения в режиме сравнения, общий масштаб 128 процентов"></a>

Перетащите миниатюру на изображение, чтобы начать сравнение. До 12 панелей с синхронным масштабированием и панорамированием; средняя кнопка возвращает исходный вид, двойной щелчок удаляет выбранную панель.

### PDF — без отдельного приложения

<table><tr><td align="center"><a href="screenshots/live-pdf-248.jpg"><img src="screenshots/live-pdf-248.jpg" width="320" alt="Реальный компактный просмотр PDF, страница 28 из 217"></a></td><td><b>Книги, рисунки и документы.</b><br><br>Непрерывная прокрутка страниц, переход по номеру, масштабирование, восстановление позиции чтения, печать и экспорт отдельных страниц.<br><br>На снимке: <i>Constructive Anatomy</i>, George B. Bridgman (1920), страница 28.</td></tr></table>

## Что нового в 2.4.8 / What's new

- **2.4.8:** синхронное исчезновение меню и кнопок окна при закрытии, исправление покадрового управления GIF, адаптивный кэш кадров и преобразование без потерь. Повторно проверены все 632 образца: результаты, размеры и контрольные пиксели совпали с 2.4.7.

- **+15 подтверждённых расширений** относительно публичной 2.4.4; возвращён PostScript (Stet), добавлены чертежи HP-GL/CGM и редкие растровые форматы.
- JPG, TIFF и PSD: исключено лишнее фоновое декодирование под ограничением оперативной памяти. Сохранены приоритет первого файла, качество просмотра и адаптивный кэш до 24 изображений / 512 МиБ.
- Улучшено время анимации миниатюр при низкой частоте кадров, без изменения оформления, прозрачности и эффектов.
- Два финальных прогона по **552/552** функциональных проверок; 632 образца в каждой сборке, 44 измеренных открытия при игровой нагрузке; проверено обновление с публичной 2.4.4.

[Изменения 2.4.8 / Latest changelog](https://github.com/1Ponomar/Velmaro-View/releases/tag/v2.4.8) · [История 2.4.0–2.4.7 / Previous changelog](https://github.com/1Ponomar/Velmaro-View/releases/tag/v2.4.7)

## Возможности

| Просмотр | Работа с файлами |
|---|---|
| Полноэкранный и компактный режимы, свободное масштабирование | Копирование изображения, поворот, отражение |
| Автоскрытие интерфейса, метаданные, лента миниатюр | Сохранение статичных изображений и страниц PDF в 15 форматах |
| GIF, APNG и анимированный WebP; управление воспроизведением | Покадровая навигация и экспорт кадров GIF (для поддерживаемых анимаций) |
| Непрерывный просмотр PDF, автопрокрутка, восстановление позиции чтения | Поиск в PDF через системный Microsoft Edge WebView2 Runtime, экспорт страниц, печать |
| Слайд-шоу с автоскрытием интерфейса, CBZ | Пипетка: HEX, RGB, HSL, HSV, CMYK и история цветов |
| Адаптивный кэш изображений и приоритет первого открытия | Сравнение до 12 изображений с синхронным масштабированием |

**Горячие клавиши:** `F11` — полноэкранный режим · `←` / `→` — навигация · `R` — поворот · `H` — отражение · `I` — пипетка · `Ctrl+C` — копирование · `Esc` — выход или завершение активного режима.

## Форматы файлов

Публичная сборка проверена на **632 образцах**: 602 образца успешно открыты, что подтверждает **495 различных расширений** (+15 относительно публичной 2.4.4). Всего программа распознаёт 638 расширений. Не все варианты одного расширения одинаковы: например, RAW зависит от камеры, а проекты графических редакторов могут требовать сохранённое композитное изображение или встроенное превью.

| Категория | Примеры подтверждённых расширений |
|---|---|
| Обычные фотографии и растровые изображения | JPEG, JPG, PNG, BMP, TIFF, TGA, WebP, QOI, PPM, PGM, PBM, PCX, SGI |
| Современные форматы | AVIF, HEIC, HEIF, JPEG XL (JXL), JPEG 2000 (JP2/J2K), JPEG-LS (JLS), JPEG XR (JXR/WDP) |
| Анимации | GIF, APNG, WebP; другие образцы (FLI/FLC/MNG) могут открываться как статический кадр |
| RAW | ARW, CR2, CR3, CRW, DNG, NEF, NRW, RAF, ORF, RW2, PEF, X3F, 3FR, IIQ, MEF, FFF и другие |
| Графические проекты / превью | PSD, PSB, XCF, ORA, KRA, PDN, AFDESIGN, AFPHOTO, CLIP, Aseprite (без редактирования слоёв) |
| Вектор и иконки | SVG, SVGZ, WMF, EMF, ICO, CUR, ICNS, ICL |
| HDR и профессиональные форматы | EXR, HDR, DPX, CIN, FITS, DICOM/DCM, NITF, RLA, RPF |
| Текстуры | DDS, KTX, KTX2, ASTC, Basis, PVR, VTF, BLP, TEX, TX (2D-превью поддерживаемых вариантов) |
| Документы | PDF, CBZ (архивы комиксов) |
| PostScript и чертежи | EPS, EPI, PS, PS2, PS3, PRN (PostScript / HP-GL), CGM, HP, HPG, HPGL, PLT — проверенные варианты |
| Новые и расширенные растры | JPH, JHC (HTJ2K), QTIF (Photo CD), VIT, дополнительные разновидности BM и PNT |
| Исторические и редкие растры | AMI, IFF, ILBM, KOA, TIL, NPM, PIC, PICT, MTV и многие другие |

<details>
<summary><b>Полный список 495 подтверждённых расширений / All verified extensions</b></summary>

| Буква | Расширения |
|---|---|
| 1 | `.16` |
| 3 | `.301`, `.3fr` |
| 4 | `.411`, `.4bit`, `.4bt` |
| 7 | `.73i` |
| 8 | `.82i`, `.83i`, `.85i`, `.86i` |
| 9 | `.92i` |
| A | `.a64`, `.ace`, `.acorn`, `.acr`, `.af`, `.afdesign`, `.afl`, `.afphoto`, `.afx`, `.ai`, `.alias`, `.als`, `.ami`, `.ani`, `.apng`, `.art`, `.arw`, `.ase`, `.aseprite`, `.astc`, `.atk`, `.avif`, `.avs` |
| B | `.b16`, `.b3d`, `.basis`, `.bfl`, `.bfli`, `.bfx`, `.bga`, `.bld`, `.blk`, `.blp`, `.bm`, `.bmf`, `.bmg`, `.bmp`, `.bob`, `.bpx`, `.brk`, `.brt`, `.bs`, `.btn`, `.bw` |
| C | `.cad`, `.cal`, `.cals`, `.cam`, `.cap`, `.cat`, `.cbm`, `.cbz`, `.cdr`, `.cdu`, `.ce1`, `.ce2`, `.cel`, `.cgm`, `.ch`, `.cin`, `.cit`, `.clip`, `.clp`, `.cmp`, `.cmu`, `.cmx`, `.cpi`, `.cpt`, `.cr2`, `.cr3`, `.crg`, `.crw`, `.ct`, `.cur`, `.cursor`, `.cut` |
| D | `.dc3`, `.dcm`, `.dcr`, `.dcs`, `.dcx`, `.dd`, `.dds`, `.dib`, `.dic`, `.dicom`, `.dis`, `.dng`, `.dol`, `.doo`, `.dpx`, `.drz` |
| E | `.ecc`, `.eip`, `.emf`, `.emz`, `.epa`, `.epi`, `.eps`, `.ept`, `.erf`, `.esm`, `.exr` |
| F | `.fac`, `.face`, `.farbfeld`, `.fax`, `.fbm`, `.ff`, `.fff`, `.fig`, `.fit`, `.fits`, `.flc`, `.fli`, `.flp`, `.fmf`, `.fp2`, `.fpg`, `.fpr`, `.fpt`, `.fre`, `.fsh`, `.fts`, `.fun`, `.fxm`, `.fxr`, `.fxs` |
| G | `.g3`, `.g3n`, `.g4`, `.gaf`, `.gb`, `.gbr`, `.geo`, `.gg`, `.gif`, `.giff`, `.gig`, `.gih`, `.gp4`, `.gpr`, `.grb`, `.grey`, `.gro`, `.gry`, `.gun` |
| H | `.hbm`, `.hdp`, `.hdr`, `.hdri`, `.hed`, `.heic`, `.heif`, `.hgl`, `.hif`, `.hir`, `.hp`, `.hpg`, `.hpgl`, `.hpi`, `.hr`, `.hru`, `.hrz` |
| I | `.ibg`, `.icb`, `.icl`, `.icn`, `.icns`, `.ico`, `.icon`, `.iff`, `.ifl`, `.iim`, `.iimg`, `.iiq`, `.ilbm`, `.im`, `.img`, `.indd`, `.indt`, `.info`, `.ipg`, `.iph`, `.ipt`, `.iris`, `.ish`, `.ism`, `.itg`, `.ivb` |
| J | `.j`, `.j2c`, `.j2k`, `.j6i`, `.jbf`, `.jfi`, `.jfif`, `.jhc`, `.jif`, `.jig`, `.jj`, `.jls`, `.jng`, `.jp2`, `.jpc`, `.jpe`, `.jpeg`, `.jpf`, `.jpg`, `.jph`, `.jps`, `.jpx`, `.jxl`, `.jxr` |
| K | `.k25`, `.kdc`, `.kfx`, `.koa`, `.kps`, `.kqp`, `.kra`, `.ktx`, `.ktx2` |
| L | `.lbm`, `.lff`, `.lif`, `.lss`, `.lvp`, `.lwi` |
| M | `.m8`, `.mac`, `.macp`, `.mag`, `.map`, `.mbfavs`, `.mbfs`, `.mbm`, `.mdc`, `.mdl`, `.mef`, `.mgr`, `.mif`, `.miff`, `.mil`, `.mng`, `.mos`, `.mpnt`, `.mpo`, `.mrf`, `.mrw`, `.msp`, `.mtv` |
| N | `.nct`, `.nef`, `.neo`, `.ngg`, `.nitf`, `.nlm`, `.nol`, `.npm`, `.nrw` |
| O | `.ocp`, `.ora`, `.orf`, `.otb` |
| P | `.p`, `.p64`, `.p7`, `.pac`, `.palm`, `.pam`, `.pan`, `.pat`, `.pbm`, `.pc1`, `.pc2`, `.pc3`, `.pcc`, `.pcd`, `.pcp`, `.pct`, `.pcx`, `.pd`, `.pdb`, `.pdd`, `.pdf`, `.pdn`, `.pds`, `.pe4`, `.pef`, `.pfm`, `.pg`, `.pgc`, `.pgf`, `.pgm`, `.pgx`, `.php`, `.pi`, `.pi1`, `.pi2`, `.pi3`, `.pic`, `.picio`, `.pict`, `.pict2`, `.pix`, `.pixar`, `.plt`, `.pm`, `.pmg`, `.pmp`, `.png`, `.pnm`, `.pnt`, `.pntg`, `.ppm`, `.ppma`, `.ppp`, `.pps`, `.pr`, `.prn`, `.ps`, `.ps2`, `.ps3`, `.psb`, `.psd`, `.psf`, `.psp`, `.pspbrush`, `.pspframe`, `.pspimage`, `.pspmask`, `.psptube`, `.pst`, `.ptx`, `.pvr`, `.pxa`, `.pxr`, `.pzl` |
| Q | `.qdv`, `.qoi`, `.qrt`, `.qti`, `.qtif`, `.qtl` |
| R | `.rad`, `.raf`, `.ras`, `.rast`, `.raw`, `.rgb`, `.rgba`, `.rgh`, `.rix`, `.rl4`, `.rl8`, `.rla`, `.rlb`, `.rle`, `.rp`, `.rpbm`, `.rpf`, `.rpgm`, `.rpm`, `.rpnm`, `.rppm`, `.rs`, `.rsb`, `.rw1`, `.rw2`, `.rwl` |
| S | `.sai`, `.sai2`, `.sar`, `.sc2`, `.sci`, `.scr`, `.sct`, `.scx`, `.sd0`, `.sd1`, `.sd2`, `.sdg`, `.sdt`, `.sfw`, `.sgi`, `.si`, `.sir`, `.six`, `.sixel`, `.sketch`, `.skf`, `.skp`, `.sna`, `.spc`, `.sps`, `.spu`, `.sr`, `.sr2`, `.srf`, `.srw`, `.ssp`, `.st4`, `.st5`, `.st6`, `.st7`, `.st8`, `.sti`, `.stx`, `.sul`, `.sun`, `.suniff`, `.svg`, `.svgz`, `.syj`, `.syn`, `.synu`, `.sys` |
| T | `.t1`, `.t2`, `.taac`, `.tap`, `.targa`, `.tdi`, `.tex`, `.tga`, `.tif`, `.tiff`, `.til`, `.tim`, `.tm2`, `.tn1`, `.tn2`, `.tn3`, `.tny`, `.trp`, `.tsk`, `.tub`, `.tx` |
| U | `.urt`, `.uyvy` |
| V | `.v`, `.vda`, `.vff`, `.vfx`, `.vga`, `.vi`, `.vic`, `.vicar`, `.vid`, `.vif`, `.viff`, `.vips`, `.vit`, `.vob`, `.vst`, `.vtf` |
| W | `.wad`, `.wal`, `.wap`, `.wb1`, `.wbc`, `.wbm`, `.wbmp`, `.wdp`, `.webp`, `.wmf`, `.wmz`, `.wpg`, `.wzl` |
| X | `.x`, `.x11`, `.x3f`, `.xar`, `.xbm`, `.xcf`, `.xpm`, `.xv`, `.xwd`, `.xyz` |
| Y | `.yuv` |
| Z | `.zbr`, `.zmf` |

</details>

**Важно:** это список успешно открытых образцов, а не утверждение о поддержке каждой разновидности контейнера. Одни расширения могут иметь несколько несовместимых значений (например, `.skp` или `.hgl`). В текущем корпусе 30 неуспешных образцов, 14 расширений с одними неуспешными образцами и 129 без достоверного образца. Ghostscript не входит в публичную сборку; поддерживаемые EPS, EPI, PS, PS2, PS3 и PostScript-содержимое PRN обрабатывает Stet. PDF работает независимо.

### Экспорт — 15 форматов

`PNG` · `JPEG` · `WebP` · `TIFF` · `BMP` · `GIF` · `ICO` · `AVIF` · `JPEG 2000` · `JPEG XL` · `TGA` · `QOI` · `PPM` · `PGM` · `PBM`

Экспорт сохраняет статичное изображение или выбранную страницу PDF. Отдельная функция сохраняет кадры поддерживаемых GIF-анимаций. Некоторые форматы не сохраняют прозрачность или используют ограниченную палитру.

## Технологии и декодеры

Приложение написано на **C#**, интерфейс — **WPF**, среда — **.NET 10 / Windows Desktop Runtime 10.0.16**. Velmaro выбирает подходящий декодер по типу и содержимому файла: быстрые системные пути для обычных фотографий, специализированные обработчики для отдельных форматов, резервные декодеры для редких вариантов. Это не один универсальный декодер и не копия Picasa или другого просмотрщика.

| Компонент | Назначение | Размер файлов |
|---|---|---:|
| Windows Imaging Component (WIC) / WPF | Системное декодирование распространённых растров, в том числе JPEG, PNG, BMP, TIFF; отображение и масштабирование | Системный WIC; WPF входит в runtime |
| ImageMagick / Magick.NET 15.1.2 | Многоформатное декодирование, конвертация, цвет и прозрачность | 27,71 МБ |
| SkiaSharp 4.151.1 | Ускоренный выборочный путь для статического WebP; графическая обработка | 12,80 МБ |
| Svg.Skia 5.2.5 / HarfBuzzSharp | Отрисовка SVG/SVGZ, включая текст | 5,68 МБ |
| Собственные обработчики Velmaro | Быстрый сохранённый композит некоторых PSD, RAW-превью, HP-GL и CGM, редкие растры и оптимизация передачи пикселей | 0,85 МБ (основная DLL) |
| Stet 0.13.0 | Поддерживаемые PostScript и EPS без Ghostscript | 27,18 МБ |
| Windows.Data.Pdf / WinRT | Просмотр и рендеринг PDF; отдельный WebView2 для поиска | WinRT SDK 25,46 МБ + WebView2 SDK 0,94 МБ |
| XamlAnimatedGif | Ограниченное потоковое воспроизведение GIF и управление анимацией | 0,10 МБ |
| OpenImageIO 3.2.3 / Python 3.13 | Специализированные профессиональные растры и резервная обработка | 47,86 МБ |
| NConvert (XnSoft) | Резервный декодер редких форматов; официальный пакет с отдельным согласием на лицензию | 10,39 МБ (архив) |
| RECOIL 7.0.1 | Исторические растровые форматы и графика ретрокомпьютеров | 0,70 МБ |
| CharLS.Managed 0.8.0 | JPEG-LS | 0,12 МБ |
| AssetRipper.TextureDecoder / Basis Universal | Декодирование поддерживаемых 2D-текстур и Basis | 3,99 МБ |

Указаны размеры соответствующих файлов в установленной сборке, не дополнительное потребление памяти. Некоторые компоненты используют общие системные библиотеки.

### Скорость и память

- Выбранный файл получает приоритет над миниатюрами и фоновыми задачами.
- Предзагрузка соседних изображений после отрисовки текущего кадра, отмена устаревших задач.
- Адаптивный кэш обычных статических изображений до 512 МиБ и до 24 записей (в зависимости от памяти); сокращается при нехватке RAM.
- Под нагрузкой предварительное декодирование PSD, JPEG и TIFF пропускается, если полноразмерный кадр не помещается в текущий бюджет кэша. Выбранный файл продолжает открываться в полном качестве.
- Быстрый путь для проверенных вариантов JP2, PGM, TIFF, HEIF и PSD. Скорость зависит от размера, кодека, содержимого и компьютера; кэш не является фиксированным расходом памяти всей программы.

## Размер и системные требования

| Что измерено (публичная версия 2.4.8) | Размер |
|---|---:|
| EXE онлайн-установщика | **113,09 МБ** (107,85 МиБ) |
| Официальные пакеты, загружаемые при чистой установке | 168,80 МБ |
| Общий объём первой загрузки | около 281,90 МБ |
| Установленные файлы (650) | **345,87 МБ** (329,84 МиБ) |
| В том числе .NET и WPF runtime | 179,05 МБ |
| В том числе Magick.NET и нативный ImageMagick | 27,71 МБ |
| В том числе Python / OpenImageIO | 47,86 МБ |

МБ — 1 000 000 байт; МиБ — 1 048 576 байт. Установленный размер не включает пользовательские изображения, кэш, резервные копии старых версий и системный WebView2 Runtime. Встроенная среда .NET позволяет запускать программу без отдельной установки .NET. Не путать размер файлов с потреблением RAM.

- Windows 10 или Windows 11, x64.
- Установка для текущего пользователя, не меняет приложения по умолчанию автоматически.
- Интернет для первой установки и проверки обновлений. Просмотр локальных файлов после установки работает офлайн.
- Системный Microsoft Edge WebView2 Runtime нужен только для дополнительного поиска в PDF.

## Установка и обновления

1. Скачайте **только** `VelmaroView-2.4.8-Setup-x64.exe` по [ссылке](https://github.com/1Ponomar/Velmaro-View/releases/download/v2.4.8/VelmaroView-2.4.8-Setup-x64.exe).
2. Запустите установщик, ознакомьтесь с условиями. Необходимые компоненты загружаются напрямую из официальных источников, проверяются по размеру и SHA-256.
3. Откройте изображение через Velmaro View. В меню настроек можно проверить новую версию; автоматическая проверка происходит не чаще раза в 12 часов.
4. Пользователи публичной 2.4.0, 2.4.4 и 2.4.7 могут обновиться непосредственно на 2.4.8 с сохранением настроек. Для проверки вручную откройте меню ☰ → «Проверить обновления»; отдельно скачивать `update-v1.json` не нужно.

<details>
<summary><b>Безопасность, целостность и конфиденциальность</b></summary>

Манифест `update-v1.json` подписан RSA-3072 с SHA-256, а загрузка установщика проверяется перед запуском. Манифест не является доверенной цифровой подписью Windows Authenticode. Сам EXE не имеет такой подписи; Windows или отдельные антивирусы могут предупреждать о незнакомом файле. Скачивайте программу только из официального репозитория и проверяйте SHA-256 в разделе Releases. Проверка обновлений не отправляет изображения или пути к файлам. Первичная установка обращается к официальным поставщикам библиотек по HTTPS. Условия и уведомления о сторонних лицензиях включены в программу.

SHA-256 публичного установщика 2.4.8:

```
595DD696A365DA5DE1C37B016A3D90F04FE8BD18C87918111B548A9C39B17712
```
</details>

## English

**[Download Velmaro View 2.4.8 for Windows x64](https://github.com/1Ponomar/Velmaro-View/releases/download/v2.4.8/VelmaroView-2.4.8-Setup-x64.exe)** — freeware for personal, non-commercial use.

A fast C#/.NET 10 WPF photo and PDF viewer with a minimalist fullscreen and compact interface. The public release has 495 sample-verified extensions (632 test samples, 602 successful openings), 15 static export formats, 20 UI languages, adaptive image caching, animation controls and comparison of up to 12 images. Supports common raster formats, RAW, HDR, layered project previews, SVG and 2D textures. Individual format variants may differ; the public edition uses Stet for supported PostScript files instead of Ghostscript. New CGM, HP-GL, VIT, JPH/JHC, QTIF and additional BM/PNT variants. Optimized speculative caching under memory pressure without changing the existing interface or quality.

The online installer is 113.09 MB, and a clean install downloads about 281.90 MB in total. Installed files occupy approximately 345.87 MB including the bundled .NET runtime. Viewing works offline once installed. Automatic update checks run at most every 12 hours. The built-in updater verifies a signed RSA-3072/SHA-256 manifest; the EXE is not Windows Authenticode signed. See [release notes](https://github.com/1Ponomar/Velmaro-View/releases/latest) and the format/decoder tables above.

## Лицензия / License

© 2026 Velmaro View Project · Ponomar

Бесплатно для личного некоммерческого использования. Исходный код приложения не размещается в этом репозитории. Сторонние компоненты сохраняют собственные лицензии. Репозиторий не заявляет об аффилированности или поддержке со стороны поставщиков библиотек.

Free for personal, non-commercial use. Application source code is not hosted in this repository. Third-party components retain their own licenses.
