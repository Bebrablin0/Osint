# MIA

SpookyCTF 2026 · **Автор задания:** LoadinConfusion

## Описание

>
>We lost direct contact with an informant days ago after someone caught onto their trail. Most recently, we intercepted some digital traffic, a photo, that may help us determine where the informant went. We >are aware that the informant did want to visit a historical site for a drop-off; the individual likely brought them somewhere nearby to hide.
>
>Flag format: spooky{Site_Name_Here}
>

---

## Решение

Дано фото ямы (нет блять, дома). Сразу подмечаем 3 детали: карта местности, карта (кредитная) (она нахуй не нужна если что) и табличка с надписью "уход за могилой".

![Старт](Скрины/Unknown_Photo.png)

Первым делом ищем оригинал карты местности, так как оттуда уже можно будет понять, куда копать дальше

![Поиск карты](Скрины/Карта.png)

Получаем, что это туристическая карта Bad Harzburg, а точнее Burgberg, но нужно понять где закопан информатор, и вот тут уже опираясь на то, что на фото была табличка следует, что информатора оперативно захуярили и закопали на кладбище, а значит ищем ближайшее кладбище (для удобства и понимания Burgberg помечен чемоданом)

![Кладбище](Скрины/Кладбище.png)

Получаем флаг: spooky{Friedhof_Bad_Harzburg}
