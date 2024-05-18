---
id: "index"
title: "WeCam"
sidebar_label: "Overview"
sidebar_position: 0.5
custom_edit_url: null
---

## Enumerations

- [BridgePostMessageTypes](enums/BridgePostMessageTypes.md)
- [EventType](enums/EventType.md)

## Classes

- [EventEmitter](classes/EventEmitter.md)
- [FaceCheckBridge](classes/FaceCheckBridge.md)
- [WebCam](classes/WebCam.md)

## Interfaces

- [BridgePostMessage](interfaces/BridgePostMessage.md)
- [BridgeReceivedMessage](interfaces/BridgeReceivedMessage.md)
- [FaceParams](interfaces/FaceParams.md)
- [IEventEmitter](interfaces/IEventEmitter.md)
- [IFaceCheckEvents](interfaces/IFaceCheckEvents.md)
- [IWebCamEvents](interfaces/IWebCamEvents.md)

## Type Aliases

### BridgeReceivedMessageTypes

Ƭ **BridgeReceivedMessageTypes**: ``"load"`` \| ``"failed"`` \| ``"detect"`` \| ``"error"``

#### Defined in

[interfaces/index.ts:7](https://github.com/sergio-lucas/webCamProcessor/blob/57d27e6/src/library/interfaces/index.ts#L7)

## Functions

### faceDetector

▸ **faceDetector**(`config?`): (`canvas`: `HTMLCanvasElement`) => { `forceStop`: () => `void` ; `onDetect`: (`cb`: `any`) => () => `void` ; `onError`: (`cb`: `any`) => () => `void` ; `onLoad`: (`cb`: `any`) => () => `void` ; `setInitialFacePosition`: () => `void` ; `startDetecting`: () => `void` ; `stop`: () => `void` ; `stopDetecting`: () => `void` ; `takeSnapshotFromStream`: () => `string`  }

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `config` | `any` | `defaultConfig` |

#### Returns

`fn`

▸ (`canvas`): `Object`

##### Parameters

| Name | Type |
| :------ | :------ |
| `canvas` | `HTMLCanvasElement` |

##### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `forceStop` | () => `void` |
| `onDetect` | (`cb`: `any`) => () => `void` |
| `onError` | (`cb`: `any`) => () => `void` |
| `onLoad` | (`cb`: `any`) => () => `void` |
| `setInitialFacePosition` | () => `void` |
| `startDetecting` | () => `void` |
| `stop` | () => `void` |
| `stopDetecting` | () => `void` |
| `takeSnapshotFromStream` | () => `string` |

#### Defined in

[FaceCheck.ts:8](https://github.com/sergio-lucas/webCamProcessor/blob/57d27e6/src/library/FaceCheck.ts#L8)
