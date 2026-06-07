# RU

## Новый дизайн

- Полностью обновлён дизайн редактора фильмов и ббс в целом, цвета стали более
  однотонные и стильные
- Обновлён дизайн таймлайна
- Убрана боковая панель, редакторы можно переключать в панели с вкладками, а
  остальные функции в всплывающем списке меню
- Категория "Персонализация" в настройках которая позволяет вам настраивать
  персонализацию
- Добавлена смена курсора взависимости от наведения
- Добавлена функция "Привязать раскладку к редактору"
- Добавлена функция "Цвет выделения"
- Новый дизайн панели настроек
- Добавлен переключатель "Тени" для дизайна элементов
- Полностью обновлена панель записи аудио с микрофона

## Физика, инверивная кинематика

- Добавлена система инверсивной кинематики в редактор формы для модели
- Добавлена система физики для костей модели в редактор формы
- Добавлена система ограничителей для костей модели в редакторе формы
- Для таргетов инверсивной кинематики или физики появляются дорожки, которые
  позволяют переопределять таргет для реплея в фильме
- Добавлена кривая и плохо работающая система коллизии для цепочек физики
- "Фиксация" в позе так же влияет на физику/инверсивную кинематику
- "Применить к дочерним костям" в редакторе физики костей
- Добавлены пресеты для физики костей/инверсивной кинематики/ограничителей

## Редактор текстур

- Обновлён редактор текстур
- Режимы рисования в редакторе текстур разделены на разные инструменты
- Добавлен режим круглой кисти
- Добавлена поддержка прозрачности
- Добавлена функция "Накопление кисти" которая заставляет прозрачные пиксели
  рисовать друг на друге
- Добавлена прозначность для инструмента ластика
- Добавлена система выделения и соответствующий инструмент
- Добавлена функция "Мягкость кисти" которая позволяет вам делать кисть более
  мягкой
- Добавлена функция предпросмотра модели в редакторе текстур
- Добавлена функция "Блокировать альфа-канал" которая запрещает рисование на
  альфа канале
- Добавлена система слоёв
- Добавлена функция выделить слой
- Добавлена функция прозрачность слоя
- Добавлена функция для импорта изображения как слоя
- Иконка сохранения теперь перезаписывает файл, что бы сохранить файл как новый
  нужно нажать ПКМ по иконке - "Сохранить как"
- Добавлен инструмент "Передвинуть слой"

# Гизмо

- Обновлённая система гизмо
- При драге, гизмо теперь следует по 3д лучу, что позволяет удобно маневрировать
  гизмо с помощью курсора
- Обновлён дизайн гизмо
- Добавлены квадратики для редактирования двух осей одновременно
- Добавлена функция "Фиксированный размер осей" которая позволяет сохранять
  размер осей при отдалении/приближении камеры
- Шорткаты для квадратиков гизмо, shift + ось которая не будет редактироваться.
  Например shift + x включает редактирования для осей z и y
- Исправлена просадка фпс при включении режима вращения гизмо
- Добавлена полноценная реализация 3д-сферы, которая позволяет очень удобно
  вращать объект сразу по трём осям
- Зажмите альт что бы скрыть 3д-сферу, это позволит вам пикнуть кость которая
  находиться в пределах этой сферы
- Опции для гизмо/осей вынесены в отдельную категорию "Трансформация" в
  настройках
- Добавлена функция "Записать трансфораацию" в меню записи
- Добавлена "Экранная ось" для гизмо, которая позволяет трансформировать объект
  относительно взгляду камеры
- Добавлен комбинированный режим гизмо, который можно переключить на "T"
- Теперь, при редактировании гизмо можно будет вписывать число/мат. выражения
  для передвижания
- Гизмо теперь работает для трансформации модель блока!

## Остальное

- Функция "Фильтры категорий" в меню морфинг
- Опция "Фокус на поиске при открытии морфинга" которая делает элемент поиска
  активным при заходе в меню морфинг
- В кейфрейме Anchor теперь можно задавать относительную трансформацию, что
  очень сильно помогает для плавной анимации anchor
- Добавлена функция "аддитивный цвет" для модели
- Улучшен режим камеры "Орбита"
- Добавлена функция "Маркер для орбиты"
- Добавлена функция "Экспортировать очередь вкладок", которая рендерит все
  поточные открытые вкладки поочерёдно
- Добавлена функция "Радиус записи мобов", которая позволяет записывать мобов
  вокруг
- Полностью обновлена орбита
- Добавлена функция "Плавность камера"


# EN

## New design

- Completely updated the design of the film editor and BBS as a whole, the colors became more
  monochromatic and stylish
- Updated timeline design
- Removed the side panel, editors can be switched in a tabbed panel, and
  other functions in a dropdown menu list
- Personalization category in settings that allows you to customize
  personalization
- Added cursor change depending on hover
- Added function Bind layout to editor
- Added function Highlight color
- New settings panel design
- Added Shadows toggle for element design
- Completely updated audio recording panel from microphone

## Physics, inverse kinematics

- Added inverse kinematics system to shape editor for model
- Added physics system for model bones in shape editor
- Added limiter system for model bones in shape editor
- For inverse kinematics or physics targets, tracks appear that
  allow you to redefine the target for replay in a film
- Added curve and poorly working collision system for physics chains
- Fixation in pose also affects physics and inverse kinematics
- Apply to child bones in bone physics editor
- Added presets for bone physics and inverse kinematics and limiters

## Texture editor

- Updated texture editor
- Drawing modes in texture editor divided into different tools
- Added round brush mode
- Added transparency support
- Added Brush accumulation function which makes transparent pixels
  draw on top of each other
- Added transparency for eraser tool
- Added selection system and corresponding tool
- Added Brush softness function which allows you to make the brush more
  soft
- Added model preview function in texture editor
- Added Lock alpha channel function which prohibits drawing on
  alpha channel
- Added layer system
- Added select layer function
- Added layer transparency function
- Added function to import image as layer
- Save icon now overwrites the file, to save file as new
  you need to right click the icon - Save as
- Added Move layer tool

# Gizmo

- Updated gizmo system
- When dragging, gizmo now follows the 3D ray, which allows convenient maneuvering
  gizmo using the cursor
- Updated gizmo design
- Added squares for editing two axes simultaneously
- Added Fixed axis size function which allows you to maintain
  axis size when zooming out and zooming in camera
- Shortcuts for gizmo squares, shift plus axis which will not be edited.
  For example shift plus x enables editing for z and y axes
- Fixed fps drop when enabling gizmo rotation mode
- Added full implementation of 3D sphere, which allows very conveniently
  rotate object along all three axes at once
- Hold alt to hide the 3D sphere, this will allow you to pick a bone which
  is within this sphere
- Options for gizmo and axes moved to separate Transformation category in
  settings
- Added Record transformation function in recording menu
- Added Screen axis for gizmo, which allows you to transform object
  relative to camera view
- Added combined gizmo mode, which can be switched with T key
- Now, when editing gizmo you can input numbers and math expressions
  for moving
- Gizmo now works for block model transformation!

## Other

- Filter categories function in morphing menu
- Focus on search when opening morphing option which makes search element
  active when entering morphing menu
- In Anchor keyframe you can now set relative transformation, which
  very much helps for smooth anchor animation
- Added Additive color function for model
- Improved Orbit camera mode
- Added Orbit marker function
- Added Export tab queue function, which renders all
  currently open tabs sequentially
- Added Mob recording radius function, which allows you to record mobs
  around
- Completely updated orbit
- Added Smooth camera function