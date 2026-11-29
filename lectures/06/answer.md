# 第6回 解答

# 第6回 解答

## 演習

- STEP 1 のツールの名前：`glossary_search_glossary`
- STEP 2 の [tool call]：`glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]：`fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
- STEP 4 の [tool call]：`aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview'})`
- 気づき・疑問：MCPを利用すると、ツールをエージェントに直接登録せずに外部から呼び出せることを確認した。また、Fetchサーバーは自分の環境で起動する一方、AWSのサーバーにはURLを通じて接続するという違いが分かった。

## 宿題

- 取り組んだレベル：実装
- やったこと：第3回で作成した`make_quiz`を`app/tools.py`に追加し、`app/mcp_server.py`からMCPツールとして公開した。また、指定された講義回に用語が存在しない場合、利用可能な回を表示するエラー処理を追加した。
- 結果：第2回では正常にクイズを生成できた。第99回を指定すると、MCP経由でエラーメッセージがモデルに渡され、利用可能な講義回を案内する回答が生成された。自動テストも21件すべて成功した。
- 気づき・疑問：MCPサーバー側にツールを追加するだけで、エージェント側のコードを変更せずに利用できた。また、エラーメッセージの内容によって、モデルがユーザーに返す案内も変わることを確認した。