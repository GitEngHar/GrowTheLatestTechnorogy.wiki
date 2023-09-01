# Linuxで○○したい

## 現在のディレクトリ位置を確認したい

コマンド : `pwd`

<details>
<summary> 実行例 </summary>

```bash
$ pwd
/root/GrowTheLatestTechnorogy/GLT-Reserve/LinuxBaseSkill
```

</details>

## ディレクトリの中身を表示したい

コマンド : `ls <表示したいディレクトリのパス>`

./ か何も指定しない場合は現在のディレクトリの中身を表示します

<details>
<summary> 実行例 </summary>

```bash
$ ls
README.md  items
```

</details>

### 現在のディレクトリ内にあるモノがファイル・ディレクトリのどちらかを確認したい

- 色で確認する
ssh先の環境で異なりますが、ファイル名は白、ディレクトリであれば色付き(青など)が多いです

- コマンドで確認する
`ls -l` で実行すると、1アイテムごとに `-rw-r--r--` などの文字が出力されます。これの一番左が `d` であればディレクトリ、 `f` であればファイルです

<details>
<summary> 実行例 </summary>

```bash
$ ls -l
total 4
-rw-r--r--    1 root     root          1299 Jul 23 01:27 README.md
drwxr-xr-x    2 root     root            56 Jul 23 01:27 items
```

</details>

## ファイルの中身を表示したい

コマンド : `cat <表示したいファイルのパス>`

<details>
<summary> 実行例 </summary>

```bash
$ cat green
apple green
aquamarine
avocado
billiard green
bottle green
celadon
chartreuse green
cobalt green
emerald
ever green
forest green
grass green
green
iron blue
ivy green
jade
jasper green
laurel green
leaf green
malachite green
marine blue
moss green
olive
parrot green
peppermint green
sage green
spruce
teal green
turquoise blue
turquoise green
viridian
```

</details>

## `index.html` ファイルを作成したい

コマンド : `touch index.html`

現在のディレクトリに中身が空の `index.htmlファイル` を作成します

<details>
<summary> 実行例 </summary>

```bash
$ touch index.html
$ ls
index.html
```

ls でindex.htmlファイルが作成されていることが分かります
</details>

## `index.html` に全てのユーザーが実行・閲覧・書き込みできる権限を付与したい

コマンド : `chmod 777 index.html`

カレントディレクトリに全てのユーザーが実行・閲覧・書き込みできるよう、ファイルの権限を編集します  
セキュリティ上あまり良くないので適切な権限付与については以下の資料で確認しておくといいと思います

<a href='https://wa3.i-3-i.info/word11204.html'>chmod【コマンド】とは｜「分かりそう」で「分からない」でも「分かった」気になれるIT用語辞典</a>

<details>
<summary> 実行例 </summary>

項番1で検索した内容はファイルなので、ファイルが存在しているディレクトリまで移動します

```bash
$ chmod 777 index.html
$ ls -l
total 0
-rwxrwxrwx    1 root     root             0 Sep  1 00:53 index.html
```

権限付与した対象ファイルが `-rwxrwxrwx` となっている

</details>

## 名前(ファイル名、ディレクトリ名等)で絞り込みたい

コマンド : `ls | grep -e <検索文字列>`

特定の文字列で絞り込むためには、絞り込むコマンドに出力を渡してあげる必要があります
コマンドの出力を別のコマンドに渡す場合は |(パイプ)を利用します

<details>
<summary> 実行例 </summary>

```bash
$ ls | grep -e red
red
```

</details>

### 複数の文字列を検索対象としたい

`ls grep -e <検索対象> -e <検索対象>`

<details>
<summary> 実行例 </summary>

```bash
$ ls | grep -e red -e blue
blue
red
```

</details>

### 特定の文字列を含まない検索をしたい

`ls | grep -v -e <検索対象>`

<details>
<summary> 実行例 </summary>

```bash
$ ls| grep -v -e red
blue
green
yellow
```

</details> 

## ファイルの中身を検索条件で絞り込みたい

○○を含む文字列や、先頭の文字が○○な文字列などで絞り込む際は、正規表現を利用します

正規表現で指定できる種類については[こちら](https://www.megasoft.co.jp/mifes/seiki/meta.html)を参照してください

### 先頭の文字列がsのものを出力したい

コマンド : `cat <ファイル名> | grep -e ^<先頭の文字列>`

<details>
<summary> 実行例 </summary>

```bash
$ cat green | grep -e ^s
sage green
spruce
```

</details>

### 末尾の文字列がeの文字列を出力したい

コマンド : `<絞り込みたい対象を出力するコマンド> | grep -e e$`

<details>
<summary> 実行例 </summary>

```bash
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

他にも[色んな絞り込み方](https://bi.biopapyrus.jp/os/linux/grep.html)があるので確認してみてください

## Q&A

### 確認したいファイルが見つかりません

1. `find` コマンドを活用して目的のファイルがどこにあるのか確認してみましょう
`find (検索を開始したい位置) -name <検索対象の文字>`

<details>
<summary> 実行例 </summary>

```bash
### /はrootディレクトリであり、一番上すなわち、端末全体からredファイルがないかを確認しています
$ find / -name red
/root/GrowTheLatestTechnorogy/GLT-Reserve/LinuxBaseSkill/items/red ※ここにある
```

</details>

2. 自分の今いる場所を確認しましょう

コマンド : `pwd`

今いる場所が目的のファイルを確認できる場所にいない可能性が高いので確認してみましょう

<details>
<summary> 実行例 </summary>

項番1を確認するとitemsディレクトリの中にあることが分かります。
即ち現在の場所からではredファイルを確認することができません。

```bash
$ pwd
/root/GrowTheLatestTechnorogy/GLT-Reserve/LinuxBaseSkill
```

</details>

3. 最後に対象ファイルを確認できる場所に移動しましょう

コマンド : `cd <findで出力されたパス>`

<details>
<summary> 実行例 </summary>

項番1で検索した内容はファイルなので、ファイルが存在しているディレクトリまで移動します

```bash
cd /root/GrowTheLatestTechnorogy/GLT-Reserve/LinuxBaseSkill/items/
```

</details>
