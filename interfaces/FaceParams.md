---
id: "FaceParams"
title: "Interface: FaceParams"
sidebar_label: "FaceParams"
sidebar_position: 0
custom_edit_url: null
---

Represents parameters for processing a face.

## Properties

### dt

• **dt**: `number`

The timestamp of the face data.

#### Defined in

[interfaces/index.ts:60](https://github.com/sergio-lucas/webCamProcessor/blob/57d27e6/src/library/interfaces/index.ts#L60)

___

### face

• **face**: `Object`

Details about the face.

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `crH` | `number` | The cropping height for the face. |
| `crW` | `number` | The cropping width for the face. |
| `crX` | `number` | The cropping X coordinate for the face. |
| `crY` | `number` | The cropping Y coordinate for the face. |
| `dH` | `any` | The destination height for rendering the face. |
| `dW` | `any` | The destination width for rendering the face. |
| `dX` | `number` | The destination X coordinate for rendering the face. |
| `dY` | `number` | The destination Y coordinate for rendering the face. |
| `sH` | `number` | The source height of the face image. |
| `sW` | `number` | The source width of the face image. |

#### Defined in

[interfaces/index.ts:36](https://github.com/sergio-lucas/webCamProcessor/blob/57d27e6/src/library/interfaces/index.ts#L36)

___

### face\_image

• **face\_image**: `any`

The face image data.

#### Defined in

[interfaces/index.ts:31](https://github.com/sergio-lucas/webCamProcessor/blob/57d27e6/src/library/interfaces/index.ts#L31)
