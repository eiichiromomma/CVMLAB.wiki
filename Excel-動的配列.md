# ([[Excel]]) 動的配列
Collectionを使うとC++のMapみたいな感じで扱える。

## 使い方
### 定義
    Dim xxList As New Collection
### 要素の追加
    xxList.Add(オブジェクト)

オブジェクトは何でもアリらしい。
ちなみにキーの指定も可能で番号の代わりにユニークなキーで呼び出せる。

before, afterを使った差し込みも可能。

### 要素の呼び出し
    xxList.Item(i)

iは番号、あるいはAddの際に指定したキー
規定メソッドらしいので

    xxList(i)

も同じ意味になる。

### 要素の削除
    xxList.Remove(i)
