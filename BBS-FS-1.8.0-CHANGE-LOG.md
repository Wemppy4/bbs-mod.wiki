# EN
* The **“Film Settings”** button is now used instead of right-clicking the film list

* Added a **“Configure Player”** window for changing player parameters (HP, foodLevel, etc.)

* **“Film Details”** — a new window with film information, the ability to add a description, and view time spent

* **“Apply Random Textures”** — a button in the context menu for applying random textures from a specified folder to selected replays

* Added the ability to change brush size in the texture editor

* Added new **B-spline** interpolation based on an idea from CML Edition

* Added three keyframe tabs: **player**, **model**, **pose**

* Added hotkeys for keyframe tabs (`1`, `2`, `3`)

* Implemented a full **PerLimb** system — a separate track is created for each character bone with transformation support

* Added the ability to specify bone names in the `disabledBones` list in `config.json` so that bone tracks are not created for them

* Removed the properties menu on right-clicking the menu. Now right-clicking a bone creates a keyframe on the corresponding track

* Default color changed to `#676767`

* Added the ability to change track thickness in settings

* Added a **“Dark Mode”** option that uses dark track colors instead of multicolored ones

* Added a quick replay selection menu opened with `F4`

* Updated track name design

* Many UI elements were reduced by decreasing spacing and height for a more compact design

* Preview window resolution now automatically adjusts to its size, removing black bars at the edges

* A sound notification now plays after rendering is complete

* The **“Audio Track Display”** option has been split into two separate settings: for preview and for keyframes

* Added **export bars** for correct render boundary visualization

  * Added an **“Export Bars Transparency”** parameter

* Added the ability to swap two windows by pressing the button between them

* Added the ability to play and record a film simultaneously in the world (`F6`)

* Added the ability to change the width of the name panel

* Removed the **“Donators”** window — now the film window opens immediately when the interface is opened

* Added a default background image (author: Necko001)

* Improved interaction with the replay list:

  * **Delete**, **Duplicate**, and **Add** buttons were moved directly into the window (instead of the context menu)
  * Added hotkeys: `Ctrl + C`, `Ctrl + V`, `Ctrl + D`, `Delete`


# RU
- Кнопка **«Настройки фильма»** теперь используется вместо ПКМ по списку фильмов
- Добавлено окно **«Настроить игрока»** для изменения параметров игрока (HP,
  foodLevel и др.)
- **«Детали фильма»** — новое окно с информацией о фильме, возможностью
  добавления описания и просмотром затраченного времени
- **«Применить рандомные текстуры»** — кнопка в контекстном меню для применения
  случайных текстур из указанной папки к выбранным реплеям
- Добавлена возможность изменять размер кисти в редакторе текстур
- Добавлена новая интерполяция **B-spline**, основанная на идее из
  [CML Edition](https://github.com/ElGatoPro300/bbs-cml-edition/)
- Добавлены три вкладки кейфреймов: **игрок**, **модель**, **поза**
- Добавлены горячие клавиши для вкладок кейфреймов (`1`, `2`, `3`)
- Реализована полноценная система **PerLimb** — для каждой кости персонажа
  создаётся отдельная дорожка с возможностью трансформации
- Добавлена возможность указывать названия костей в списке `disabledBones` в
  `config.json`, чтобы для них не создавались костевые дорожки
- Убрано меню свойств при ПКМ по меню. Теперь ПКМ по кости создаёт кейфрейм на
  соответствующей дорожке
- Цвет по умолчанию изменён на `#676767`
- Добавлена возможность менять толщину дорожек в настройках
- Добавлен параметр **«Тёмный режим»**, который задаёт тёмные цвета дорожек
  вместо разноцветных
- Добавлено быстрое меню выбора реплеев по нажатию `F4`
- Обновлён дизайн названий дорожек
- Многие элементы интерфейса уменьшены за счёт сокращения отступов и высоты для
  более компактного дизайна
- Разрешение окна превью теперь автоматически подстраивается под его размер,
  устраняя чёрные полосы по краям
- После завершения рендеринга воспроизводится звуковое уведомление
- Параметр **«Отображение аудиополосы»** разделён на два отдельных параметра:
  для превью и для кейфреймов
- Добавлены **полосы экспорта** для корректного отображения границ рендера
  - Добавлен параметр **«Прозрачность полос экспорта»**

- Добавлена возможность менять два окна местами нажатием кнопки между ними
- Добавлена возможность одновременно воспроизводить и записывать фильм в мире
  (`F6`)
- Добавлена возможность изменять ширину блока с названиями
- Убрано окно **«Донаторы»** — теперь при открытии интерфейса сразу открывается
  окно с фильмами
- Добавлено изображение заднего фона по умолчанию (автор: Necko001)

- Улучшено взаимодействие со списком реплеев:
  - Кнопки **удалить**, **дублировать** и **добавить** перенесены прямо в окно
    (вместо контекстного меню)
  - Добавлены горячие клавиши: `Ctrl + C`, `Ctrl + V`, `Ctrl + D`, `Delete`
