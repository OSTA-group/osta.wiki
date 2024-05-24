[osta](../wiki/modules) / [services/TripService](../wiki/services.TripService) / setNextLandmarkInTrip

# Function: setNextLandmarkInTrip()

> **setNextLandmarkInTrip**(): `Promise`\<`void`\>

Moves to the next landmark in the trip and updates the trip information in storage.
If the next landmark exists in the trip, it updates the trip with the next landmark.
If the next landmark does not exist, it marks the trip as completed.

## Returns

`Promise`\<`void`\>

A promise that resolves when the next landmark is shown or the trip is completed.

## Source

[services/TripService.d.ts:54](https://github.com/BauwenDR/osta/blob/40e018431d9e715e2c4037cd1e2326d33f485c3d/src/services/TripService.d.ts#L54)
