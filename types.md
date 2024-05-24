[osta](../wiki/modules) / types

# types

File containing all type declaration for the project.

## Index

### Interfaces

- [WebExtension](../wiki/types.Interface.WebExtension)

## Type Aliases

### AdapterMethodParameters

> **AdapterMethodParameters**: `object`

Represents the parameters used in adapter methods, defining either a bounding box or a bounding circle.

#### Property

extension Defines the extension that should be used.

#### Type declaration

##### boundingBox

> **boundingBox**: [`BoundingBox`](../wiki/types#boundingbox-1)

##### boundingCircle

> **boundingCircle**: [`BoundingCircle`](../wiki/types#boundingcircle-1)

##### extension

> **extension**: [`Extension`](../wiki/types#extension-1)

#### Source

[types.d.ts:182](https://github.com/BauwenDR/osta/blob/40e018431d9e715e2c4037cd1e2326d33f485c3d/src/types.d.ts#L182)

***

### Area

> **Area**: `object`

Represents a downloaded area.

#### Type declaration

##### countOfLandmarks

> **countOfLandmarks**: `number`

##### id

> **id**: `number`

##### name

> **name**: `string`

#### Source

[types.d.ts:84](https://github.com/BauwenDR/osta/blob/40e018431d9e715e2c4037cd1e2326d33f485c3d/src/types.d.ts#L84)

***

### BoundingBox

> **BoundingBox**: `object`

Represents a bounding box with top-left and bottom-right coordinates.

#### Type declaration

##### bottomRight

> **bottomRight**: [`Location`](../wiki/types#location-1)

##### topLeft

> **topLeft**: [`Location`](../wiki/types#location-1)

#### Source

[types.d.ts:171](https://github.com/BauwenDR/osta/blob/40e018431d9e715e2c4037cd1e2326d33f485c3d/src/types.d.ts#L171)

***

### BoundingCircle

> **BoundingCircle**: `object`

Represents a downloaded area.

#### Type declaration

##### center

> **center**: [`Location`](../wiki/types#location-1)

##### radius

> **radius**: `number`

#### Source

[types.d.ts:161](https://github.com/BauwenDR/osta/blob/40e018431d9e715e2c4037cd1e2326d33f485c3d/src/types.d.ts#L161)

***

### Extension

> **Extension**: `object`

Represents an extension.

#### Type declaration

##### configurationVariables

> **configurationVariables**: [`ExtensionConfigurationVariable`](../wiki/types#extensionconfigurationvariable)[] \| `undefined`

##### configured

> **configured**: `boolean`

##### id

> **id**: `number`

##### name

> **name**: `string`

##### type

> **type**: `string`

##### url

> **url**: `string`

##### variables

> **variables**: `string`[]

##### verified

> **verified**: `boolean`

##### version

> **version**: `number`

#### Source

[types.d.ts:102](https://github.com/BauwenDR/osta/blob/40e018431d9e715e2c4037cd1e2326d33f485c3d/src/types.d.ts#L102)

***

### ExtensionConfigurationVariable

> **ExtensionConfigurationVariable**: `object`

Represents a marketplace extension configuration variable.

#### Type declaration

##### name

> **name**: `string`

##### options?

> `optional` **options**: `object`[]

##### required

> **required**: `boolean`

##### title

> **title**: `string`

##### type

> **type**: `string`

#### Source

[types.d.ts:148](https://github.com/BauwenDR/osta/blob/40e018431d9e715e2c4037cd1e2326d33f485c3d/src/types.d.ts#L148)

***

### Landmark

> **Landmark**: `object`

Represents a landmark.

#### Type declaration

##### area

> **area**: `string`

##### id

> **id**: `string`

##### inTrip

> **inTrip**: `boolean`

##### location

> **location**: [`Location`](../wiki/types#location-1)

##### sources

> **sources**: [`SourceInformation`](../wiki/types#sourceinformation)[]

##### types

> **types**: `string`[]

##### visited

> **visited**: `boolean`

#### Source

[types.d.ts:16](https://github.com/BauwenDR/osta/blob/40e018431d9e715e2c4037cd1e2326d33f485c3d/src/types.d.ts#L16)

***

### Location

> **Location**: `object`

Represents a geographical location.

#### Type declaration

##### lat

> **lat**: `number`

##### lng

> **lng**: `number`

#### Source

[types.d.ts:57](https://github.com/BauwenDR/osta/blob/40e018431d9e715e2c4037cd1e2326d33f485c3d/src/types.d.ts#L57)

***

### MarketplaceExtension

> **MarketplaceExtension**: `object`

Represents an extension as downloaded from the marketplace.

#### Type declaration

##### area

> **area**: `string`

##### configurationUrl

> **configurationUrl**: `string`

##### fileHash

> **fileHash**: `string`

##### id

> **id**: `string`

##### languages

> **languages**: `string`

##### name

> **name**: `string`

##### properties

> **properties**: `Record`\<`string`, `string`\>

##### type

> **type**: `string`

##### url

> **url**: `string`

##### version

> **version**: `number`

#### Source

[types.d.ts:127](https://github.com/BauwenDR/osta/blob/40e018431d9e715e2c4037cd1e2326d33f485c3d/src/types.d.ts#L127)

***

### SourceInformation

> **SourceInformation**: `object`

Represents information about a landmark from a specific source.

#### Type declaration

##### description

> **description**: `string`

##### name

> **name**: `string`

##### source

> **source**: `string`

#### Source

[types.d.ts:46](https://github.com/BauwenDR/osta/blob/40e018431d9e715e2c4037cd1e2326d33f485c3d/src/types.d.ts#L46)

***

### SourceLandmark

> **SourceLandmark**: `object`

Represents a geographical landmark with associated metadata. This type is used as the return type for adapters.

#### Type declaration

##### description

> **description**: `string`

##### lat

> **lat**: `number`

##### lng

> **lng**: `number`

##### name

> **name**: `string`

##### types

> **types**: `string`[]

#### Source

[types.d.ts:70](https://github.com/BauwenDR/osta/blob/40e018431d9e715e2c4037cd1e2326d33f485c3d/src/types.d.ts#L70)

***

### Trip

> **Trip**: `object`

Represents a trip.

#### Type declaration

##### isLastVisited

> **isLastVisited**: `boolean`

##### landmarks

> **landmarks**: [`Landmark`](../wiki/types#landmark)[]

##### nextLandmarkId

> **nextLandmarkId**: `number`

##### started

> **started**: `boolean`

#### Source

[types.d.ts:33](https://github.com/BauwenDR/osta/blob/40e018431d9e715e2c4037cd1e2326d33f485c3d/src/types.d.ts#L33)
