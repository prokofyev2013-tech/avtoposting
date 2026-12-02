# Автопостинг: психология (TG + VK)

Воркфлоу n8n: по форме (тема, стиль) нейросеть через OpenRouter пишет пост и картинку, публикует в Telegram и во ВКонтакте. VK-токен обновляется автоматически самим воркфлоу.

Подробности: [docs/dokumentaciya.md](docs/dokumentaciya.md).

## Что в репозитории

- `workflow/avtoposting.json` — воркфлоу без ключей (импорт в n8n: меню → Import from file).
- `docs/dokumentaciya.md` — схема, настройка сети, токены VK, ошибки, хроника проблем.
- `secrets-example/vk_tokens.example.json` — пример формата файла токенов. Настоящий `vk_tokens.json` в репозиторий не попадает (см. `.gitignore`).

## Быстрый старт

1. Запустить n8n в Docker с папкой для токенов:
   ```
   docker run -d --name n8n --restart unless-stopped -p 5678:5678 -v n8n_data:/home/node/.n8n -v C:\n8n-secrets:/home/node/.n8n-files docker.n8n.io/n8nio/n8n
   ```
2. Импортировать `workflow/avtoposting.json`.
3. В узле «Настройки» вписать ключ OpenRouter, токен Telegram-бота, ID чатов, ID сообщества VK.
4. Положить `vk_tokens.json` (по образцу из `secrets-example`) в `C:\n8n-secrets`.
5. Сеть: в узлах LLM и Telegram указать прокси, узлы VK без прокси (раздел 8 документации).

## Безопасность

- Ключи и токены не хранить в репозитории и не отправлять в чаты. Репозиторий лучше держать приватным.
- Перед каждым коммитом выгрузки воркфлоу проверять на секреты (PowerShell):
  ```
  Select-String -Path workflow\avtoposting.json -Pattern 'sk-or-','vk1\.a\.','vk2\.a\.','\d{8,10}:AA[\w-]{30,}'
  ```
  Команда не должна ничего найти.
- Если ключ или токен всё же попал в репозиторий, считать его скомпрометированным: сменить ключ (OpenRouter, BotFather, вход в VK заново), а не просто удалить файл (история Git сохраняет старое).
