# c6

Браузерный калькулятор — статический сайт без сборки.

## Локальный запуск

Откройте `index.html` в браузере или запустите локальный сервер:

```powershell
npx serve .
```

## Деплой на Vercel

### Через веб-интерфейс

1. Импортируйте репозиторий на [vercel.com/new](https://vercel.com/new).
2. Vercel автоматически определит статический проект.
3. Настройки сборки оставьте по умолчанию:
   - **Framework Preset:** Other
   - **Build Command:** *(пусто)*
   - **Output Directory:** *(пусто)*
4. Нажмите **Deploy**.

### Через CLI

```powershell
npm install -g vercel
vercel login
vercel
```

Для продакшн-деплоя:

```powershell
vercel --prod
```

## Структура проекта

```
index.html    — главная страница (калькулятор)
vercel.json   — конфигурация Vercel
package.json  — метаданные проекта
```

Старый URL `/calculator.html` перенаправляется на `/`.
