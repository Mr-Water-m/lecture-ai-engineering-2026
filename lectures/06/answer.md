# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：
    [tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：
    [tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})- STEP 4 の [tool call]：
    [tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})
    [tool call]   aws_aws___search_documentation({'search_phrase': 'What is S3 Versioning', 'topics': ['general']})
- 気づき・疑問：
  - エージェント本体のコードを変更せず，設定ファイルにMCPサーバーを追加するだけで，利用できるツールを1個から7個に増やすことができた．
  - 自作サーバー，公開されているサーバー，外部で動作するサーバーを共通の仕組みで利用できることを確認した．
  - STEP 4では，日本語で検索した後に英語で再検索していた．モデルがどのような基準で最初の検索結果を判断し，再検索を行ったのかが気になった．

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：
  - app/mcp_server.py に以下の1行を追加し，get_lecture_summary をMCPサーバーのツールとして公開した．
    ```python
    server.tool()(tools.get_lecture_summary)
    ```
  - --list-tools を実行し，追加したツールが一覧に表示されることを確認した．
  - --trace を用いて「第2回では何を学びますか？」と質問し，ツールの呼び出しを確認した．
  - pytest を実行し，既存の機能に問題がないか確認した．

- 結果：
  - モデルから利用できるツールが7個から8個に増加した．
  - glossary_get_lecture_summary がツール一覧に追加された．
  - 以下のツールの呼び出しが確認できた．
    ```
    [tool call]   glossary_get_lecture_summary({'lecture': 2})
    ```
  - 第2回の講義内容であるファインチューニングとLoRAについて，取得した講義概要に基づく回答が生成された．
  - 入力トークン数は5,942，出力トークン数は231，モデル応答回数は2回であった．
  - テスト結果は以下のとおりであり，21件すべて成功した．
    ```
    21 passed in 4.40s
    ```

- 気づき・疑問：
  - エージェント側のコードや設定を変更せず，MCPサーバー側に1行追加するだけで，新しいツールを利用できることが確認できた．
  - MCPを利用することで，ツールとエージェントを分離して管理でき，機能の追加や保守が容易になると感じた．
  - 今回は8個のツールの中から適切なツールが選択されたが，ツールの数がさらに増えた場合，選択の精度やトークン消費量にどのような影響が生じるのか気になった．