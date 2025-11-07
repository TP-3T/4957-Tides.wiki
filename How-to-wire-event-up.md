1. Right click in assets window and create new GameEvent scriptable object.
2. On the monobehaviour that raises the event, add [SerializeField] myEvent of type GameEvent.
3. myEvent.Raise(new MyEventARgs)
4. MyEventArgs extends UnityEngine.Object
5. On the monobehaviour that listen for event add GameEventListener component.
6. Write function that does something with the event args payload.
7. Profit.

![]()