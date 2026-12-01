# deeix-chat-skills

_Одиночные скиллы для ручной вставки в DEEIX-Chat (eli5, brainstorming, претензия): где лежат и по какому шаблону сделаны._

- Скиллы для ручной вставки (Skills & Prompts → New) лежат в ../instrukcii/skills-<имя>/: eli5-deeix.md, skills-brainstorming/brainstorming-deeix.md (2026-10-21, из obra/superpowers, MIT, триггер /штурм, ~8000 символов), skills-pretenziya/pretenziya-deeix.md (2026-11-30, переработка privychnaya-pretenziya под DEEIX: make_docx вместо python-docx, без calc_395.py и PDF, ставка и практика через deepseek, 9 986 символов).
- Шаблон: русский текст, без инструментов Claude Code (файлы, git, субагенты); инструменты только если выбраны в сообщении; ответ прямо в чате. Триггер строчными (поиск LOWER() не понижает кириллицу), текст ≤ 10 000 символов. См. [deeix-skills-ru](deeix-skills-ru.md).
