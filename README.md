<img align="left" width="96" height="96" src="docs/icon.png" alt="JMGO Profiles">

# JMGO Profiles

Picture profiles for JMGO laser projectors: save and apply SDR / HDR / Dolby Vision calibrations.
Профили изображения проекторов JMGO — [по-русски ниже](#по-русски).

<br clear="left">

**Download:** [latest release](../../releases/latest) — `JMGO_Profiles_V<version>.apk`, installs on the projector.

## What it does
- Save the current picture calibration as a named profile and apply it later; profiles are not tied
  to a specific input — visible and applicable on any input.
- Separate signal paths: SDR, HDR10 and Dolby Vision are calibrated and stored separately.
- Export / import profiles as JSON files and as shareable codes.
- Laser brightness and iris (aperture) are deliberately **not** stored in profiles — a profile changes
  color/picture only, not the global hardware brightness.
- «About» header: app name and version, update check against this repo's GitHub releases,
  changelog from the release notes. The app talks to GitHub only, sends nothing about you or the projector.

Tested live on JMGO N5S Ultra Max (KD11CN), firmware 1.1.52.6. Other models are not verified —
see [CHANGELOG.md](CHANGELOG.md) for what was checked where.

## Install
Download the APK from [Releases](../../releases/latest) and install it on the projector
(wireless ADB: `adb install -r JMGO_Profiles_V<version>.apk`). Official releases are signed with the
author's key; a build signed with another key won't install over them. JMGO Profiles and
[JMGO Settings](https://github.com/jmgotemp/jmgo-settings) must share the same signing key
(the profile link between them is a signature-level permission).

## Support
The app is free. If you want to say thanks: [boosty.to/jmgotemp](https://boosty.to/jmgotemp/donate)
(accepts cards from outside Russia too).

## Disclaimer
Unofficial project, not affiliated with or endorsed by JMGO. JMGO is a trademark of its owner.
The app does not modify the firmware: it uses the projector's own services. Provided without warranty
(see [LICENSE](LICENSE)) — use at your own risk.

## License
[GPL-3.0](LICENSE).

---

## По-русски

Профили изображения для проекторов JMGO: сохраняйте текущую калибровку картинки как именованный профиль
и применяйте ее позже. Профили не привязаны к входу — видны и применимы на любом входе.

- SDR, HDR10 и Dolby Vision — отдельные сигнальные пути, калибруются и хранятся раздельно.
- Экспорт / импорт профилей: JSON-файлы и коды для обмена.
- Яркость лазера и диафрагма в профиль сознательно НЕ сохраняются: профиль меняет цвет/картинку,
  а не глобальную яркость железа.
- Шапка «О программе»: название и версия, проверка обновлений по релизам этого репозитория,
  список изменений из описания релиза. Приложение обращается только к GitHub,
  ничего о вас и проекторе не отправляет.

Проверено живьем на JMGO N5S Ultra Max (KD11CN), прошивка 1.1.52.6. Другие модели не проверялись.
Скачать — в [Releases](../../releases/latest). История изменений — [CHANGELOG.md](CHANGELOG.md).
Поддержать: [boosty.to/jmgotemp](https://boosty.to/jmgotemp/donate).

Неофициальный проект, с JMGO не связан. Прошивку не меняет: использует службы самого проектора.
Без гарантий — используете на свой риск.
