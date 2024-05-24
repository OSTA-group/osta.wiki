[osta](../wiki/modules) / types

# types

File containing all type declarations for the project.

## Interfaces

### WebExtension

Represents a web extension.

#### Extends

- [`Extension`](../wiki/types#extension-1)

#### Properties

##### configurationVariables

> **configurationVariables**: `undefined` \| [`ExtensionConfigurationVariable`](../wiki/types#extensionconfigurationvariable)[]

###### Inherited from

`Extension.configurationVariables`

###### Source

[types.d.ts:111](https://github.com/BauwenDR/osta/blob/70335d4274a7f46e9fbefe35b0f1028eba45ee98/src/types.d.ts#L111)

***

##### configured

> **configured**: `boolean`

###### Inherited from

`Extension.configured`

###### Source

[types.d.ts:110](https://github.com/BauwenDR/osta/blob/70335d4274a7f46e9fbefe35b0f1028eba45ee98/src/types.d.ts#L110)

***

##### id

> **id**: `number`

###### Inherited from

`Extension.id`

###### Source

[types.d.ts:103](https://github.com/BauwenDR/osta/blob/70335d4274a7f46e9fbefe35b0f1028eba45ee98/src/types.d.ts#L103)

***

##### name

> **name**: `string`

###### Inherited from

`Extension.name`

###### Source

[types.d.ts:104](https://github.com/BauwenDR/osta/blob/70335d4274a7f46e9fbefe35b0f1028eba45ee98/src/types.d.ts#L104)

***

##### type

> **type**: `string`

###### Inherited from

`Extension.type`

###### Source

[types.d.ts:107](https://github.com/BauwenDR/osta/blob/70335d4274a7f46e9fbefe35b0f1028eba45ee98/src/types.d.ts#L107)

***

##### url

> **url**: `string`

###### Inherited from

`Extension.url`

###### Source

[types.d.ts:106](https://github.com/BauwenDR/osta/blob/70335d4274a7f46e9fbefe35b0f1028eba45ee98/src/types.d.ts#L106)

***

##### urlFilterable

> **urlFilterable**: `boolean`

Indicates whether the extension is filterable by URL.

###### Source

[types.d.ts:194](https://github.com/BauwenDR/osta/blob/70335d4274a7f46e9fbefe35b0f1028eba45ee98/src/types.d.ts#L194)

***

##### variables

> **variables**: `string`[]

###### Inherited from

`Extension.variables`

###### Source

[types.d.ts:109](https://github.com/BauwenDR/osta/blob/70335d4274a7f46e9fbefe35b0f1028eba45ee98/src/types.d.ts#L109)

***

##### verified

> **verified**: `boolean`

###### Inherited from

`Extension.verified`

###### Source

[types.d.ts:105](https://github.com/BauwenDR/osta/blob/70335d4274a7f46e9fbefe35b0f1028eba45ee98/src/types.d.ts#L105)

***

##### version

> **version**: `number`

###### Inherited from

`Extension.version`

###### Source

[types.d.ts:108](https://github.com/BauwenDR/osta/blob/70335d4274a7f46e9fbefe35b0f1028eba45ee98/src/types.d.ts#L108)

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

[types.d.ts:182](https://github.com/BauwenDR/osta/blob/70335d4274a7f46e9fbefe35b0f1028eba45ee98/src/types.d.ts#L182)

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

[types.d.ts:84](https://github.com/BauwenDR/osta/blob/70335d4274a7f46e9fbefe35b0f1028eba45ee98/src/types.d.ts#L84)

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

[types.d.ts:171](https://github.com/BauwenDR/osta/blob/70335d4274a7f46e9fbefe35b0f1028eba45ee98/src/types.d.ts#L171)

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

[types.d.ts:161](https://github.com/BauwenDR/osta/blob/70335d4274a7f46e9fbefe35b0f1028eba45ee98/src/types.d.ts#L161)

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

[types.d.ts:102](https://github.com/BauwenDR/osta/blob/70335d4274a7f46e9fbefe35b0f1028eba45ee98/src/types.d.ts#L102)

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

[types.d.ts:148](https://github.com/BauwenDR/osta/blob/70335d4274a7f46e9fbefe35b0f1028eba45ee98/src/types.d.ts#L148)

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

[types.d.ts:16](https://github.com/BauwenDR/osta/blob/70335d4274a7f46e9fbefe35b0f1028eba45ee98/src/types.d.ts#L16)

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

[types.d.ts:57](https://github.com/BauwenDR/osta/blob/70335d4274a7f46e9fbefe35b0f1028eba45ee98/src/types.d.ts#L57)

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

[types.d.ts:127](https://github.com/BauwenDR/osta/blob/70335d4274a7f46e9fbefe35b0f1028eba45ee98/src/types.d.ts#L127)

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

[types.d.ts:46](https://github.com/BauwenDR/osta/blob/70335d4274a7f46e9fbefe35b0f1028eba45ee98/src/types.d.ts#L46)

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

[types.d.ts:70](https://github.com/BauwenDR/osta/blob/70335d4274a7f46e9fbefe35b0f1028eba45ee98/src/types.d.ts#L70)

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

[types.d.ts:33](https://github.com/BauwenDR/osta/blob/70335d4274a7f46e9fbefe35b0f1028eba45ee98/src/types.d.ts#L33)
