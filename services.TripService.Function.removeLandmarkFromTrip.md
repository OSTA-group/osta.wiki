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

[services/TripService.d.ts:26](https://github.com/BauwenDR/osta/blob/70335d4274a7f46e9fbefe35b0f1028eba45ee98/src/services/TripService.d.ts#L26)
