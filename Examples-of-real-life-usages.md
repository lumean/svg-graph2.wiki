## Vulnerabilities gravity

![graph](https://i.imgur.com/9yafhX9.png)

```ruby
require 'svggraph'

fields = %w[Critical High Medium Low]
vulnerabilities = [2, 3, 6, 3].map { |x| [x] }

graph = SVG::Graph::BarHorizontal.new(
  height: 270,
  width: 600,
  fields: ['Gravity'],
  #rotate_y_labels: 0,
  #stagger_y_labels: true,
  show_graph_title: true,
  graph_title: 'Vulnerabilities',
  number_format: '%1i',
  stack: :side,
  scale_integers: true,
  key_position: :right
)

(0...vulnerabilities.length).each do |i|
  graph.add_data(
    data: vulnerabilities[i],
    title: fields[i]
  )
end

File.open('bar.svg', 'w') { |f| f.write(graph.burn_svg_only) }
```
