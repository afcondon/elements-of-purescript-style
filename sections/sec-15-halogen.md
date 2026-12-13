# XV. Halogen patterns

Halogen is PureScript's most widely used UI framework. These entries cover patterns specific to Halogen's component model — not general PureScript style, but idioms that make Halogen code cleaner and more maintainable.


---


## 157. Prefer render functions over components

Not every piece of reusable HTML needs to be a Halogen component. A component carries overhead: a `State` type, an `Action` type, an `initialState`, a `handleAction`, lifecycle management, and a slot type at every use site. If the piece in question has no independent state and raises no actions, all of that machinery is waste.

A plain render function is simpler:

```purescript
-- A render function: no state, no lifecycle, no slot type
statusBadge :: forall w i. Status -> HH.HTML w i
statusBadge = case _ of
  Active   -> HH.span [ HP.class_ (ClassName "badge-active") ] [ HH.text "Active" ]
  Inactive -> HH.span [ HP.class_ (ClassName "badge-inactive") ] [ HH.text "Inactive" ]
```

Use a component when you need internal state, subscriptions, or effects in response to user interaction. Use a render function -- a value or function returning `HTML` -- when you are simply translating data into markup. The distinction is not about size; it is about whether the thing has behaviour of its own.


---


## 158. Store minimal canonical state; derive the rest in render

If a value can be computed from other state, compute it in `render`. Do not store it alongside the data it depends on.

```purescript
-- Derived state stored explicitly: can go stale
type State =
  { items :: Array Item
  , selectedItems :: Array Item   -- derived from items + selection
  , totalPrice :: Number          -- derived from selectedItems
  }

-- Minimal canonical state: nothing to synchronise
type State =
  { items :: Array Item
  , selectedIds :: Set ItemId
  }

render :: State -> HTML
render state =
  let
    selectedItems = filter (\i -> Set.member i.id state.selectedIds) state.items
    totalPrice = foldl (\acc i -> acc + i.price) 0.0 selectedItems
  in
    ...
```

Every piece of derived state is a synchronisation obligation. When you update `items`, you must remember to update `selectedItems` and `totalPrice`. Forget one, and the UI shows stale data with no compiler warning.

The canonical state is the smallest set of values from which everything else can be recomputed. Store that, and let `render` do the rest.


---


## 159. Know what a render costs: it runs on every change of state

Entry 158 says to derive in `render`, and it is right: a derived value that is stored can go stale. The price is that everything `render` derives is derived again at every `H.modify_`. A click pays it once and nobody notices. A text field whose value lives in the state pays it for each key, and a handler that records what the pointer is over pays it for each move.

```purescript
render state =
  let
    report = summarise state.orders        -- half a second on a real month of orders
  in
    HH.div_
      [ HH.input [ HP.value state.note, HE.onValueInput NoteChanged ]
      , reportView report
      ]
```

Type a sentence into that field and the words arrive seconds after the keys. Nothing is wrong with the field; it is waiting for the report.

Entry 157 sharpens this. One large component built from render functions is simpler than a tree of components, and it also means that a key pressed in one field redraws everything the component draws.

First, find out. `render` is a pure function of the state, so a redraw can be timed in a test with no browser: build a state from data of real size, call `render`, and fail if it takes longer than a budget. Fixtures of ten rows hide every piece of work that is repeated for each row (entry 110); a real snapshot does not.

Then, when a derivation is honestly expensive, keep entry 158's discipline and move where the work is done:

```purescript
-- 1. Skip the subtree while its arguments are the same values as last time.
, HH.lazy reportView state.orders

-- 2. Derive when the input arrives, through the one function that derives it.
handleAction = case _ of
  Receive input -> H.modify_ _ { input = input, report = summarise input.orders }

-- 3. Let the field keep its own keys: a small child component, or
--    `onValueChange`, which speaks when the typing is done.
```

`HH.lazy` compares by reference, both the argument and the function. So pass a value that is in the state as it stands, and a function defined at the top level. A record or an array put together inside `render` is a new value at every redraw, a lambda written there is a new function, and neither ever matches.

The second is the one to be careful with, because it is stored derived state again. Keep it honest by having exactly one function that computes it and calling that function everywhere the input can change, so that there is still nothing to remember.


---


## 160. Model component actions as what happened, not what to do

Name actions after events, not effects. An action is a record of something that occurred; the handler decides what it means.

Prefer:

```purescript
data Action
  = SearchTermChanged String
  | ResultClicked ResultId
  | FilterToggled FilterType
  | PageLoaded
```

Over:

```purescript
data Action
  = UpdateSearchResults String
  | NavigateToResult ResultId
  | SetFilterAndRefresh FilterType
  | FetchInitialData
```

The first set describes what the user did. The second prescribes what the system should do, embedding implementation decisions in the type. When requirements change -- perhaps `FilterToggled` should now also log an analytics event -- the event-style action accommodates the change in the handler without renaming the action. The imperative-style action, `SetFilterAndRefresh`, must either be renamed (breaking every reference) or become a lie.

Actions named after events also compose better with parent-child communication. A parent receiving `ResultClicked` can decide independently what that means. A parent receiving `NavigateToResult` has already been told what to do.


---


## 161. Use the ReaderT pattern for non-trivial Halogen apps

As applications grow, components need access to shared resources: API clients, configuration, authentication state. Threading these as props through every layer of the component tree does not scale.

The `ReaderT` pattern, demonstrated extensively in Real World Halogen, provides a principled alternative. Your application monad carries an environment, and any component can read from it.

```purescript
newtype AppM a = AppM (ReaderT Env Aff a)

derive newtype instance Functor AppM
derive newtype instance Apply AppM
derive newtype instance Applicative AppM
derive newtype instance Bind AppM
derive newtype instance Monad AppM
derive newtype instance MonadEffect AppM
derive newtype instance MonadAff AppM

instance MonadAsk Env AppM where
  ask = AppM ask
```

For global mutable state — the current user, a notification queue — prefer `halogen-store` over rolling your own `ReaderT` with a `Ref`. The library handles subscription, notification of changes, and cleanup. Reserve manual `ReaderT` + `Ref` for cases where you need fine-grained control over when subscribers are notified. (Thomas Honeyman)

See also entry 93 on newtypes for transformer stacks, and entry 168 on the capability pattern that builds on this foundation.


---
