# Македонска тастатура со Ѐ и Ѝ за Windows

<a id="mk"></a>
**Македонски** · [English](#en)

Стандардниот македонски распоред на тастатурата во Windows, дополнет со `Ѐ` и `Ѝ` на `AltGr`, поправен `Ctrl+Z` и вратени знаци што недостасуваат. Има и латинична програмерска верзија.

| Кирилична верзија | Латинична програмерска верзија |
|---|---|
| Македонска тастатура со `Ѐ`, `Ѝ` и `€` | Латиница со дијакритици (`Š`, `Č`, `Ž`…) врз US QWERTY |
| [⬇️ Преземи (.zip)](https://github.com/KKire/mk-keyboard-layout/releases/download/download/keyboard-mk-diacritics.zip) | [⬇️ Преземи (.zip)](https://github.com/KKire/mk-keyboard-layout/releases/download/download/keyboard-mk-latin.zip) |

⚙️ [Како се инсталира](#install-mk)

## Најважни кратенки

| Знак | Кратенка |
|---|---|
| `Ѐ` | `AltGr+E` |
| `Ѝ` | `AltGr+I` |
| `€` | `AltGr+5` |

> **`AltGr`** е десниот `Alt` (десно од `Space`) или `Alt+Ctrl`.

---

## Кирилична верзија

Измена на стандардниот македонски распоред во Microsoft Windows.

| | Измена |
|---|---|
| ✅ Додадено | `Ѐ` на `AltGr+E`, `Ѝ` на `AltGr+I`, `€` на `AltGr+5` |
| 🔧 Поправено | `Ctrl+Z` (Undo) сега работи како што се очекува |
| ↩️ Вратено | `` ` `` и `~` на копчето над `Tab`, лево од `1` |
| ↩️ Вратено | `_` (долна црта) на `Shift+-` |
| ↩️ Вратено | `\` и <code>&vert;</code> на копчето десно од левиот `Shift` (каде што претходно беше `Ѐ`) |

> Копчето десно од левиот `Shift` ретко го има на тастатурите во Македонија.

<details>
<summary>Зошто Ctrl+Z не работи?</summary>

Стандардната македонска тастатура е базирана на QWERT**Z** распоред. Виртуелниот код на `Ѕ` е `VK_Z`, па `Ctrl+Z` не го извршуваше Undo. Проблемот е решен со замена на виртуелните копчиња `VK_Y` и `VK_Z`.

</details>

![Распоред на кирилична тастатура со Ѐ и Ѝ](assets/img/keyboard-mk-diacritics-image.png)

За споредба, оригиналниот распоред можете да го најдете [тука](https://kbdlayout.info/kbdmacst).

---

## Латинична програмерска верзија

**Macedonian (Latin) - Programmers** е базирана на стандардниот US QWERTY распоред. Дијакритиците се добиваат со `AltGr` на соодветната буква, според [ISO 9](https://mk.wikipedia.org/wiki/Транслитерација_на_македонското_писмо). Инспирирана е од [полската верзија](https://kbdlayout.info/KBDPL1/).

| Знак | Кирилица | Кратенка |
|---|---|---|
| `Š` | Ш | `AltGr+S` |
| `Ž` | Ж | `AltGr+Z` |
| `Č` | Ч | `AltGr+C` |
| `Ǵ` | Ѓ | `AltGr+G` |
| `Ḱ` | Ќ | `AltGr+K` |
| `D̂` | Џ | `AltGr+D` |
| `J̌` | Ј | `AltGr+J` |
| `L̂` | Љ | `AltGr+L` |
| `N̂` | Њ | `AltGr+N` |
| `Ẑ` | Ѕ | `AltGr+X` |
| `È` | Ѐ | `AltGr+E` |
| `Ì` | Ѝ | `AltGr+I` |
| `€` | – | `AltGr+5` |

![Распоред на латинична програмерска тастатура](assets/img/keyboard-mk-programmers-image.png)

---

<a id="install-mk"></a>
## Инсталирање

1. Преземете ја [кириличната](https://github.com/KKire/mk-keyboard-layout/releases/download/download/keyboard-mk-diacritics.zip) и/или [латиничната](https://github.com/KKire/mk-keyboard-layout/releases/download/download/keyboard-mk-latin.zip) верзија.
2. Отворете го архивот или екстрахирајте го.
3. Двоен клик на `setup.exe` и прифатете ги административните дозволи.
   Ако Windows прикаже предупредување (SmartScreen), кликнете **More info → Run anyway**.
4. **Рестартирајте го компјутерот.**

   > ⚠️ **Задолжително.** Без рестарт може да имате проблеми со префрлањето на јазикот (crashing).
5. Изборно: отстранете ги дупликатите:
   - Ако сте имале македонски внес, отстранете го *Macedonian - Standard ЉЊЕРТЅ*.
   - Ако сте ја инсталирале и латиничната верзија, отстранете го *English (US) - US*.

## Деинсталирање

1. Отворете **Инсталирани апликации** (Apps and Features).
2. Пребарајте *Macedonian - Standard - AltGr Diacritics* и/или *Macedonian (Latin) - Programmers*.
3. Кликнете **Деинсталирај** (Uninstall).

<details>
<summary>Технички информации</summary>

Распоредите се инсталираат во `C:\Windows\System32` и во регистарот под `HKLM\SYSTEM\CurrentControlSet\Control\Keyboard Layouts`.

- `kbdmacsd.dll` – Macedonian > Macedonian - Standard - AltGr Diacritics
- `kbdmaclp.dll` – English (United States) > Macedonian (Latin) - Programmers

Соодветната `.klc` датотека е вклучена во `.zip` архивата.

</details>

---

<a id="en"></a>
# Macedonian Keyboard Layout with Ѐ and Ѝ for Windows

[Македонски](#mk) · **English**

The standard Macedonian keyboard layout for Windows, with `Ѐ` and `Ѝ` added on `AltGr`, a fixed `Ctrl+Z`, and several missing characters restored. A Latin programmer layout is also included.

| Cyrillic version | Latin programmer version |
|---|---|
| Macedonian keyboard with `Ѐ`, `Ѝ` and `€` | Latin with diacritics (`Š`, `Č`, `Ž`…) on US QWERTY |
| [⬇️ Download (.zip)](https://github.com/KKire/mk-keyboard-layout/releases/download/download/keyboard-mk-diacritics.zip) | [⬇️ Download (.zip)](https://github.com/KKire/mk-keyboard-layout/releases/download/download/keyboard-mk-latin.zip) |

⚙️ [How to install](#install-en)

## Key shortcuts

| To type | Press |
|---|---|
| `Ѐ` | `AltGr+E` |
| `Ѝ` | `AltGr+I` |
| `€` | `AltGr+5` |

> **`AltGr`** is the right `Alt` (right of `Space`) or `Alt+Ctrl`.

---

## Cyrillic version

A modification of the default Macedonian layout in Microsoft Windows.

| | Change |
|---|---|
| ✅ Added | `Ѐ` on `AltGr+E`, `Ѝ` on `AltGr+I`, `€` on `AltGr+5` |
| 🔧 Fixed | `Ctrl+Z` (Undo) now works as expected |
| ↩️ Restored | `` ` `` and `~` on the key above `Tab`, left of `1` |
| ↩️ Restored | `_` (underscore) on `Shift+-` |
| ↩️ Restored | `\` and <code>&vert;</code> on the key right of the left `Shift` (where `Ѐ` used to be) |

> The key right of the left `Shift` is rare on keyboards in Macedonia.

<details>
<summary>Why Ctrl+Z do not work?</summary>

The standard Macedonian keyboard is based on the QWERT**Z** layout. The virtual code of `Ѕ` (Cyrillic Dze) is `VK_Z`, so `Ctrl+Z` did not trigger Undo. This is fixed by swapping the virtual keys `VK_Y` and `VK_Z`.

</details>

![Cyrillic keyboard layout with Ѐ and Ѝ](assets/img/keyboard-mk-diacritics-image.png)

For comparasion, you can find the original layout [here](https://kbdlayout.info/kbdmacst).

---

## Latin programmer version

**Macedonian (Latin) - Programmers** is based on the standard US QWERTY layout. Diacritics are typed with `AltGr` on the corresponding letter, following [ISO 9](https://en.wikipedia.org/wiki/Romanization_of_Macedonian). It is inspired by the [Polish version](https://kbdlayout.info/KBDPL1/).

| Character | Cyrillic | Shortcut |
|---|---|---|
| `Š` | Ш | `AltGr+S` |
| `Ž` | Ж | `AltGr+Z` |
| `Č` | Ч | `AltGr+C` |
| `Ǵ` | Ѓ | `AltGr+G` |
| `Ḱ` | Ќ | `AltGr+K` |
| `D̂` | Џ | `AltGr+D` |
| `J̌` | Ј | `AltGr+J` |
| `L̂` | Љ | `AltGr+L` |
| `N̂` | Њ | `AltGr+N` |
| `Ẑ` | Ѕ | `AltGr+X` |
| `È` | Ѐ | `AltGr+E` |
| `Ì` | Ѝ | `AltGr+I` |
| `€` | – | `AltGr+5` |

![Latin programmer keyboard layout](assets/img/keyboard-mk-programmers-image.png)

---

<a id="install-en"></a>
## Installing

1. Download the [Cyrillic](https://github.com/KKire/mk-keyboard-layout/releases/download/download/keyboard-mk-diacritics.zip) and/or [Latin](https://github.com/KKire/mk-keyboard-layout/releases/download/download/keyboard-mk-latin.zip) version.
2. Open or extract the archive.
3. Double-click `setup.exe` and accept the administrator permissions.
   If Windows shows a warning (SmartScreen), click **More info → Run anyway**.
4. **Restart your computer.**

   > ⚠️ **This is required.** Without a restart you may have problems with language switching (crashing).
5. Optional: remove duplicate layouts:
   - If you had Macedonian input before, remove *Macedonian - Standard ЉЊЕРТЅ*.
   - If you also installed the Latin version, remove *English (US) - US*.

## Uninstalling

1. Open **Installed apps** (Apps and Features).
2. Search for *Macedonian - Standard - AltGr Diacritics* and/or *Macedonian (Latin) - Programmers*.
3. Click **Uninstall**.

<details>
<summary>Technical information</summary>

Layouts are installed in `C:\Windows\System32` and in the registry under `HKLM\SYSTEM\CurrentControlSet\Control\Keyboard Layouts`.

- `kbdmacsd.dll` – Macedonian > Macedonian - Standard - AltGr Diacritics
- `kbdmaclp.dll` – English (United States) > Macedonian (Latin) - Programmers

The corresponding `.klc` file is included in the layout's `.zip` archive.

</details>

---

Made with ❤️ using [Microsoft Keyboard Layout Creator (MSKLC)](https://www.microsoft.com/en-us/download/details.aspx?id=102134)
