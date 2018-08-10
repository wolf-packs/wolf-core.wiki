## Introduction
Wolf Middleware facilitates the passing of the wolfStore (which has the wolfState) from one stage to the next.  It also provides some helper functions for you to easily get the messages from the final wolf stage.

## To Use
To utilize the `wolfMiddleware`, you'd need pass it to the botAdapter like so
```ts
const {ConversationState, Promiseable, TurnContext} from 'botbuilder'
const {wolfMiddleware} from 'botbuilder-wolf'

// ... bot boilerplate code

adapter.use(
  ...wolfMiddleware(
    // Wolf Middleware Parameters here.. (see more detail below)
  ) 
)
```

> **Note**: the wolfMiddleware function actually creates an array of bot middlewares, so you'd need to spread the array across the `use` parameters using the spread operator `...`

## Wolf Middleware Parameters
Here is the `wolfMiddleware` code above with the parameters and their associated types.

```ts
const {ConversationState, Promiseable, TurnContext} from 'botbuilder'
const {wolfMiddleware} from 'botbuilder-wolf'

// ... bot boilerplate code

adapter.use(
  ...wolfMiddleware(
    conversationState: ConversationState,
    userMessageDataFunc: (context: TurnContext) => Promiseable<NlpResult>,
    getAbilitiesFunc: (context: TurnContext) => Promiseable<Ability[]>,
    defaultAbility: string,
    storeCreator: (wolfStateFromConvoState: {[key: string]: any} | null) => Store<WolfState>,
    getSlotDataFunc?: (context: TurnContext) => Promiseable<IncomingSlotData[]>
  ) 
)
```

### `conversationState`
This is the conversationState that you created on the bot level, such as 
```js
  const conversationState = new ConversationState(new MemoryStorage())
```

### `userMessageDataFunc`
* Type: Function
  * Parameters: [context]
  * Return: 
This is a function where you are given the `context` of the bot, and on every turn you'd need to output an `NlpResult` for Wolf to process.  Please refer to [Types](https://github.com/great-lakes/botbuilder-wolf/blob/master/src/types/state.ts) to see what `NlpResult` looks like. 

### getAbilitiesFunc
This is a function that gets the abilities definition on every turn.  the return resu

### defaultAbility

### storeCreator

### getSlotDataFunc