## Функциональные интерфейсы

Интерфейсы/классы с единственным абстрактным методом (без реализации)

Аннотация @FunctionalInterface - при компиляции проверят, что ровно один метод - абстрактный. (Не обязательная)

Примеры функциональных интерфейсов:
* Function<T, R> R applay(T t)
* BiFunction<T, U, R> R applay(T t, U u)
* Consumer<T> / void accept(T t)
* Runnable / void run()
* Callable<T> / T call()

Основные
* Function<T, R> :: T => R
* Predicate<T> :: T => boolean
* Supplier<T> :: () => T
* Consumer<T> :: T => void

* UnaryOperator<T> :: T => T
* BinaryOperator<T> :: T => T => T

* BiFunction<T, U, R> :: T => U => R
* Predicate<T, U> :: T => U => boolean
* Consumer<T, U> :: T => U => void

Проблема: в джаве нет возможности generic параметризовать примитивным типом и придется работать с оберткой, поэтому были введены специальные интерфейсы:

* IntPredicate
* IntBinaryOperator
* IntToDoubleFunction
* ObjIntConsumer
* ToIntBiFunction

## Лямбда

Синтаксис для инстанцирования функционального интерфейса.

Можно писать много действий в {} и return в конце.

Важно: Лямбда - НЕ синтаксический сахар для анонимных классов (это долго).

Пример: 
    List<User> users = getAllUsers();
    Collections.sort(users, (u1, u2) -> 
        u1.getName().compareTo(u2.getName()));

Компилятор умеет выводить типы.


Еще примеры:

    Function<Integer, String> f = x -> Integer.valueOf(x + 3).toString();
    BiFunction<Integer, Boolean, String> b = (x, b) -> {if (b) return x.toString(); else return "Help";};
    Callable<Integer> c = () -> 5;
    Runnable r = () -> {
        System.out.println("Hello");
    };

### Применение лямбда-функций

Например их можно передавать в методы: 

    List<User> list = getAllUsers();
    list.forEach((u) -> System.out.println(u));

### Появилась возможность делать ссылки на методы
    Function<String, Integer> f = Integer::parseInt;
    Function<Integer, Float> ff = Integer::floatValue;
    private Integer i = 9;
    Supplier<String> c = i::toString;
    Function<String, Integer> cc = Integer::new;

### Ограничения

1. Захват не final переменных
2. Нельзя использовать в лямбда-выражениях методы, которые бросают исключения
3. Нельзя менять поток управления
4. Лямбды - НЕ классы! (для каждой лямбды НЕ создается класс + в лямбдах НЕТ состояний, в анонимных может быть)

