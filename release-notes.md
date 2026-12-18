Гатовы патч беларускай лакалізацыі для **Hermes One Desktop 0.8.0**.

## Што новага ў 0.8.0

- Перакладзены **161 новы радок** інтэрфейсу: **World** (карта, агенты,
  сувязі), **Уваходныя** (вынікі раскладаў), **плагіны агента** і станы
  MCP, аўтаматычнае аднаўленне субагентаў, «Аднавіць чаргу агента».
- Беларускія формы множнага ліку для новых лічыльнікаў
  (непрачытаныя вынікі, інструменты MCP).
- Вычытка моцнай мадэллю ўсіх 2063 радкоў: 19 праўдак у лакалі
  і 1 у слоўніку вызначэнняў (`Провайдэр` → `Правайдэр`).
- Абноўленыя англійскія падказкі (праверка арфаграфіі, хуткі рэжым)
  перакладзены нанова.
- Разам: 24 прасторы імёнаў (**2063** радкі), **280** вызначэнняў па-за i18n,
  **63** правілы для захардкожаных радкоў (43 з іх яшчэ актуальныя ў 0.8.0).

## Як паставіць

1. Усталюйце Hermes One Desktop 0.8.0.
2. Спампуйце ў адну папку файлы `app.asar` і `install-be.ps1`.
3. Запусціце PowerShell:

   ```powershell
   powershell -ExecutionPolicy Bypass -File .\install-be.ps1
   ```

   Скрыпт праверыць версію (0.8.0), пачакае закрыцця Hermes One, зробіць
   рэзервовыя копіі, падменіць `app.asar`, паставіць `locale: be` і
   перазапусціць праграму. Каб закрыць аўтаматычна — дадайце `-Force`.

4. Пасля перазапуску: **Налады → Мова → Беларуская**.

> Калі Windows пазначыў спампаваны скрыпт як заблакаваны, спачатку
> выканайце `Unblock-File .\install-be.ps1`.

## Праверка цэласнасці

```
SHA256(app.asar) = 3235a9c7b23735323b3fafa8530075624619c03a1dc270a336a7b240b7b6fdfc
```

Параўнаць можна так:

```powershell
Get-FileHash .\app.asar -Algorithm SHA256
```

## Адкат

Скрыпт захоўвае арыгіналы як `app.asar.backup` у
`%LOCALAPPDATA%\Programs\hermes-desktop\resources\` і як
`desktop.json.backup` у `%LOCALAPPDATA%\hermes\`. Каб вярнуць англійскую
мову (пры закрытай праграме):

```powershell
Copy-Item "$env:LOCALAPPDATA\Programs\hermes-desktop\resources\app.asar.backup" "$env:LOCALAPPDATA\Programs\hermes-desktop\resources\app.asar" -Force
if (Test-Path "$env:LOCALAPPDATA\hermes\desktop.json.backup") {
  Copy-Item "$env:LOCALAPPDATA\hermes\desktop.json.backup" "$env:LOCALAPPDATA\hermes\desktop.json" -Force
}
```

## Заўвагі

- Патч толькі для версіі **0.8.0**.
- Гэта неафіцыйная лакалізацыя; арыгінальная праграма — MIT.
- Поўнае апісанне і зборка з зыходнікаў — у [README](https://github.com/yurashet/hermes-belarusian#readme).
