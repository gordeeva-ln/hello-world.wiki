## Сокет

Низкоуровневый API для пересылки БАЙТОВ по сети. Поддерживаются TCP, UDP.

Java не предоставляет API для работы с сетевым уровнем.

## UDP (user datagram) Клиент:
        try (DatagramSocket s = new DatagramSocket()) {
            DatagramPacket p = new DatagramPacket(b, b.length, adress);
            s.send(p);
        }

Сокеты обязательно надо закрывать, так как иначе продолжаем занимать порт.

На уровне приложений можно сформировать пакет в 1Гб, но на сетевом уровне есть ограничение (некоторое поле не MTU), которое обозначает размер пакета и оно не может быть больше 16 бит.

MTU (maximum transfer unit) - максимальный размер пакета, который может быть передан без проблем, он есть на каждом уровне стека протоколов.

На транспортном уровне это 1024 байт.

Это нужно потому что бывают сбои. 

Если пакет на транспортном уровне слишком большой, то он будет разбит.

TCP при этом пронумерует кусочки и попытается собрать, UDP порежет, но ничего не гарантирует, может быть даже соберет.
 
## UDP (user datagram) Сервер:
        try (DatagramSocket s = new DatagramSocket(port)) {
            byte[] b = new byte[1024];
            DatagramPacket p = new DatagramPacket(b, b.length);
            s.receive(p);
        }

## TCP. Как устроен.

Клиент и сервер постоянно обмениваются сообщениями через постоянное соединение. Если бы все клиенты подключались через один порт, то это было бы не эффективно, так как буфер на сетевой карте переполнится и из-за фонового взаимодействия будет медленнее обрабатываться.

Поэтому каждому клиенту выделяется отдельный порт (а может и остаться на том же, но так никто не делает).

## TCP Клиент

        byte[] bytes = new byte[5];
        byte[] ans = new byte[5];
        Socket socket = new Socket("localhost", 1111);
        OutputStream os = socket.getOutputStream();
        os.write(bytes);
        os.flush();

        InputStream is = socket.getInputStream();
        is.read(ans);

Сокет может принимать на вход конструктора 4 параметра (+ localAdress, localPort). Это нужно если у компа много разных ip адресов.

## TCP Сервер
        byte[] bytes = new byte[5];
        byte[] ans = new byte[5];
        ServerSocket serverSocket = new ServerSocket(1111);
        Socket socket = serverSocket.accept();

        InputStream is = socket.getInputStream();
        is.read(bytes);
        
        OutputStream os = socket.getOutputStream();
        os.write(ans);
        os.flush();

Сервер-сокет может принимать еще backlog (int)  размер буфера для сокета. Можно так же добавить (+ localAdress, localPort).

Проблемы этого кода: 
1. не закрывает сокет
2. работает только с одним клиентом.