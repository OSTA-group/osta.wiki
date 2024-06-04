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

[repository/LandmarkRepository.d.ts:13](https://github.com/BauwenDR/osta/blob/7ca375fb330095e9ba48a042ef26a3a161791fa2/src/repository/LandmarkRepository.d.ts#L13)
