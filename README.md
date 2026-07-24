# f9p_rtk_rover

u-blox ZED-F9P をローバーとして動作させる Python クライアント。NMEA / UBX メッセージを読み取りつつ、NTRIP キャスターまたはローカル基準局 F9P から受信した RTCM3 補正データを受信機にフィードする。

## 機能

- シリアル経由で ZED-F9P の GGA / NAV-PVT を解析・表示
- GGA の Quality からフィックス状態（RTK FIXED / RTK FLOAT / DGNSS / 3D など）を判定
- RTCM3 補正データのソースを2系統サポート（排他）:
  - **NTRIPキャスター**: HTTP接続で受信、VRS対応として GGA を定期送信
  - **基準局F9Pのシリアル**: ローカル基準局から直接 RTCM3 を取り込みローバーへ転送
- RTCM ソース指定がなければローカル受信のみで動作
- **GNSSコンパス（Moving Base）**: 基準局F9Pを Moving Base として使い、2アンテナ間の方位を算出（`UBX-NAV-RELPOSNED`）。Web UI にコンパス表示、`$GPHDT` を NMEA 転送
- 切断時の自動再接続

## システム構成

```mermaid
flowchart LR
    subgraph SRC["RTCM ソース（いずれか一方）"]
        NTRIP["NTRIP キャスター<br/>(HTTP/TCP)"]
        BASE["基準局 F9P<br/>(USB シリアル)"]
    end

    subgraph APP["f9p_rtk_rover.py"]
        NW["ntrip_worker<br/>スレッド"]
        BW["base_serial_worker<br/>スレッド"]
        MAIN["main ループ<br/>UBXReader"]
        WS["WebServer<br/>Flask + SSE<br/>スレッド"]
    end

    ROVER["ローバー F9P<br/>(USB シリアル)"]
    BROWSER["ブラウザ<br/>Leaflet + EventSource"]
    EXT["外部GIS/GNSSアプリ<br/>QGIS / Mission Planner / OpenCPN 等"]

    subgraph APP
        NW
        BW
        MAIN
        WS
        FWD["NmeaForwarder<br/>UDP送信 + TCPサーバー"]
    end

    NTRIP -- "RTCM3" --> NW
    BASE  -- "RTCM3" --> BW
    NW    -- "write" --> ROVER
    BW    -- "write" --> ROVER
    ROVER -- "NMEA / UBX" --> MAIN
    MAIN  -- "GGA（VRS用）" --> NW
    MAIN  -- "publish(state)" --> WS
    MAIN  -- "forward(NMEA)" --> FWD
    WS    -- "SSE / HTTP" --> BROWSER
    FWD   -- "NMEA over UDP / TCP" --> EXT
```

- RTCMソースは NTRIP か 基準局シリアルのいずれか一方（同時指定はエラー）。
- ローバーから受信した NMEA(GGA) は、NTRIP 利用時のみキャスターへ送り返される（VRS対応）。
- `--web` 指定時のみ WebServer スレッドが起動し、ブラウザに測位状態を SSE で配信する。
- `--nmea-udp` / `--nmea-tcp-port` 指定時のみ NmeaForwarder が起動し、ローバーの NMEA を外部GIS/GNSSアプリへ転送する。

## 動作環境

- Python 3.8 以上
- ZED-F9P など u-blox F9 系受信機（USB シリアル接続）

## インストール

```bash
pip install -r requirements.txt
```

依存ライブラリ:

- `pyserial`
- `pyubx2`
- `flask`（Web UI 利用時のみ。`--web` を指定しなければ未使用でも動作）

## 使い方

### 1. ローカルのみ（NTRIP 無効）

```bash
python f9p_rtk_rover.py --serial COM9 --baud 115200
```

### 2. NTRIP クライアントとして利用

```bash
python f9p_rtk_rover.py ^
  --serial COM9 ^
  --baud 115200 ^
  --host rtk2go.example.com ^
  --port 2101 ^
  --mountpoint MOUNT_NAME ^
  --user USERNAME ^
  --password PASSWORD
```

`--host` と `--mountpoint` の両方が指定された場合のみ NTRIP スレッドが起動する。

### 3. 基準局F9Pをシリアル直結して使う

PC に USB シリアル接続した基準局 F9P から RTCM3 を読み取り、ローバー F9P のシリアルへ転送する。NTRIP プロトコル不要。

```bash
python f9p_rtk_rover.py ^
  --serial COM9 ^
  --baud 115200 ^
  --base-serial COM10 ^
  --base-baud 115200
```

`--base-serial` は `--host` / `--mountpoint` とは排他。同時指定するとエラー終了する。基準局 F9P 側は u-center 等で base mode に設定し、UART/USB から RTCM3 が出力されている必要がある。

### 4. Web UI で測位結果をブラウザ表示

`--web` を付けると Flask + SSE による軽量Webサーバーが起動し、ブラウザでリアルタイムに測位結果（地図 + 軌跡 + ステータス）を確認できる。初回起動時に Leaflet を `static/vendor/leaflet/` に自動ダウンロードする（インターネット必要）。

```bash
python f9p_rtk_rover.py ^
  --serial COM8 ^
  --baud 230400 ^
  --base-serial COM9 ^
  --base-baud 230400 ^
  --web ^
  --web-port 8765
```

ブラウザで `http://127.0.0.1:8765/` を開くと、地図上に現在位置がプロットされ、軌跡が描画される。RTKステータスはバッジ色で識別可能（緑=FIXED / 橙=FLOAT / 青=DGNSS / 赤=NO FIX）。

| エンドポイント | 内容 |
|------|------|
| `GET /` | UI (index.html) |
| `GET /api/state` | 現在の測位スナップショット + 軌跡 (JSON) |
| `GET /api/stream` | Server-Sent Events での測位データ配信 |

### 5. 外部GIS/GNSSアプリへ NMEA を転送

ローバーから受信した NMEA を UDP / TCP で外部アプリに転送する。プロトコルは **NMEA 0183**（GIS/GNSS界の事実上の標準）なので、QGIS / Mission Planner / u-center / OpenCPN などが追加コードなしで受信できる。

#### UDP転送（複数同時可、ブロードキャスト可）

```bash
python f9p_rtk_rover.py ^
  --serial COM8 ^
  --baud 230400 ^
  --base-serial COM9 ^
  --base-baud 230400 ^
  --nmea-udp 127.0.0.1:10110 ^
  --nmea-udp 192.168.1.255:10110
```

#### TCPサーバとして配信（受信側がクライアントとして接続）

```bash
python f9p_rtk_rover.py ^
  --serial COM8 ^
  --baud 230400 ^
  --base-serial COM9 ^
  --base-baud 230400 ^
  --nmea-tcp-port 10110
```

#### 送信するセンテンスをフィルタする場合

```bash
python f9p_rtk_rover.py --serial COM8 --baud 230400 ^
  --nmea-udp 127.0.0.1:10110 ^
  --nmea-sentences GGA,RMC,VTG
```

`10110` は NMEA 用に広く使われるポート番号。受信側アプリで「NMEA over UDP/TCP」入力として上記ホスト・ポートを指定する。

### 6. GNSSコンパス（Moving Base で方位を取得）

F9P 2台とアンテナ2本を使い、基準局F9Pを **Moving Base** として動作させると、2アンテナ間の方位（heading）が得られる。基準局・ローバーとも移動してよいのが通常RTKとの違いで、車両・船・ロボットの機首方位に使える。位置(RTK)は使わず方位のみを取得する構成。

データ経路は「基準局シリアル直結」（上記3）と同じで、起動コマンドも同じ。方位は `UBX-NAV-RELPOSNED` から取得し、`--web` 指定時はコンパス表示、NMEA転送指定時は `$GPHDT`（真方位）を出力する。

```bash
python f9p_rtk_rover.py ^
  --serial COM9 ^
  --baud 230400 ^
  --base-serial COM8 ^
  --base-baud 230400 ^
  --web ^
  --nmea-tcp-port 10110
```

> **注**: `--nmea-sentences` でフィルタする場合、方位を外部転送するには `HDT` を含めること（例: `--nmea-sentences GGA,HDT`）。既定（全センテンス）ならそのまま流れる。

#### u-center 設定（実機で必須・コード外）

Moving Base はアプリ側だけでは成立しない。両F9Pを u-center で以下に設定する。

**基準局F9P（Moving Base 側）** — PC へ繋ぐ UART/USB の出力を ON:

| メッセージ | 用途 |
|-----------|------|
| **RTCM 4072.0** | u-blox 独自。**これが無いと Moving Base 不成立**（必須） |
| RTCM 1077 / 1087 / 1097 / 1127 | GPS / GLONASS / Galileo / BeiDou の観測データ（使う衛星系のみでも可） |
| RTCM 1230 | GLONASS コードバイアス |

- ※ 通常RTKと異なり **1005（固定基準点座標）は不要**（基準局が動くため）。

**ローバーF9P** — USB 出力を ON:

- **UBX-NAV-RELPOSNED**（方位はここに入る）
- 既存の GGA も維持（Web地図・NTRIP併用時に必要）

**両機共通:**

- `CFG-RATE` で航法レートを一致させる（例: 両方 8Hz）
- 2アンテナのベースライン長は **0.5〜1m** 推奨（長いほど高精度）。両アンテナは強固に固定する

設定後、`relPosHeadingValid` が有効になると Web UI のコンパス針が回り、TCP/UDP へ `$GPHDT` が流れる。RTK FIXED（`carrSoln=2`）で方位精度は概ね 0.4°（ベースライン1m時）。

## オプション

| オプション | 既定値 | 説明 |
|------------|--------|------|
| `--serial` | （必須） | ローバーF9Pのシリアルポート（例: `COM9`, `/dev/ttyACM0`） |
| `--baud` | `115200` | ローバーF9Pのボーレート |
| `--host` | `None` | NTRIP キャスターのホスト名 |
| `--port` | `2101` | NTRIP キャスターのポート |
| `--mountpoint` | `None` | マウントポイント名 |
| `--user` | `None` | NTRIP 認証ユーザー |
| `--password` | `None` | NTRIP 認証パスワード |
| `--base-serial` | `None` | 基準局F9Pのシリアルポート（NTRIPと排他） |
| `--base-baud` | `115200` | 基準局F9Pのボーレート |
| `--gga-interval` | `10.0` | GGA を NTRIP キャスターへ送る間隔（秒） |
| `--reconnect-interval` | `5.0` | 切断時の再接続待機時間（秒、NTRIP/基準局共通） |
| `--verbose` | `False` | NAV-PVT や RTCM 受信量の詳細ログを出力 |
| `--web` | `False` | Web UI サーバーを起動する |
| `--web-host` | `127.0.0.1` | Web サーバーのバインドアドレス |
| `--web-port` | `8000` | Web サーバーのポート |
| `--nmea-udp` | `None` | NMEA UDP転送先 `HOST:PORT`（複数指定可、ブロードキャスト可） |
| `--nmea-tcp-port` | `None` | NMEA配信用TCPサーバーの待受ポート |
| `--nmea-tcp-host` | `0.0.0.0` | NMEA配信用TCPサーバーのバインドアドレス |
| `--nmea-sentences` | `None` | 転送するNMEAセンテンスをカンマ区切り指定（例: `GGA,RMC`） |

## 出力例

```
reading GNSS messages...
[NTRIP] connecting...
[NTRIP] connected
ICY 200 OK
RTK FIXED | lat=35.68123600, lon=139.76712500, alt=40.0m, sats=22, hdop=0.6, RTCM=1024 bytes, age=0.2s
```

Moving Base（GNSSコンパス）利用時は方位も出力される:

```
HEADING FIXED | hdg=123.4deg, baseline=1.00m
```

## 停止方法

`Ctrl+C` で終了。シリアルポートと NTRIP 接続はクローズされる。

## ライセンス

未指定。
