## Скачать
### pre-release
|SDK v.0.8.1b [06.08.2023]|||
|---|---|---|
|[HybridXRay.Release.64-bit![download](https://github.com/Roman-n/HybridXRay/blob/Renewal_SDK_dev/utils/image/download.png)](https://github.com/Roman-n/HybridXRay/releases/download/SDK__v.0.8.1b/HybridXRay.Release.64-bit.7z)|[Symbols.Release.64-bit![download](https://github.com/Roman-n/HybridXRay/blob/Renewal_SDK_dev/utils/image/download.png)](https://github.com/Roman-n/HybridXRay/releases/download/SDK__v.0.8.1b/Symbols.Release.64-bit.7z)|[![Build Project](https://github.com/Roman-n/HybridXRay/actions/workflows/cibuild.yml/badge.svg?branch=Renewal_SDK)](https://github.com/Roman-n/HybridXRay/actions/workflows/cibuild.yml)|
|[HybridXRay.Debug.64-bit![download](https://github.com/Roman-n/HybridXRay/blob/Renewal_SDK_dev/utils/image/download.png)](https://github.com/Roman-n/HybridXRay/releases/download/SDK__v.0.8.1b/HybridXRay.Debug.64-bit.7z)||[![Build Project](https://github.com/Roman-n/HybridXRay/actions/workflows/cibuild.yml/badge.svg?branch=Renewal_SDK)](https://github.com/Roman-n/HybridXRay/actions/workflows/cibuild.yml)|
### Тестовая версия
|Свежайшая сборка|||
|---|---|---|
|[HybridXRay.Release.64-bit![download](https://github.com/Roman-n/HybridXRay/blob/Renewal_SDK_dev/utils/image/download.png)](https://github.com/Roman-n/HybridXRay/releases/download/latest-nightly/HybridXRay.Release.64-bit.7z)|[Symbols.Release.64-bit![download](https://github.com/Roman-n/HybridXRay/blob/Renewal_SDK_dev/utils/image/download.png)](https://github.com/Roman-n/HybridXRay/releases/download/latest-nightly/Symbols.Release.64-bit.7z)|[![Build Project](https://github.com/Roman-n/HybridXRay/actions/workflows/cibuild.yml/badge.svg?branch=Renewal_SDK_dev)](https://github.com/Roman-n/HybridXRay/actions/workflows/cibuild.yml)|
|[HybridXRay.Debug.64-bit![download](https://github.com/Roman-n/HybridXRay/blob/Renewal_SDK_dev/utils/image/download.png)](https://github.com/Roman-n/HybridXRay/releases/download/latest-nightly/HybridXRay.Debug.64-bit.7z)||[![Build Project](https://github.com/Roman-n/HybridXRay/actions/workflows/cibuild.yml/badge.svg?branch=Renewal_SDK_dev)](https://github.com/Roman-n/HybridXRay/actions/workflows/cibuild.yml)|
### Все релизы находятся [здесь](https://github.com/Roman-n/HybridXRay/releases).

<details>
  <summary>Пояснение версий сборок</summary>

> Архивы именуются следующим образом: `HybridXRay.Release.64-bit.7z`, где
>
> Первое слово обозначает содержимое, `Release` это конфигурация сборки и `64-bit` это архитектура.
> ***
> Есть три типа содержимого:
> * **HybridXRay – основной архив с СДК и движком(необходимым для `InGame` режима(в дальнейшем и движок будет развиваться)).**
> * _Symbols – символы с отладочной информацией, необходимы для отладки ошибок._
>
> `Если вы планируете не только пользоваться СДК и движком, но так же и присылать отчёты по ошибкам и багам - `
>
> `необходимо скачать так же и 'Symbols',и распаковать в корень установленного 'HybridXRay.Release.64-bit.7z'.`
>
> Есть два типа конфигураций:
>
> * _Debug – специальная отладочная сборка, предназначенная только для разработчиков СДК и движка._
> * `Debug распаковывается в корень уже установленной версии 'HybridXRay.Release.64-bit.7z', в архиве Debug версии также есть cmd для запуска отладочной версии.`
> * **Release – финальная релизная версия.**
>
> * **Свежайшая сборка([Latest nightly build](https://github.com/Roman-n/HybridXRay/releases/tag/latest-nightly))** - Это самая свежая сборка, по последнему коммиту в рабочей ветке, но это не означает, что это стабильная версия, это тестовая версия, которая может содержать ошибки. Но может быть полезна, если необходим свежий фикс чего либо, а релиза новой версии в ближайшее время не планируется.
</details>

## Установка

<details>
  <summary>Что необходимо:</summary>

> 1) Распакованная оригинальная игра 'Зов Припяти[1.6.02]'.
> 2) Исходники объектов/текстур/локаций в формате СДК.
</details>

1. Скачать архив `HybridXRay.Release.64-bit.7z`, желаемого релиза. При необходимости скачиваем и `Symbols.Release.64-bit.7z`(того же релиза).
2. Если требуется тщательная отладка какой либо ошибки - скачиваем так же архив `HybridXRay.Debug.64-bit.7z`.
3. Распаковываем архив(ы) в любое удобное место(`не рекомендуется устанавливать на системный диск`), называя папку к примеру - `Stalker_SDK_081`.
    * Крайне не желательно, чтоб в пути установки присутствовали кириллица, пробелы и точки(последнее фиксили, но всё же).
> После распаковки архива - СДК уже готов к запуску, в архиве имеется необходимый минимум файлов для запуска.
> Также в архиве есть небольшая тестовая локация, которую уже можно открыть в LE - и полностью скомпилировать.
> Также добавлены компиляторы от SkyLoader(v1.3a), так как родные пока полностью не функционируют.
4. И уже в эту папку добавляем папку `gamedata`, из предварительно распакованной оригинальной игры 'Зов Припяти[1.6.02]' - ни в коем случае не соглашаемся на замену файлов.
5. И таким же образом добавляем папку `rawdata` - Исходники объектов/текстур/локаций в формате СДК, из оригинального СДК 0.7 - ни в коем случае не соглашаемся на замену файлов.

### Всё, СДК готов к работе, редакторы и компиляторы запускаются соответствующим cmd файлам.
   * Если у вас возникает ошибка `OpenAL: Can't create sound device.`, то установите его через `oalinst.exe`, который есть в архиве, по пути - `utils\oalinst.exe`.

[Видео по установке и запуску СДК](https://vk.com/video-219137052_456239017?list=ln-cvwdIqHxLNlEuAJG4v).

[Видео по полной установке СДК](https://vk.com/video-219137052_456239019?list=ln-1mta8CDaoKH7ECzZNX).