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



