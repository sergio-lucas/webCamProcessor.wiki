[webCamProcessor](../wiki/Home) / [EventEmitter](../wiki/EventEmitter) / EventEmitter

# Class: EventEmitter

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

## Extended by

- [`FaceCheckBridge`](../wiki/FaceCheckBridge.Class.FaceCheckBridge)
- [`WebCam`](../wiki/WebCam.Class.WebCam)

## Implements

- [`IEventEmitter`](../wiki/EventEmitter.Interface.IEventEmitter)

## Constructors

### new EventEmitter()

> **new EventEmitter**(): [`EventEmitter`](../wiki/EventEmitter.Class.EventEmitter)

#### Returns

[`EventEmitter`](../wiki/EventEmitter.Class.EventEmitter)

## Properties

| Property | Modifier | Type | Default value |
| :------ | :------ | :------ | :------ |
| `events` | `private` | `Map`\<`any`, `any`\> | `...` |

## Methods

### emit()

> `protected` **emit**(`event`, `payload`?): `void`

#### Parameters

| Parameter | Type |
| :------ | :------ |
| `event` | `string` |
| `payload`? | `EmitterPayload` |

#### Returns

`void`

#### Source

[EventEmitter.ts:66](https://github.com/sergio-lucas/webCamProcessor/blob/49a722fd1c8426dcef794aa8cd1b734405171166/src/library/EventEmitter.ts#L66)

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

#### Implementation of

[`IEventEmitter`](../wiki/EventEmitter.Interface.IEventEmitter).`off`

#### Memberof

EventEmitter

#### Source

[EventEmitter.ts:56](https://github.com/sergio-lucas/webCamProcessor/blob/49a722fd1c8426dcef794aa8cd1b734405171166/src/library/EventEmitter.ts#L56)

***

### on()

> **on**(`event`, `callback`): `void`

Add event listener. Push it to the events array and invoke by calling emit

#### Parameters

| Parameter | Type | Description |
| :------ | :------ | :------ |
| `event` | `string` |  |
| `callback` | `EmitterPayload` |  |

#### Returns

`void`

#### Implementation of

[`IEventEmitter`](../wiki/EventEmitter.Interface.IEventEmitter).`on`

#### Memberof

EventEmitter

#### Source

[EventEmitter.ts:42](https://github.com/sergio-lucas/webCamProcessor/blob/49a722fd1c8426dcef794aa8cd1b734405171166/src/library/EventEmitter.ts#L42)
