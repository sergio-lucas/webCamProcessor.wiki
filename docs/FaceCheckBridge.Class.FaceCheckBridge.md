[webCamProcessor](../wiki/Home) / [FaceCheckBridge](../wiki/FaceCheckBridge) / FaceCheckBridge

# Class: FaceCheckBridge

EventEmitter class

## Export

EventEmitter

## Implements

## Example

```ts
const emitter = new EventEmitter();
emitter.on('event', (payload) => console.log(payload));
emitter.emit('event', 'Hello, world!');
```

## Extends

- [`EventEmitter`](../wiki/EventEmitter.Class.EventEmitter)

## Constructors

### new FaceCheckBridge()

> **new FaceCheckBridge**(`url`): [`FaceCheckBridge`](../wiki/FaceCheckBridge.Class.FaceCheckBridge)

#### Parameters

| Parameter | Type |
| :------ | :------ |
| `url` | `string` \| `URL` |

#### Returns

[`FaceCheckBridge`](../wiki/FaceCheckBridge.Class.FaceCheckBridge)

#### Inherited from

[`EventEmitter`](../wiki/EventEmitter.Class.EventEmitter).[`constructor`](../wiki/EventEmitter.Class.EventEmitter#constructors)

#### Source

[FaceCheckBridge.ts:16](https://github.com/sergio-lucas/webCamProcessor/blob/4003851f1f1c952c8e8329c24d64654619eb4d7d/src/library/FaceCheckBridge.ts#L16)

## Properties

| Property | Type |
| :------ | :------ |
| `instance` | [`FaceCheckBridge`](../wiki/FaceCheckBridge.Class.FaceCheckBridge) |
| `url` | `string` \| `URL` |
| `worker` | `Worker` |

## Methods

### destroy()

> **destroy**(): `void`

#### Returns

`void`

#### Source

[FaceCheckBridge.ts:58](https://github.com/sergio-lucas/webCamProcessor/blob/4003851f1f1c952c8e8329c24d64654619eb4d7d/src/library/FaceCheckBridge.ts#L58)

***

### emit()

> `protected` **emit**(`event`, `payload`?): `void`

#### Parameters

| Parameter | Type |
| :------ | :------ |
| `event` | `string` |
| `payload`? | `EmitterPayload` |

#### Returns

`void`

#### Inherited from

[`EventEmitter`](../wiki/EventEmitter.Class.EventEmitter).[`emit`](../wiki/EventEmitter.Class.EventEmitter#emit)

#### Source

[EventEmitter.ts:66](https://github.com/sergio-lucas/webCamProcessor/blob/4003851f1f1c952c8e8329c24d64654619eb4d7d/src/library/EventEmitter.ts#L66)

***

### init()

> `private` **init**(): `void`

#### Returns

`void`

#### Source

[FaceCheckBridge.ts:25](https://github.com/sergio-lucas/webCamProcessor/blob/4003851f1f1c952c8e8329c24d64654619eb4d7d/src/library/FaceCheckBridge.ts#L25)

***

### off()

> **off**(`event`, `callback`): `void`

Remove event listener. Remove callback from array

#### Parameters

| Parameter | Type | Description |
| :------ | :------ | :------ |
| `event` | `string` |  |
| `callback` | `EmitterPayload` |  |

#### Returns

`void`

#### Inherited from

[`EventEmitter`](../wiki/EventEmitter.Class.EventEmitter).[`off`](../wiki/EventEmitter.Class.EventEmitter#off)

#### Memberof

EventEmitter

#### Source

[EventEmitter.ts:56](https://github.com/sergio-lucas/webCamProcessor/blob/4003851f1f1c952c8e8329c24d64654619eb4d7d/src/library/EventEmitter.ts#L56)

***

### on()

> **on**\<`U`\>(`event`, `callback`): `void`

Add event listener. Push it to the events array and invoke by calling emit

#### Type parameters

| Type parameter |
| :------ |
| `U` *extends* keyof [`IFaceCheckEvents`](../wiki/interfaces.Interface.IFaceCheckEvents) |

#### Parameters

| Parameter | Type | Description |
| :------ | :------ | :------ |
| `event` | `U` |  |
| `callback` | [`IFaceCheckEvents`](../wiki/interfaces.Interface.IFaceCheckEvents)\[`U`\] |  |

#### Returns

`void`

#### Inherited from

[`EventEmitter`](../wiki/EventEmitter.Class.EventEmitter).[`on`](../wiki/EventEmitter.Class.EventEmitter#on)

#### Memberof

EventEmitter

#### Source

[FaceCheckBridge.ts:5](https://github.com/sergio-lucas/webCamProcessor/blob/4003851f1f1c952c8e8329c24d64654619eb4d7d/src/library/FaceCheckBridge.ts#L5)

***

### onError()

> **onError**(`ev`): `void`

#### Parameters

| Parameter | Type |
| :------ | :------ |
| `ev` | `ErrorEvent` |

#### Returns

`void`

#### Source

[FaceCheckBridge.ts:37](https://github.com/sergio-lucas/webCamProcessor/blob/4003851f1f1c952c8e8329c24d64654619eb4d7d/src/library/FaceCheckBridge.ts#L37)

***

### onmessageReceive()

> **onmessageReceive**(`ev`): `void`

#### Parameters

| Parameter | Type |
| :------ | :------ |
| `ev` | `MessageEvent`\<[`BridgeReceivedMessage`](../wiki/interfaces.Interface.BridgeReceivedMessage)\> |

#### Returns

`void`

#### Source

[FaceCheckBridge.ts:32](https://github.com/sergio-lucas/webCamProcessor/blob/4003851f1f1c952c8e8329c24d64654619eb4d7d/src/library/FaceCheckBridge.ts#L32)

***

### postMessage()

> **postMessage**(`message`, `transferableObject`?): `void`

#### Parameters

| Parameter | Type |
| :------ | :------ |
| `message` | [`BridgePostMessage`](../wiki/interfaces.Interface.BridgePostMessage) |
| `transferableObject`? | `Transferable`[] |

#### Returns

`void`

#### Source

[FaceCheckBridge.ts:41](https://github.com/sergio-lucas/webCamProcessor/blob/4003851f1f1c952c8e8329c24d64654619eb4d7d/src/library/FaceCheckBridge.ts#L41)

***

### preloadFaceCheck()

> **preloadFaceCheck**(`data`): `void`

#### Parameters

| Parameter | Type |
| :------ | :------ |
| `data` | `any` |

#### Returns

`void`

#### Source

[FaceCheckBridge.ts:45](https://github.com/sergio-lucas/webCamProcessor/blob/4003851f1f1c952c8e8329c24d64654619eb4d7d/src/library/FaceCheckBridge.ts#L45)

***

### process\_frame()

> **process\_frame**(`data`, `transfer`): `void`

#### Parameters

| Parameter | Type |
| :------ | :------ |
| `data` | `object` |
| `data.originImage` | `ImageData` |
| `transfer` | `Transferable`[] |

#### Returns

`void`

#### Source

[FaceCheckBridge.ts:50](https://github.com/sergio-lucas/webCamProcessor/blob/4003851f1f1c952c8e8329c24d64654619eb4d7d/src/library/FaceCheckBridge.ts#L50)

***

### resetAnchor()

> **resetAnchor**(): `void`

#### Returns

`void`

#### Source

[FaceCheckBridge.ts:54](https://github.com/sergio-lucas/webCamProcessor/blob/4003851f1f1c952c8e8329c24d64654619eb4d7d/src/library/FaceCheckBridge.ts#L54)
