Заканчиваются быстро и когда-нибудь потом выполнятся и сообщат об этом (неблокирующий)

Блокирующий - когда закончится когда закончится и выполнит ComplitionHandler.

Интерфейс AsynchronousChannel
Когда выполняем какую-то операцию с асинхронным каналом мы хотим получить какой-то результат, два возможных варианта:

1.  Future<T> op(...) - когда-то здесь появится результат
2.  op(..., A attachment, CompletionHandler<V, A>)

CompleteionHandler - нечто, что вызовется, когда операция завершится.

Принципиальная разница между этими способами.Если есть Future, то пока операция не выполнилась ее можно отменить.

ComplitionHandler<V, A>
* V - тип возвращаемого значения
* A - attachment

Два метода:
* void complete(V v, A a) - вызовется в случае удачи
* void failed(Throwable t, A a) - вызовется в случае неудачи

Пример операции read:
s.read(
                b, context,
                new CompletionHandler<Integer, Context>() {
                    @Override
                    public void completed(Integer result, Context attachment) {
                        if (attachment.process(result)) {
                            s.read(b, attachment, this);
                        }
                    }

                    @Override
                    public void failed(Throwable exc, Context attachment) {
                        attachment.error();
                        exc.printStackTrace();
                    }
                }
        );

## Класс AsynchronousSocketChannel

* Создание: ASC.open()
* Действия:
1. привязать к какому-то адресу bind(SocketAdress)
2. прекратить ввод shutdownInptu()
3. прекратить вывод shutdownOutput()

* Установить соединение

    <Void> connect(socketAddress, ...)
## Группы асинхронных каналов
Где вызываются ComletionHandlers? 

AsynchronousChannelGroup - где-то в фоне есть такая сущность. Это некоторый Executor, в который будут складываться completionHandler.

Read, который выполняется на самом деле - БЛОКИРУЮЩИЙ.

Блокирующее чтение - внутри ОС есть некоторый механизм, который будет поток, для которого пришли данные. Данные пришли на TCP уровень, скопировались на уровень приложений и в этот момент мы проснулись.

На самом деле есть один поток на все асинхронные каналы, который слушает все. Когда какой-нибудь клиент готов его будят и он забирает данные. Поставил галочку на handler, что его можно исполнять. Где его исполнять?
Для этого и нужны группы асинхронных каналов. Группа - это threadpool, в который попадают handlers, которые нужно исполнить. 

В каждым каналом ОБЯЗАТЕЛЬНО связана какая-то группа.

