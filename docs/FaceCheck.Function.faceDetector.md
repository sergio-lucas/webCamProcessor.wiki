[webCamProcessor](../wiki/Home) / [FaceCheck](../wiki/FaceCheck) / faceDetector

# Function: faceDetector()

> **faceDetector**(`config`): (`canvas`) => `object`

## Parameters

| Parameter | Type | Default value |
| :------ | :------ | :------ |
| `config` | `any` | `defaultConfig` |

## Returns

`Function`

### Parameters

| Parameter | Type |
| :------ | :------ |
| `canvas` | `HTMLCanvasElement` |

### Returns

`object`

| Member | Type |
| :------ | :------ |
| `forceStop` | () => `void` |
| `onDetect` | (`cb`) => () => `void` |
| `onError` | (`cb`) => () => `void` |
| `onLoad` | (`cb`) => () => `void` |
| `setInitialFacePosition` | () => `void` |
| `startDetecting` | () => `void` |
| `stop` | () => `void` |
| `stopDetecting` | () => `void` |
| `takeSnapshotFromStream` | () => `string` |

## Source

[FaceCheck.ts:8](https://github.com/sergio-lucas/webCamProcessor/blob/4003851f1f1c952c8e8329c24d64654619eb4d7d/src/library/FaceCheck.ts#L8)
