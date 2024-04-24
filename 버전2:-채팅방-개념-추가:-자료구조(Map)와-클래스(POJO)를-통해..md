## 기능 요구 사항
- 사용자는 **채팅방에 입장**하여 다른 사용자와 메시지를 주고받을 수 있다.
- 채팅방에 입장한 사용자에게 동일한 메시지가 전송된다.

## 이전 버전의 클래스간 관계
#### TcpMultichatServer
<image src="https://github.com/gumgu/tcp-chat/assets/87007010/3e5914d9-e84b-4d09-88cd-80b2ac404383" width="30%"></image>
- 기존 서버 코드 구조는 그림과 같다.
   - 클라이언트로부터 입력을 받아 처리하는 ```ServerReceiver```라는 **내부 클래스(Inner Class)** 를 포함한다.
   - ```ServerReceiver```는 클라이언트의 메시지를 받아 모든 참가자에게 전송하는 ```sendToRoomAll()``` 메서드를 호출한다.
- 현 구조에서 ```ServerReceiver```가 **상위 클래스**(```TcpMultichatServer```)의 인스턴스 변수```clients```와 ```sendToAll()```에 직접 접근할 수 있는 것이 장점이라고 생각했다.
   - 채팅방 기능을 추가하면서 이러한 구조를 유지하기 위해, 사용자 정보를 저장하는 Map 객체 위에 **채팅방을 관리하는 또 다른 Map 객체를 추가**하는 **계층적 데이터 구조**를 선택했다.
      - ```Map<String, Map<String, DataOutputStream>> rooms;```

## 해결 방법
### 1. 계층적 자료 구조(Map) 선택
```java
package main.java.server;

import java.io.DataInputStream;
import java.io.DataOutput;
import java.io.DataOutputStream;
import java.io.IOException;
import java.net.ServerSocket;
import java.net.Socket;
import java.util.Collections;
import java.util.HashMap;
import java.util.Iterator;
import java.util.Map;

public class TcpIpMultichatServer {

    Map<String, Map<String, DataOutputStream>> rooms;

    TcpIpMultichatServer() {
        rooms = Collections.synchronizedMap(new HashMap<String, Map<String, DataOutputStream>>());
    }

    public void start() {
        ServerSocket serverSocket = null;
        Socket socket = null;

        try {
            serverSocket = new ServerSocket(7777);
            System.out.println("서버가 시작되었습니다.");

            while(true) {
                socket = serverSocket.accept();
                ServerReceiver thread = new ServerReceiver(socket);
                thread.start();
            }
        } catch(Exception e) {
            e.printStackTrace();
        }
    }

    void sendToRoomClients(String roomId, String msg) {
        Map<String, DataOutputStream> roomClients = rooms.get(roomId);

        if(roomClients != null) {
            for (DataOutputStream out : roomClients.values()) {
                try {
                    out.writeUTF(msg);
                } catch(IOException e) {
                    e.printStackTrace();
                }
            }
        }
    }// sendToAll

    public static void main(String args[]) {
        new TcpIpMultichatServer().start();
    }

    class ServerReceiver extends Thread {
        Socket socket;
        DataInputStream in;
        DataOutputStream out;

        ServerReceiver(Socket socket) {
            this.socket = socket;
            try {
                in = new DataInputStream(socket.getInputStream());
                out = new DataOutputStream(socket.getOutputStream());
            } catch(IOException e) {}
        }

        public void run() {
            String name = "";
            String roomId = "";

            try {
                String joinMessage = in.readUTF();
                String[] split = joinMessage.split(":");
                roomId = split[1];
                name = split[2];

                synchronized (rooms) {
                    if (!rooms.containsKey(roomId)) {
                        rooms.put(roomId, Collections.synchronizedMap(new HashMap<>()));
                        System.out.println("새 방 " + roomId + "가 생성되었습니다.");
                    }
                    rooms.get(roomId).put(name, out);
                }

                System.out.println("방 [" + roomId + "]의 사용자 수는 " + rooms.get(roomId).size() + "입니다.");

                while(in != null) {
                    String msg = in.readUTF();
                    Map<String, DataOutputStream> roomClients = rooms.get(roomId);
                    for(DataOutputStream out : roomClients.values()) {
                        out.writeUTF(msg);
                    }
                }
            } catch(IOException e) {
                // Ignore
            } finally {
                if (rooms.containsKey(roomId)) {
                    rooms.get(roomId).remove(name);
                    if (rooms.get(roomId).isEmpty()) {
                        rooms.remove(roomId); // 방이 비었다면 방도 제거
                    }
                }
                // 같은 방의 클라이언트들에게 사용자가 나갔음을 알림
                sendToRoomClients(roomId, "#" + name + "님이 나가셨습니다.");
                System.out.println("[" + socket.getInetAddress() + " : " + socket.getPort() + "] 에서 접속을 종료하셨습니다.");
                System.out.println("현재 [" + roomId + "] 방의 사용자 수는 " + rooms.get(roomId).size() + "입니다.");
            } // try
        } // run

    } // ReceiverThread
} // class

```

### 2. 클래스(POJO)로 변경
가독성이나 확장성 부분에서 너무 부족하다고 생각되어 채팅방 개념을 ```Room```클래스로 분리하고, 이 채팅방을 ```RoomManager```에서 관리하는 방식으로 변경했다.

### 변경된 클래스 관계
![](https://velog.velcdn.com/images/bienlee/post/e78dcd3e-0e71-4e34-9ba8-47dacceb0690/image.png)
- connection은 클라이언트와의 연결을 의미한다.

#### Room
```java
package main.java.server.chat;

import main.java.server.connection.ClientConnection;
import main.java.server.connection.protocol.ChatRoomState;

import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

/**
 * 채팅방을 나타내는 클래스입니다.
 * 채팅방은 여러 클라이언트(ClientConenction)이 연결될 수 있으며, 이들 간의 메시지를 중계합니다.
 */
public class Room {

    private final String roomId; // 채팅방의 고유 ID
    private final List<ClientConnection> users; // 채팅방에 연결된 사용자 목록

    /**
     * 채팅방 객체를 생성합니다.
     *
     * @param roomId 채팅방의 고유 ID
     */
    public Room(String roomId) {
        this.roomId = roomId;
        this.users = Collections.synchronizedList(new ArrayList<>());
    }

    /**
     * 새로운 클라이언트를 채팅방에 추가합니다.
     *
     * @param clientId 추가할 클라이언트의 ID
     * @param conn 추가할 클라이언트의 연결 객체
     * @return 클라이언트가 성공적으로 추가되면 true, 이미 존재하는 클라이언트라면 false를 반환합니다.
     */
    public boolean addClient(String clientId, ClientConnection conn) {
        boolean clientExist = users.stream()
                .anyMatch(user -> user.getName().equals(clientId));

        if (!clientExist) {
            conn.setState(new ChatRoomState(this));
            users.add(conn);
            return true;
        }

        return false; // 이용자 추가 실패
    }

    /**
     * 채팅방에 있는 모든 클라이언트에게 메시지를 전송합니다.
     *
     * @param writer 메시지를 작성한 클라이언트의 이름
     * @param msg 전송할 메시지 내용
     */
    public void broadcast(String writer, String msg) {
        String message = "[ " + writer + " ] " + msg;

        synchronized (users) {
            for (ClientConnection user : users) {
                user.printMessage(message);
            }
        }
    }

    /**
     * 채팅방의 고유 ID를 반환합니다.
     *
     * @return 채팅방의 고유 ID
     */
    public String getRoomId() {
        return roomId;
    }

}

```

#### RoomManager
```java
package main.java.server.chat;

import main.java.server.connection.ClientConnection;

import java.util.*;
import java.util.stream.Collectors;

/**
 * 채팅방을 관리하는 클래스입니다.
 * 채팅방의 생성, 조회 및 사용자의 채팅방 입장 처리를 담당합니다.
 */
public class RoomManager {

    private final List<Room> rooms; // 관리 중인 채팅방 목록

    /**
     * RoomManager 객체를 생성하고 초기화합니다.
     */
    public RoomManager() {
        System.out.println("roomManager 생성");
        rooms = Collections.synchronizedList(new ArrayList<>());
    }

    /**
     * 새로운 채팅방을 생성합니다.
     *
     * @param roomId 생성할 채팅방의 고유 ID
     * @return 채팅방이 성공적으로 생성되었으면 true, 이미 같은 ID의 채팅방이 존재한다면 false를 반환합니다.
     */
    public boolean createRoom(String roomId) {
        if (findByRoomId(roomId) == null) {
            rooms.add(new Room(roomId));
            return true;
        }

        return false; // 방 생성 실패
    }

    /**
     * 사용자를 지정된 채팅방에 입장시킵니다.
     * 채팅방이 존재하지 않는 경우 사용자는 입장할 수 없습니다.
     *
     * @param roomId 입장할 채팅방의 ID
     * @param clientId 입장하는 사용자의 ID
     * @param conn 사용자와의 연결 객체
     */
    public void enterRoom(String roomId, String clientId, ClientConnection conn) {
        Room room = findByRoomId(roomId);
        if (room != null) {
            room.addClient(clientId, conn);
        }
    }

    /**
     * 관리 중인 모든 채팅방의 ID 목록을 반환합니다.
     *
     * @return 채팅방 ID 목록
     */
    public List<String> getRoomIdList() {
        return rooms.stream()
                .map(Room::getRoomId)
                .collect(Collectors.toList());
    }

    /**
     * 주어진 ID에 해당하는 채팅방을 찾습니다.
     *
     * @param roomId 찾고자 하는 채팅방의 ID
     * @return 찾은 채팅방 객체. 존재하지 않을 경우 null을 반환합니다.
     */
    private Room findByRoomId(String roomId) {
        return rooms.stream()
                .filter(room -> room.getRoomId().equals(roomId))
                .findFirst()
                .orElse(null);
    }

}

```

## 추가 요구사항
- ```Room``` 개념도 Thread로 관리해 병렬처리되어야 한다.
   - ```RoomManager```에서 ```Room```을 List로 다루고 있는 상황이라, 더 공부해보고 업데이트하려고 한다.
