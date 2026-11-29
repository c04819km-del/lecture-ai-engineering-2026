# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：ツール: 7 個
 - glossary_search_glossary
 - fetch_fetch
 - aws_aws___read_documentation
 - aws_aws___search_documentation
 - aws_aws___list_regions
 - aws_aws___get_regional_availability
 - aws_aws___retrieve_skill

- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})

- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})

- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})

- 気づき・疑問：ツールに記載された記述を読み込み、要約などの作業を実行してくれている

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.py にツール説明の一文を追加
- 結果：変更前は質問「第2回では何を学びますか？」に対して、glossary_search_glossary("第2回")が呼ばれたが、
変更後はglossary_get_lecture_summary(lecture=2)が呼ばれた
- 気づき・疑問：ツールの説明文（プロンプト）は想像以上に重要で、コード本体を変えなくてもモデルの行動が変わる。
