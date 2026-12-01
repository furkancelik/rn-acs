# React Native ACS (Action – Components – Store)

[English](README.md) · **Türkçe**

Küçük bir liste uygulamasını Action, Store ve Components klasörlerine bölen, 2016 Ekim'inden
tek ekranlı bir React Native 0.35 örneği.

> **Durum:** Arşivlendi. 2016 tarihli deneme; kayıt için duruyor, artık geliştirilmiyor.

2016'da React Native'de "state nerede duracak?" sorusunun yaygın cevapları Flux ve Redux'tı. Bu
repo daha hafif bir yapı kuruyor: her özelliğin bir **Action**'ı (özelliğin
verisini ve o veriyi değiştiren metotları tutan singleton sınıf), bir **Store**'u (bu veriyi ve
action'ı component'lere ulaştıran düz bir nesne) ve store'u props ile alan **Components**'i var.
Örnek özellik bir liste: metni yaz, **+** ile ekle, **Sil** ile kaldır. Koddaki yorumlar Türkçe.

## Özellikler
- Tek ekran (`ListPage`): metin alanı, **+** butonu ve her satırında **Sil** butonu olan liste ("Listeler").
- Veri yalnız bellekte tutuluyor; uygulama yeniden yüklenince gidiyor.
- Yalnız iOS: `index.android.js` hâlâ React Native şablonu.

## Kullanılan teknolojiler
- React Native 0.35.0, React 15.3.2
- Jest 16 ve `jest-react-native` preset'i (şablonun render testleri)
- babel-preset-react-native 1.9.0

## Proje yapısı
```text
index.ios.js                # kök component RNACS: ListPage'i List store'uyla çizer
index.android.js            # dokunulmamış React Native şablonu
App/
├── Action/List.js          # ListAction singleton'ı: data.lists + addList() / removeList()
├── Store/List.js           # List = { store: listAction.data, action: listAction }
├── Components/ListPage.js  # tek ekran
├── config.js               # Configs.URL: API adresi için yer tutucu (henüz kullanılmıyor)
└── style.js                # ortak StyleSheet
__tests__/                  # React Native şablon testleri
android/, ios/              # react-native init'in oluşturduğu native projeler
```

## Parçalar nasıl birleşiyor

Veri **Action**'da duruyor. `App/Action/List.js` tek bir örnek oluşturup dışa aktarıyor
(yorumlar çıkarıldı):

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

**Store** hiçbir şeyi kopyalamıyor; action'ın `data` nesnesini ve action'ın kendisini gösteriyor
(`App/Store/List.js`):

```js
import listAction from '../Action/List.js';

export const List = {
  store:listAction.data,
  action:listAction,
}
```

Kök component store'u props ile aşağı geçiyor (`index.ios.js`):

```js
render() {
  return(<ListPage list={List} />)
}
```

**Component**, `render()` içinde `this.props.list.store.lists`'i okuyor, olay fonksiyonlarından
action'ı çağırıyor. Değişiklik olayı ya da abonelik yok; component, action çağrısının etrafındaki
`setState`'lerle kendini yeniden çiziyor (`App/Components/ListPage.js`):

```js
<TouchableOpacity onPress={()=>{
  this.setState({loading:false});
  this.props.list.action.addList(this.state.text);
  this.setState({loading:true,text:null});
}}>
```

`loading` adı yanıltıcı: bayrak aynı fonksiyon içinde `false` olup yeniden `true` oluyor; tek
işi, veri yerinde değiştirildikten sonra component'in tekrar çizilmesini sağlamak. Silme de
`removeList(index)` ile aynı şekilde çalışıyor.

### Bağlantılar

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
    Page -.->|"render() list.store.lists okur"| Data
```

### Madde ekleme

```mermaid
sequenceDiagram
    actor Kullanici as Kullanıcı
    participant Page as ListPage
    participant Action as listAction
    participant Data as listAction.data.lists
    Kullanici->>Page: metni yazar (onChangeText onu state.text içinde tutar)
    Kullanici->>Page: + butonuna dokunur
    Page->>Page: setState({ loading: false })
    Page->>Action: this.props.list.action.addList(this.state.text)
    Action->>Data: this.data.lists.push(value)
    Page->>Page: setState({ loading: true, text: null })
    Page->>Data: render() this.props.list.store.lists üzerinde map yapar
    Note over Page,Data: list.store ile listAction.data aynı nesne, yeni madde zaten orada
```

## Yeni bir özellik ekleme
Aynı kalıpla ikinci bir özellik, örneğin notlar:

1. **Action:** `App/Action/List.js` gibi bir `App/Action/Notes.js` oluştur. Veriyi `this.data`
   içinde tut (örneğin `{ notes: [] }`) ve onu değiştiren metotlar ekle, örneğin `addNote(value)`.
2. **Store:** `{ store: notesAction.data, action: notesAction }` dışa aktaran bir
   `App/Store/Notes.js` oluştur.
3. **Component:** `App/Components/NotesPage.js` içinde `render()`'da
   `this.props.notes.store.notes`'u oku; olay fonksiyonlarında
   `this.props.notes.action.addNote(...)` çağır, ardından sayfa yeniden çizilsin diye `setState`
   çağır (`ListPage`'in yaptığı gibi).
4. **Bağla:** store'u `index.ios.js`'te içe aktar ve aşağı geç: `<NotesPage notes={Notes} />`.
   `index.ios.js`'te ayrıca yorum satırına alınmış bir `mainProps` nesnesi var; tüm store'ları ve
   `Configs`'i toplayıp tek seferde aşağı geçmek için düşünülmüş.

Akılda tutulacak iki sınır: yalnız action'ı çağıran component yeniden çiziliyor; aynı store'u
okuyan başka bir açık component, başka bir sebeple yeniden çizilene kadar eski veriyi gösterir.
Ayrıca örnekte tek ekran var ve navigator yok; ikinci bir ekran için navigasyon da gerekir
(React Native 0.35'te `Navigator` ve `NavigatorIOS` vardı).

## Flux ve Redux ile farkı

| | Flux | Redux | Bu repo |
|---|---|---|---|
| Veri nerede duruyor | Store'larda | Tek store'da (tek state ağacı) | Action örneğinin içinde (`listAction.data`) |
| Değişiklik nasıl başlıyor | Dispatcher'dan geçen bir action nesnesiyle | `dispatch()`'e verilen bir action nesnesiyle | Doğrudan metot çağrısıyla: `list.action.addList(text)` |
| Veri nasıl değişiyor | Store'un kayıtlı callback'i günceller | Reducer yeni state döndürür; hiçbir şey yerinde değişmez | Metot diziyi yerinde değiştirir (`push`, `splice`) |
| Görünüm nasıl güncelleniyor | Store değişiklik olayı yayar; view'lar dinleyip `setState` çağırır | react-redux `connect()` component'leri abone eder | Çağrıyı yapan component `setState`'i kendisi çağırır |
| Component veriye nasıl ulaşıyor | Controller view'lar store'lardan okur | `Provider` + `connect()` | Store nesnesi props ile aşağı geçilir |

İkisinden de koruduğu şey akışın yönü: component → action → veri → yeniden çizim. Dışarıda
bıraktıkları: her değişikliği gören bir dispatcher ya da middleware, diğer component'lere
değişiklik bildirimi ve değişmez (immutable) güncellemeler. 2017'de
[TotoListApp](https://github.com/furkancelik/TotoListApp)'te bu işi `inject` ve `observer` ile
bağlanan MobX store'ları üstleniyor.

## Yerelde çalıştırma
```bash
npm install
npm start   # React Native packager
npm test    # Jest (şablon testleri)
```

Sonra uygulamayı Xcode'dan (`ios/RNACS.xcodeproj`) ya da `react-native run-ios` ile çalıştır.

> 2016'da React Native 0.35 için yazıldı; güncel sürümlerde çalışması için büyük ihtimalle güncelleme gerekir.

## İlgili projeler
- [rn-todo-starterkit](https://github.com/furkancelik/rn-todo-starterkit) — listenin component state'inde durduğu daha önceki yapılacaklar uygulaması (2016 Mayıs)
- [TotoListApp](https://github.com/furkancelik/TotoListApp) — `Provider` / `inject` ile MobX store'ları, `ListView` ve `FlatList` karşılaştırması (2017)
- [cms](https://github.com/furkancelik/cms) — MobX kullanan React yönetim paneli başlangıcı (2018)
