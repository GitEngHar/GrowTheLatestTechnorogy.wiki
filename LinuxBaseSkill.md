## Linuxでよく使われるコマンド

現在のディレクトリ位置を確認したい
---
`pwd`

<details>
<summary> 実行例 </summary>

```
### 現在 /root/GrowTheLatestTechnorogy/GLT-Reserve/LinuxBaseSkill に居ることを表しています
$ pwd
/root/GrowTheLatestTechnorogy/GLT-Reserve/LinuxBaseSkill
```

</details>


現在のディレクトリ内にあるアイテムがファイル・ディレクトリのどちらかを表示したい
---
`ls`

<details>
<summary> 実行例 </summary>

```
$ ls
README.md  items
```

</details>

#### 現在のディレクトリ内にあるファイル・ディレクトリの種類を確認したい
- 色で確認する
ssh先の環境で異なりますが、ファイル名は白、ディレクトリであれば色付き(青など)が多いです

- コマンドで確認する
`ls -l` で実行すると、1アイテムごとに `-rw-r--r--` などの文字が出力されます。これの一番左が `d` であればディレクトリ、 `f` であればファイルです
<details>
<summary> 実行例 </summary>

```
$ ls -l
total 4
-rw-r--r--    1 root     root          1299 Jul 23 01:27 README.md
drwxr-xr-x    2 root     root            56 Jul 23 01:27 items
```

</details> 

出力から特定の文字列に絞り込みたい
---
特定の文字列で絞り込むためには、絞り込むコマンドに出力を渡してあげる必要があります
コマンドの出力を別のコマンドに渡す場合は |(パイプ)を利用します

`ls | grep -e <検索文字列>`

<details>
<summary> 実行例 </summary>

```
$ ls | grep -e red
red
```

</details> 

#### 複数の文字列を検索対象としたい
`ls grep -e <検索対象> -e <検索対象>`

<details>
<summary> 実行例 </summary>

```
$ ls | grep -e red -e blue
blue
red
```

</details> 

#### 特定の文字列を含まない検索をしたい
`ls | grep -v -e <検索対象>`

<details>
<summary> 実行例 </summary>

```
$ ls| grep -v -e red
blue
green
yellow
```

</details> 

検索に条件を設定し出力を絞り込みたい
---
○○を含む文字列や、先頭の文字が○○な文字列などで絞り込む際は、正規表現を利用します
正規表現で指定できる種類については[こちら](https://www.megasoft.co.jp/mifes/seiki/meta.html)を参照してください
#### 先頭の文字列がsのものを出力したい
`<絞り込みたい対象を出力するコマンド> | grep -e ^s`

<details>
<summary> 実行例 </summary>

```
$ cat green | grep -e ^s
sage green
spruce
```

</details> 

#### 末尾の文字列がeの文字列を出力したい
`<絞り込みたい対象を出力するコマンド> | grep -e e$`

```

<details>
<summary> 実行例 </summary>

```
$ cat green | grep -e  e$
aquamarine
iron blue
jade
marine blue
olive
spruce
turquoise blue
```

</details> 