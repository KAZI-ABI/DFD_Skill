# Mermaid → DFD-HTML スキル 配布物

Mermaidで書いた流れDFDを、隠し表で編集可能なHTMLにするための、Claude用スキル  
Yourdon & DeMarco 記法に沿った作法違反を警告として表示する

## 資材一覧

| ファイル | 内容 |
|---|---|
| `Skill.md` | スキル本体（Claudeに渡す手順書） |
| `input-sample.md` | 動作確認に使ったMermaid |
| `output-sample.html` | 上のサンプルから作ったHTML |
| `README.md` | このファイル |

## 使い方

1. `input-sample.md`を参考にDFD概略図をMermaid記法で作成
2. 作成したMermaidと `Skill.md` でClaudeへ作業依頼
    - プロンプト例「Skill.md に従って、次のMermaidをDFDのHTMLにしてください。対象システム名は「〇〇システム」、版は 1.0 です。」
3. 出来上がった `HTML` を、ブラウザで確認
4. `HTML` をテキストエディタで開き、隠し表を編集
