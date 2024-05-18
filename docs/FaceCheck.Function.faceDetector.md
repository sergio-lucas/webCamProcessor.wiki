[github-wiki-example](../wiki/Home) / [FaceCheck](../wiki/FaceCheck) / faceDetector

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

[FaceCheck.ts:8](https://github.com/sergio-lucas/webCamProcessor/blob/5a95a8a620acfdd29c8b0e7cb54e8cc10ad5d2ba/src/library/FaceCheck.ts#L8)
