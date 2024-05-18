---
id: "EventEmitter"
title: "Class: EventEmitter"
sidebar_label: "EventEmitter"
sidebar_position: 0
custom_edit_url: null
---

## Hierarchy

- **`EventEmitter`**

  ↳ [`WebCam`](WebCam.md)

  ↳ [`FaceCheckBridge`](FaceCheckBridge.md)

## Implements

- [`IEventEmitter`](../interfaces/IEventEmitter.md)

## Constructors

### constructor

• **new EventEmitter**()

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

#### Implementation of

IEventEmitter.off

#### Defined in

[EventEmitter.ts:33](https://github.com/sergio-lucas/webCamProcessor/blob/57d27e6/src/library/EventEmitter.ts#L33)

___

### on

▸ **on**(`event`, `callback`): `void`

Add event listener. Push it to the events array and invoke by calling emit

**`Memberof`**

EventEmitter

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `string` |
| `callback` | `EmitterPayload` |

#### Returns

`void`

#### Implementation of

IEventEmitter.on

#### Defined in

[EventEmitter.ts:19](https://github.com/sergio-lucas/webCamProcessor/blob/57d27e6/src/library/EventEmitter.ts#L19)
