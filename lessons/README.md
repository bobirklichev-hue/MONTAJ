# Уроки — профессиональные разборы

Все уроки собраны в этой папке, каждый урок лежит в своей подпапке `NN-тема/`:
- `README.md` — разбор: методология, структура, промты, тактика;
- `skill/` — скиллы автора, если они есть;
- `source/` — первоисточники (промты, запросы, статья).

| № | Урок | Тема | Инструменты |
|---|---|---|---|
| 01 | [higgsfield-ai-realism-delivery-ad](01-higgsfield-ai-realism-delivery-ad/README.md) | 3-шаговый воркфлоу AI-реализма: рекламный ролик доставки «Higgos» (ассеты → режиссура → таймкод-промты) | Soul Cinema, Seedream 5.0 Pro, Claude + `higgsfield-timed-prompts`, Seedance 2.5 |
| 02 | [higgsfield-stop-burning-credits-wyt-ad](02-higgsfield-stop-burning-credits-wyt-ad/README.md) | Как не сжигать кредиты: ч/б раскадровка → все состояния пропов → чинить кадр, а не перегенерировать (реклама пасты WYT) | Claude + MCP, Seedream 5.5 / 5.0 Pro, Soul Cinema, Seedance 2.5, скиллы `seedance-prompt-writer` + `acting-director` |
| 03 | [higgsfield-clipping-katana-edit-studio](03-higgsfield-clipping-katana-edit-studio/README.md) | Клиппинг: aura edits, тизеры, пачки и языковые версии из длинного видео; плагин edit-studio — монтаж кодом (Python + ffmpeg) | Higgsfield Katana (MCP), Claude Opus 5.5, плагин edit-studio (edit-director / edit-voice / edit-gen) |
| 04 | [higgsfield-meta-ads-astra-6-formats](04-higgsfield-meta-ads-astra-6-formats/README.md) | 6 форматов рекламы Meta: аудитория → стратегия → генерация → проверка; PROOF для товара (Callout / Review / Offer), QUEST для услуг (квиз / кейс / оффер); тест и поиск клиентов через Ad Library | GPT-6 Astra + плагин Higgsfield, Nano Banana, Seedream 5, Seedance 2.5, скилл `create-ads-with-agents` |
| 05 | [higgsfield-motion-graphics-fable-claude](05-higgsfield-motion-graphics-fable-claude/README.md) | Моушн-графика кодом в Claude: 2D-эксплейнер, подкаст-Reel, 3D-реклама продукта, лонч-видео; правила assets-first / one job at a time / fix, don't restart | Claude Fable + Higgsfield MCP, Soul 2.0, Seedance 2.5, Three.js (покадровый рендер) |
