Самое главное, что появилось в связи с лямбдами - это пакет java.util.stream, который позволяет делать потоковую обработку данных.

У коллекций появился метод stream()/parallelStream().

Пример:
    collection.stream().filter(s -> 
    s.endsWith("s")).mapToInt(String::length).max();