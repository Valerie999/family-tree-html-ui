---
name: family-tree-html-ui
description: Оформление и сборка HTML семейного древа «по поколениям»: один шрифт, три размера, карточки с монограммами, ветки-вкладки, боковой профиль. Только вёрстка, не поиск и не анализ.
---

# Семейное древо в HTML: оформление «по поколениям»

Скилл про то, как собрать (или перерисовать) один самодостаточный HTML-файл с древом предков, который выглядит как современный минималистичный интерфейс. Он ничего не говорит о поиске по архивам, статусах доказательности и выводах: для этого нужен отдельный исследовательский процесс. Здесь только структура страницы, стили, скрипт отрисовки и проверка.

## Когда применять

- Нужно собрать новое древо в HTML или перенести данные в такое оформление.
- Пользователь просит «сделай красиво», «единый шрифт», «в стиле современного UI», «покажи предков по поколениям».
- Данные уже есть (люди, связи, тексты карточек), нужно только показать их.

Не применять, если просят найти людей, проверить родство или оценить источники.

## Принципы дизайна

1. **Один шрифт, три размера.** Только `Inter` с системным запасным вариантом (без внешних загрузок). Размеры строго 12, 14 и 20 px, насыщенность 400, 500, 600. Никаких 13, 15, 16, 18 px.
2. **Иерархия через цвет и вес, а не через размер.** Второстепенное: 12 px и серый `--text-3`. Основное: 14 px. Заголовки: 20 px, 600.
3. **Один акцент** (`#4338ca`, индиго). Он означает «выбрано» и «путь к корню». Цвета веток используются только в монограммах и легенде.
4. **Спокойный холст.** Фон `#f7f7f9` с точечной сеткой, белые карточки, тонкая граница, тень на 1–2 px. Тяжёлую тень получают только выпадающие панели.
5. **Гипотеза видна без подписи.** Пунктирная рамка карточки, пунктирная линия связи, серая монограмма, знак « ?» после имени.
6. **Структура важнее украшений.** Поколения идут слева направо, у каждого столбца своя «пилюля» с названием и числом карточек. Линии связей плавные (кривая Безье), путь от выбранного человека к корню подсвечен.
7. **Карточка человека открывается сбоку**, а не уводит со страницы. На телефоне она ложится поверх схемы на всю ширину.
8. **Текст только через `textContent` и DOM API**, не через `innerHTML` с данными. Внешние ссылки: `target="_blank" rel="noopener noreferrer"`.
9. **Один файл, без сети.** Стили и скрипт внутри, никаких CDN и шрифтов с сервера. Файл открывается двойным щелчком.

## Токены

| Токен | Значение |
|---|---|
| Шрифт | `Inter, -apple-system, BlinkMacSystemFont, "SF Pro Text", "Segoe UI", Roboto, system-ui, sans-serif` |
| Размеры | 12 / 14 / 20 px; строки 16 / 20 (22 для длинных текстов) / 24 |
| Фон, поверхность | `#f7f7f9`, `#ffffff`, `#f1f2f5` для плашек |
| Линии | `#e6e8ec`, усиленная `#d0d4db` |
| Текст | `#14161c`, второй `#4a5160`, третий `#6b7280` |
| Акцент | `#4338ca`, мягкий фон `#eef0ff`, линия `#c9cef8` |
| Ветка по маме | монограмма фиолетовая: фон `#efebfd`, буквы `#5a3fb4` |
| Ветка по папе | бирюзовая: `#dcf4ef`, `#0b6b61` |
| Корень и супруг | янтарная: `#fde9cc`, `#9a4505` |
| Гипотеза | серая `#f1f2f5` / `#6b7280`, контур `#a3abb8` |
| Радиусы | карточка 14, поля и кнопки 10, вкладки 9 в контейнере 12, пилюли 999 |

## Геометрия схемы (в пикселях)

- Карточка: 232 × 76, внутри монограмма 36 × 36, зазор 10, поля 12.
- Шаг по горизонтали между поколениями: 276. Шаг по вертикали между строками: 96.
- Левое поле холста 24, верхнее 46 (над ним пилюли поколений на `top: 15px`).
- Линия связи выходит из середины высоты карточки (`y + 38`): от правого края ребёнка к левому краю родителя.
- Ширина холста: `max(x) + 256`, высота: `max(y) + 100`.
- Имя в карточке: максимум 2 строки (`-webkit-line-clamp: 2`), подпись одной строкой с многоточием.
- Боковая карточка: ширина `clamp(360px, 32vw, 460px)`. Порог мобильной раскладки: 900 px.

## Алгоритм расположения

Рекурсия вверх от выбранного человека. Родители уходят на уровень вправо. Строка человека равна среднему между строкой первого и последнего родителя, поэтому ребёнок стоит посередине между отцом и матерью. Листья (у кого нет родителей) получают строки подряд (`leaf++`). `seen` защищает от циклов. Гипотетические связи участвуют в расположении наравне с остальными, но рисуются пунктиром.

## Каркас HTML

```html
<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Семейное древо</title>
<style>
/* сюда CSS из раздела «Стили» */
</style>
</head>
<body>
<div id="workspace">
  <div id="map-area">
    <header class="tree-header">
      <div class="header-row">
        <div class="brand">
          <svg class="mark" viewBox="0 0 36 36" aria-hidden="true"><rect width="36" height="36" rx="10" fill="#4338ca"/><g fill="none" stroke="#fff" stroke-width="1.7" stroke-linecap="round"><path d="M12 18h4.5c3.5 0 3-6.5 7-6.5M16.5 18c3.5 0 3 6.5 7 6.5"/></g><g fill="#fff"><circle cx="11" cy="18" r="2.6"/><circle cx="24.5" cy="11.5" r="2.6"/><circle cx="24.5" cy="24.5" r="2.6"/></g></svg>
          <div><h1>Семейное древо</h1><p id="stats"></p></div>
        </div>
        <label class="search"><span class="search-label">Найти человека</span>
          <select id="person-select" aria-label="Найти человека"><option value="">Выбрать карточку</option></select></label>
        <!-- необязательно: выпадающий список «Зацепки без привязки» -->
        <details class="loose-leads"><summary>Зацепки без привязки</summary>
          <div class="drawer"><p>Пояснение.</p><ol><li>…</li></ol></div></details>
      </div>
      <nav id="branches" aria-label="Ветки семьи"></nav>
      <div class="subrow">
        <nav id="lineage" aria-label="Путь от корня"></nav>
        <div class="legend" aria-label="Обозначения"><span><i class="m"></i>По маме</span><span><i class="d"></i>По папе</span><span><i class="r"></i>Корень и супруг</span><span><i class="g"></i>Гипотеза, не доказано</span></div>
      </div>
    </header>
    <main id="tree-scroll" aria-label="Предки по поколениям" tabindex="0"><div id="tree-grid"></div></main>
  </div>
  <aside class="profile" id="details" aria-labelledby="name" hidden>
    <header class="profile-header">
      <button type="button" id="close-profile" class="close" aria-label="Закрыть карточку">×</button>
      <span id="p-avatar" class="avatar large" aria-hidden="true"></span>
      <div><h1 id="name" tabindex="-1"></h1><p id="relation" class="profile-meta"></p></div>
    </header>
    <div id="profile-content" class="profile-content"></div>
  </aside>
</div>
<script>
/* сюда данные и JS из разделов «Данные» и «Скрипт» */
</script>
</body>
</html>
```

## Данные

Демонстрационные персонажи, связи и источник ниже используются только для иллюстрации формата. Для публичных примеров не используй реальные семейные сведения.

Данные лежат в начале скрипта простыми массивами. Если у пользователя уже есть такая структура, не меняй её, только подключи.

```js
// [id, "Фамилия Имя Отчество", "Роль", "Девичья фамилия или ''", цвет, x, y, [факты]]
// цвет: 'root' | 'mom' | 'dad' | 'hypothesis'; x, y — необязательные координаты для совместимости; для поколений не используются
const people = [
  ["me", "Персонаж А", "", "", "root", 0, 0, []],
  ["mama", "Персонаж Б", "Мама", "", "mom", 0, 0, ["Мама", "Вымышленная запись для демонстрации."]],
];
// [родитель, ребёнок, вид]; вид: 'mom' | 'dad' | 'hypothesis' | 'hypothesis-mother' | 'spouse'
const edges = [["mama", "me", "mom"]];
const tentativeEdgeLabels = { "hypothesis": ["Возможный отец", "Возможный ребёнок"], "hypothesis-mother": ["Возможная мать", "Возможный ребёнок"] };
const publicSourcesByPerson = { "mama": [["Название источника", "https://example.org/"]] };
// bio/family/history/questions: индексы в массиве фактов человека; *Text: готовые строки
const profileData = {
  mama: { side: "по маме", bio: [1], bioText: [], family: [0], familyText: [], history: [], historyText: [],
          archiveText: [], questions: [], questionsText: [], searchText: null, sources: "S-001", extra: [] },
};
const ROOT = "me";
const branchControls = [["me", "Все предки"], ["mama", "Мамина ветка"]];
```

## Стили

```css
:root {
  color-scheme: light;
  --font: Inter, -apple-system, BlinkMacSystemFont, "SF Pro Text", "Segoe UI", Roboto, system-ui, sans-serif;
  --bg: #f7f7f9; --surface: #ffffff; --muted-bg: #f1f2f5;
  --line: #e6e8ec; --line-strong: #d0d4db;
  --text: #14161c; --text-2: #4a5160; --text-3: #6b7280;
  --accent: #4338ca; --accent-soft: #eef0ff; --accent-line: #c9cef8;
  --guess: #a3abb8;
  --shadow: 0 1px 2px rgba(20, 22, 28, .05);
  --shadow-lg: 0 16px 40px rgba(20, 22, 28, .16);
}
* { box-sizing: border-box; }
body { margin: 0; background: var(--bg); color: var(--text); font: 400 14px/20px var(--font); -webkit-font-smoothing: antialiased; }
button, select { font-family: inherit; }
:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }
#name:focus { outline: none; }
#workspace { display: grid; grid-template-columns: minmax(0, 1fr) auto; height: 100dvh; }
#map-area { display: flex; flex-direction: column; min-width: 0; min-height: 0; }

/* Монограммы: цвет ветки; у гипотез серая с контуром */
.avatar { flex: none; display: grid; place-items: center; width: 36px; height: 36px; border-radius: 50%; background: var(--tint); color: var(--ink); font: 600 12px/1 var(--font); letter-spacing: .02em; }
.avatar.mom { --tint: #efebfd; --ink: #5a3fb4; }
.avatar.dad { --tint: #dcf4ef; --ink: #0b6b61; }
.avatar.root { --tint: #fde9cc; --ink: #9a4505; }
.avatar.hypothesis { --tint: #f1f2f5; --ink: #6b7280; box-shadow: inset 0 0 0 1.5px var(--guess); }
.avatar.large { width: 48px; height: 48px; font-size: 14px; }

/* Шапка */
.tree-header { position: relative; z-index: 5; padding: 16px 24px 12px; background: var(--surface); border-bottom: 1px solid var(--line); }
.header-row { display: flex; align-items: center; flex-wrap: wrap; gap: 12px 16px; }
.brand { display: flex; align-items: center; gap: 12px; margin-right: auto; }
.mark { flex: none; width: 36px; height: 36px; }
.tree-header h1 { margin: 0; font: 600 20px/24px var(--font); letter-spacing: -.01em; }
.brand p { margin: 0; color: var(--text-3); font: 400 12px/16px var(--font); }
.search { display: inline-flex; align-items: center; gap: 8px; color: var(--text-2); }
#person-select { height: 36px; max-width: min(300px, 60vw); padding: 0 32px 0 12px; border: 1px solid var(--line-strong); border-radius: 10px; color: var(--text); font: 400 14px/20px var(--font); appearance: none; cursor: pointer;
  background: #fff url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='8' fill='none' stroke='%236b7280' stroke-width='1.6' stroke-linecap='round' stroke-linejoin='round'%3E%3Cpath d='M1 1.5l5 5 5-5'/%3E%3C/svg%3E") no-repeat right 12px center; }
/* Вкладки веток: сегментированный переключатель */
#branches { display: flex; gap: 2px; width: max-content; max-width: 100%; margin-top: 16px; padding: 4px; overflow-x: auto; scrollbar-width: none; background: var(--muted-bg); border-radius: 12px; }
#branches::-webkit-scrollbar { display: none; }
#branches button { flex: none; height: 32px; padding: 0 14px; border: 0; border-radius: 9px; background: transparent; color: var(--text-2); font: 500 14px/20px var(--font); cursor: pointer; transition: background .15s, color .15s, box-shadow .15s; }
#branches button:hover { color: var(--text); }
#branches button[aria-pressed="true"] { background: var(--surface); color: var(--text); box-shadow: 0 1px 3px rgba(20, 22, 28, .12), 0 0 0 1px rgba(20, 22, 28, .04); }
.subrow { display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 8px 24px; margin-top: 12px; min-height: 28px; }
#lineage { display: flex; flex-wrap: wrap; align-items: center; gap: 4px; color: var(--text-3); font: 400 12px/16px var(--font); }
#lineage button { padding: 4px 8px; border: 0; border-radius: 6px; background: var(--muted-bg); color: var(--text-2); font: 500 12px/16px var(--font); cursor: pointer; }
#lineage button:hover { background: var(--line); }
.legend { display: flex; flex-wrap: wrap; gap: 4px 16px; color: var(--text-3); font: 400 12px/16px var(--font); }
.legend span { display: inline-flex; align-items: center; gap: 6px; }
.legend i { width: 10px; height: 10px; border-radius: 50%; background: var(--ink); }
.legend .m { --ink: #8b6fe0; } .legend .d { --ink: #19a597; } .legend .r { --ink: #e8892b; }
.legend .g { width: 14px; height: 10px; border-radius: 50%; background: none; border: 1.5px dashed var(--guess); }

/* Выпадающий список «Зацепки без привязки» (необязателен) */
.loose-leads { position: relative; }
.loose-leads summary { display: inline-flex; align-items: center; gap: 8px; height: 36px; padding: 0 14px; list-style: none; border: 1px solid var(--line-strong); border-radius: 10px; background: var(--surface); font: 500 14px/20px var(--font); cursor: pointer; user-select: none; }
.loose-leads summary::-webkit-details-marker { display: none; }
.loose-leads summary:hover { background: var(--muted-bg); }
.loose-leads summary::after { content: ""; width: 6px; height: 6px; margin-top: -3px; border-right: 1.5px solid var(--text-3); border-bottom: 1.5px solid var(--text-3); transform: rotate(45deg); transition: transform .15s; }
.loose-leads[open] summary::after { margin-top: 3px; transform: rotate(-135deg); }
.loose-leads .drawer { position: absolute; z-index: 20; top: calc(100% + 8px); right: 0; width: min(480px, calc(100vw - 32px)); max-height: min(70dvh, 580px); overflow: auto; padding: 16px 20px; border: 1px solid var(--line); border-radius: 14px; background: var(--surface); box-shadow: var(--shadow-lg); font: 400 14px/22px var(--font); }
.loose-leads p { margin: 0 0 12px; color: var(--text-2); }
.loose-leads ol { display: grid; gap: 12px; margin: 0; padding-left: 20px; }
.loose-leads a, .profile a { color: var(--accent); text-decoration-color: rgba(67, 56, 202, .35); text-underline-offset: 3px; }

/* Холст с точечной сеткой */
#tree-scroll { flex: 1; min-height: 0; overflow: auto; background-color: var(--bg); background-image: radial-gradient(circle, #d3d7de 1px, transparent 1.2px); background-size: 24px 24px; background-attachment: local; }
#tree-grid { position: relative; min-height: 100%; }
#tree-grid svg { position: absolute; inset: 0; pointer-events: none; }
.tree-title { position: absolute; display: inline-flex; align-items: center; gap: 8px; height: 24px; padding: 0 10px; border-radius: 999px; background: rgba(255, 255, 255, .85); box-shadow: 0 0 0 1px var(--line); color: var(--text-2); font: 500 12px/16px var(--font); white-space: nowrap; }
.tree-title b { display: grid; place-items: center; min-width: 18px; height: 18px; padding: 0 5px; border-radius: 9px; background: var(--muted-bg); color: var(--text-3); font: 600 12px/1 var(--font); }
.tree-line { fill: none; stroke: var(--line-strong); stroke-width: 1.5; }
.tree-line.uncertain { stroke-dasharray: 5 4; }
.tree-line.on-path { stroke: var(--accent); stroke-width: 2.25; }
.tree-person { position: absolute; width: 232px; height: 76px; padding: 0 12px; display: flex; align-items: center; gap: 10px; border: 1px solid var(--line); border-radius: 14px; background: var(--surface); box-shadow: var(--shadow); color: var(--text); text-align: left; font: 500 14px/20px var(--font); cursor: pointer; transition: border-color .15s, box-shadow .15s, background .15s, transform .15s; }
.tree-person:hover { border-color: var(--line-strong); box-shadow: 0 6px 16px rgba(20, 22, 28, .1); transform: translateY(-1px); }
.tree-text { display: block; min-width: 0; }
.tree-name { display: -webkit-box; -webkit-box-orient: vertical; -webkit-line-clamp: 2; overflow: hidden; }
.tree-person small { display: block; overflow: hidden; white-space: nowrap; text-overflow: ellipsis; color: var(--text-3); font: 400 12px/16px var(--font); }
.tree-person.root { background: linear-gradient(180deg, #fffaf1, #fff 70%); border-color: #f3d9ae; }
.tree-person.hypothesis { border-style: dashed; border-color: var(--line-strong); background: rgba(255, 255, 255, .7); box-shadow: none; }
.tree-person.on-path { border-color: var(--accent-line); background: var(--accent-soft); }
.tree-person[aria-expanded="true"] { border-color: var(--accent); box-shadow: 0 0 0 3px rgba(67, 56, 202, .18); }

/* Боковая карточка человека */
.profile { position: relative; width: clamp(360px, 32vw, 460px); min-height: 0; overflow-y: auto; overscroll-behavior: contain; background: var(--surface); border-left: 1px solid var(--line); }
.profile:not([hidden]) { animation: reveal .2s ease-out; }
@keyframes reveal { from { opacity: .4; transform: translateX(10px); } }
.profile-header { position: sticky; top: 0; z-index: 1; display: flex; align-items: center; gap: 16px; padding: 24px 64px 20px 24px; background: var(--surface); border-bottom: 1px solid var(--line); }
.profile h1 { margin: 0; font: 600 20px/24px var(--font); letter-spacing: -.01em; }
.profile-meta { margin: 2px 0 0; color: var(--text-2); font: 400 14px/20px var(--font); }
.profile-meta:empty { display: none; }
.close { position: absolute; top: 20px; right: 20px; width: 32px; height: 32px; border: 0; border-radius: 10px; background: transparent; color: var(--text-2); font: 400 20px/1 var(--font); cursor: pointer; }
.close:hover { background: var(--muted-bg); color: var(--text); }
.profile-content { padding: 0 24px 32px; }
.profile section { padding: 20px 0; border-bottom: 1px solid var(--line); }
.profile section:last-child { border-bottom: 0; }
.profile h2 { margin: 0 0 12px; color: var(--text-3); font: 600 12px/16px var(--font); letter-spacing: .05em; text-transform: uppercase; }
.profile ul { display: grid; gap: 10px; margin: 0; padding: 0; list-style: none; }
.profile li { color: var(--text); font: 400 14px/22px var(--font); overflow-wrap: anywhere; }
/* Родственники: плитки в два столбца */
.profile section[data-kind="Родство и семья"] ul { grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 8px; }
.profile section[data-kind="Родство и семья"] li:not(:has(.profile-label)) { grid-column: 1 / -1; }
.profile section[data-kind="Родство и семья"] li:has(.profile-label) { padding: 10px 12px; border: 1px solid var(--line); border-radius: 12px; }
.profile section[data-kind="Родство и семья"] li:has(.profile-label):hover { border-color: var(--accent-line); background: var(--accent-soft); }
.profile-label { display: block; margin-bottom: 2px; color: var(--text-3); font: 400 12px/16px var(--font); }
.profile-link { padding: 0; border: 0; background: transparent; color: var(--text); font: 500 14px/20px var(--font); text-align: left; cursor: pointer; }
.profile-link:hover { color: var(--accent); }
/* «Что уточнить»: тёплая заметка */
.profile section[data-kind="Что уточнить"] { margin: 16px 0; padding: 16px; border: 1px solid #f5d9a3; border-radius: 14px; background: #fffaf0; }
.profile section[data-kind="Что уточнить"] h2 { color: #93500a; }
/* Журналы: тонкая линия слева */
.profile section[data-kind="Что уже проверено"] ul, .profile section[data-kind="По документу"] ul { gap: 12px; }
.profile section[data-kind="Что уже проверено"] li, .profile section[data-kind="По документу"] li { padding-left: 12px; border-left: 2px solid var(--line); color: var(--text-2); }
/* Источники: пилюли со стрелкой */
.profile section[data-kind="Источники"] ul { display: flex; flex-wrap: wrap; gap: 8px; }
.profile section[data-kind="Источники"] li { max-width: 100%; }
.profile section[data-kind="Источники"] li:first-child { flex-basis: 100%; color: var(--text-3); font: 400 12px/16px var(--font); }
.profile section[data-kind="Источники"] li a { display: inline-flex; align-items: center; gap: 6px; max-width: 100%; padding: 6px 10px; border: 1px solid var(--line); border-radius: 999px; background: var(--surface); color: var(--text); font: 500 12px/16px var(--font); text-decoration: none; }
.profile section[data-kind="Источники"] li a::after { content: "↗"; color: var(--text-3); }
.profile section[data-kind="Источники"] li a:hover { border-color: var(--accent-line); background: var(--accent-soft); color: var(--accent); }

@media (max-width: 900px) {
  .tree-header { padding: 12px 16px; }
  .profile { position: fixed; z-index: 30; inset: 0 0 0 auto; width: min(440px, 100vw); box-shadow: var(--shadow-lg); }
  .profile-header { padding-left: 16px; }
  .profile-content { padding: 0 16px 32px; }
  .loose-leads, .loose-leads summary { width: 100%; }
  .loose-leads summary { justify-content: space-between; }
  .loose-leads .drawer { left: 0; right: 0; width: auto; }
}
@media (prefers-reduced-motion: reduce) {
  .profile:not([hidden]) { animation: none; }
  * { transition: none !important; }
}
```

## Скрипт

```js
const $ = id => document.getElementById(id);
const peopleById = new Map(people.map(p => [p[0], p]));
const parentKinds = new Set(['mom', 'dad', 'hypothesis', 'hypothesis-mother']);
const parentsOf = child => edges.filter(([, to, kind]) => to === child && parentKinds.has(kind));
const pinIds = new Set();
let selectedBranch = ROOT, activeProfile = null;

function initials(name) {
  if (/^Имя\s|неизвестн|не расслыш/i.test(name)) return '?';
  const w = name.replace(/[/?]/g, ' ').split(/\s+/).filter(Boolean);
  return (w[0][0] + (w[1] ? w[1][0] : '')).toUpperCase();
}
function plural(n, f) {
  const k = n % 100, d = n % 10;
  return n + ' ' + (k > 10 && k < 20 ? f[2] : d === 1 ? f[0] : d > 1 && d < 5 ? f[1] : f[2]);
}
function button(label, action) {
  const el = document.createElement('button');
  el.type = 'button'; el.textContent = label; el.addEventListener('click', action);
  return el;
}
function ancestryPath(person, seen = new Set()) {           // [корень, …, person]
  if (person === ROOT) return [person];
  if (seen.has(person)) return [];
  const next = new Set([...seen, person]);
  for (const [, child, kind] of edges.filter(([from]) => from === person)) {
    if (parentKinds.has(kind)) { const p = ancestryPath(child, next); if (p.length) return [...p, person]; }
  }
  return [];
}
function generationsFrom(id, seen = new Set()) {
  if (seen.has(id)) return 0;
  const up = parentsOf(id).map(([parent]) => generationsFrom(parent, new Set([...seen, id])));
  return 1 + (up.length ? Math.max(...up) : 0);
}

/* Боковая карточка */
function profileSection(title, items) {
  if (!items.length) return;
  const section = document.createElement('section'), h = document.createElement('h2'), ul = document.createElement('ul');
  h.textContent = title; section.dataset.kind = title;
  for (const item of items) { const li = document.createElement('li'); li.append(item); ul.append(li); }
  section.append(h, ul); $('profile-content').append(section);
}
function relativeLink(label, id) {
  const row = document.createElement('div'), cap = document.createElement('span');
  cap.className = 'profile-label'; cap.textContent = label;
  const b = button(peopleById.get(id)[1], () => showPerson(id)); b.className = 'profile-link';
  row.append(cap, b); return row;
}
function showPerson(id) {
  const [, fullName, relation, maiden, color, , , facts] = peopleById.get(id);
  const data = profileData[id] ?? {};
  const pick = key => (data[key] ?? []).map(i => facts[i]);
  const depth = ancestryPath(id).length - 1;
  if (activeProfile) $('pin-' + activeProfile)?.setAttribute('aria-expanded', 'false');
  activeProfile = id;
  $('pin-' + id)?.setAttribute('aria-expanded', 'true');
  $('name').textContent = fullName;
  $('p-avatar').className = 'avatar large ' + color;
  $('p-avatar').textContent = initials(fullName);
  $('relation').textContent = [[relation, data.side].filter(Boolean).join(' '),
    depth > 0 && 'От корня: ' + depth + ' ' + (depth === 1 ? 'поколение' : 'поколения') + ' вверх'].filter(Boolean).join(' · ');
  $('profile-content').replaceChildren();
  const rel = [];
  for (const [from, to, kind] of edges) {
    if (tentativeEdgeLabels[kind]) {
      if (to === id) rel.push(relativeLink(tentativeEdgeLabels[kind][0], from));
      if (from === id) rel.push(relativeLink(tentativeEdgeLabels[kind][1], to));
    } else if (kind === 'spouse') {
      if (from === id) rel.push(relativeLink('Супруг(а)', to));
      if (to === id) rel.push(relativeLink('Супруг(а)', from));
    } else {
      if (to === id) rel.push(relativeLink('Родитель', from));
      if (from === id) rel.push(relativeLink('Ребёнок', to));
    }
  }
  for (const [label, other] of data.extra ?? []) rel.push(relativeLink(label, other));
  profileSection('Родство и семья', [...rel, ...pick('family'), ...(data.familyText ?? [])]);
  profileSection('Имя, даты и места', [...(maiden ? ['Девичья фамилия — ' + maiden] : []), ...pick('bio'), ...(data.bioText ?? [])]);
  profileSection('Со слов семьи', [...pick('history'), ...(data.historyText ?? [])]);
  profileSection('По документу', data.archiveText ?? []);
  profileSection('Что уточнить', [...pick('questions'), ...(data.questionsText ?? [])]);
  profileSection('Что уже проверено', data.searchText ?? ['Внешний поиск не проводился.']);
  const materials = ['Материалы · ' + (data.sources ?? '—')];
  for (const [caption, url] of publicSourcesByPerson[id] ?? []) {
    const a = document.createElement('a');
    a.href = url; a.target = '_blank'; a.rel = 'noopener noreferrer'; a.textContent = caption;
    materials.push(a);
  }
  profileSection('Источники', materials);
  $('details').hidden = false; $('details').scrollTop = 0;
  selectTreePerson(id);
  $('name').focus({ preventScroll: true });
}
function closeProfile() {
  if (!activeProfile) return;
  const pin = document.getElementById('pin-' + activeProfile);
  pin?.setAttribute('aria-expanded', 'false');
  $('details').hidden = true; activeProfile = null;
  (pin ?? $('person-select')).focus({ preventScroll: true });
  selectTreePerson(null);
}
$('close-profile').addEventListener('click', closeProfile);
document.addEventListener('keydown', e => { if (e.key === 'Escape' && activeProfile) closeProfile(); });

/* Подсветка пути и «хлебные крошки» */
function selectTreePerson(id) {
  const path = id ? ancestryPath(id) : [];
  $('lineage').replaceChildren();
  path.forEach((m, i) => { if (i) $('lineage').append(' → '); $('lineage').append(button(peopleById.get(m)[1], () => showPerson(m))); });
  if (id && !path.length) $('lineage').append(peopleById.get(id)[1]);
  for (const m of pinIds) $('pin-' + m).classList.toggle('on-path', path.includes(m));
  for (const l of $('tree-grid').querySelectorAll('.tree-line'))
    l.classList.toggle('on-path', path.includes(l.dataset.parent) && path.includes(l.dataset.child));
  $('person-select').value = id ?? '';
}

/* Схема по поколениям */
const STEP_X = 276, STEP_Y = 96, CARD_W = 232, CARD_H = 76;
const GEN_LABELS = ['Корень', 'Родители', 'Бабушки и дедушки', 'Прабабушки и прадедушки', 'Прапрабабушки и прапрадедушки'];
function drawTree() {
  const grid = $('tree-grid'); grid.replaceChildren(); pinIds.clear();
  let leaf = 0; const nodes = [], links = [];
  function visit(id, level, seen) {
    if (seen.has(id)) return null;
    const up = parentsOf(id).map(([parent, , kind]) => [visit(parent, level + 1, new Set([...seen, id])), kind]).filter(([p]) => p);
    const row = up.length ? (up[0][0].row + up.at(-1)[0].row) / 2 : leaf++;
    const node = { id, level, row, x: 24 + level * STEP_X, y: 46 + row * STEP_Y };
    nodes.push(node);
    for (const [parent, kind] of up) links.push({ node, parent, kind });
    return node;
  }
  visit(selectedBranch, 0, new Set());
  const back = ancestryPath(selectedBranch);
  const width = Math.max(...nodes.map(n => n.x)) + CARD_W + 24, height = Math.max(...nodes.map(n => n.y)) + CARD_H + 24;
  grid.style.width = width + 'px'; grid.style.height = height + 'px';
  const ns = 'http://www.w3.org/2000/svg', svg = document.createElementNS(ns, 'svg');
  svg.setAttribute('width', width); svg.setAttribute('height', height); svg.setAttribute('aria-hidden', 'true');
  for (const { node, parent, kind } of links) {
    const x = node.x + CARD_W, y = node.y + CARD_H / 2, x2 = parent.x, y2 = parent.y + CARD_H / 2, mid = (x + x2) / 2;
    const path = document.createElementNS(ns, 'path');
    path.setAttribute('d', 'M' + x + ' ' + y + ' C' + mid + ' ' + y + ' ' + mid + ' ' + y2 + ' ' + x2 + ' ' + y2);
    path.setAttribute('class', 'tree-line' + (kind.startsWith('hypothesis') ? ' uncertain' : ''));
    path.dataset.parent = parent.id; path.dataset.child = node.id;
    svg.append(path);
  }
  grid.append(svg);
  for (const level of new Set(nodes.map(n => n.level))) {            // пилюли поколений
    const title = document.createElement('div'), badge = document.createElement('b');
    title.className = 'tree-title'; title.style.left = (24 + level * STEP_X) + 'px'; title.style.top = '15px';
    const g = back.length - 1 + level;
    title.append(GEN_LABELS[g] ?? 'Поколение ' + g);
    badge.textContent = nodes.filter(n => n.level === level).length; title.append(badge);
    grid.append(title);
  }
  for (const { id, x, y } of nodes) {                                 // карточки
    const [, name, relation, maiden, color] = peopleById.get(id);
    const pin = button('', () => showPerson(id)), av = document.createElement('span'),
      text = document.createElement('span'), nameEl = document.createElement('span'), cap = document.createElement('small');
    av.className = 'avatar ' + color; av.textContent = initials(name);
    text.className = 'tree-text'; nameEl.className = 'tree-name';
    nameEl.textContent = name + (color === 'hypothesis' ? ' ?' : '');
    cap.textContent = [relation, maiden && 'урожд. ' + maiden].filter(Boolean).join(' · ');
    text.append(nameEl, cap); pin.append(av, text);
    pin.id = 'pin-' + id; pin.title = name; pin.className = 'tree-person ' + color;
    pin.style.left = x + 'px'; pin.style.top = y + 'px';
    pin.setAttribute('aria-controls', 'details'); pin.setAttribute('aria-expanded', String(activeProfile === id));
    grid.append(pin); pinIds.add(id);
  }
  $('tree-scroll').scrollLeft = 0; $('tree-scroll').scrollTop = 0;
  selectTreePerson(activeProfile ?? (selectedBranch === ROOT ? null : selectedBranch));
}

/* Вкладки веток, выбор человека, подзаголовок */
for (const [id, label] of branchControls) {
  const tab = button(label, () => {
    if (activeProfile) closeProfile();
    selectedBranch = id;
    for (const item of $('branches').querySelectorAll('button')) item.setAttribute('aria-pressed', String(item === tab));
    drawTree();
  });
  tab.setAttribute('aria-pressed', String(id === selectedBranch));
  $('branches').append(tab);
}
for (const [id, name, relation] of [...people].sort((a, b) => a[1].localeCompare(b[1], 'ru'))) {
  const o = document.createElement('option'); o.value = id;
  o.textContent = [name, relation].filter(Boolean).join(' · '); $('person-select').append(o);
}
$('person-select').addEventListener('change', e => { if (e.target.value) showPerson(e.target.value); else if (activeProfile) closeProfile(); });
$('stats').textContent = [
  plural(people.length, ['карточка', 'карточки', 'карточек']),
  plural(generationsFrom(ROOT), ['поколение', 'поколения', 'поколений']),
  plural(people.filter(p => p[4] === 'hypothesis').length, ['гипотеза', 'гипотезы', 'гипотез'])
].join(' · ');
drawTree();
```

## Порядок работы

1. **Найди исходный файл и данные.** Если пользователь прислал свой HTML, перенеси из него `people`, `edges`, `profileData` и прочие данные как есть. Структуру и тексты карточек не пересказывай и не «улучшай».
2. **Исходный файл не перезаписывай.** Новую версию сохрани рядом с понятным именем, например «Семейное древо — по поколениям (обновлённое ГГГГ-ММ-ДД).html».
3. **Если менялись обе стороны** (пользователь поправил оформление, а ты добавил данные), объедини трёхсторонним слиянием: `git merge-file -p свой.html общая_основа.html мой.html`. Конфликтов быть не должно; если есть, реши вручную и скажи об этом.
4. **Подключи шаблон**: скелет, CSS, данные, скрипт. Дополнения вроде «Зацепок без привязки» оставляй, если они были.
5. **Тексты в карточках пиши как есть из данных.** Оформление не должно менять формулировки о доказательности: гипотеза остаётся гипотезой, слова семьи остаются словами семьи.
6. **Личные данные.** Не включай в публикуемый пример реальные имена, даты, адреса, контакты, номера документов, закрытые ссылки или локальные пути. Перед публикацией проверь исходный файл и историю коммитов.

## Проверка перед отправкой

Прогони файл в Playwright (Chromium) без сети. Запрещай всё, кроме `file:`.

```python
from playwright.sync_api import sync_playwright
F = 'file:///путь/к/файлу.html'
with sync_playwright() as p:
    b = p.chromium.launch(); errs = []
    pg = b.new_page(viewport={'width': 1440, 'height': 900})
    pg.on('pageerror', lambda e: errs.append(str(e)))
    pg.route('**/*', lambda r: r.continue_() if r.request.url.startswith('file:') else r.abort())
    pg.goto(F); pg.wait_for_timeout(300); pg.screenshot(path='home.png')
    ids = pg.evaluate("people.map(p=>p[0])")
    for i in ids: pg.evaluate("i=>showPerson(i)", i)                    # все карточки открываются
    for n in range(1, len(pg.query_selector_all('#branches button')) + 1):
        pg.click(f'#branches button:nth-child({n})')                    # все ветки рисуются
    sizes = pg.evaluate("""()=>{const m={};for(const el of document.querySelectorAll('body *')){
      const s=getComputedStyle(el);if(![...el.childNodes].some(n=>n.nodeType===3&&n.textContent.trim()))continue;
      const k=s.fontSize+' | '+s.fontFamily.split(',')[0]+' | '+s.fontWeight;m[k]=(m[k]||0)+1}return m}""")
    print(sorted(sizes))                                                # только 12/14/20 px и один шрифт
    print('обрезанные имена', pg.evaluate("[...document.querySelectorAll('.tree-name')].filter(e=>e.scrollHeight>e.clientHeight+1).map(e=>e.textContent)"))
    print('переполнение', pg.evaluate("[...document.querySelectorAll('.tree-person')].filter(e=>e.scrollHeight>e.clientHeight+1).map(e=>e.textContent)"))
    m = b.new_page(viewport={'width': 390, 'height': 844})              # телефон
    m.route('**/*', lambda r: r.continue_() if r.request.url.startswith('file:') else r.abort())
    m.goto(F); m.wait_for_timeout(300); m.screenshot(path='mobile.png')
    m.evaluate("showPerson(people[1][0])"); m.wait_for_timeout(300); m.screenshot(path='mobile_profile.png')
    print('ошибки', errs); b.close()
```

Критерии: `ошибки []`, число открытых карточек равно числу людей, в списке шрифтов один Inter и только размеры 12, 14 и 20, `переполнение` пусто. `Обрезанные имена` тоже должны быть пусты на реальных данных; если имя не помещается в две строки (например, записано через несколько вариантов), сократи его в подписи карточки, а полное оставь в `title` и в профиле. Потом **посмотри скриншоты глазами**: главный вид, карточка с гипотезой, карточка с длинным именем, телефон. Проверь, что нет горизонтальной прокрутки у страницы на 390 px и что пилюли поколений не налезают на карточки.

Дополнительно для файла, который уходит пользователю: `node --check` на извлечённый скрипт, поиск по тексту на улицы, телефоны и e-mail.

## Типичные ошибки

- **Размеры «поплыли»:** где-то остался `font-size: 13px` или `1rem`. Лечится поиском по файлу и заменой на 12 / 14 / 20.
- **Два шрифта:** у `button` и `select` по умолчанию системный шрифт. Нужно `button, select { font-family: inherit; }`.
- **Имена вылезают из карточки:** забыт `min-width: 0` у `.tree-text` или `line-clamp` у `.tree-name`.
- **Линии идут мимо карточек:** смещение по высоте не равно половине высоты карточки (`CARD_H / 2`) либо у `#tree-grid` нет `position: relative`.
- **Пилюли поколений накладываются:** `top` карточек должен быть не меньше 46.
- **Профиль перекрывает схему на ноутбуке:** `.profile` должна быть второй колонкой грида, а `position: fixed` включается только на ширине до 900 px.
- **Гипотеза выглядит как факт:** у неё нет класса `hypothesis` у карточки, монограммы и связи, или пропал знак « ?».
- **Пустая карточка при отсутствии `profileData[id]`:** используй `?? {}`, как в шаблоне, и всегда оставляй раздел «Источники».
- **Перезаписан исходный файл пользователя:** так делать нельзя, версию сохраняй под новым именем.
