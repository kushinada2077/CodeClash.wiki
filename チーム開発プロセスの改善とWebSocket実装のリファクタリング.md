# **チーム開発プロセスの改善とWebSocket実装のリファクタリング**

このドキュメントでは、チーム開発における課題をどのように解決し、また技術的にWebSocket実装のアーキテクチャをどのように改善したかについて解説します。

### **1. 課題：ペアプログラミングにおける非効率の発生**

当初、WebSocket関連機能は、同じバックエンドチームのメンバーとペアプログラミングで開発を開始しました。しかし、互いのコーディングスタイルが大きく異なり、コミュニケーションにも齟齬が生じた結果、コードの構造が複雑化するという問題に直面しました。

そこで、彼と議論を重ねた結果、担当分野を明確に分離する方が効率的だという結論に至りました。既に作成したコードも少なくなく、互いにストレスを感じかねない状況でしたが、チームメイトが快く理解し、配慮してくれたおかげで、スムーズに役割を分担し、各自の業務に集中できる環境を再構築することができました。

### **2. 技術的課題：ゲートウェイとサービスの責務分離**

リファクタリング前の構造における第一の問題は、**サービスレイヤーにSocketオブジェクトを直接渡していた**点でした。

```javascript
// 変更前の rooms.service.ts

  enterRoom(client: Socket, roomId: string) {
    client.join(roomId);
    client.data.roomId = roomId;
    this.roomList[roomId].userList.push(client);
  }
```

上記のように、ServiceがSocketオブジェクトを直接パラメータとして受け取り、そのオブジェクトをサーバー内部で管理するRoomオブジェクトに保存するコードが散見されました。

MVCアーキテクチャにおける責務の分離の重要性を鑑みると、これは改善が必要な点だと考えました。Gateway（Controller層に相当）とService層の責務を明確に分離することで、互いの依存性を下げ、コードの再利用性や拡張性を高めることができるからです。この原則は、WebSocketを扱う上でも同様に適用されるべきだと判断しました。

### **3. 解決策：責務の分離によるアーキテクチャ改善**

解決策として、**Socketオブジェクトはゲートウェイレイヤーのみで扱い、サービスレイヤーには責務を渡さない**方針に変更しました。Socket.IOが提供する`join()`や`leave()`といったメソッドは全てGatewayで実行し、サーバー内部のRoomやUserに関するドメインロジックの処理のみをServiceで行うようにしました。

これにより、上記のコードは以下のように改善されました。

```javascript
// 変更後の rooms.gateway.ts

  @SubscribeMessage('enter_room')
  enterRoom(@ConnectedSocket() client: Socket, @MessageBody() data) {
    const { roomId } = data;
    // ServiceにはSocketオブジェクトではなく、必要なデータのみをDTOとして渡す
    const userDto = plainToClass(RoomsUserDto, {
      socketId: client.id,
      userName: client.data.user.name,
      // ...
    });

    this.roomsService.enterRoom(roomId, userDto);
    
    // Socket関連の操作はGateway層で完結させる
    client.join(roomId);
    client.data.roomId = roomId;
    client.to(roomId).emit('user_enter_room', { userName: userDto.userName });
    // ...

    return {
      status: WS_STATUS.SUCCESS,
      roomId,
    };
  }
```
```javascript
// 変更後の rooms.service.ts

  enterRoom(roomId: string, user: RoomsUserDto) {
    // Serviceは渡されたデータオブジェクトを処理する責務のみを持つ
    this.room(roomId).userList.push(user);
  }
```

このように、Socketオブジェクトに依存する処理は全てGateway層で完結させ、Service層はドメインロジックにのみ集中できるように責務を分離しました。Serviceが扱うRoomオブジェクトにも、Socketオブジェクトそのものではなく、そこから抽出した必要な情報のみを含む`User`オブジェクトを保存するように変更し、より関心事が分離されたクリーンなアーキテクチャを実現しました。

---
*本稿は、筆者が作成した[韓国語の原文](https://github.com/boostcampwm2023/web06-CodeClash/wiki/%EC%84%9C%EB%B9%84%EC%8A%A4-%EB%A0%88%EC%9D%B4%EC%96%B4%EC%97%90%EC%84%9C-%EC%86%8C%EC%BC%93-%EA%B0%9D%EC%B2%B4-%EB%B6%84%EB%A6%AC%ED%95%98%EA%B8%B0)を、日本語で翻訳・再構成したものです。*