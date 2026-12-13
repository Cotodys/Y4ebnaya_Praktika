Система взаимодействий (IgnatovInteractionPackage)

Как закинуть в проект

1. Справа в разделе Releases скачай архив IgnatovInteractionPackage.zip.
2. Распакуй его и перетащите файл IgnatovInteractionPackage.unitypackage в окно Проекта
3. Импортируй


Дальше.
-IInteractable.cs — интерфейс для всех интерактивных объектов 
PlayerInteractor.cs — скрипт на игрока. Принимает нажатие "E" и пускает луч из камеры.

-Lever.cs — кнопка на ивентах юнити. Можно привязать любое действие в инспекторе (открыть проход, убрать препятствие, включить платформу).

-Cookie.cs и CookieCounter.cs — подбор предметов через событие Action (ещё добавил вывод счёта в тмп)

-InteractionControls.inputactions — настроенный инпут с кнопкой "E"

Папка TestPlayer и IgnatovInteractiveTestScene — временный контроллер и тестовая сцена для проверки (при сборке общего билда их можно не трогать).

Как подключить к нашему игроку
1) Повесь скрипт PlayerInteractor на игрока.
2) В поле Interact Action выбери Player/Interact из InteractionControls (ну или перекинь на наш общий файл инпута).
3) В Camera Transform закинь Main Camera игрока
4) Если захочешь добавить ещё один интерактивный объект просто наследуй его скрипт от IInteractable и пропиши логику внутри public void Interact()
