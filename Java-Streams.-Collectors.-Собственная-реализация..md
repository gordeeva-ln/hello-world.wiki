## Collectors. Теория

Collector<T, A, R> - интерфейс.
* T - тип элементов стрима
* A - тип аккумулятора (обычно вместо него ?, потому что не важно в каком контейнере хранились промежуточные результаты)
* R - тип результата

Следующая логика:
* Supplier<A> aupplier
* BiConsumer<A, T> accumulator (не finction, потому что ничего не возвращает, а модифицируерт контейнер)
* BinaryOperator<A> combiner (из двух контейнеров делает новый и возвращает его)
* Function<A, R> finisher

Collectors.toList() = ArrayList::new, Collection::add, Collection::addAll

Универсальный способ: Collectors.toCollection(TreeSet::new)

Всего в Collectors 33 статических метода:
* groupingBy(как получить ключ) - возвращает мап, где ключу соответствует список элементов с таким ключом

    Map<Integer, List<Person>> list = 
     pearsons.stream().collect(Collectors.groupingBy(Person::getAge));

## GroupingBy. Теория.
    public static <T, K>
    Collector<T, ?, Map<K, List<T>>> groupingBy(
        Function<? super T, ? extends K> classifier   
    )

Проблема: хотим по ключу хранить не список элементов стрима, а какую-то функцию от них. 

GroupingBy от двух параметров - от classifier и downstream(как-то обрабатывает список клиентов по каждому ключу)

GroupingBy от трех - второй параметр mapFactory (создает какую-то конкретую мапу). Реальный пример - хотим упорядоченную мапу, тогда задает TreeMap::new

Collectors.summingInt(e -> 1) преобразует элементы в int и складывает

Collectors.counting() - возвращает Long

Collectors.mapping(как получить ключ, что сделать со списком по ключу)

Collectors.averagingInt(как получить int из элемента) - отдаст среднее значение

Collectors.summarizingInt(как получить int из элемента) - отдаст статистику по элементам

Collectors.toMap(как получить ключ, во что преобразовывать каждое значение, как собирать значения (collector))

Collector.of(applier, accumulator, combiner, finisher) - полностью описать свой коллектор