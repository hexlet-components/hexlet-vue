<div align="center">

<a href="https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=hexlet-vue">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_white_rus.svg">
        <img src="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_primary_rus.svg" alt="Хекслет" height="64">
    </picture>
</a>

# hexlet-vue

[![CI](https://github.com/hexlet-components/hexlet-vue/actions/workflows/nodeci.yml/badge.svg)](https://github.com/hexlet-components/hexlet-vue/actions/workflows/nodeci.yml)
[![Check](https://github.com/hexlet-components/hexlet-vue/actions/workflows/check.yml/badge.svg)](https://github.com/hexlet-components/hexlet-vue/actions/workflows/check.yml)

</div>

Проект создаёт и поддерживает команда [Хекслета](https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=hexlet-vue), образовательного проекта.

Examples repository for Vue lessons used in Hexlet courses.

## Зачем это нужно

Примеры к урокам Vue, собранные монорепозиторием: на каждую тему свой маленький проект, который запускается отдельно.

Так сделано, чтобы пример не тонул в чужом коде: смотришь `pinia` — видишь только работу со стором, смотришь `virtual-dom` — только перерисовку. Список тем виден по каталогам: `async`, `optimization`, `pinia`, `provide-inject`, `router`, `slots`, `template-ref`, `virtual-dom`.

## Included demo projects

- `async`
- `virtual-dom`
- `template-ref`
- `slots`
- `provide-inject`
- `pinia`
- `router`
- `optimization`

## How to contribute

- Discuss the project on [Telegram Hexlet](https://t.me/hexletcommunity/12)

## Requirements

- Node.js >= 22
- npm >= 10
- make >= 4 (optional)

## Setup

```bash
make install
make build
```

## Run demos

Run any workspace from the repository root:

```bash
make -C router start
make -C pinia start
```

Or run a demo from its own directory:

```bash
cd async
make install
make start
# open http://localhost:5173
```
