```mermaid
flowchart LR
    CRM["CRMシステム"] --> P1["顧客抽出"] --> F1["顧客CSV"]
    WEB["Webアクセスログ"] --> P2["ログ収集"] --> F2["生ログ"]
    POS["POSシステム"] --> P3["売上抽出"] --> F3["売上CSV"]

    F1 --> P4["名寄せ"]
    F2 --> P5["セッション化"]
    F3 --> P6["売上整形"]
    CFG1["名寄せルール"] --> P4
    P4 --> DB1[("顧客マスタ")]
    P5 --> DB2[("行動DB")]
    P6 --> DB3[("売上DB")]

    %% 次の3行は、顧客マスタが先に並ぶようここに置く
    DB1 --> P7["顧客別集計"]
    DB2 --> P7
    DB3 --> P7
    P7 --> DB4[("顧客別サマリ")] --> P8["セグメント分け"] --> DB5[("セグメントDB")]
    DB5 --> P9["レポート作成"] --> F4["月次レポート"]
    CFG2["レポート設定"] --> P9

    class CRM,WEB,POS ext
    class P1,P2,P3,P4,P5,P6,P7,P8,P9 proc
    class F1,F2,F3,F4,CFG1,CFG2 file
    class DB1,DB2,DB3,DB4,DB5 db
```