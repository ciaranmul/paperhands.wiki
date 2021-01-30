
## Story ##
```
var _heading: String
    get()
var _file_path: String
var _is_true: bool
    get()
var _was_shown: bool
    get();set()
func get_body() -> String
```

## CoinTicker ##
```
var  _fait_value: float
    get()
var func increase(by: float)
var func decrease(by: Float)
```

## Player ##
```
var _has_wallet: Bool
    get();set()
var _has_private_key: Bool
    get();set()
```

## Apartment ##
```
var rooms = [] 
```

## Room ##
```
var _has_wallet: bool
    get();set()
var _hasPrivateKey: bool
    get();set()
var _adjacent_rooms = []
```

LivingRoom: Room
Bedroom: Room
Hall: Room
Kitchen: Room
Garden: Room

## Phone ##
```
var _story_manager: StoryManger
var _coin_tracker: CoinTracker
func show_story()
func vote_on_story()
func _modify_coin_value(wasCorrect: bool)
```

## StoryManager ##
```
var _stories = []
var _current_story: Story
    get()
var _story_frequency: int
func evaluate_vote(vote: Bool) -> Bool
func _mark_current_story_as_shown()
