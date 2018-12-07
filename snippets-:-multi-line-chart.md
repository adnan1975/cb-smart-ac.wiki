const {LineChart, Line, XAxis, YAxis, CartesianGrid, Tooltip, Legend} = Recharts;
const series = [
      {name: 'Series 1', data: [
        {category: 'A', value: Math.random()},
        {category: 'B', value: Math.random()},
        {category: 'C', value: Math.random()}
      ]},
      {name: 'Series 2', data: [
        {category: 'B', value: Math.random()},
        {category: 'C', value: Math.random()},
        {category: 'D', value: Math.random()}
      ]},
      {name: 'Series 3', data: [
        {category: 'C', value: Math.random()},
        {category: 'D', value: Math.random()},
        {category: 'E', value: Math.random()}
      ]},
];

const dataKeys = series.map(s => s.name)

const dataObj = series.reduce((obj,series) => {
  series.data.forEach(d => {
    obj[d.category] = obj[d.category] || {}
    obj[d.category][series.name] = d.value
  })
  return obj
}, {})

const data = Object.keys(dataObj).map(key => ({category: key, ...dataObj[key] }))

const SimpleBarChart = React.createClass({
	render () {
  	return (
    	<LineChart width={600} height={300} data={data}>
       <XAxis dataKey="category"/>
       <YAxis/>
       <CartesianGrid strokeDasharray="3 3"/>
       <Tooltip/>
       <Legend />
       {dataKeys.map(dataKey => (
         <Line dataKey={dataKey} />
       ))}
      </LineChart>
    );
  }
})

ReactDOM.render(
  <SimpleBarChart />,
  document.getElementById('container')
);
