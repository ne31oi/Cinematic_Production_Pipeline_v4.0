# Voice Bible / Scale Lock — D&D v3.3

Статус: кастинг предложен, аудио не сгенерировано и не утверждено. Все актёры — взрослые. Один и тот же оригинальный синтетический голос или согласившийся актёр на весь сериал. Не имитировать конкретных людей. Записывать 15–25 секунд чистой сухой речи на голос, нейтральная и эмоциональная реплики с паузой, mono WAV PCM 48 kHz для архива; формат загрузки адаптировать к конкретному интерфейсу. Не добавлять музыку и шум. Один утверждённый мастер, сохранять версию и контрольную сумму, не рекурсивно извлекать голос из новых клипов. Сравнить тесты на спокойной речи и эмоции.

В H3 для каждой генерации номера Audio и S назначаются по фактическому составу и порядку первого голоса; голос персонажа определяется стабильным мастер-файлом. Для чистого образца использовать отдельный TTS/запись. Если H3 путает голос, ударения или обрезает слова, ADR из того же мастер-голоса; на монтаже сохранить шумы, room tone и акустическую перспективу. Если лицо в кадре, синхронизировать губы или использовать перебивку, не ускорять реплики до неестественной скорости.

Ударения: знак U+0301 после ударной гласной, буква ё явно, проверять словарём; не отмечать monosyllables без необходимости. Не считать акут гарантией TTS. Имена вымышленных героев — произношение согласовать с игроками, пока не назначено.

## VOICE_D_MASTER.wav — Диппердор

adult male mid-high register, dry slightly nasal grain, intelligent understated irony, precise consonants, natural unhurried Russian; never squeaky or cartoonish.

Тестовые реплики: Я не отвлека́лся. Я чита́л. Э́то соверше́нно ра́зные ве́щи. | Погоди́те, тут есть кое-что интере́сное.

## VOICE_M_MASTER.wav — Мейбелин

adult female warm low contralto, lightly textured resonance, direct confident phrasing, energetic but never shouting by default; native Russian.

Тестовые реплики: Хоро́шо, я разберу́сь. То́лько не меша́йте. | Эй! Вы там в поря́дке?

## VOICE_R_MASTER.wav — Родрик

adult male smooth resonant middle-low baritone, elegant measured phrasing, crisp consonants, subtle dry wit; native Russian.

Тестовые реплики: Пожа́луй, начнём с са́мого просто́го. | Не ду́маю, что э́то хоро́шая иде́я.

## VOICE_E_MASTER.wav — Элиара

adult female warm middle-register mezzo, rounded vowels, spontaneous friendly inflection, light natural smile in the voice; native Russian.

Тестовые реплики: Как же здесь краси́во! Да́вайте оста́немся ещё́ немно́го. | Подожди́те, я хочу́ вам помо́чь.

## VOICE_G_MASTER.wav — Эдмонд

adult male powerful low bass-baritone with a dry rough edge, grounded chest resonance and crisp commanding consonants; native Russian, same vocal identity when angry or friendly.

Тестовые реплики: Ну что, господа́, как отдыха́ется? | Ну что там с бухло́м? Привезли́ наконе́ц? | Да како́го хре́на?! Како́й день уже́ одно́ и то́ же!

## VOICE_B_MASTER.wav — Бармен

adult male modest middle-register voice, slightly tired and deferential, natural Russian, no caricature.

Тестовые реплики: Нет, господи́н. Поста́вок всё ещё не́ было. | Я обяза́тельно сообщу́, как то́лько что́-нибудь узна́ю.

## VOICE_S_MASTER.wav — Сотрудник

adult male clear neutral middle-register voice, courteous professional delivery, native Russian.

Тестовые реплики: Уважа́емые го́сти, проси́м соблюда́ть пра́вила. | Жела́ю прия́тного о́тдыха.

## VOICE_I_MASTER.wav — Инструктор

adult male lively warm middle-register voice, natural Russian, confident clear projection without singing.

Тестовые реплики: Добро́е у́тро! Подходи́те бли́же. | Отлично, продолжа́ем!

## Дополнительный кастинг
Элин — собранный женский средний регистр; Умберо — зрелый мужской с лёгкой сиплостью. Позднее фиксируем мастер-файлы и индивидуальные речевые привычки.

## Scale Lock
Предварительная шкала 105/165/185/205/225 см (Диппер/Элиара/Родрик/Мейбелин/Эдмонд), без шляп, рогов и причёсок. Не растягивать рефлисты. Проверять общий план, стопы на одной плоскости, взгляд и мебель. Мейбелин выше обычных людей, Эдмонд крупнее обычного человека, Диппер существенно ниже. Величины согласовать при наличии игровых данных.

## Источники
- https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_ref_en.md — §§2.4, 3, 4.2, 5.4: голосовые ссылки, теги и retention.
- https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_base_en.md — диалоги и говорящие.
- https://github.com/MiniMax-AI/MiniMax-H3/issues/100 — пользовательский отчёт о путанице голосов, не официальная гарантия поведения.
