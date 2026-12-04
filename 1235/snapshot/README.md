# SKY RIFT

Интерактивный 3D-сайт **SKY RIFT** на React, TypeScript, Tailwind CSS и Three.js.

## Локальный запуск

```bash
npm install
npm run dev
```

## Сборка для публикации

```bash
npm run build
```

Собранная статическая версия автоматически обновляется в папках `dist/` и `docs/`.

## Публикация на GitHub Pages

1. Создайте новый репозиторий на GitHub и отправьте туда файлы проекта (или воспользуйтесь кнопкой **Save to GitHub** в интерфейсе).
2. Откройте **Settings → Pages → Build and deployment → Source**:
   - выберите **GitHub Actions** (сработает `.github/workflows/deploy.yml`), **или**
   - выберите **Deploy from a branch** → ветка `main` → папка `/docs`.
