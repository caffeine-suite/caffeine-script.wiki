# Facebook-React and Art-React

CaffeineScript is ideal for React-style programming.

```coffeescript
import &react, &reactdom, &ArtStandardLib.createObjectTreeFactories
  [] :div
  React.createElement

class Timer extends Component
  constructor: ->
    @state = secondsElapsed: 0

  tick: ->
    @setState (prevState) -> 
      secondsElapsed: prevState.secondsElapsed + 1

  componentDidMount: ->
    @interval = setInterval 
      -> @tick()
      1000

  componentWillUnmount: ->
    clearInterval @interval

  render: ->
    Div "" Seconds Elapsed: #{@state.secondsElapsed}

render Timer, mountNode
```