# Asteria 1.20 (Yagodia) — что изменено при переносе на HOI4 1.20.2

Основа: AsteriaMod-main.zip (supported_version 1.16.*). Оригинальные файлы Астерии и Мастерской не тронуты.

## Что сделано
- descriptor.mod: supported_version = 1.20.*, имя «Asteria 1.20 (Yagodia)», убран remote_file_id.
- Дерево фокусов Ягодании: файл common/national_focus/YAG.txt заменён моим деревом yag_focus_tree.txt (60 фокусов + 10 фокусов Астерии отдельной веткой внизу).
  Добавлены: yag_ideas, yag_events, yag_decisions (+категории), yag_scripted_effects, yag_dynamic_modifiers, yag_traits, yag_on_actions, иконки, локализация.
- Технические файлы обновлены до версии игры 1.20.2 (взяты из игры): common/units (+equipment, critical_parts, unit_modifiers),
  common/ideas (одноимённые), game_rules, difficulty_settings, intelligence_agencies, unit_leader, scorers, MIO, raids, on_actions, scripted_effects, scripted_localisation.
- Удалены устаревшие копии ванильных файлов: common/technologies/land_doctrine.txt, common/defines/00_defines.lua (устаревшая копия без собственных правок), ванильные on_actions/scripted_effects/scripted_localisation 1.16.
- Сняты replace_path: common/on_actions, scripted_effects, scripted_localisation, ideas, bop, characters, military_industrial_organization/organizations, raids
  (иначе ванильные файлы 1.20 теряют зависимости).
- history/countries: из set_technology убраны технологии, которых нет в 1.20 (старые доктрины: trench_warfare и др.).
- Опечатки: UNR.txt swarp_ideas→swap_ideas, hidden_effects→hidden_effect; WER.txt linit→limit; ideas/LIV.txt icon→picture.

## Результат проверки (error.log при загрузке)
- Было: 1857 строк. Стало: 544. Строк про Ягодию: 0.
- Остаток — ошибки самой Астерии (опечатки и ссылки на несуществующие теги в её файлах) и ванильные файлы, ссылающиеся на вырезанное содержимое. Список: logs/error.log игры.