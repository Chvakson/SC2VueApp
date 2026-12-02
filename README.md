# SC2VueApp

Квиз «Какая ты раса в StarCraft 2» на Vue.js (без сборщика): вопросы, очки по расам, результат, достижения в `localStorage`, звук и ссылки автора.

<p align="center">
  <img src="img/logo.png" alt="StarCraft 2 logo" width="220" />
</p>

<p align="center">
  <img src="img/background__main.jpg" alt="Главный фон квиза" width="720" />
</p>

### Расы в квизе

| | | |
| :---: | :---: | :---: |
| ![Zerg](img/zerg_logo.png) | ![Protoss](img/protoss_logo.png) | ![Terran](img/terran_logo.png) |
| Zerg | Protoss | Terran |
| ![Primal](img/primal_logo.png) | ![Tal'darim](img/taldarim_logo.png) | ![Infested](img/infested_logo.png) |
| Primal | Tal'darim | Infested |

> Гифки геймплея в репо нет. Если снимете прохождение — положите в `docs/demo.gif` и добавьте сюда.

## Стек

- Vue 2 (`js/vue.js` локально)
- HTML / CSS / JS: `index.html`, `js/const.js`, `js/main.js`
- Ассеты: `img/`, `audio/`, `css/`, `fonts/`

## Запуск

```bash
python3 -m http.server 8080
```

Откройте http://localhost:8080 (или просто `index.html` в браузере).
