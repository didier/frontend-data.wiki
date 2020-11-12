# Creating the visualisation

> Sets up the X-scale and Y-scale based on X and Y values.
```js
export function setupScales({
  xValue,
  yValue,
  innerWidth,
  innerHeight
}, data) {

  // X-axis domain + range
  const xScale = scaleLinear()
    .domain([0, max(data, xValue)])
    .range([0, innerWidth])

  // Y-axis domain + range
  const yScale = scaleBand()
    .domain(data.map(yValue))
    .range([0, innerHeight])

  return { xScale, yScale }
}
```

> Renders a visualisation based on a given element, a dataset, and size properties.

### Calculate innerWidth to account for margins. Prevents overflow.
```js
const innerWidth = width - margin.left - margin.right
const innerHeight = height - margin.top - margin.bottom
```
### Declare axis values to be reused throughout the flow.
```js
const [xValue, yValue] = [
  (data) => data.hourlyCost,
  (data) => data.description
]
```

```js
const { xScale, yScale } = setupScales(
  {
    xValue,
    yValue,
    innerWidth,
    innerHeight,
  },
  data
)
```

### Create a new group element.
```js
const g = element
  .append('g')
  .attr('transform', `translate(${margin.left}, ${margin.top})`)
```

### Append the yAxis labels to the group.
```js
  g.append('g').call(axisLeft(yScale))
  g.append('g').call(axisBottom(xScale))
    // Translate axis to the bottom
    .attr('transform', `translate(0, ${innerHeight})`)
```

### Insert all data into the group
```js
  g.selectAll('rect')
    .data(data)
    .enter()
    .append('rect')
    .attr('y', (d) => yScale(d.description))
    .attr('width', (d) => xScale(d.hourlyCost))
    .attr('height', yScale.bandwidth())
```
