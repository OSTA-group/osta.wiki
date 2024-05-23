[**osta**](../../../README.md) • **Docs**

***

[osta](../../../modules.md) / [services/LandmarkService](../README.md) / downloadLandmarksForNewArea

# Function: downloadLandmarksForNewArea()

> **downloadLandmarksForNewArea**(`areaName`, `boundingBox`, `setSourceName`): `Promise`\<`void`\>

Downloads landmarks for a new area by calling all extensions that have been configured.

## Parameters

• **areaName**: `string`

The name of the area.

• **boundingBox**: [`BoundingBox`](../../../types/type-aliases/BoundingBox.md)

The bounding box for the area.

• **setSourceName**

A callback method for keeping track of the extension that is currently being executed.

## Returns

`Promise`\<`void`\>

A promise that resolves when the landmarks are downloaded and saved.

## Source

services/LandmarkService.d.ts:15
