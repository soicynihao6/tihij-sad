# Тихий сад

Спокойная игра-кликер. Обычный статический сайт: `index.html` + PWA-файлы, сборки нет.

## Публикация одной командой

После любых правок в файлах, в папке репозитория:

```bash
git add .
git commit -m "Что изменил"
git push
```

Через 1–2 минуты GitHub Pages обновит сайт. Номер кеша в `sw.js` менять не нужно: сайт всегда сначала берёт свежую версию из сети.

## Первая настройка (один раз)

Если папка ещё не связана с репозиторием:

```bash
git init -b main
git remote add origin https://github.com/ВАШ_ЛОГИН/ИМЯ_РЕПОЗИТОРИЯ.git
git add .
git commit -m "Обновление сада"
git push -u origin main
```

(если на GitHub уже есть файлы, перед первым push выполните `git pull origin main --allow-unrelated-histories`, либо `git push -u origin main --force`, чтобы заменить их).

На GitHub: **Settings → Pages → Source: Deploy from a branch → Branch: main, папка / (root)**.
Для входа в git при push используйте `gh auth login` или Personal Access Token вместо пароля.
