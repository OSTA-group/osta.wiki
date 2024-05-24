[osta](../wiki/modules) / [services/LandmarkService](../wiki/services.LandmarkService) / downloadLandmarksForNewArea

# Function: downloadLandmarksForNewArea()

> **downloadLandmarksForNewArea**(`areaName`, `boundingBox`, `setSourceName`): `Promise`\<`void`\>

Downloads landmarks for a new area by calling all extensions that have been configured.

## Parameters

• **areaName**: `string`

The name of the area.

• **boundingBox**: [`BoundingBox`](../wiki/types.Type.BoundingBox)

The bounding box for the area.

• **setSourceName**

A callback method for keeping track of the extension that is currently being executed.

## Returns

`Promise`\<`void`\>

A promise that resolves when the landmarks are downloaded and saved.

## Source

[services/LandmarkService.d.ts:15](https://github.com/BauwenDR/osta/blob/49f4a2ee793b6f4a548981791ab98d18b3c758fe/src/services/LandmarkService.d.ts#L15)
