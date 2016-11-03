frontplateとは、フロントエンド開発の効率を上げるテンプレートの総称です。

複数のJSをまとめたり、Babelを使ったり、SASSを使ったり様々なコンパイル環境が出てきており、環境も様々になっています。

そこで、ある程度のビルド環境を共通化することで、プロジェクト間の差異を減らすことができるのではということで始まったテンプレートです。

## Dependence

frontplateを使うためにはNode.jsが必要です。

- [NodeJS](https://nodejs.org/) 5.0以上

## frontplateグループ

frontplateはCLIとテンプレートの２つで構成されています。

### CLI

SASSやJSなどをビルドするCLIです。テンプレートはこちらのCLIを使ってビルドされます。

- [frontplate-cli](https://github.com/frontainer/frontplate-cli): 

### テンプレート

基本テンプレートは以下のものがあります。また、独自でカスタマイズして作ることも可能です。
frontplateをベースにカスタマイズすると良いでしょう。

- [frontplate](https://github.com/frontainer/frontplate): 静的なWebサイトを作るためのテンプレート 
- [wp-frontplate](https://github.com/frontainer/wp-frontplate): Wordpressを用いたサイトを作るためのテンプレート 