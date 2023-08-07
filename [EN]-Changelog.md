The most recent changes are listed first.

`[Sequence of changes - from bottom to top]`

___
<details>
  <summary>
    <h1 align="center">
      SDK v.0.8.1b
    </h1>
  </summary>

## SDK 0.8.1b:
- [XrEngine] Support for animations of the new format (without compression). by Mortan.
- [LevelEditor] Fix grass in the editor.
+ Added default settings for editors:
    - Now by default, when you first start the editors, the editor windows will be with customized windows.
    - By default, editors in windowed mode have a resolution of 1280x800 - if the screen resolution is less than this resolution, the editors can start with broken window settings -> in this case, you have to manually configure everything yourself on a new one.
    - Default geometry render radius increased to 500m.
    - 'Far Plane' has been reduced to 1000m by default, lowering 'Far Plane' allows performance by enabling static light in LE.
- [LevelEditor]  Crash fix when clicking 'Align To Object' in Groups with an empty scene.
- Tooltips have been added to new features in AE, props have been added. In the future, it will be necessary to add hints to all functions.
- Added the ability to add tooltips to props.
- Tooltips have been added to all buttons on the menu bar, in two localizations.
- [ShaderEditor] 'Preview' and 'Item Properties' moved to 'UIRightBarForm'. For it is much more convenient to work when the properties are in a separate window.
- [ShaderEditor|ActorEditor] Added cleaning in props. So that when you change the item, there are no sections left from the previously selected items.
- [ParticleEditor] Added cleaning effects in props. So that when changing particles, there are no sections of effects from the last selected particles.
- The interface of all editors has been improved, made more convenient and similar to the original SDK.
+ Improved log.
    - Moved some logging output under "advanced logging" options in settings.
    - Fixed colors of messages in the log.
    - Extended logging is enabled by default. I also enabled the animations flag by default "force 16Bit".
+ [shaders] Fix shader bugs from LVutner:
    - Light stroke around objects when lit.
    - Problem with cloud shadows.
- [ActorEditor]  Drag'N'Drop in 'UIBoneForm', he is 'BonePart'.
- Fix loading / unloading materials in AE, thanks for the help abramcumner.
- Implementation of localization, in editors, into 2 En/Ru languages, switching added to the editors menu bar.
- Engine fix - when it could not load save texture on r3-r4.
+ [Splash]:
    - Splash has a progress bar and the display of download stages.
    - Added Splash on startup to all editors.
+ [Image Editor]:
    - The ability to independently specify the bump format.
    - Increased texture preview window.
    - 'RedImage' update, Image Editor is now fully functional. (thanks for RedPanda update)
    - At the same time, after the RedImage update, the engine on r3-r4 also started working.
    - Fixed update property list when changing texture type in 'ImageEditor'.[tsmp]
- Removed redundant projects.
- Formatting files(code) with customized .clang-format. Not everything and not everywhere, and not perfect - but better than it was.
- The icons of all editors and the engine have been redone and replaced.
- Setting up projects under 'PlatformToolset v141/v142/v143'. That is, support for VS2017-VS2022, tested on VS2019-VS2022. (Seen in OpenXRay)
- Fixed compilation of all projects, fixed almost all varnings.

___
## List of changes from other authors/projects:

### List of changes [XrayExportTool(VaIeroK)]:
- Fix loading render buffers. Ideally, they should be reloaded after changing the anti-aliasing type for rendering.
- Fixed ogf export without skeleton, optional normals.
- Scale saving for static objects.
+ Autodetect smoothing type.
    - Model anti-aliasing is automatically detected when the model is imported into AE, and the anti-aliasing flag is automatically set to match the model's anti-aliasing.
- The GSC static model export system has been rewritten, the limit on the number of polygons has been removed.
- Fixed the GSC mesh sorting curve.
- Edits for DM, scale for DM.
- Added separation of meshes if the mesh has more than 60000 vertices, 65535 most often knocked out because it was already too late to separate.
- Multithreaded Batch, runs 8 times faster than without multithreading.
- Stripify for static.
- A bit of multithreading(tbb).
- Setting up messages in the Log.
- tbb for static geometry.
- Added tbb.
- Scale support for boneless ogf, obj.
- Support SoC export ogf.
- SoC anti-aliasing support!
- Instead of crash `<!(Pos <= Size) && (Pos >= 0)` - log entry.
- Model scaling in Actor Editor - BORSCHT SDK.
- Added the necessary and cut out unnecessary model optimizations.
- Support for original model normals from Mortan.
- Brought stripify optimization under the flag, by default it is not needed.
- HQ Geometry+
- Optimize surfaces.
- Export animations without compression.
- Cut out skls optimization and animation key optimization.
- Ability to export animations with broken boneparts.

___
### List of changes [xraySdkEditors(tsmp)]:
- Переделаны иконки редакторов.
- Исправлен краш при рендере связи вейпоинтов в одной точке.
- Исправлено неправильное поведение окна подтверждения.
- Починено отображение выделения рамкой партиклов.
- Расширен лимит команды в рпоинте до 31.
- Не падаем при ошибках в анимациях.
- Починен множественный выбор файлов в диалогах.
- Исправлено несохранение настроек расположения окон когда путь до сдк содержит кириллицу и некоторые символы.
- Увеличен FRUSTUM_SAFE в 4 раза(Вылетало на гигантских локациях с кучей порталов при их выделелении прямоугольником).
- Исправлены неправильные координаты на экране при качестве рендера не 100% (#1).
- Исправлен краш при изменении текстовых свойств нескольких объектов с разными значениями.
- Исправлена установка значения -1 вместо любого вводимого, для числовых свойств с максимальным значением u32(-1).
- ChooseForm при открытии выделяет выбранные ранее элементы.
- Поправлен запуск с рабочим каталогом, отличающимся от корня сдк на ресурсах чистого sdk 0.7. Часть путей в fs.ltx стандартного sdk 0.7 имеет вместо root add, и не имеет add. Предусматриваем такой вариант.
- Исправлен краш при закрытии Level Editor.
- Исправлен краш при нажатии apply и ok в текстовых свойствах.
- Закрываем редактор текстового свойства по нажатию "ок" если сохраненное значение совпадает с введенным.
- Исправлено не закрывающееся окно Minimap editor.
- Восстановлена настройка Respawn time.
- Починена работа с буфером обмена. Также переделана иначе правка сохранения настроек расположения окон.
- Обновление списка объектов вынесено в отдельный поток.
+ [Library Editor]:
    - Реализована основа Library Editor на imgui.
    - Исправлено отображение случайного количества полигонов при отсутствии превью.
    - Реализовано превью в Library editor.
    - Library editor: создание превью-картинки.
    - Library editor: создание lod текстур.
- Исправлен вылет от неправильного типа звука.
- Добавлено выставление флага сохраненной сцены.
- Исправлен спавн рпоинта и env mod.
- Исправлена ошибка с неправильным сохранением количества объектов.
- Исправлен вылет на верификации при отсутствии шейдера.
- Добавлено сообщение при экспорте сетки большего размера, чем может обработать стандартный компилятор и игра.

___
### Список изменений [Graff46]:
- Fixed path when compiling DO
- Поправил добавление расширения файла (dds) текстуры травы локации простым добавлением строки. Функция `EFS_Utils::ChangeFileExt(LPCSTR src, LPCSTR ext)` работает с ошибками.
- Исправлен не корректный поиск пути к файлу если в названии папок присутствуют точки.

___
### Список изменений [X-RAY - SDK(OMP fix v1)]:
- Исправлено создание порталов на х64.
- Исправлена возможность поворачивать объекты.
- Исправлены лютые лаги при взаимодействии с объектом, после изменения чего либо в Properties.
- Исправлена возможность создания $rpoint.
- Расширено количество Team у $rpoint'a до 32 (для МП проектов).
- Исправлены галочки GameType.
- Исправлен вылет при попытке задать имя Waypoint'у.
- Исправлена ситуации когда объекту не назначается имя (после сохранения\загрузки происходил вылет _name).
- Добавлены недостающие параметры в Properties к Sound source.
- Добавлена возможность загрузить лог xrAI после verify (облегчен поиск некоректных нодов).
- В Object List добавлена кнопка Focus on Selected - для фокусировки камеры на выделенный объект в списке.
- В контекстное меню (по ПКМ) добавлена кнопка Duplicate - дублирует выделенный объект.
- Добавлен фикс битых thm (взято из https://github.com/OGSR/OGSR-Engine).
- Увеличен максимальный размер LOD текстуры до 8192х8192.
- Увеличен максимальный размер Detail текстуры до 8192х8192, количество detail object до 512.
- Исправлен контрол выбора цвета (например в секторах).
- Исправлен баг с созданием дерева каталогов, приводило к вылету если у файла и папки рядом с ним одинаковое имя. Так же добавлен пропуск и предупреждение при ошибке в построении древа каталогов\файлов.
- Добавлен фокус на Properties после выбора другого объекта во вьюпорте.
- Увеличена максимальная длина текста в TextView с 20 до 40.
- Исправлена генерация *_bump#.
- Ускорена компрессия текстур.
- Добавлена фозможность растягивать Image Editor.
- Добавлен горизонтальный скролл в Image Editor.
- Исправлена не правильная позиция во вью порте при изменении параметра Quality.
- Исправлен не корректный поиск пути к файлу если в названии папок присутствуют точки (взято из https://github.com/Graff46/XRayEngine).
- Измененена цветовая палитра редакторов.
- Исправлен Object List при низких или высоких разрешениях (теперь имеет фиксированый размер и добавлен общий скролл).
- Прочие мелкие изменения.

</details>