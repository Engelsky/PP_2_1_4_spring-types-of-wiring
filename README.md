# PP_2_1_4_spring-types-of-wiring
  
Тема: способы связывания (Dependency Injection) бинов — **setter**, **field**, **constructor** injection, а также создание бинов через `@Bean`.

## Цель задания
- Понять, как Spring собирает граф объектов (цепочку зависимостей) автоматически.
- На практике применить разные виды внедрения зависимостей.
- Собрать цепочку до 8-го элемента и получить корректную итоговую строку.

## Цепочка зависимостей
`KoscheiTheDeathless -> Ocean1 -> Island2 -> Wood3 -> Rabbit4 -> Duck5 -> Egg6 -> Needle7 -> Deth8`

Итоговая строка формируется через последовательный вызов `toString()` каждого звена цепочки.

## Способы связывания
- `KoscheiTheDeathless -> Ocean1` — **setter injection** (`@Autowired` на `setOcean(...)`).
- `Ocean1 -> Island2` — **field injection** (`@Autowired` на поле `island`).
- `Island2 -> Wood3` — через **@Bean + параметр метода** (бин `Island2` создаётся в `AppConfig`, а `Wood3` подставляется в аргумент метода `@Bean`).
- `Wood3 -> Rabbit4` — **constructor injection** (`@Autowired`-конструктор, поле обычно `final`).
- `Rabbit4 -> Duck5` — **field injection** (`@Autowired` на поле `duck`).
- `Duck5 -> Egg6` — **setter injection** (`@Autowired` на `setEgg(...)`).
- `Egg6 -> Needle7` — **constructor injection** (`@Autowired`-конструктор, поле обычно `final`).
- `Needle7 -> Deth8` — **constructor injection** (или field injection — зависит от твоего кода).

## Структура проекта
PP_2_1_4_spring-types-of-wiring/
├─ pom.xml
└─ src/
   ├─ main/
   │  └─ java/
   │     └─ koschei/
   │        ├─ Application.java
   │        ├─ KoscheiTheDeathless.java
   │        ├─ config/
   │        │  └─ AppConfig.java
   │        └─ models/
   │           ├─ Ocean1.java
   │           ├─ Island2.java
   │           ├─ Wood3.java
   │           ├─ Rabbit4.java
   │           ├─ Duck5.java
   │           ├─ Egg6.java
   │           ├─ Needle7.java
   │           └─ Deth8.java
   └─ test/
      └─ java/
         └─ MainTest.java

## Как запустить
### Запуск приложения
Запусти `Application.main()` — в консоль будет выведена итоговая фраза.

### Запуск тестов
В IntelliJ IDEA:
- открой `MainTest` → Run

Или через Maven:
- mvn test
