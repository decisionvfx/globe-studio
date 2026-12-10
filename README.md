#globe-studio by decision

## Состав
- index.html — интерфейс и стили.
- app.js — логика, вращение глобуса, плоская проекция Робинсона, выделение и экспорт SVG.
- regions.js — соответствия кодов регионов и стран для русских названий.
- d3.min.js, d3-geo-projection.min.js, topojson.min.js — локальные библиотеки.
- countries-50m.json, countries-110m.json — карты мира (world-atlas v2, Natural Earth).
- russia-regions.json — административные границы России и Украины (Natural Earth Admin 1), включая отдельно маркированные спорные территории, на которые претендует РФ.
- licenses/ — лицензии сторонних компонентов.
- .nojekyll — отключение обработки Jekyll на GitHub Pages.

Никаких ключей, серверной части, npm или базы данных не требуется. Текущий сайт ChatGPT не изменяется.

Граница и названия: исходные данные Natural Earth. Спорные территории маркируются как территории Украины, на которые претендует РФ; карта не является картой фактического контроля.
Данные Admin 1: https://www.naturalearthdata.com/downloads/10m-cultural-vectors/10m-admin-1-states-provinces/
