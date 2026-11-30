# Living World — production reference book

Примеры демонстрационные, не канон первой сессии D&D. Использовать принципы, а не копировать каждое действие, расу, реквизит или погоду. Любой значимый дизайн согласовать с уже утверждённой локацией.

## A. Карточка локации (копируемый шаблон)

```yaml
location_id: LOC-000
canon_sources: []
status: draft # draft / approved / observed-in-video
purpose: ''
region_and_culture: ''
scale_relative_to_cast: ''
layout:
  world_axes: ''
  entrances_exits: []
  pathways: []
  anchors: []
  offscreen_spaces: []
materials_and_wear: []
visible_daily_life: []
palette_sources: []
light_direction_and_quality: ''
weather_time: ''
background_zones: []
recurring_extras: []
physical_processes: []
acoustics_and_ambience: ''
forbidden_inventions: []
state_in: ''
state_out: ''
accepted_visual_reference: ''
open_questions: []
```

## B. Планирование конкретного шота (внутреннее, не поля H3)

```yaml
shot: 01
local_start: '00:00.000'
local_end: '00:03.500'
function: ''
hero_action_in_out: ''
performance: ''
camera_position_height_lens: ''
movement_and_focus: ''
world_axis_and_eyeline: ''
background_mode: L2
foreground_visible: ''
midground_visible: ''
background_visible: ''
background_tasks:
  - zone: ''
    actor_or_process: ''
    action_and_phase: ''
    physical_route: ''
    response_to_hero: ''
    focus_and_sound: ''
source_of_light: ''
physical_contact: ''
state_to_next_shot: ''
```

## C. Библиотека фоновых процессов

| Место | Что создаёт ощущение жизни | Что не делать по умолчанию |
|---|---|---|
| Городской рынок | У отдельных прилавков идут разные этапы продажи: взвешивание, упаковка, передача корзины; по свободной полосе движутся люди, ткани навесов реагируют на ветер; колея, навесы, следы труда | Все торговцы кричат, герою непрерывно загораживают лицо, случайные современные товары, оркестрованная толпа |
| Таверна | Занятые столы, отдельные беседы, подача еды по свободному проходу, доски стола с пятнами, свет от окна и очага, скрип стула, затихающие реакции | Все пьют синхронно, посетители смотрят в камеру, фальшивый общий смех, бармен в каждом контрплане |
| Тихий лес | Разные глубины стволов, следы естественного роста, корни и сухая листва, ветер локально шевелит листья, свет меняется под кронами, шаги сминают подстилку | Автоматический густой туман, светящиеся частицы, животное в каждом плане, непрерывные пролёты камеры |
| Деревня | Подворье, бытовая утварь, работа у дома, сохнущее бельё, дрова и следы колёс, отдельные жители идут по делу | Рынок на каждом углу, лишние гербы/расы, бесконечные прохожие, одинаковые дома |
| Замок / крепость | Караульный маршрут, следы обуви, крепления ворот, бытовые службы, наблюдаемые уровни доступа, каменная акустика | Стража присутствует в каждой комнате, все реагируют на героя, невозможный масштаб пространства |
| Библиотека | Лестница, системы хранения, следы пальцев на корешках, открытая рабочая книга, тихая деятельность отдельных читателей, узкая световая зона | Книги самопроизвольно летают, магическое свечение без причины, постоянное перелистывание каждым NPC |
| Храм | Пространство для ритуала, проход, износ ступеней и пола, тихое поведение присутствующих, отражённый свет, естественная реверберация | Неподтверждённая иконография божества или фракции, все молящиеся движутся одновременно |
| Подземелье | Износ в местах прохода, вода только при наличии источника, сложные, но проходимые углы, локальный факел освещает фактическую стену | Паутина, капли, факелы и туман в каждом помещении автоматически; свет из ниоткуда |
| Порт | Канаты под нагрузкой, укладка груза, мокрые поверхности, качка судов и понтонов с разными фазами, грузчики имеют понятные пути | Канаты без креплений, суда скользят без реакции воды, грузчики проходят сквозь груз |
| Пещера | Геология и разная фактура по зонам, малое число источников, движение героя меняет тени; естественный звуковой хвост | Равномерная подсветка всего объёма, сияющие кристаллы без основания |
| Поле боя (фэнтези) | Разборчивые отдельные пары/группы, локальные реакции среды на действия, свободные линии движения, сохраняющиеся изменения | Бесконечные одинаковые бойцы, перегруженная одновременная хореография, самовосстановление разрушений |
| Безлюдная комната / напряжение | Единый статичный объект, далёкий звук, световой контраст или едва заметное движение ткани, если уместно | Добавление прохожих, жестикуляции и частиц ради «живости» |

## D. Пример карты и state ledger: таверна (не канон)

Вход на юге. Стойка вдоль северной стены. Очаг у западной стены, окно на востоке. Два ряда столов по краям, центральный проход свободен. Герой идёт с юга к северной стойке; камера в первой части остаётся западнее оси движения. Дневной свет входит с востока; очаг даёт тёплый локальный акцент на западном камне, а не глобальный оранжевый фильтр.

| Зона | Фоновый процесс | Переход состояния |
|---|---|---|
| восточный стол | Двое гостей обсуждают что-то тихо, один слушает, другой делает небольшой жест | Остаются за столом, только разный естественный ритм движения |
| северо-западная часть стойки | Хозяин вытирает одну кружку льняной тряпкой | При приближении героя кладёт кружку на стойку |
| западный проход | Работница идёт с двумя деревянными чашами к занятому столу | Ставит чаши, не телепортируется обратно |
| дальняя дверь | Незначительные перемещения на входе только если нужны | Не закрывается сама без причины |

| Shot | Hero | Host | Worker | Anchors |
|---|---|---|---|---|
| 1 | входит с юга | вытирает кружку | идёт к западному столу | окно восток, очаг запад |
| 2 | движется на север | заканчивает действие | огибает край западного стола | та же стойка, тот же проход |
| 3 | остановился у стойки | ставит кружку, смотрит на героя | ставит чаши (если видна/слышна) | кружка на стойке |
| 4 | говорит | слушает, рот закрыт | дальше вне кадра | окно в расфокусе при допустимом угле |
| 5 | ждёт ответа | отвечает | не возвращается на исходную позицию | та же кружка и направление света |

## E. Слабый и усиленный шот

Слабый: `A cinematic shot of a goblin walking into a lively medieval tavern. A busy background, warm lighting, realistic people, highly detailed.`

Проблема: нет географии, нет действий фоновых людей, нет конкретного источника света, нет фокуса, модель сама определяет, что означает «busy».

Усиленный: `At goblin shoulder height, a 35mm lateral tracking shot follows the goblin walking toward the oak counter along the clear central aisle. A dark chair back briefly slides past the lower foreground without covering his face. At the eastern table a seated patron listens while his companion gestures once over a clay cup; farther west a server carries two wooden bowls around a bench toward her table. Cool daylight from the east window catches the goblin's ear and worn cloth, while the hearth warms the western stone. Keep the goblin sharply legible, with the independent background activities slightly softer. Footsteps on floorboards lead into the room's subdued conversation and crockery sounds.`

Крупный план в той же таверне: `An 85mm eye-level close-up holds his face in focus. The east window remains a pale soft rectangle behind his right shoulder; distant seated patrons remain subdued, with only a small independent shift of posture. No passerby crosses the face. The room tone continues underneath his clear voice.`

Не копируй этот правый/левый экранный ориентир в другой ракурс без проверки географии.

## F. Полный демонстрационный H3 Ref2VA (15 с)

**Название:** Tavern inquiry — пять планов — 15 с генерация / 15 с монтаж. **Picture 1:** референс внешности гоблина (подключить реальный лист персонажа; не использовать этот пример без фактического референса). Все остальные актёры и среда задаются текстом. Реплики придуманы для демонстрации формата, НЕ являются событиями первой сессии. Плотность L3 в общем, L2 в проходе, L1 в диалоге. Это не готовый эпизод игры.

```text
subject_definitions:

<Subject 1> is the adult goblin in <Picture 1>. Preserve the referenced facial anatomy, skin, ear shape, stature, hands, hair and outfit; use the sheet only for character appearance, never its studio backdrop, layout or pose.

summary:

[reference generation] A 15-second, five-shot live-action fantasy tavern scene follows <Subject 1> entering, crossing an inhabited room and asking the host a short question. The environment remains spatially consistent and active without competing with the conversation.

retention_analysis:

<Subject 1> (appears in [Shot 1], [Shot 2], [Shot 3], [Shot 4], [Shot 5]): fully_preserved - maintain the identity, physical proportions and clothing defined by <Picture 1>, with natural acting in the new location.

detailed_description:

Grounded live-action medieval fantasy, natural materials and restrained performances. The tavern has a south entrance, a north oak counter, a west stone hearth and an east window. Tables flank a clear central aisle. Overcast daylight enters from the east, the hearth warms nearby stone. Hard cuts, real-time action.

[Shot 1] Wide 24mm from the southwest, chest-height camera holding still as <Subject 1> enters from the south and heads north. A foreground bench frames the aisle. Two patrons sit at the eastern table; one listens while the other gestures over a cup. A server with two wooden bowls crosses only the west aisle. The gray-haired, brown-aproned host wipes a cup at the far counter. Worn floorboards, rubbed table edges and stacked firewood establish a working tavern. Footsteps join the low room murmur.

[Shot 2] At 00:03.000, cut to a shoulder-height 35mm lateral follow from west of the northward axis. A chair back passes low in the foreground. <Subject 1> walks toward the counter with clear footing. Beyond him the eastern patrons remain seated, slightly softer. The server continues toward her western table, going around its bench. Window light catches the goblin's ear and worn clothing. Soft wooden footfalls.

[Shot 3] At 00:06.000, cut to a stable 50mm side two-shot from the west. <Subject 1> stops south of the counter facing north; the host faces south. The host sets the cup on the oak counter and shifts his gaze down to the shorter visitor. The hearth is offscreen west; its warm reflected light touches the near counter edge. The background patrons are subdued. A wooden cup taps the counter.

[Shot 4] At 00:09.000, cut to an 85mm goblin eye-level close-up from beside the host, remaining on the west side of the dialogue axis. The eastern window light softly shapes <Subject 1>'s face. He looks up at the host, calmly and directly. The room behind is soft, with no passing body obscuring his expression. <Subject 1> (S1) asks in clear, natural Russian, <d>[Russian] Кто здесь хозяин?</d> His lips stop moving after the question. The room murmur stays low.

[Shot 5] At 00:12.000, cut to a 65mm medium close-up of the host across the counter, with the goblin's ear at the edge of frame. The cup remains on the counter; the host glances down at the goblin, gives a small matter-of-fact response, (S2) <d>[Russian] Я. А что?</d> He holds his gaze afterward. Dim shelves and the stationary counter anchor the background. The same room ambience continues through the end.

overall_soundscape:

Continuous low tavern room tone, indistinct distant conversation without additional intelligible words, individual footsteps on wood, a small cup contact and faint hearth crackle. The two foreground Russian lines remain clear, native and unhurried. No narration or additional voices addressing the foreground actors. No music of any kind: no score, soundtrack, instrumental backing, singing, humming, musical performances or rhythmic musical accompaniment. Generate only specified diegetic ambience, physical sound effects and scripted dialogue. No narration.

non_diegetic_music:

N/A
```

Пример — тест постановки, не доказательство стабильности модели. При использовании согласовать состав, внешность и реальный диалог с материалами сессии. Если нужен запас 0,5 с, при максимуме 15 с сделать в монтаж 14,5 с и сохранить последнюю реакцию до 15 с; не запрашивать 15,5 с без проверки модели.

## G. Протокол проверки на реальных генерациях

1. Выбрать одинаковые референсы, модель, режим, длительность и настройки для A/B. A — прежний промпт; B — тот же бит с новым Living World (не менять стиль, текст реплик или действие одновременно). При возможности повторить несколько генераций с одинаковым набором seed; если seed недоступен, сравнивать несколько независимых попыток.
2. Сравнить пять шкал 0–2: узнаваемость места, естественность фоновых процессов, читаемость основного действия, непрерывность фона и пропсов, стабильность героя и артефакты. Слушать диалоги и фон отдельно. Оценивать всю последовательность, а не один лучший стоп-кадр.
3. Если новая версия улучшила фон, но ухудшила главный бит — уменьшить активность или убрать конфликтующий элемент. Зафиксировать конкретные причины в журнале. Не делать вывод о превосходстве модели по одной случайной генерации.
4. Выбрать утверждённую генерацию, извлечь её фактические якоря/state, обновить карточку локации. При необходимости сохранить 1–3 обзорных кадра для внутреннего анализа, не использовать их как обязательные ключевые кадры генерации.
5. В следующем блоке проверить, переносится ли место: архитектура, освещение, маршруты, реквизит и состояние NPC, если они снова видны. Если не переносится — сократить описательные вариации и добавить предыдущий принятый клип как visual reference, если поддерживается.

Журнал: `scene | version | model/settings | shot/timecode | failure | hypothesis | one change | result | accepted state`.
