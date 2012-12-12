# 各種マネージャのインターフェース検討
以下のインターフェースを実装するように変更する．
```java
public interface Manager {
    /** keyに対する値としてValueオブジェクトを登録する．
     * 既にkeyに対する値が存在していた場合，そのValueオブジェクトを返す．そうでなければValue.NULLを返す */
    public Value put(int key, Value value);

    /** keyに対応するValueを返す．存在しないkeyの場合Value.NULLを返す*/
    public Value get(int key);

    /** keyに対応するvalueを削除し，削除したValueオブジェクトを返す．存在しないkeyの場合Value.NULLを返す*/
    public Value delete(int key);
 }
```
