[osta](../wiki/modules) / [repository/LandmarkRepository](../wiki/repository.LandmarkRepository) / saveLandmark

# Function: saveLandmark()

> **saveLandmark**(`landmark`): `Promise`\<`void`\>

Adds a landmark to the database. Before adding the landmark it will calculate and set its ID.

## Parameters

• **landmark**: [`Landmark`](../wiki/types#landmark)

The landmark object to be added.

## Returns

`Promise`\<`void`\>

A Promise that resolves when the operation is completed.

## Source

[repository/LandmarkRepository.d.ts:13](https://github.com/BauwenDR/osta/blob/40e018431d9e715e2c4037cd1e2326d33f485c3d/src/repository/LandmarkRepository.d.ts#L13)
