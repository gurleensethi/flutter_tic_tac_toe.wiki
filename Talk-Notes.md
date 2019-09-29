Notes for talk at Flutter Montreal meet up

#### 1. Start with hello world

#### 2. Create a single tic tac toe square

```dart
class Square extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Container(
      width: 60.0,
      height: 60.0,
      decoration: BoxDecoration(
        border: Border.all(),
      ),
      child: Center(
        child: Text('X'),
      ),
    );
  }
}
```

#### 3. Create a board to display 9 squares

```dart
class Board extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Container(
      width: 200.0,
      child: GridView.builder(
        itemCount: 9,
        gridDelegate: SliverGridDelegateWithFixedCrossAxisCount(
          crossAxisCount: 3,
        ),
        itemBuilder: (context, index) {
          return Square();
        },
      ),
    );
  }
}
```

#### 4. Need to store game state, we need a stateful widget for that.

```dart
class Game extends StatefulWidget {
  @override
  _GameState createState() => _GameState();
}

class _GameState extends State<Game> {
  @override
  Widget build(BuildContext context) {
    return Container(
      child: Board(),
    );
  }
}
```

#### 5. The text in `Square` is hard coded, take it from constructor.

```dart
class Square extends StatelessWidget {
  final String text;

  const Square({
    Key key,
    this.text,
  }) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Container(
      width: 60.0,
      height: 60.0,
      decoration: BoxDecoration(
        border: Border.all(),
      ),
      child: Center(
        child: Text(this.text ?? ""),
      ),
    );
  }
}
```

#### 6. Create `gameData` in `Game` and pass it to `Board`.

```dart
class _GameState extends State<Game> {
  List<String> gameData = List.generate(9, (index) => null);

  @override
  Widget build(BuildContext context) {
    return Container(
      child: Board(
        data: gameData,
      ),
    );
  }
}
```

```dart
class Board extends StatelessWidget {
  final List<String> data;

  const Board({
    Key key,
    this.data,
  }) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Container(
      width: 200.0,
      child: GridView.builder(
        itemCount: 9,
        gridDelegate: SliverGridDelegateWithFixedCrossAxisCount(
          crossAxisCount: 3,
        ),
        itemBuilder: (context, index) {
          return Square(
            text: this.data[index],
          );
        },
      ),
    );
  }
}
```

#### 7. Record tap events from `Square` widgets.

```dart
class Square extends StatelessWidget {
  final String text;
  final void Function() onTap;

  const Square({
    Key key,
    this.text,
    this.onTap,
  }) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return GestureDetector(
      onTap: this.onTap,
      child: Container(
        width: 60.0,
        height: 60.0,
        decoration: BoxDecoration(
          border: Border.all(),
        ),
        child: Center(
          child: Text(this.text ?? ""),
        ),
      ),
    );
  }
}
```

```dart
class Board extends StatelessWidget {
  final List<String> data;
  final void Function(int index) onTap;

  const Board({
    Key key,
    this.data,
    this.onTap,
  }) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Container(
      width: 200.0,
      child: GridView.builder(
        itemCount: 9,
        gridDelegate: SliverGridDelegateWithFixedCrossAxisCount(
          crossAxisCount: 3,
        ),
        itemBuilder: (context, index) {
          return Square(
            onTap: () => this.onTap(index),
            text: this.data[index],
          );
        },
      ),
    );
  }
}
```

```dart
class _GameState extends State<Game> {
  List<String> gameData = List.generate(9, (index) => 'X');

  @override
  Widget build(BuildContext context) {
    return Container(
      child: Board(
        data: gameData,
        onTap: (index) {
          print(index);
        },
      ),
    );
  }
}
```

#### 8. Handle taps

```dart
class _GameState extends State<Game> {
  List<String> _gameData = List.generate(9, (index) => null);
  bool _isXTurn = true;

  @override
  Widget build(BuildContext context) {
    return Container(
      child: Board(
        data: _gameData,
        onTap: _handleTap,
      ),
    );
  }

  void _handleTap(int index) {
    _gameData[index] = _isXTurn ? "X" : "O";
    setState(() {
      _isXTurn = !_isXTurn;
    });
  }
}
```

#### 9. Prevent changing `Square` that has already been tapped.

```dart
void _handleTap(int index) {
  if (_gameData[index] != null) {
    return null;
  }
  _gameData[index] = _isXTurn ? "X" : "O";
  setState(() {
    _isXTurn = !_isXTurn;
  });
}
```

#### 10. Show current turn

```dart
class _GameState extends State<Game> {
  List<String> _gameData = List.generate(9, (index) => null);
  bool _isXTurn = true;

  @override
  Widget build(BuildContext context) {
    return Container(
      child: Column(
        children: <Widget>[
          Board(
            data: _gameData,
            onTap: _handleTap,
          ),
          Text(_getTurn()),
        ],
      ),
    );
  }

  String _getTurn() {
    return "Current turn is ${_isXTurn ? "X" : "O"}";
  }

  void _handleTap(int index) {
    if (_gameData[index] != null) {
      return null;
    }
    _gameData[index] = _isXTurn ? "X" : "O";
    setState(() {
      _isXTurn = !_isXTurn;
    });
  }
}
```

#### 11. Calculate Winner

```dart
String _calculateWinner(List<String> squares) {
  const lines = [
    [0, 1, 2],
    [3, 4, 5],
    [6, 7, 8],
    [0, 3, 6],
    [1, 4, 7],
    [2, 5, 8],
    [0, 4, 8],
    [2, 4, 6],
  ];

  for (int i = 0; i < lines.length; i++) {
    List<int> line = lines[i];
    if (squares[line[0]] == squares[line[1]] &&
        squares[line[1]] == squares[line[2]]) {
      return squares[line[0]];
    }
  }

  return null;
}
```

```dart
class _GameState extends State<Game> {
  List<String> _gameData = List.generate(9, (index) => null);
  bool _isXTurn = true;

  @override
  Widget build(BuildContext context) {
    return Container(
      child: Column(
        children: <Widget>[
          Board(
            data: _gameData,
            onTap: _handleTap,
          ),
          Text(_getTurn()),
        ],
      ),
    );
  }

  String _getTurn() {
    final winner = _calculateWinner(this._gameData);
    if (winner != null) {
      return "Winner is $winner";
    }
    return "Current turn is ${_isXTurn ? "X" : "O"}";
  }

  void _handleTap(int index) {
    final winner = _calculateWinner(this._gameData);
    if (_gameData[index] != null || winner != null) {
      return null;
    }
    _gameData[index] = _isXTurn ? "X" : "O";
    setState(() {
      _isXTurn = !_isXTurn;
    });
  }

  String _calculateWinner(List<String> squares) {
    const lines = [
      [0, 1, 2],
      [3, 4, 5],
      [6, 7, 8],
      [0, 3, 6],
      [1, 4, 7],
      [2, 5, 8],
      [0, 4, 8],
      [2, 4, 6],
    ];

    for (int i = 0; i < lines.length; i++) {
      List<int> line = lines[i];
      if (squares[line[0]] == squares[line[1]] &&
          squares[line[1]] == squares[line[2]]) {
        return squares[line[0]];
      }
    }

    return null;
  }
}
```

### Adding Time Travel

#### 12. Convert gameData to list of steps and add current step variable

```dart
class _GameState extends State<Game> {
  List<List<String>> _gameData = [
    List.generate(9, (index) => null),
  ];
  bool _isXTurn = true;
  int _currentStep = 0;
```

```dart
void _handleTap(int index) {
  final squares = _gameData[_currentStep];
  final winner = _calculateWinner(squares);
  if (squares[index] != null || winner != null) {
    return null;
  }

  final newSqaures = squares.sublist(0);
  newSqaures[index] = _isXTurn ? "X" : "O";

  setState(() {
    _gameData.add(newSqaures);
    _currentStep++;
    _isXTurn = !_isXTurn;
  });
}
```

#### 13. Add as list of buttons to display game data history

```dart
class _GameState extends State<Game> {
  List<List<String>> _gameData = [
    List.generate(9, (index) => null),
  ];
  bool _isXTurn = true;
  int _currentStep = 0;

  @override
  Widget build(BuildContext context) {
    return Container(
      child: Column(
        children: <Widget>[
          Board(
            data: _gameData[_currentStep],
            onTap: _handleTap,
          ),
          Text(_getTurn()),
          Expanded(
            child: ListView.builder(
              itemCount: _gameData.length,
              itemBuilder: (context, index) {
                return RaisedButton(
                  child: Text('Step $index'),
                  onPressed: () {},
                );
              },
            ),
          ),
        ],
      ),
    );
  }
}
```

#### 14. Change the current step when a button in list is tapped

```dart
Expanded(
  child: ListView.builder(
    itemCount: _gameData.length,
    itemBuilder: (context, index) {
      return RaisedButton(
        child: Text('Step $index'),
        onPressed: () {
          setState(() {
            _currentStep = index;
          });
        },
      );
    },
  ),
),
```

#### 15. Don't add the squares directly, instead replace the squares

```dart
void _handleTap(int index) {

  ...

  setState(() {
    _gameData.replaceRange(_currentStep + 1, _gameData.length, [newSqaures]);
    _currentStep++;
    _isXTurn = !_isXTurn;
  });
}
```