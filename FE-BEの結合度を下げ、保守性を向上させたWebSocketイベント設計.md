# **FE/BEの結合度を下げ、保守性を向上させたWebSocketイベント設計**

このドキュメントでは、フロントエンド(FE)で発生していたコードの重複問題を解決するために、バックエンド(BE)のWebSocketイベント構造をどのように分析し、リファクタリングしたかについて解説します。

### **課題：イベント処理とデータ取得の密結合**

当初の実装では、フロントエンド（FE）側である問題が発生していました。ルームへの入退室など、異なるアクションを引き金とする複数のイベントがあるにも関わらず、最終的にFE側で行う「ルーム情報を取得してページをレンダリグする」という処理は同じでした。しかし、BEの各イベントハンドラがそれぞれ個別にルーム情報を返していたため、FE側では各イベントに対して同様のデータ取得・状態更新処理を重複して記述する必要がありました。

▼ **変更前のコード：各イベント内でデータ送信まで完結している**
```javascript
// rooms.gateway.ts

  @SubscribeMessage('create_room')
  createRoom(@ConnectedSocket() client: Socket, @MessageBody() data) {
    // ...ルーム作成ロジック...
    const roomInfo = this.roomsService.createRoom(client, roomName, capacity);
    
    // X: イベント内で直接ルーム情報を送信
    client.emit('create_room', {
      status: 'success',
      ...roomInfo,
    });
  }

  @SubscribeMessage('enter_room')
  enterRoom(@ConnectedSocket() client: Socket, @MessageBody() data) {
    // ...入室ロジック...
    const roomInfo = this.roomsService.getGameRoom(roomId);

    // X: こちらでも同じ形式のルーム情報を送信
    client.emit('enter_room', {
      status: 'success',
      userList: this.roomsService.getAllClient(roomId),
      ...roomInfo,
    });
  }
```
このコードが示すように、`create_room`と`enter_room`は異なるイベントですが、最終的にはクライアントにルーム情報を渡してページを更新させています。FE側は、これら2つのイベントに対して、ほぼ同じ内容のハンドラを個別に実装する必要がありました。このコードの重複は、ルームからロビーに戻る際など、他の場面でも同様に発生していました。

### **原因分析：フロントエンドの視点に立った考察**

問題の根本原因を特定するため、私はバックエンドの視点だけでなく、フロントエンドのコードを読み解くことから始めました。FEのコードを学習する中で、Reactの`useEffect()`フックの動作に着目しました。`useEffect`内のコールバック関数は、ページのコンポーネントがマウント（表示）またはアンマウント（非表示）される際に実行されます。

ここから、FE側が本当に求めているのは**「ページが表示されたタイミングで、そのページのレンダリングに必要なデータを一度だけ取得したい」**ということだと理解しました。

この気付きから、**「アクション（入退室など）」と「ページのデータ取得」の責務を分離する**という解決策に至りました。

### **解決策：データ取得イベントの導入**

具体的な解決策として、各ページのレンダリングに必要なデータを提供するだけの、目的が明確なイベントを新たに作成しました。

* `room_info`: ルームページのレンダリングに必要な情報（ルーム名、参加者リストなど）を返す。
* `lobby_info`: ロビーページのレンダリングに必要な情報（ルームリストなど）を返す。

そして、`create_room`や`enter_room`といった既存のアクションイベントからは、データ送信ロジックを完全に削除しました。

この設計変更により、以下のような改善がもたらされました。
* **FE側**は、各ページの`useEffect`内で対応するデータ取得イベントを呼び出すだけで済み、**コードの重複が解消**されます。
* **BE側**も、各アクションの責務が「状態を変更すること」だけに限定され、コードが簡潔になることで**保守性が向上**します。

▼ **変更後のコード：責務を分離したイベントハンドラ**
```javascript
// rooms.gateway.ts

  // O: ページ情報取得のための専用イベント
  @SubscribeMessage('room_info')
  roomInfo(@MessageBody() data) {
    const roomInfo = this.roomsService.roomInfo(data.roomId);
    return roomInfo;
  }

  @SubscribeMessage('create_room')
  createRoom(@ConnectedSocket() client: Socket, @MessageBody() data) {
    // ...ルーム作成ロジック...
    const roomInfo = this.roomsService.createRoom(client, data.roomName, data.capacity);
    
    // O: データ送信は行わず、成功ステータスと基本的な情報のみを返す
    client.emit('create_room', {
      status: 'success',
      ...roomInfo,
    });
  }

  @SubscribeMessage('enter_room')
  enterRoom(@ConnectedSocket() client: Socket, @MessageBody() data) {
    // ...入室ロジック...
    this.roomsService.enterRoom(client, data.roomId);
    
    // O: こちらもデータ送信は行わない。データ取得はFEが'room_info'をコールして行う。
  }
```

### **結果**

このリファクタリングの結果、`create_room`や`enter_room`といった複数のイベントフローの最終的な到達点であるルームページのレンダリングが、`room_info`という単一のイベントで処理できるようになりました。

さらに、ロビーからの退室ロジックなども自然に分離可能になりました。FEはページのアンマウント時に退室イベントを呼び出すだけで済み、BE側のロジックもシンプルになります。このように、FEとBE間の関心事を明確に分離することで、よりクリーンで拡張性の高いアーキテクチャを実現することができました。

---
*本稿は、筆者が作成した[韓国語の原文](https://github.com/boostcampwm2023/web06-CodeClash/wiki/%ED%8E%98%EC%9D%B4%EC%A7%80-%EB%A7%88%EC%9A%B4%ED%8A%B8,-%EC%96%B8%EB%A7%88%EC%9A%B4%ED%8A%B8%EC%97%90-%EB%8C%80%ED%95%9C-%EC%9D%B4%EB%B2%A4%ED%8A%B8-%EB%B6%84%EB%A6%AC%ED%95%98%EA%B8%B0)を、日本語で翻訳・再構成したものです。*