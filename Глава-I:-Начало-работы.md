Чтобы начать работу с SateEvents - нужно создать несколько классов в вашем плагине и научиться работать с SateEventManager:

## SateEventManager - мозг всех ивентов
Этот класс является утилитой и имеет множество полезных методов для использования:
```java
public EventManager getManager(String pluginId); // Вернёт вам EventManager плагина, по названию самого плагина, но если вы хотите получать свой менеджер, то советую просто записать его в какое-то статического поле и использовать от туда
public EventManager getManager(LunaPlugin lunaPlugin); // Получение EventManager по его LunaPlugin
public boolean run(EventManager eventManager, SateEvent sateEvent); // Запуск ивента по его предварительном создании, вернёт true - если удалось запустить ивент, false - если на данный момент ивент какой-либо уже существует
public boolean run(EventManager eventManager); // Запуск ивента и создание его через метод createEvent из EventManager
public void forceRun(EventManager eventManager, SateEvent sateEvent); // Такой же метод, что и run, но если сейчас существует ивент - он его предварительно удалит
public void forceRun(EventManager eventManager);
public EventManager getRandom(); // Получение рандомного менеджера ивента
public boolean remove(); // Удаление текущего ивента

public boolean isTime(EventManager eventManager); // Метод для проверки, настало ли время для запуска вашего ивента. Полезно для использования в планировщиках задач
public LocalTime getNextTime(EventManager eventManager); // Вернёт следующее время для запуска ивента
public EventManager getNext(); // Вернёт менеджер ближайшего ивента
public String getLeftTime(EventManager eventManager); // Вернёт оставшееся время до запуска ивента
```

### Все запуски ивентов делаете с помощью SateEventManager!!! Иначе могут быть баги

## EventManager - система управления ивента
EventManager - класс, созданный для разработки менеджера по управлению вашего ивента, всё просто: 1 ивент - 1 менеджер. Он отвечает за создание ивента через команду /event start (SateEvents), за действия при запуске ивента и за получение времён автоматического вызова метода createEvent в формате HH:MM

Создание своего менеджера:
```java
public class Test extends EventManager {
    public Test() {
        super(SateEvents.getINSTANCE(), "Название ивента, например Маяк смерти");
    }

    @Override
    public SateEvent createEvent() {
        // Логика создания ивента, если такая не нужна - советую вызывать любое исключение
        return null;
    }

    @Override
    public void run(SateEvent sateEvent) {
        sateEvent.create();
        // Если никакая логика не нужно, то просто оставьте строку выше
    }

    @Override
    public List<String> getTimes() {
        return List.of("12:00", "14:00", "18:00");
    }
}
```

Обязательно зарегистрируйте ваш менеджер при запуске плагина:
```java
public void onEnable() {
    new Manager().register();
}
```

## SateEvent - ядро вашего ивента

SateEvent - абстрактный класс, в котором вы будете описывать всю логику ивента: запуск, остановку, инитиализацию локации, создание региона, вставку схематики и остальное.

```java
public class Test extends SateEvent {
    public Test(int lifeTime, String name, int regionSize) {
        super(SateEvents.getINSTANCE(), lifeTime, name, regionSize);
    }

    @Override
    public void create() {
        // Логика запуска
    }

    @Override
    public void remove() {
        // Логика остановки
    }
}
```

Методы SateEvents:
```java
public Location initLocation(World world, int maxX, int maxY, int minY, int maxZ, List<String> materials, List<String> blacklistBiomes, BlockFilter filter); // Метод вернёт найденную локацию по заданным параметрам. BlockFilter бывает либо WHITE, либо BLACK - нужен для списка materials
public Location initLocation(World world, int maxX, int maxY, int minY, int maxZ, List<String> materials, List<String> blacklistBiomes); // Такой же метод, что и выше, но BlockFilter по умолчанию Black
public Location initLocation(ConfigurationSection section, World world) // Вызов первого метода, но все значения будут доставаться из секции:
/*
section:
    maxX: 1000
    maxY: 250
    maxZ: 1000
    minY: 60
    invalid_biomes:
        - OCEAN
    filter_blocks:
        - STONE
    block_filter: BLACK
    schematic: // Используется для того, чтобы подвинуть немного спавн ивента, полезно для вставки схематики
        x: 0
        y: 0
        z: 0
*/

public boolean checkRegion(Location location, int cuboidSize); // Проверяет, есть ли рядом регион. Требуется плагин WorldGuard
public boolean checkBiome(Location location, List<String> biomes); // Проверка, находиться ли ивент в запрещённом биоме
public boolean checkMaterial(Location location, List<String> list, BlockFilter filter); // Проверка на материал блока, на котором будет стоять ивент

public void insertSchematic(String id); // Вставка схематики по её ID. Нужен плагин SateSchematics!
public void insertSchematic(ConfigurationSection schemSection); // Вставка схематики из секции:
/*
section: 
    enabled: true
    id: schematic_id_from_sateschematic
*/

public void createRegion(int regionSize, List<String> flagList); // Создание региона с центром локации ивента и с добавлением флагов формата:
// CHEST_ACCESS <> DENY
// INTERACT <> ALLOW
// *! Принимаются только флаги, которые можно либо включить (ALLOW), либо выключить (DENY)

public void removeRegion(); // Удаление региона, если таковой был создан
public void removeSchematic(); // Удаление схематики, если таковая была создана
public void timerAction(Delay delay); // Метод асинхронного потока, который срабатывает каждую секунду активности ивента. Пустой. Можно переписать под свои нужды
```

### Delay - время активности ивента
Delay - класс, который отслеживает сколько еще осталось "жить" вашему ивенту, создаётся этот таймер автоматически после создания объекта ивента. Но при этом не забывайте его запускать в режиме runTaskAsynchronously