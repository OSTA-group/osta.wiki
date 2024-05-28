[osta](../wiki/modules) / [services/LandmarkService](../wiki/services.LandmarkService) / downloadLandmarksForNewArea

# Function: downloadLandmarksForNewArea()

> **downloadLandmarksForNewArea**(`areaName`, `boundingBox`, `setSourceName`): `Promise`\<`void`\>

Downloads landmarks for a new area by calling all extensions that have been configured.

## Parameters

• **areaName**: `string`

The name of the area.

• **boundingBox**: [`BoundingBox`](../wiki/types#boundingbox-1)

The bounding box for the area.

• **setSourceName**

A callback method for keeping track of the extension that is currently being executed.

## Returns

`Promise`\<`void`\>

A promise that resolves when the landmarks are downloaded and saved.

## Source

[services/LandmarkService.d.ts:15](https://github.com/BauwenDR/osta/blob/8292a17fa2944e4a693d0de381f514d581bd82d6/src/services/LandmarkService.d.ts#L15)
