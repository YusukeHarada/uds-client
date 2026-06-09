# CLAUDE.md

## プロジェクト概要

ISO 14229-1 (UDS) / ISO 13400-2 (DoIP) 対応の車載ECU診断ツール。  
CLI (`main.py`) と GUI (`gui_main.py`) の両方を提供し、TDD + ATDD で段階的に開発している。

## セットアップ

```bash
pip install -e ".[dev]"
```

## テスト実行

```bash
# ユニットテストのみ（高速・外部依存なし）
python -m pytest tests/unit/ -v

# 統合テスト（ECUシミュレータを自動起動）
python -m pytest tests/integration/ -v -s

# 全テスト
python -m pytest tests/ -v
```

> `pytest-qt` は GUI テスト用だが `libEGL.so.1` が必要。ヘッドレス環境では除外して実行:  
> `pip uninstall pytest-qt -y` するか `tests/atdd/test_step3_gui.py` を除いて実行。

## 動作確認 (実ECU不要)

```bash
# ターミナル1: ECUシミュレータ起動
python ecu_simulator.py

# ターミナル2: CLI
python main.py --ip 127.0.0.1 rdbi F190
python main.py --ip 127.0.0.1 session 03
python main.py --ip 127.0.0.1 read-dtc --subfn 02
```

## アーキテクチャ

```
[GUI (PySide6)]    [CLI (click)]
       │                │
       └────────┬────────┘
                │
     [DiagnosticService]      ← GUI/CLI共有ロジック (src/application/diagnostic_service.py)
                │
         [ProtocolBase]       ← Strategyパターン (src/protocol/protocol_base.py)
                │
         [DoIPProtocol]       ← doipclient ライブラリをラップ (src/protocol/doip.py)
```

- **UDSサービス層** (`src/uds/`): 各SIDが独立したクラス。`build_request()` でバイト列生成、`parse_response()` でパース。フレーム構築は `udsoncan` ライブラリに委ねる（自前でバイト列を組み立てない）。
- **NRC処理**: `src/uds/nrc.py` の `NRCDecoder.decode()` で一元管理。
- **ログ**: `src/logger/uds_logger.py` の `UDSLogger` が JSON Lines 形式で出力。

## ディレクトリ構成

```
├── main.py                          # CLIエントリポイント (click サブコマンド)
├── gui_main.py                      # GUIエントリポイント (PySide6)
├── ecu_simulator.py                 # ローカルテスト用 DoIP/UDS ECUシミュレータ
├── src/
│   ├── application/
│   │   └── diagnostic_service.py    # GUI/CLI共有ビジネスロジック
│   ├── protocol/
│   │   ├── protocol_base.py         # Strategy インターフェース (ABC)
│   │   └── doip.py                  # DoIP実装 (ISO 13400-2)
│   ├── uds/
│   │   ├── service_base.py          # 共通データモデル (Pydantic)
│   │   ├── nrc.py                   # NRC コード定義・変換
│   │   ├── diagnostic_session_control.py  # SID 0x10
│   │   ├── ecu_reset.py             # SID 0x11
│   │   ├── clear_dtc.py             # SID 0x14
│   │   ├── read_dtc_information.py  # SID 0x19
│   │   ├── read_data_by_identifier.py     # SID 0x22
│   │   ├── write_data_by_identifier.py    # SID 0x2E
│   │   ├── routine_control.py       # SID 0x31
│   │   └── tester_present.py        # SID 0x3E
│   └── logger/
│       └── uds_logger.py            # JSON Lines 構造化ログ
└── tests/
    ├── unit/                        # UDSサービス・NRC・CLIのユニットテスト
    ├── atdd/                        # ATDD (ストーリーベース受け入れテスト)
    └── integration/                 # ECUシミュレータを使った統合テスト
```

## 実装済みUDSサービス

| SID  | サービス                   | クラス                       |
|------|--------------------------|------------------------------|
| 0x10 | DiagnosticSessionControl | `DiagnosticSessionControl`  |
| 0x11 | ECUReset                 | `ECUReset`                  |
| 0x14 | ClearDiagnosticInformation | `ClearDTC`                |
| 0x19 | ReadDTCInformation (subfn 0x02/0x0A) | `ReadDTCInformation` |
| 0x22 | ReadDataByIdentifier     | `ReadDataByIdentifier`      |
| 0x2E | WriteDataByIdentifier    | `WriteDataByIdentifier`     |
| 0x31 | RoutineControl           | `RoutineControl`            |
| 0x3E | TesterPresent            | `TesterPresent`             |

## 新しいUDSサービスを追加するときのパターン

1. **`src/uds/<service>.py`** を作成:
   - `build_request(...) -> bytes`: `udsoncan.Request()` で組み立て、`request.get_payload()` を返す
   - `parse_response(raw: bytes) -> <Result>`: `udsoncan.Response.from_payload(raw)` でパース、`response.positive` で分岐
   - NRC メッセージは `NRCDecoder.decode(nrc)` を使う

2. **`src/uds/service_base.py`** に返却型 (Pydantic BaseModel) を追加

3. **`src/application/diagnostic_service.py`** にメソッドを追加

4. **`main.py`** に click サブコマンドを追加

5. **`ecu_simulator.py`** に対応する UDS ハンドラを追加（`handle_uds()` 内）

6. **`tests/unit/test_<service>.py`** を作成（`udsoncan.Response()` でテスト用ペイロードを生成）

7. **`tests/integration/`** に統合テストを追加

## 仕様準拠の重要ルール

### UDS (ISO 14229-1)
- 正常応答 SID = リクエスト SID + 0x40（`udsoncan` ライブラリが自動処理）
- 負常応答: SID 0x7F + 要求SID + NRCコード
- サブファンクションのビット7 (0x80) はサプレスビット（`& 0x7F` でサブファンクション値を取得）
- DiagnosticSessionControl の正常応答には P2ServerMax (2B, 1ms単位) と P2*ServerMax (2B, 25ms単位) が含まれる
- ECUReset のリセットタイプ: 0x01=hardReset, 0x02=keyOffOnReset, 0x03=softReset

### DoIP (ISO 13400-2)
- TCPポート 13400 (デフォルト)
- ヘッダ (8バイト): `[version(1B), ~version(1B), payloadType(2B), payloadLength(4B)]`
- Protocol Version: 0x02 (ISO 13400-2:2012)、inverse = `~version & 0xFF` = 0xFD
- 受信時に inverse version を検証する（不一致はフレーム破棄）
- 論理アドレス: クライアント 0x0E00、ECU 0x1000 (デフォルト)

## NRC コード表 (ISO 14229-1)

主要なコードは `src/uds/nrc.py` に定義。

| NRC  | 意味 |
|------|------|
| 0x10 | General Reject |
| 0x11 | Service Not Supported |
| 0x12 | Sub Function Not Supported |
| 0x13 | Incorrect Message Length Or Invalid Format |
| 0x22 | Conditions Not Correct |
| 0x24 | Request Sequence Error |
| 0x31 | Request Out Of Range |
| 0x33 | Security Access Denied |
| 0x35 | Invalid Key |
| 0x78 | requestCorrectlyReceivedResponsePending |
| 0x7E | Sub Function Not Supported In Active Session |
| 0x7F | Service Not Supported In Active Session |

## 将来の開発ステップ

| ステップ | 内容 | 状態 |
|---------|------|------|
| Step4  | DoIP通信強化（再接続・タイムアウト設定） | 未着手 |
| Step6  | SecurityAccess (0x27) | 未着手 |
| Step7  | UDSonCAN (ISO-TP + python-can) | 未着手 |

UDSonCAN を追加する場合は `ProtocolBase` を実装する `CANProtocol` クラスを `src/protocol/can.py` に作成し、`DiagnosticService` は変更不要。
