[osta](../wiki/modules) / [services/TripService](../wiki/services.TripService) / removeLandmarkFromTrip

# Function: removeLandmarkFromTrip()

> **removeLandmarkFromTrip**(`landmark`): `Promise`\<`void`\>

Removes a landmark from the trip, updates storage, and sets the landmark's status to not in trip.

## Parameters

• **landmark**: [`Landmark`](../wiki/types.Type.Landmark)

The landmark to remove from the trip.

## Returns

`Promise`\<`void`\>

A promise that resolves when the landmark is removed from the trip.

## Source

[services/TripService.d.ts:26](https://github.com/BauwenDR/osta/blob/49f4a2ee793b6f4a548981791ab98d18b3c758fe/src/services/TripService.d.ts#L26)
