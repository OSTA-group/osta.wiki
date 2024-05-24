[osta](../wiki/modules) / [services/TripService](../wiki/services.TripService) / removeLandmarkFromTrip

# Function: removeLandmarkFromTrip()

> **removeLandmarkFromTrip**(`landmark`): `Promise`\<`void`\>

Removes a landmark from the trip, updates storage, and sets the landmark's status to not in trip.

## Parameters

• **landmark**: [`Landmark`](../wiki/types#landmark)

The landmark to remove from the trip.

## Returns

`Promise`\<`void`\>

A promise that resolves when the landmark is removed from the trip.

## Source

[services/TripService.d.ts:26](https://github.com/BauwenDR/osta/blob/40e018431d9e715e2c4037cd1e2326d33f485c3d/src/services/TripService.d.ts#L26)
