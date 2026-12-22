<p align="center">
  <img src="images/icon.png" width="96" height="96" alt="Heart Launcher">
</p>

<h1 align="center">Heart Launcher</h1>

<p align="center">
  Лаунчер сервера Heart для Minecraft Java Edition 1.21.11.<br>
  Сам ставит Java, игру и моды сервера. Вам остаётся войти и нажать «Играть».
</p>

<p align="center">
  <a href="#скачать">Скачать</a> •
  <a href="#установка">Установка</a> •
  <a href="#если-windows-или-macos-не-дают-открыть">Предупреждения системы</a> •
  <a href="#первый-запуск">Первый запуск</a> •
  <a href="#если-что-то-не-работает">Помощь</a>
</p>

![Главный экран лаунчера](images/home.png)

> [!IMPORTANT]
> **У вас версия 0.5.3 или старше?** Скачайте новую один раз вручную по ссылке ниже. Старые версии сами обновиться не могут. Заново скачивать игру не придётся: новый лаунчер берёт ту же папку.

## Скачать

| Ваша система | Что скачать |
| --- | --- |
| **Windows 10 и 11** (64 бита, почти все компьютеры) | [Установщик](https://github.com/Heart-Community/Minecraft-Launcher-Releases/releases/latest/download/HeartLauncher_windows_x64-setup.exe) или [версия без установки](https://github.com/Heart-Community/Minecraft-Launcher-Releases/releases/latest/download/heart-launcher.exe) |
| **Windows 10** (32 бита) | [Установщик](https://github.com/Heart-Community/Minecraft-Launcher-Releases/releases/latest/download/HeartLauncher_windows_x86-setup.exe) или [версия без установки](https://github.com/Heart-Community/Minecraft-Launcher-Releases/releases/latest/download/heart-launcher-x86.exe) |
| **Ubuntu 22.04+, Debian 12+, Mint 21+** | [.deb](https://github.com/Heart-Community/Minecraft-Launcher-Releases/releases/latest/download/HeartLauncher_linux_amd64.deb) |
| **Fedora, openSUSE** | [.rpm](https://github.com/Heart-Community/Minecraft-Launcher-Releases/releases/latest/download/HeartLauncher_linux_amd64.rpm) |
| **Другой Linux** (64 бита) | [AppImage](https://github.com/Heart-Community/Minecraft-Launcher-Releases/releases/latest/download/HeartLauncher_linux_amd64.AppImage) |
| **macOS** (Intel и Apple Silicon) | [.dmg](https://github.com/Heart-Community/Minecraft-Launcher-Releases/releases/latest/download/HeartLauncher_macos_universal.dmg) |

Все версии и список изменений лежат на странице [Releases](https://github.com/Heart-Community/Minecraft-Launcher-Releases/releases). Если ссылка отвечает «Not Found», эта версия ещё не опубликована.

Версии для Linux, macOS и 32-разрядной Windows новые и пока не проверены на настоящих компьютерах. На 32-разрядной Windows игре доступно не больше 1,2 ГБ памяти, поэтому она может тормозить и вылетать.

Не знаете, сколько бит у вашей Windows? Откройте «Параметры» → «Система» → «О системе» и посмотрите строку «Тип системы».

## Установка

### Windows

1. Скачайте установщик и запустите его.
2. Откройте Heart Launcher из меню «Пуск».

Версию без установки можно просто положить в любую папку и запустить. Ей нужен [Microsoft Edge WebView2](https://developer.microsoft.com/microsoft-edge/webview2/): обычно он уже есть в системе, а установщик при необходимости скачает его сам.

### Linux

```bash
# Ubuntu, Debian, Mint
sudo apt install ./HeartLauncher_linux_amd64.deb

# Fedora
sudo dnf install ./HeartLauncher_linux_amd64.rpm

# AppImage
chmod +x HeartLauncher_linux_amd64.AppImage
./HeartLauncher_linux_amd64.AppImage
```

Если AppImage не запускается, установите пакет `libfuse2`.

### macOS

Откройте `.dmg` и перетащите Heart Launcher в «Программы».

## Если Windows или macOS не дают открыть

Файлы не подписаны платным сертификатом разработчика, поэтому при первом запуске система предупредит. Скачивайте лаунчер только с этой страницы.

- **Windows:** в окне «Система Windows защитила ваш компьютер» нажмите «Подробнее» → «Выполнить в любом случае».
- **macOS:** попробуйте открыть лаунчер, потом зайдите в «Системные настройки» → «Конфиденциальность и безопасность» и нажмите «Всё равно открыть».
- **macOS пишет, что приложение повреждено:** выполните в Терминале `xattr -cr "/Applications/Heart Launcher.app"` и откройте снова.

## Первый запуск

1. Войдите в свой аккаунт Heart или зарегистрируйтесь. Пароль должен быть не короче 10 символов, с заглавной буквой и цифрой.
2. Нажмите «Играть». Лаунчер скачает Java 21, Minecraft, Fabric, моды и ресурс-паки сервера. В первый раз это занимает время.
3. Игра откроется и сама зайдёт на сервер Heart. Это можно выключить в настройках.

<p>
  <img src="images/modpack.png" width="49%" alt="Страница сборки модов">
  <img src="images/profile.png" width="49%" alt="Профиль и скин">
</p>

## Обновления

Версии для Windows и AppImage обновляются сами. Версии из `.deb`, `.rpm` и `.dmg` обновляйте вручную: скачайте новый файл и установите поверх.

## Если что-то не работает

- На странице «Модпак» нажмите «Проверить файлы».
- Там же откройте «Журнал операций»: в нём видно, на чём всё остановилось.
- Напишите нам в [Discord](https://discord.gg/heartru) и приложите текст из журнала. Пароль никому не присылайте.
