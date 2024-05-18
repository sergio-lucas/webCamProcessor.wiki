[github-wiki-example](../wiki/Home) / [EventEmitter](../wiki/EventEmitter) / EventEmitter

# Class: EventEmitter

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

[EventEmitter.ts:51](https://github.com/sergio-lucas/webCamProcessor/blob/a9c7104886a0e77a623dd559fe9f6a78c3dafa38/src/library/EventEmitter.ts#L51)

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

[EventEmitter.ts:41](https://github.com/sergio-lucas/webCamProcessor/blob/a9c7104886a0e77a623dd559fe9f6a78c3dafa38/src/library/EventEmitter.ts#L41)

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

[EventEmitter.ts:27](https://github.com/sergio-lucas/webCamProcessor/blob/a9c7104886a0e77a623dd559fe9f6a78c3dafa38/src/library/EventEmitter.ts#L27)
