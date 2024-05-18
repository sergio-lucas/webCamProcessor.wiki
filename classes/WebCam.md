---
id: "WebCam"
title: "Class: WebCam"
sidebar_label: "WebCam"
sidebar_position: 0
custom_edit_url: null
---

## Hierarchy

- [`EventEmitter`](EventEmitter.md)

  ↳ **`WebCam`**

## Constructors

### constructor

• **new WebCam**(`canvasElement`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `canvasElement` | `HTMLCanvasElement` |

#### Inherited from

[EventEmitter](EventEmitter.md).[constructor](EventEmitter.md#constructor)

#### Defined in

[WebCam.ts:32](https://github.com/sergio-lucas/webCamProcessor/blob/57d27e6/src/library/WebCam.ts#L32)

## Properties

### canvasElement

• **canvasElement**: `HTMLCanvasElement`

#### Defined in

[WebCam.ts:25](https://github.com/sergio-lucas/webCamProcessor/blob/57d27e6/src/library/WebCam.ts#L25)

___

### ctx

• **ctx**: `CanvasRenderingContext2D`

WebCam context

#### Defined in

[WebCam.ts:28](https://github.com/sergio-lucas/webCamProcessor/blob/57d27e6/src/library/WebCam.ts#L28)

___

### stream

• **stream**: `MediaStream`

#### Defined in

[WebCam.ts:23](https://github.com/sergio-lucas/webCamProcessor/blob/57d27e6/src/library/WebCam.ts#L23)

___

### video

• **video**: `any`

#### Defined in

[WebCam.ts:30](https://github.com/sergio-lucas/webCamProcessor/blob/57d27e6/src/library/WebCam.ts#L30)

## Accessors

### isStreamActive

• `get` **isStreamActive**(): `boolean`

#### Returns

`boolean`

#### Defined in

[WebCam.ts:75](https://github.com/sergio-lucas/webCamProcessor/blob/57d27e6/src/library/WebCam.ts#L75)

## Methods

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
| `U` | extends keyof [`IWebCamEvents`](../interfaces/IWebCamEvents.md) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `U` |
| `callback` | [`IWebCamEvents`](../interfaces/IWebCamEvents.md)[`U`] |

#### Returns

`void`

#### Inherited from

[EventEmitter](EventEmitter.md).[on](EventEmitter.md#on)

#### Defined in

[WebCam.ts:6](https://github.com/sergio-lucas/webCamProcessor/blob/57d27e6/src/library/WebCam.ts#L6)

___

### onFailStream

▸ **onFailStream**(`error`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `error` | `any` |

#### Returns

`void`

#### Defined in

[WebCam.ts:65](https://github.com/sergio-lucas/webCamProcessor/blob/57d27e6/src/library/WebCam.ts#L65)

___

### onRenderFrame

▸ **onRenderFrame**(`context`): `void`

Call this action on each frame request

**`Memberof`**

WebCam

#### Parameters

| Name | Type |
| :------ | :------ |
| `context` | `CanvasRenderingContext2D` |

#### Returns

`void`

#### Defined in

[WebCam.ts:113](https://github.com/sergio-lucas/webCamProcessor/blob/57d27e6/src/library/WebCam.ts#L113)

___

### onStopStream

▸ **onStopStream**(): `void`

#### Returns

`void`

#### Defined in

[WebCam.ts:70](https://github.com/sergio-lucas/webCamProcessor/blob/57d27e6/src/library/WebCam.ts#L70)

___

### onstartStream

▸ **onstartStream**(`stream`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `stream` | `MediaStream` |

#### Returns

`void`

#### Defined in

[WebCam.ts:60](https://github.com/sergio-lucas/webCamProcessor/blob/57d27e6/src/library/WebCam.ts#L60)

___

### renderFrame

▸ **renderFrame**(): `string`

#### Returns

`string`

#### Defined in

[WebCam.ts:52](https://github.com/sergio-lucas/webCamProcessor/blob/57d27e6/src/library/WebCam.ts#L52)

___

### requestAccess

▸ **requestAccess**(): `Promise`<`MediaStream`\>

Request camera stream

**`Memberof`**

WebCam

#### Returns

`Promise`<`MediaStream`\>

#### Defined in

[WebCam.ts:84](https://github.com/sergio-lucas/webCamProcessor/blob/57d27e6/src/library/WebCam.ts#L84)

___

### stopStream

▸ **stopStream**(): `void`

Stop camera streaming

**`Memberof`**

WebCam

#### Returns

`void`

#### Defined in

[WebCam.ts:98](https://github.com/sergio-lucas/webCamProcessor/blob/57d27e6/src/library/WebCam.ts#L98)
