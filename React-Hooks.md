# **React Hooksについて**

## **React Hooksとは何か**<hr>
React Hooksとは、React16.8から導入された機能で、StateなどのReactの機能を、関数コンポーネントを用いて、クラスを書かずに実装することができる機能です。Hooksを使用することで、ソースコード全体の可読性を向上させ、楽に機能実装を行うことができるようになります。以下に各Hooksの説明を追記します。

## **useStateとは**<hr>
useState()は、関数コンポーネントでstateを管理（stateの保持と更新）するためのReactフックであり、最も利用されるフックです。

stateとはコンポーネントが内部で保持する「状態」のことで、画面上に表示されるデータ等、アプリケーションが保持している状態を指しています。stateはpropsと違い後から変更することができます。

使い方は以下の通りです。
```js
const App = () => {
    // 配列内に定義した値、関数の解説
    // 一つ目の要素: 現在の状態
    // 二つ目の要素: 値の設定を行う際に使用する関数の宣言

    // useState()の引数には、初期値を設定することができる
    const [count, setCount] = useState(0);

    // setCountの引数に値を入れることで状態を変更することができる
    return (
        <>  
            <div>{count}</div>
            <button onClick={() => setCount(count + 1)}>
                Click me
            </button>
        </>
    )
}
