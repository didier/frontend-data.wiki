# ✓ Cleaning Data

In order to properly clean up the datasets from _Information Design_ using functional programming, I've decided to split up my most used 'cleanup functions' into a seperate file called [`utils.js`](https://github.com/didiercatz/functional-programming/blob/main/utils.js).

## Utility Functions


### `replaceAll`
> Replace all occurences of a substring (`replace`) within a string (`string`) with another value (`replaceBy`)
```js
const replaceAll = (string, replace, replaceBy) => {
  const regex = new RegExp(replace, 'g')
  const newString = string.replace(regex, replaceBy)
  return newString
}
```


### `replaceByArray` (WIP)
> Replace all occurences of multiple values within an array (`replaceArray`) within a string (`string`) with another value (`replaceBy`)
```js
const replaceByArray = (string, replaceArray, replaceBy) => { 
  let newString = string
  return replaceArray.forEach(item => replaceAll(string, item, replaceBy))
  return newString
}
```

### `capitalizeFirst`
> Capitalizes the first letter of a string
```js
const capitalizeFirst = (string) => (
  string.charAt(0).toUpperCase() + string.slice(1)
)
```

### `removeWhitespce`
> Removes leading and trailing whitespace from object properties.
```js
export function removeWhitespace(data, property) {
  return data.map((item) => {
    const trimmed = item[property].trim()
    return { [property]: trimmed }
  })
}
```
### `sortBy`
> Sorts an array of objects alphabetically or by property
```js
eexport function sortBy(array, property) {
  if (property) {
    return array.sort((a, z) => a[property] - z[property])
  } else {
    return array.sort()
  }
}
```


Here's an example of how I cleaned my actual data.

```js

import { getData } from '/src/modules/utils'

// Constants
import {
  TARIEFDEEL,
  SPECIFICATIES_PARKEERGEBIED,
  GEO_PARKEERGARAGES,
} from './constants'

export default async function cleanData() {
  // Destructure data after all three promises have been resolved
  const [
    tariefData,
    geoData,
    specsData
  ] = await getData([
    TARIEFDEEL,
    GEO_PARKEERGARAGES,
    SPECIFICATIES_PARKEERGEBIED,
  ])

  const mergedData = geoData
    .map(location => {
      // Merge specs and geo based on AreaId
      const spec = specsData.find(spec => location.areaid === spec.areaid)
      return { ...location, ...spec }
    })

    .map(entry => {
      // Merge tarief, specs and geo based on AreaManagerId
      const tarief = tariefData.find(tarief => entry.areamanagerid === tarief.areamanagerid)
      return { ...entry, ...tarief }
    })
    .map(entry => ({
      ...entry,
      wheelchairAccessible: Boolean(+entry.disabledaccess),
      parkingCapacity: +entry.capacity,
      chargingPointCapacity: +entry.chargingpointcapacity,

      // Cost of parking for one hour.
      hourlyCost: (entry.amountfarepart / entry.stepsizefarepart) * 60,

      // The area ID of the parking zone.
      areaManagerId: +entry.areamanagerid,
      areaId: entry.areaid,
      description: entry.areadesc,

      location: {
        latitude: +entry.location.latitude,
        longitude: +entry.location.longitude,
        humanReadableAdress: JSON.parse(entry.location.human_address || '{}'),
      }
    }))

  // Return ✨utterly pristine✨ data
  return mergedData
}
```
