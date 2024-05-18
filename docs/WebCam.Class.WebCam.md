[github-wiki-example](../wiki/Home) / [WebCam](../wiki/WebCam) / WebCam

# Class: WebCam

EventEmitter class

## Export

EventEmitter

## Implements

## Extends

- [`EventEmitter`](../wiki/EventEmitter.Class.EventEmitter)

## Constructors

### new WebCam()

> **new WebCam**(`canvasElement`): [`WebCam`](../wiki/WebCam.Class.WebCam)

#### Parameters

| Parameter | Type |
| :------ | :------ |
| `canvasElement` | `HTMLCanvasElement` |

#### Returns

[`WebCam`](../wiki/WebCam.Class.WebCam)

#### Inherited from

[`EventEmitter`](../wiki/EventEmitter.Class.EventEmitter).[`constructor`](../wiki/EventEmitter.Class.EventEmitter#constructors)

#### Source

[WebCam.ts:32](https://github.com/sergio-lucas/webCamProcessor/blob/ca1097a0140fae08687c8baf95e072cccc3b3837/src/library/WebCam.ts#L32)

## Properties

| Property | Modifier | Type | Default value | Description |
| :------ | :------ | :------ | :------ | :------ |
| `canvasElement` | `public` | `HTMLCanvasElement` | `undefined` | - |
| `ctx` | `public` | `CanvasRenderingContext2D` | `undefined` | WebCam context |
| `state` | `private` | `State` | `State.Stop` | My diary. |
| `stream` | `public` | `MediaStream` | `undefined` | - |
| `video` | `public` | `any` | `undefined` | - |

## Accessors

### isStreamActive

> `get` **isStreamActive**(): `boolean`

#### Returns

`boolean`

#### Source

[WebCam.ts:75](https://github.com/sergio-lucas/webCamProcessor/blob/ca1097a0140fae08687c8baf95e072cccc3b3837/src/library/WebCam.ts#L75)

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

#### Inherited from

[`EventEmitter`](../wiki/EventEmitter.Class.EventEmitter).[`emit`](../wiki/EventEmitter.Class.EventEmitter#emit)

#### Source

[EventEmitter.ts:58](https://github.com/sergio-lucas/webCamProcessor/blob/ca1097a0140fae08687c8baf95e072cccc3b3837/src/library/EventEmitter.ts#L58)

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

[EventEmitter.ts:48](https://github.com/sergio-lucas/webCamProcessor/blob/ca1097a0140fae08687c8baf95e072cccc3b3837/src/library/EventEmitter.ts#L48)

***

### on()

> **on**\<`U`\>(`event`, `callback`): `void`

Add event listener. Push it to the events array and invoke by calling emit

#### Type parameters

| Type parameter |
| :------ |
| `U` *extends* keyof [`IWebCamEvents`](../wiki/IWebCamEvents.Interface.IWebCamEvents) |

#### Parameters

| Parameter | Type | Description |
| :------ | :------ | :------ |
| `event` | `U` |  |
| `callback` | [`IWebCamEvents`](../wiki/IWebCamEvents.Interface.IWebCamEvents)\[`U`\] |  |

#### Returns

`void`

#### Inherited from

[`EventEmitter`](../wiki/EventEmitter.Class.EventEmitter).[`on`](../wiki/EventEmitter.Class.EventEmitter#on)

#### Memberof

EventEmitter

#### Source

[WebCam.ts:6](https://github.com/sergio-lucas/webCamProcessor/blob/ca1097a0140fae08687c8baf95e072cccc3b3837/src/library/WebCam.ts#L6)

***

### onCameraReady()

> `private` **onCameraReady**(): `void`

#### Returns

`void`

#### Source

[WebCam.ts:45](https://github.com/sergio-lucas/webCamProcessor/blob/ca1097a0140fae08687c8baf95e072cccc3b3837/src/library/WebCam.ts#L45)

***

### onFailStream()

> **onFailStream**(`error`): `void`

#### Parameters

| Parameter | Type |
| :------ | :------ |
| `error` | `any` |

#### Returns

`void`

#### Source

[WebCam.ts:65](https://github.com/sergio-lucas/webCamProcessor/blob/ca1097a0140fae08687c8baf95e072cccc3b3837/src/library/WebCam.ts#L65)

***

### onRenderFrame()

> **onRenderFrame**(`context`): `void`

Call this action on each frame request

#### Parameters

| Parameter | Type |
| :------ | :------ |
| `context` | `CanvasRenderingContext2D` |

#### Returns

`void`

#### Memberof

WebCam

#### Source

[WebCam.ts:113](https://github.com/sergio-lucas/webCamProcessor/blob/ca1097a0140fae08687c8baf95e072cccc3b3837/src/library/WebCam.ts#L113)

***

### onStopStream()

> **onStopStream**(): `void`

#### Returns

`void`

#### Source

[WebCam.ts:70](https://github.com/sergio-lucas/webCamProcessor/blob/ca1097a0140fae08687c8baf95e072cccc3b3837/src/library/WebCam.ts#L70)

***

### onstartStream()

> **onstartStream**(`stream`): `void`

#### Parameters

| Parameter | Type |
| :------ | :------ |
| `stream` | `MediaStream` |

#### Returns

`void`

#### Source

[WebCam.ts:60](https://github.com/sergio-lucas/webCamProcessor/blob/ca1097a0140fae08687c8baf95e072cccc3b3837/src/library/WebCam.ts#L60)

***

### renderFrame()

> **renderFrame**(): `string`

#### Returns

`string`

#### Source

[WebCam.ts:52](https://github.com/sergio-lucas/webCamProcessor/blob/ca1097a0140fae08687c8baf95e072cccc3b3837/src/library/WebCam.ts#L52)

***

### requestAccess()

> **requestAccess**(): `Promise`\<`MediaStream`\>

Request camera stream

#### Returns

`Promise`\<`MediaStream`\>

#### Memberof

WebCam

#### Source

[WebCam.ts:84](https://github.com/sergio-lucas/webCamProcessor/blob/ca1097a0140fae08687c8baf95e072cccc3b3837/src/library/WebCam.ts#L84)

***

### stopStream()

> **stopStream**(): `void`

Stop camera streaming

#### Returns

`void`

#### Memberof

WebCam

#### Source

[WebCam.ts:98](https://github.com/sergio-lucas/webCamProcessor/blob/ca1097a0140fae08687c8baf95e072cccc3b3837/src/library/WebCam.ts#L98)
