## property

### declarations
このmoduleに属するview classの配列。
Angularにはcomponent, directive, pipeの3種類のview classがある。

### exports
この配列に追加されたdeclarationsの要素は他のmoduleで使えるようになる。(exportする)

### imports
他のmodule内でexportされたclassをimportする。

### providers
このmodule内でglobalに使うservice。

### bootstrap
root component。
root moduleにだけ設置するべきproperty。
