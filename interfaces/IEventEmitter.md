---
id: "IEventEmitter"
title: "Interface: IEventEmitter"
sidebar_label: "IEventEmitter"
sidebar_position: 0
custom_edit_url: null
---

## Implemented by

- [`EventEmitter`](../classes/EventEmitter.md)

## Properties

### off

• **off**: (`event`: `string`, `callback`: `EmitterPayload`) => `void`

#### Type declaration

▸ (`event`, `callback`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `string` |
| `callback` | `EmitterPayload` |

##### Returns

`void`

#### Defined in

[EventEmitter.ts:5](https://github.com/sergio-lucas/webCamProcessor/blob/57d27e6/src/library/EventEmitter.ts#L5)

___

### on

• **on**: (`event`: `string`, `callback`: `EmitterPayload`) => `void`

#### Type declaration

▸ (`event`, `callback`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `string` |
| `callback` | `EmitterPayload` |

##### Returns

`void`

#### Defined in

[EventEmitter.ts:4](https://github.com/sergio-lucas/webCamProcessor/blob/57d27e6/src/library/EventEmitter.ts#L4)
