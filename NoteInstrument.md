NoteInstruments are a way to create custom Note Block Instruments.

Simply create a `NoteInstrument` instance, as your instrument will work!

## NoteInstument
`NoteInstument` is an abstract class that can be implemented to provide a sound for a given blockstate.
Usually you will only need to implement `isValidState`, though see the implementation classes below to see if your usecase is already covered.

### `isValidState`  
This method will determine if a given blockstate is a valid instrument. This has no default implementation.

### `play`  
This the method that will be called to play the sound, if you wish to do custom logic when playing your sound, this is the place to do it.  
The default implementation is identical to vanilla.

### `getPitch`  
Get pitch will determine the pitch the sound plays at.  
The default implementation is identical to vanilla.

### `doParticle`  
This method will add the noteblock particle.  
The default implementation is identical to vanilla.


## Implementations  

### `BlockNoteInstrument`  
This will accept a single block. This is the most generic of the implementations.

### `BlockStateNoteInstrument`  
This will accept a single blockstate. If you wish to have a specific BlockState trigger your instrument, this is for you.  

### `TagNoteInstrument`  
This will accept a `Tag<Block>`. Any block that matches the tag will trigger the instrument. If you wish to have a group of blocks trigger your instrument, this is probably the one for you.  

### `PredicateNoteInstrument`  
This accepts a `Predicate<BlockState>` to determine if the instrument matches. This is useful if you have complex logic related to the BlockState. 

**Creating your own implementation is easy, simple extend `NoteInstrument`**