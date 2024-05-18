---
id: "FaceCheckBridge"
title: "Class: FaceCheckBridge"
sidebar_label: "FaceCheckBridge"
sidebar_position: 0
custom_edit_url: null
---

## Hierarchy

- [`EventEmitter`](EventEmitter.md)

  ↳ **`FaceCheckBridge`**

## Constructors

### constructor

• **new FaceCheckBridge**(`url`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `url` | `string` \| `URL` |

#### Inherited from

[EventEmitter](EventEmitter.md).[constructor](EventEmitter.md#constructor)

#### Defined in

[FaceCheckBridge.ts:16](https://github.com/sergio-lucas/webCamProcessor/blob/57d27e6/src/library/FaceCheckBridge.ts#L16)

## Properties

### instance

• **instance**: [`FaceCheckBridge`](FaceCheckBridge.md)

#### Defined in

[FaceCheckBridge.ts:14](https://github.com/sergio-lucas/webCamProcessor/blob/57d27e6/src/library/FaceCheckBridge.ts#L14)

___

### url

• **url**: `string` \| `URL`

#### Defined in

[FaceCheckBridge.ts:11](https://github.com/sergio-lucas/webCamProcessor/blob/57d27e6/src/library/FaceCheckBridge.ts#L11)

___

### worker

• **worker**: `Worker`

#### Defined in

[FaceCheckBridge.ts:9](https://github.com/sergio-lucas/webCamProcessor/blob/57d27e6/src/library/FaceCheckBridge.ts#L9)

## Methods

### destroy

▸ **destroy**(): `void`

#### Returns

`void`

#### Defined in

[FaceCheckBridge.ts:58](https://github.com/sergio-lucas/webCamProcessor/blob/57d27e6/src/library/FaceCheckBridge.ts#L58)

___

### off

▸ **off**(`event`, `callback`): `void`

Remove event listener. Remove callback from array

**`Memberof`**

EventEmitter

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `string` |
| `callback` | `EmitterPayload` |

#### Returns

`void`

#### Inherited from

[EventEmitter](EventEmitter.md).[off](EventEmitter.md#off)

#### Defined in

[EventEmitter.ts:33](https://github.com/sergio-lucas/webCamProcessor/blob/57d27e6/src/library/EventEmitter.ts#L33)

___

### on

▸ **on**<`U`\>(`event`, `callback`): `void`

Add event listener. Push it to the events array and invoke by calling emit

**`Memberof`**

EventEmitter

#### Type parameters

| Name | Type |
| :------ | :------ |
| `U` | extends keyof [`IFaceCheckEvents`](../interfaces/IFaceCheckEvents.md) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `U` |
| `callback` | [`IFaceCheckEvents`](../interfaces/IFaceCheckEvents.md)[`U`] |

#### Returns

`void`

#### Inherited from

[EventEmitter](EventEmitter.md).[on](EventEmitter.md#on)

#### Defined in

[FaceCheckBridge.ts:5](https://github.com/sergio-lucas/webCamProcessor/blob/57d27e6/src/library/FaceCheckBridge.ts#L5)

___

### onError

▸ **onError**(`ev`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `ev` | `ErrorEvent` |

#### Returns

`void`

#### Defined in

[FaceCheckBridge.ts:37](https://github.com/sergio-lucas/webCamProcessor/blob/57d27e6/src/library/FaceCheckBridge.ts#L37)

___

### onmessageReceive

▸ **onmessageReceive**(`ev`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `ev` | `MessageEvent`<[`BridgeReceivedMessage`](../interfaces/BridgeReceivedMessage.md)\> |

#### Returns

`void`

#### Defined in

[FaceCheckBridge.ts:32](https://github.com/sergio-lucas/webCamProcessor/blob/57d27e6/src/library/FaceCheckBridge.ts#L32)

___

### postMessage

▸ **postMessage**(`message`, `transferableObject?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `message` | [`BridgePostMessage`](../interfaces/BridgePostMessage.md) |
| `transferableObject?` | `Transferable`[] |

#### Returns

`void`

#### Defined in

[FaceCheckBridge.ts:41](https://github.com/sergio-lucas/webCamProcessor/blob/57d27e6/src/library/FaceCheckBridge.ts#L41)

___

### preloadFaceCheck

▸ **preloadFaceCheck**(`data`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `any` |

#### Returns

`void`

#### Defined in

[FaceCheckBridge.ts:45](https://github.com/sergio-lucas/webCamProcessor/blob/57d27e6/src/library/FaceCheckBridge.ts#L45)

___

### process\_frame

▸ **process_frame**(`data`, `transfer`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Object` |
| `data.originImage` | `ImageData` |
| `transfer` | `Transferable`[] |

#### Returns

`void`

#### Defined in

[FaceCheckBridge.ts:50](https://github.com/sergio-lucas/webCamProcessor/blob/57d27e6/src/library/FaceCheckBridge.ts#L50)

___

### resetAnchor

▸ **resetAnchor**(): `void`

#### Returns

`void`

#### Defined in

[FaceCheckBridge.ts:54](https://github.com/sergio-lucas/webCamProcessor/blob/57d27e6/src/library/FaceCheckBridge.ts#L54)
