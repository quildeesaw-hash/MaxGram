# MaxGram

<p align="center">
  <strong>Android-клиент на базе AyuGram4A</strong><br>
  Персональный экспериментальный форк с отдельным названием и собственной сборкой.
</p>

<p align="center">
  <a href="https://github.com/quildeesaw-hash/MaxGram/actions/workflows/release.yml">
    <img src="https://github.com/quildeesaw-hash/MaxGram/actions/workflows/release.yml/badge.svg?branch=no-ayusync" alt="Build MaxGram APK">
  </a>
  <a href="https://github.com/quildeesaw-hash/MaxGram/commits/no-ayusync">
    <img src="https://img.shields.io/github/last-commit/quildeesaw-hash/MaxGram/no-ayusync?label=last%20commit" alt="Last commit">
  </a>
  <a href="https://github.com/quildeesaw-hash/MaxGram">
    <img src="https://img.shields.io/github/repo-size/quildeesaw-hash/MaxGram?label=repository%20size" alt="Repository size">
  </a>
</p>

---

## О проекте

**MaxGram** — неофициальный Android-форк, основанный на [AyuGram4A](https://github.com/AyuGram/AyuGram4A) (ветка rewrite). Проект собирается отдельно под названием MaxGram.

> Проект находится в разработке. Возможны ошибки, нестабильная работа и изменения без предварительного уведомления.

## Статус сборки

Каждый push в ветку `no-ayusync` запускает GitHub Actions. Workflow собирает release APK универсальной архитектуры.

- **Проверить сборку:** [GitHub Actions](https://github.com/quildeesaw-hash/MaxGram/actions/workflows/release.yml)
- **Последние запуски:** [Все сборки](https://github.com/quildeesaw-hash/MaxGram/actions?query=branch%3Ano-ayusync)
- **Скачать APK:** откройте успешный запуск (зелёная галочка), найдите раздел **Artifacts** и скачайте `MaxGram-universal-APK`.

Артефакты сборки временные и доступны ограниченное время. Если сборка завершилась с ошибкой, APK для этого запуска не публикуется.

## Как получить APK

1. Перейдите на страницу [GitHub Actions](https://github.com/quildeesaw-hash/MaxGram/actions/workflows/release.yml).
2. Откройте последний запуск со статусом **Success**.
3. Прокрутите страницу до блока **Artifacts**.
4. Скачайте архив `MaxGram-universal-APK` и распакуйте его.
5. Установите APK на Android.

## Сборка вручную

Для самостоятельной сборки потребуется Android SDK, JDK 17 и настроенное окружение проекта.

```bash
git clone -b no-ayusync https://github.com/quildeesaw-hash/MaxGram.git
cd MaxGram
./gradlew assembleAfatRelease
```

## Основа и благодарности

MaxGram основан на открытом проекте [AyuGram4A](https://github.com/AyuGram/AyuGram4A). Спасибо авторам исходного проекта и разработчикам проектов, на которых он опирается.

## Важно

- MaxGram — независимый неофициальный проект.
- Проект не связан с Telegram или командой AyuGram.
- Названия и товарные знаки соответствующих проектов принадлежат их владельцам.
- Используйте тестовые сборки на свой риск.

---

<p align="center">
  <sub>MaxGram · Android · Community build</sub>
</p>
