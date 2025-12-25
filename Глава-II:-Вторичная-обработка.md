Практически каждый ивент имеет какой-либо блок, по которому можно например нажать, чтобы открыть какое-то меню с действиями или просто выдать ресурсы. Для вашего ивента вы можете использовать EventBlock.

## EventBlock
Это абстрактный класс, который имеет следующие методы:
```java
public abstract void onInteract(PlayerInteractEvent e); // Метод, который вызывается при нажатии на блок
public abstract void onBreak(BlockBreakEvent e); // Метод, который вызывается при попытке сломать блок
public abstract void place(); // Метод вставки блока в мир для установки материала (и например, создания голограммы) 
public abstract void destroy(); // Метод удаления блока из мира
```

После создания класса-наследника от EventBlock, создайте его в методе create() из SateEvent и добавьте в список, предварительно вызвав метод place():
```java
public void create() {
    EventBlock block = new TestEventBlock(this.getLocation(), TestPlugin.getInctance().getEventManager());
    block.place();
    this.getEventBlocks().add(block);
}
```

## EventBar - босс-бар вашего ивента
Определённо, чтобы придать красоты ивенту, или, например, показать только вошедшему игроку координаты ивента - используется босс-бар. 
В SateEvents для этого используется отдельный класс - EventBar.

Методы EventBar:
```java
    public void update(); // Метод, который вызывается каждую секунду активности ивента. По умолчанию уменьшает прогресс и обновляет текст
    public void addPlayer(Player player, Function<Player, Boolean> function); // Метод добавления игрока в сам босс-бар. Можно настроить условия добавления через function. При этом, если надо отследить то, что игрока добавили в босс-бар при входе на сервере - можно проверить, равна ли function - null.
    public void remove(); // Метод для удаления босс-бара, должен вызываться обязательно внутри метода remove() из SateEvent
```

Не забывайте, что при создании босс-бара, в нём нет игроков. Добавьте игроков, используя метод addPlayer, пройдясь по всем игрокам после старта ивента.
Также, после создания босс-бара, его нужно записать в ивент:
```java
    public TestEvent(DropConfig dropConfig, World world) {
        super(SateDrops.getINSTANCE(),
                Config.getInt("spawn_settings.life_time"),
                dropConfig.getString("name"),
                Config.getInt("spawn_settings.region.size"));
        ConfigurationSection barSection = Config.getSection("bossbar");
        if (!barSection.getBoolean("enable")) return;

        String title = barSection.getString("text");
        if (title == null || title.isEmpty()) return;

        EventBar eventBar = new EventBar(this,
                BarColor.valueOf(barSection.getString("color")),
                BarStyle.valueOf(barSection.getString("style")), title);
        this.setEventBar(eventBar); // Запись босс-бара в ивент, сам метод setEventBar можно переписать, например для добавления игроков в новый босс-бар и удаление старого
    }
```