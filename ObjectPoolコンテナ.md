```
つかいかた
#include "ObjectPool.hpp"
#include <iostream>

void Main()
{
//プール作成（int型の変数を30個分用意）
 elipmocframework::ObjectPool<int> o(30);
//placement newする（超高速＆＆コンストラクタも呼んでくれる）
 o.New(45);
 o.New(25);
 o.New(15);

//2番目に追加した要素を高速に削除する
//デストラクタも呼んでくれる
 o.DeleteAt(1);

//range based forで回す
 for(auto&& item : o)
  std::cout<<item;

//i番目の要素にアクセスできる
std;;cout<<o[2];

```

***
仕様


vectorみたいに[]でアクセスできますが、何が呼ばれるかは保証されません


45,32,78,0,4と要素が並んでいた場合


deleteAt(1)すると32が消えるんですが


このときSWAPされ

45,4,78,0,32となります

このときsizeは-1され、実質 0が末尾の要素となります。

イテレータはランダムアクセスイテレータです。