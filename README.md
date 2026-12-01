# React Native ACS (Action – Components – Store)

**English** · [Türkçe](README.tr.md)

A one-screen React Native 0.35 sample from October 2016 that splits a small list app into
Action, Store and Components folders.

> **Status:** Archived. Experiment from 2016, kept for reference; no longer maintained.

In 2016 the common answers to "where does the state live?" in React Native were Flux and Redux.
This repo sets up a lighter structure: a feature has an **Action** (a singleton class
that holds the feature's data and the methods that change it), a **Store** (a plain object that
hands that data and the action to components) and **Components** that receive the store through
props. The sample feature is a list: type a text, tap **+** to add it, tap **Sil** (delete) to
remove it. The code comments are in Turkish.

## Features
- One screen (`ListPage`): a text input, a **+** button and the list ("Listeler") with a **Sil** button on every row.
- Data is kept in memory only; it is gone when the app reloads.
- iOS only: `index.android.js` is still the React Native template.

## Tech stack
- React Native 0.35.0, React 15.3.2
- Jest 16 with the `jest-react-native` preset (the template's render tests)
- babel-preset-react-native 1.9.0

## Project structure
```text
index.ios.js                # root component RNACS: renders ListPage with the List store
index.android.js            # untouched React Native template
App/
├── Action/List.js          # ListAction singleton: data.lists + addList() / removeList()
├── Store/List.js           # List = { store: listAction.data, action: listAction }
├── Components/ListPage.js  # the only screen
├── config.js               # Configs.URL: API base URL placeholder (not used yet)
└── style.js                # shared StyleSheet
__tests__/                  # React Native template tests
android/, ios/              # native projects created by react-native init
```

## How the pieces fit together

The **Action** owns the data. `App/Action/List.js` creates a single instance and exports it
(comments removed):

```js
let inst = null;
class ListAction  {
  constructor() {
   if(!inst){ inst = this; }
   this.data = {lists:[]};
   return inst;
  }

  addList(value){
    this.data.lists.push(value);
  }

  removeList(index){
    this.data.lists.splice(index, 1);
  }
}

export default listAction = new ListAction();
```

The **Store** copies nothing. It points at the action's `data` object and at the action itself
(`App/Store/List.js`):

```js
import listAction from '../Action/List.js';

export const List = {
  store:listAction.data,
  action:listAction,
}
```

The root component passes the store down as a prop (`index.ios.js`):

```js
render() {
  return(<ListPage list={List} />)
}
```

The **Component** reads `this.props.list.store.lists` in `render()` and calls the action from its
event handlers. There is no change event or subscription; the component re-renders itself with
`setState` around the action call (`App/Components/ListPage.js`):

```js
<TouchableOpacity onPress={()=>{
  this.setState({loading:false});
  this.props.list.action.addList(this.state.text);
  this.setState({loading:true,text:null});
}}>
```

The `loading` name is misleading: the flag goes to `false` and back to `true` in the same
handler, and its only job is to make the component render again after the data was changed in
place. Deleting works the same way with `removeList(index)`.

### Wiring

```mermaid
flowchart LR
    Root["index.ios.js<br/>RNACS"]
    Page["Components<br/>ListPage.js"]
    Store["Store<br/>App/Store/List.js"]
    Action["Action<br/>App/Action/List.js<br/>listAction (singleton)"]
    Data["listAction.data<br/>{ lists: [] }"]

    Store -->|"import { List }"| Root
    Root -->|"prop list={List}"| Page
    Page -->|"list.action.addList(text)<br/>list.action.removeList(index)"| Action
    Action -->|"push / splice"| Data
    Store -.->|"store: listAction.data"| Data
    Store -.->|"action: listAction"| Action
    Page -.->|"render() reads list.store.lists"| Data
```

### Adding an item

```mermaid
sequenceDiagram
    actor User
    participant Page as ListPage
    participant Action as listAction
    participant Data as listAction.data.lists
    User->>Page: types a text (onChangeText keeps it in state.text)
    User->>Page: taps +
    Page->>Page: setState({ loading: false })
    Page->>Action: this.props.list.action.addList(this.state.text)
    Action->>Data: this.data.lists.push(value)
    Page->>Page: setState({ loading: true, text: null })
    Page->>Data: render() maps this.props.list.store.lists
    Note over Page,Data: list.store is listAction.data, so the new item is already there
```

## Adding a feature
The same pattern for a second feature, for example notes:

1. **Action:** create `App/Action/Notes.js` like `App/Action/List.js`. Keep the data in
   `this.data` (for example `{ notes: [] }`) and add methods that change it, such as `addNote(value)`.
2. **Store:** create `App/Store/Notes.js` that exports
   `{ store: notesAction.data, action: notesAction }`.
3. **Component:** in `App/Components/NotesPage.js`, read `this.props.notes.store.notes` in
   `render()`, call `this.props.notes.action.addNote(...)` from handlers and then call `setState`
   so the page renders again, as `ListPage` does.
4. **Wire it up:** import the store in `index.ios.js` and pass it down:
   `<NotesPage notes={Notes} />`. `index.ios.js` also has a commented-out `mainProps` object that
   was meant to collect every store and `Configs` so they can be passed down together.

Two limits to keep in mind: only the component that called the action renders again, so another
mounted component reading the same store keeps showing old data until it renders for some other
reason. And the sample has one screen and no navigator, so a second screen also needs navigation
(React Native 0.35 shipped `Navigator` and `NavigatorIOS`).

## Compared with Flux and Redux

| | Flux | Redux | This repo |
|---|---|---|---|
| Where the data lives | Stores | One store (a single state tree) | Inside the action instance (`listAction.data`) |
| How a change starts | An action object sent through the dispatcher | An action object passed to `dispatch()` | A direct method call: `list.action.addList(text)` |
| How the data changes | The store's registered callback updates it | A reducer returns a new state; nothing is mutated | The method mutates the array in place (`push`, `splice`) |
| How views update | The store emits a change event; views listen and call `setState` | react-redux `connect()` subscribes components | The calling component calls `setState` itself |
| How components get the data | Controller views read from stores | `Provider` + `connect()` | The store object is passed down as a prop |

What it keeps from both is the direction of the flow: component → action → data → render. What it
leaves out is a dispatcher or middleware that sees every change, change notifications for other
components, and immutable updates. In 2017, in
[TotoListApp](https://github.com/furkancelik/TotoListApp), MobX stores with `inject` and
`observer` take over this job.

## Running locally
```bash
npm install
npm start   # React Native packager
npm test    # Jest (template tests)
```

Then run the app from Xcode (`ios/RNACS.xcodeproj`) or with `react-native run-ios`.

> Written for React Native 0.35 in 2016; it will likely need updates to run on current versions.

## Related projects
- [rn-todo-starterkit](https://github.com/furkancelik/rn-todo-starterkit) — an earlier todo app (May 2016) where the list lives in component state
- [TotoListApp](https://github.com/furkancelik/TotoListApp) — MobX stores with `Provider` / `inject`, `ListView` vs `FlatList` (2017)
- [cms](https://github.com/furkancelik/cms) — React admin panel starter with MobX (2018)
