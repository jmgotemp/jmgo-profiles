<img width="96" height="96" src="docs/icon.png" alt="JMGO Profiles">

# JMGO Profiles

Профили изображения для проекторов JMGO: сохраняйте текущую калибровку картинки как именованный профиль и применяйте ее позже. Профили не привязаны к входу — видны и применимы на любом входе.

SDR, HDR10 и Dolby Vision — отдельные сигнальные пути, калибруются и хранятся раздельно.
Экспорт / импорт профилей: JSON-файлы и коды для обмена.

Неофициальный проект, с JMGO не связан. Прошивку не меняет: использует службы самого проектора. Без гарантий — используете на свой риск.

Проверено живьем на JMGO N5S Ultra Max.

Скачать — в [Releases](../../releases/latest). История изменений — [CHANGELOG.md](CHANGELOG.md). Поддержать: [boosty.to/jmgotemp](https://boosty.to/jmgotemp/donate).

## Установка
APK из [Releases](../../releases/latest) устанавливается на проектор (беспроводной ADB: `adb install -r JMGO_Profiles_V<версия>.apk`). Официальные релизы подписаны ключом автора; сборка с другим ключом поверх них не встанет. JMGO Profiles и [JMGO Settings](https://github.com/jmgotemp/jmgo-settings) должны использовать один ключ подписи (связь профилей между ними — permission уровня подписи).

## Лицензия
[GPL-3.0](LICENSE).

---

## English

Picture profiles for JMGO projectors: save the current picture calibration as a named profile and apply it later. Profiles are not tied to an input — visible and applicable on any input.

SDR, HDR10 and Dolby Vision are separate signal paths, calibrated and stored separately.
Export / import profiles: JSON files and shareable codes.

Unofficial project, not affiliated with JMGO. Does not modify the firmware: uses the projector's own services. No warranty — use at your own risk.

Tested live on JMGO N5S Ultra Max.

Download — in [Releases](../../releases/latest). Changelog — [CHANGELOG.md](CHANGELOG.md). Support: [boosty.to/jmgotemp](https://boosty.to/jmgotemp/donate).

## Install
Download the APK from [Releases](../../releases/latest) and install it on the projector (wireless ADB: `adb install -r JMGO_Profiles_V<version>.apk`). Official releases are signed with the author's key; a build signed with another key won't install over them. JMGO Profiles and [JMGO Settings](https://github.com/jmgotemp/jmgo-settings) must share the same signing key (the profile link between them is a signature-level permission).

## License
[GPL-3.0](LICENSE).
