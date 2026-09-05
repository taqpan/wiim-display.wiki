# アーキテクチャ

本書はアーキテクチャの前提と決定事項を記述する。判断の経緯・比較検討の結果・リスクは [ADR](ADR) を参照。

---

## 1. 前提

### 1.1 ハードウェアと性能予算

実行端末は Raspberry Pi 3 Model B（Cortex-A53 4コア 1.2GHz / RAM 1GB / 100M Ethernet / microSD）。
ボトルネックは CPU ではなく **RAM 1GB と Chromium のレンダリングコスト**である。

RAM 予算:

| 項目 | 目安 |
|---|---|
| OS + systemd + ネットワーク | ~120 MB |
| X11 + openbox | ~50 MB |
| Chromium（1タブ） | 300〜450 MB |
| Python サーバ | 40〜60 MB |
| tmpfs (`/dev/shm` 上の Chromium プロファイルとキャッシュ) | ~20 MB |
| 合計 / 実効 ~920 MB | ~570〜700 MB |

その他の制約:

- Cortex-A53 (BCM2837) は ARMv8 暗号拡張を持たず、TLS はソフトウェア実装で処理される
- GPU は VideoCore IV。`filter: blur()` / `backdrop-filter` は静止画でも高コスト
- microSD は書き込み速度・寿命の両面で制約があり、常時書き込みを避ける必要がある
- 内蔵 WiFi は 2.4GHz のみでレイテンシスパイクが出やすい
- 表示パネルは Freenove 5インチ (FNK0078 シリーズ)。実機で以下を確認済み
  - `display_auto_detect=1` により追加の overlay なしで `DSI-1` に `800x480` で認識される
  - 800x480 がネイティブの横向きであり、画面回転とタッチ座標変換は不要
  - バックライトは `/sys/class/backlight/10-0045/`（`type=raw`、`max_brightness=255`）。`0` で完全に消灯する
  - 輝度の応答は非線形で、実測では `30` は消灯と区別がつかず `64` で暗い表示になる。**減光表示に使える実効範囲は 64〜255** で、下端の約1/4は使えない
  - タッチは `10-0038 generic ft5x06`。バックライト・タッチともに I2C アドレスが公式 Raspberry Pi Touch Display と同一で、公式パネル向けの情報が適用できる

### 1.2 要件から導かれる前提

- **再生位置（プログレス）は表示しない** → `curpos` / `totlen` を扱わない
- **状態反映は数秒の遅延を許容する** → リアルタイム性のための機構を持たない
- **画面は動きのない静止レイアウト** → アニメーション由来の描画負荷を考慮しない
- **開発環境で CSS を手動調整できることを重視する** → ビルド不要、かつ実機・実 WiiM なしで見た目を詰められること

### 1.3 WiiM HTTP API（外部仕様）

ベースURL は `https://<WiiM-IP>/httpapi.asp?command=<コマンド>`。HTTPS 必須で、自己署名証明書のため証明書検証を無効化する。

使用コマンド:

| 用途 | コマンド | 備考 |
|---|---|---|
| 再生状態・音量・ミュート取得 | `getPlayerStatus` | ポーリングのメイン |
| 楽曲メタデータ取得 | `getMetaInfo` | 機種・ファームウェアにより精度差あり |
| 一時停止 | `setPlayerCmd:pause` | |
| 再生再開 | `setPlayerCmd:resume` | |
| 次の曲 | `setPlayerCmd:next` | AirPlay等外部ソース経由だとソースアプリの対応状況に依存 |
| 前の曲 | `setPlayerCmd:prev` | 同上 |
| 音量絶対値指定 | `setPlayerCmd:vol:<0-100>` | 相対指定 (`vol++`/`vol--`) より確実 |
| ミュートON / OFF | `setPlayerCmd:mute:1` / `setPlayerCmd:mute:0` | |

レスポンス（WiiM Pro 実測）:

- `getPlayerStatus` は平坦な JSON。`Title` / `Artist` / `Album` は16進エンコードされた UTF-8（大文字）で返るためデコードが必要
  - その他のフィールド: `status`（`play`/`pause`/`stop`）、`vol`（0-100）、`mute`（`0`/`1`）、`curpos` / `totlen` / `offset_pts`（ミリ秒）、`loop`、`mode`、`type`、`ch`、`eq`、`plicount`、`plicurr`、`alarmflag`、`vendor`
- `getMetaInfo` は `metaData` オブジェクト下にプレーンテキストで返る（16進エンコードなし）
  - フィールド: `title`、`artist`、`album`、`albumArtURI`、`subtitle`、`trackId`、`bitDepth`、`bitRate`、`sampleRate`
- アルバムアートURIは `getMetaInfo` の `albumArtURI` にのみ含まれる
- 数値も含めて全て文字列で返るため、利用側で変換する

`tools/check.py` による実機検証（2026-09-02、Spotify Connect 再生中）で確認した内容:

- `getPlayerStatus` が返すフィールドは上記の18個ちょうどで、過不足がない
- **`getPlayerStatus` の `Title` / `Artist` / `Album` は HTML エンティティを含む。** 16進デコード後の文字列が `Break &amp; Boost -` となる一方、`getMetaInfo` の同じ値は `Break & Boost -` で返る。`getPlayerStatus` 側の値を表示に使う場合はアンエスケープが必要
- **`metaData.subtitle` は値が無いとき `"unknow"` というリテラルを返す。** 空文字列ではないため、そのまま表示すると画面に出てしまう
- **アルバムアートは Spotify 経由で 640x640 / 約205KiB の JPEG。** [ADR-007](ADR#adr-007-アルバムアートはサーバ側で縮小してから配信する) が前提とする 1000〜1500px より小さいが、`ART_SIZE=400` への縮小とデコード量の削減という判断自体は変わらない
- **操作コマンドの反映は速く、ばらつきも小さい。** `setPlayerCmd` の HTTP 応答が median 61ms、状態への反映が median 126ms / max 133ms（有線 LAN 経由で20回）。`pause` / `resume` と `vol` でコマンド種別による差は観測されなかった。ただしこれは WiiM が正常応答している条件下の値であり、待機幅を固定値で決める根拠には使わない（[ADR-011](ADR#adr-011-操作コマンドのレスポンスで最新状態を返す確定は固定待機ではなく変化の検出で行う)）

コマンド送出から状態に反映されるまでの時間（`tools/check.py latency` で計測、有線 LAN、`vol` を交互に30回）:

| 項目 | 実測 |
|---|---|
| `setPlayerCmd` の HTTP 応答 | median 61 ms / max 68 ms |
| 送出から反映が確認できるまで | median 125 ms / p90 130 ms / max 133 ms |

- 反映は常に**送出後の最初の `getPlayerStatus` で既に完了している**。上表の値は再取得の往復時間（約65ms）を含んだ上限であり、実際の反映はこれより速い
- `pause` / `play` も同じ水準で、`vol` との差は観測されなかった
- **この計測は開発環境（WSL2 → 有線 LAN）のものである。** Pi 3 の実機とは経路が異なるため、実機での再計測が必要

制約:

- 公式ドキュメント外の非公式コマンドが多く、機種・ファームウェアバージョンによって挙動が変わりうる
- リアルタイムのイベント通知の仕組みはなく、ポーリング前提

---

## 2. 決定事項

### 2.1 全体構成

WiiM との通信・状態管理・画像変換をすべて Python 常駐プロセスに集約し、Chromium には静的な DOM を1枚描かせるだけにする。

```
┌─ Raspberry Pi 3 Model B ─────────────────────────────────┐
│  wiim-display.service (Python / aiohttp)                 │
│   ├ Poller task ──── HTTPS (keep-alive, 3s) ────► WiiM   │
│   ├ State (in-memory, rev付き)                           │
│   ├ ArtCache task (Pillowで縮小, LRU 16件)               │
│   └ HTTP :8080                                            │
│        ├ GET  /               → static/index.html         │
│        ├ GET  /static/*       → CSS / JS / SVG            │
│        ├ GET  /api/state      → 状態JSON                  │
│        ├ GET  /art/<hash>.jpg → 縮小済みアルバムアート     │
│        └ POST /api/command    → 操作、実行後の状態を返す   │
│                                                           │
│  wiim-kiosk.service : X11 + openbox + Chromium --kiosk    │
└───────────────────────────────────────────────────────────┘
                          ▲
          Chromium が 2秒ごとに /api/state を GET
```

サーバは WiiM を3秒ごとにポーリングし、ブラウザはサーバを2秒ごとにポーリングする。曲変更が画面に反映されるまでの最悪レイテンシは約6秒。

### 2.2 プロセス構成

systemd ユニットを2本に分ける。

| ユニット | 内容 |
|---|---|
| `wiim-display.service` | Python サーバ。`Restart=always` / `RestartSec=5` |
| `wiim-kiosk.service` | X11 + openbox + Chromium。`After=wiim-display.service`、`Restart=always` |

サーバの listen アドレスは既定で `127.0.0.1`。開発時のみ `SERVER_HOST` で `0.0.0.0` に切り替える。

### 2.3 ディレクトリ構成

```
src/wiim_display/
  config.py       # .env 読み込み
  wiim_client.py  # WiiM HTTP API クライアント
  state.py        # State dataclass + rev カウンタ
  poller.py       # 単一ポーリングタスク
  art.py          # アルバムアートの取得・縮小・LRUキャッシュ
  mock.py         # 開発モード用フィクスチャ
  server.py       # aiohttp ルーティング
  diag.py         # 管理パネルの診断情報
  power.py        # シャットダウン / 再起動
  probe.py        # 疎通確認CLI
static/           # Python パッケージ外に置く
  index.html
  app.css
  app.js
  placeholder.svg
tools/            # WiiM API 検証コマンド。プロダクトから独立させる
  wiim_raw.py
  check.py
docs/
```

`static/` を Python パッケージ外に置くのは、Pi 上で直接編集してブラウザをリロードするだけで見た目を変更できるようにするため。

`tools/` を `src/wiim_display/` から分けるのは、検証対象の実装を検証手段が共有しないようにするため（[ADR-019](ADR#adr-019-単体テストの枠組みを導入せず実機に対する検証コマンドで外部仕様を確かめる)）。

リポジトリ直下には開発環境の定義として `pyproject.toml` / `Dockerfile` / `compose.yaml` / `Taskfile.yml` を置く（[ADR-018](ADR#adr-018-開発環境を-docker-コンテナに閉じホストから-taskfile-で操作する)）。

### 2.4 状態モデル

サーバはプロセス内に単一の状態オブジェクトを保持する。永続化はしない。

```json
{
  "rev": 17,
  "status": "play",
  "vol": 42,
  "muted": false,
  "title": "曲名",
  "artist": "アーティスト",
  "album": "アルバム",
  "art": "/art/ab12cd34.jpg",
  "conn": "ok",
  "idle": false
}
```

- `rev` は状態が実際に変化したときだけインクリメントする。クライアントは `rev` が前回と同じなら DOM を更新しない
- `art` はアートが無い場合 `null`
- `conn` は `ok` / `stale`（連続失敗中、前回値を表示継続）/ `down`（長時間失敗）
  - `stale` は保持している前回値があることを前提とする。起動直後など一度も取得できていない間は `down` とする
- `idle` はバックライト消灯中を表す
- `curpos` / `totlen` は状態に含めない
- サーバは設定に応じて `power`（`ALLOW_POWER=1` のとき）と `assets_rev`（`DEV_MODE=1` のとき）を応答に加える。これらは状態ではなく機能の有効性を示すもので、`rev` の対象に含めない

### 2.5 ポーラー

ポーリングタスクはプロセス内に常に1本だけ持ち、クライアント接続数と独立させる。

- `aiohttp.ClientSession` と `SSLContext` はプロセス起動時に1回だけ生成して使い回す（TLS ハンドシェイクの再実行を避けるため）
- ポーリング間隔:

| 状態 | 間隔 |
|---|---|
| `play` | 3s |
| `pause` / `stop` | 5s |
| バックライト消灯中 | 15s |

- `getMetaInfo` は差分駆動で取得する。トリガは次のいずれか:
  - `getPlayerStatus` の `Title` / `Artist` の16進文字列が変化
  - `plicurr` が変化
  - `status` が `stop` / `pause` から `play` へ遷移
  - `conn` が `down` から復帰
- 通信失敗時は指数バックオフでポーリング間隔を広げる（3→6→12→… `POLL_MAX_INTERVAL` まで）。前回取得値は保持したまま `conn` のみ落とす

### 2.6 アルバムアート

`albumArtURI` をブラウザに直接渡さず、サーバ側で取得・縮小してから配信する。

処理:

1. トラック変化時に、ポーリングループとは別タスクで取得する
2. Pillow で開き、JPEG の場合は `Image.draft()` で DCT 段階から縮小デコードしたうえで `resize()` する
3. 表示実寸（`ART_SIZE`、既定 300×300）に合わせて JPEG 品質82で再エンコードする
4. URI の SHA-1 をキーにメモリ上で LRU 16件を保持する。microSD には書かない
5. `/art/<hash>.jpg` を `Cache-Control: public, max-age=31536000, immutable` で配信する

ぼかし背景が必要な場合は、サーバ側で小さい画像にブラーを焼き込んで別ハッシュとして配信する。CSS の `filter` / `backdrop-filter` は使わない。

縮小サイズは `config.py` で一元管理し、CSS の `--art-size` と一致させる。

### 2.7 HTTP エンドポイント

| メソッド | パス | 内容 |
|---|---|---|
| GET | `/` | `static/index.html` |
| GET | `/static/*` | CSS / JS / SVG。開発モードでは `Cache-Control: no-store` |
| GET | `/api/state` | 状態 JSON。開発モードでは `?mock=<scenario>` を受け付ける |
| GET | `/art/<hash>.jpg` | 縮小済みアルバムアート |
| POST | `/api/command` | 操作。コマンド送出 → 状態の変化を検出するまで `getPlayerStatus` を再取得 → その状態をレスポンスボディで返す |
| POST | `/api/wake` | 消灯からの復帰。操作を伴わない画面への接触を受ける |
| POST | `/api/power` | シャットダウン / 再起動。`ALLOW_POWER=1` のときのみ受け付け、それ以外は 403 |
| GET | `/api/diag` | 管理パネルの診断情報。パネルを開いたときにだけ取得する |
| GET | `/healthz` | 死活確認 |

`POST /api/command` が実行後の状態を返すことで、操作の即応性をポーリング周期と切り離す。

確定の待ち方は固定待機ではなく変化の検出とする（[ADR-011](ADR#adr-011-操作コマンドのレスポンスで最新状態を返す確定は固定待機ではなく変化の検出で行う)）。

| 設定 | 内容 |
|---|---|
| `COMMAND_CONFIRM_INTERVAL` | 送出後に `getPlayerStatus` を再取得する間隔。既定 0.1 秒 |
| `COMMAND_CONFIRM_TIMEOUT` | 変化を待つ上限。既定 1.0 秒 |

上限で打ち切った場合も最後に取得した状態を返し、エラーにはしない。クライアントは楽観的更新済みで、値がずれていても次のポーリングで収束する。打ち切りは「コマンドは受理されたが状態が変わらなかった」ことの検知にも使う（[R-3](ADR#r-3-外部ソース経由での曲送りが効かない)）。

リクエストボディは `action` と、必要な場合のみ `value` を持つ。

| `action` | `value` | 送出される `setPlayerCmd` |
|---|---|---|
| `play` | なし | `resume` |
| `pause` | なし | `pause` |
| `next` / `prev` | なし | `next` / `prev` |
| `vol` | 0〜100 の整数 | `vol:<value>` |
| `mute` | `true` / `false` | `mute:1` / `mute:0` |

レスポンスは状態 JSON に `confirmed` を加えたものとする。`confirmed` は上限内に変化を検出できたかを表し、`false` は「コマンドは受理されたが状態が変わらなかった」ことを示す。

`WIIM_MOCK=1` のときは WiiM に送出せず、状態を直接更新して返す。

### 2.8 フロントエンド

ビルド不要の素の HTML / CSS / JS とする。フレームワーク、Webフォント、外部リソースは使わない。

**状態は `<html>` 要素の `data-*` 属性に転写し、見た目の分岐はすべて CSS 側に持たせる。**
JS の責務は「状態を data 属性とテキストスロットに反映する」ことのみとする。

```html
<html data-status="play" data-muted="false" data-art="yes" data-conn="ok">
```

| 属性 | 値 |
|---|---|
| `data-status` | `play` / `pause` / `stop` |
| `data-muted` | `true` / `false` |
| `data-art` | `yes` / `no` |
| `data-conn` | `ok` / `stale` / `down` |
| `data-power` | `yes`（電源操作が有効なときのみ付く） |
| `data-dialog` | `power`（管理パネル表示中）/ `poweroff` / `reboot`（実行受理後）。無い場合はオーバーレイを出さない |
| `data-throttle` | `ok` / `past` / `now`。取得できない場合は付かない |

状態の `idle` は転写しない。消灯はバックライトで行い、画面の見た目は変えないため。

テキストは `data-slot` 属性で受け渡す。JS はクラス名を参照しない。

```html
<div class="track__title" data-slot="title"></div>
```

デザイン上の数値は `app.css` 冒頭の `:root` にカスタムプロパティとして集約する。

```css
:root {
  --screen-w: 800px;  --screen-h: 480px;
  --pad: 24px;        --gap: 20px;
  --art-size: 300px;  --art-radius: 8px;
  --fg: #f2f2f2;      --fg-dim: #9a9a9a;
  --bg: #0d0d0f;      --accent: #4ea1ff;
  --title-size: 34px; --artist-size: 24px; --album-size: 18px;
  --btn-size: 72px;
}
```

その他:

- 日本語表示は OS 側の `fonts-noto-cjk`（1ウェイト）を system font stack 経由で参照する。Webフォントは読み込まない
- 長いタイトルは `-webkit-line-clamp: 2` と省略記号で確定させる
- タッチ領域は 64px 以上を確保する
- `touch-action: manipulation` / `cursor: none` / `user-select: none` / `overscroll-behavior: none` を指定する
- 音量スライダーは 200ms スロットルし、絶対値で送信する
- 操作時はサーバ応答を待たずに楽観的更新を行い、レスポンスの状態で上書きする

#### 管理パネル

画面左下に電源アイコンを置き、タップで管理パネルをオーバーレイ表示する。診断情報の表示と電源操作を兼ねる。

表示する情報:

| 項目 | 取得元 |
|---|---|
| ホスト名 | `socket.gethostname()` |
| IPアドレス | 外向き経路のアドレス。UDP ソケットの `connect` で解決し、送信はしない |
| スロットリング状態 | `vcgencmd get_throttled`。判定を `data-throttle` に、生の値をテキストに出す |
| CPU 温度 | `/sys/class/thermal/thermal_zone0/temp` |
| メモリ空き / 総量 | `/proc/meminfo` の `MemAvailable` / `MemTotal` |

操作は「Shut down」「Restart」「Cancel」。

- **診断情報はパネルを開いたときにだけ `/api/diag` から取得する。** 常時ポーリングに載せると、静止画面という前提と RAM/CPU 予算を崩す
- 取得できない値は `null` で返し、画面には `-` を出す。開発環境には `vcgencmd` も thermal zone も存在しない
- スロットリングは「現在発生中」と「起動以降に発生」を区別する。Pi 3 では電源不足による電圧低下が実害として出るため、履歴が残っていること自体が判断材料になる
- アイコンは `ALLOW_POWER=1` のときだけ表示する。サーバは状態 JSON に `power: true` を加え、クライアントはそれを `data-power` に転写する
- **電源操作は確認を挟まずに実行しない。** タッチ操作で誤って電源が落ちることを防ぐ
- 実行を受理したら `data-dialog` を `poweroff` / `reboot` に変え、診断情報と選択肢を消して進行中の表示に切り替える。同時にポーリングを止める（サーバが停止に向かうため）
- 常用しない操作なので目立たせない。アイコンは小さく背景を持たせないが、タッチ領域は他のボタンと同じ 64px を確保する

### 2.9 開発モード

`DEV_MODE=1` のときのみ有効。WiiM 実機にも Pi 実機にも接続せず、ホストのブラウザで CSS を調整できる状態を維持する。

- **モック状態** (`WIIM_MOCK=1`): WiiM にアクセスせず固定フィクスチャを返す。ポーリングタスクを起動せず、アルバムアートは生成した画像を `/art/` から配信する
- **シナリオ切替** (`GET /api/state?mock=<name>`): 固定レイアウトが破綻しうる入力を網羅する
  - `normal` / `long_title_ja` / `long_artist` / `no_art` / `muted` / `vol_0` / `vol_100` / `stopped` / `stale` / `down` / `ascii_only`
  - シナリオはその場の応答としてのみ返し、保持している状態は置き換えない
  - 画面上部にシナリオ切替の dev バーを挿入する
- **CSS ホットリロード**: サーバが `static/` の mtime を監視し `/api/state` に `assets_rev` を含める。クライアントは変化を検知したら `<link>` の href にクエリを付け替える。ページはリロードせず、表示中の状態を保ったまま CSS だけを差し替える
- **`?frame=1`**: 800×480 の実寸枠とマスクを描画する

本番ビルドとの差分は `DEV_MODE` フラグ1つに留める。

### 2.10 OS / キオスク層

- **OS**: Raspberry Pi OS Lite (32bit / armhf)。デスクトップ環境は導入しない
- **表示層**: X11 + openbox + Chromium キオスク
- **Xorg 設定**: `/etc/X11/xorg.conf.d/` に `Option "UseGammaLUT" "off"` と `Option "AccelMethod" "msdri3"`（`modesetting`）、および `vc4` の `OutputClass` を置く。Raspberry Pi OS Lite には同梱されず、無いと X が正常にモードセットしたと報告しながらパネルに何も表示されない
- **Chromium 起動フラグ**:
  ```
  --kiosk --noerrdialogs --disable-infobars --disable-session-crashed-bubble
  --disable-features=Translate,MediaRouter --check-for-update-interval=31536000
  --renderer-process-limit=1 --disable-pinch --overscroll-history-navigation=0
  --password-store=basic --use-mock-keychain
  --user-data-dir=/dev/shm/kiosk --disk-cache-dir=/dev/shm/kiosk-cache
  --disk-cache-size=8388608
  ```
  GPU 関連のフラグは指定しない。Xorg は `modesetting` + glamor で VC4 V3D を使用できており、`--disable-gpu-compositing` を付けると画面が描画されない事例がある。
  `/dev/shm` は RAM を消費するため、ディスクキャッシュは 8MB に制限する。localhost 配信でキャッシュ対象はアルバムアート（30〜50KB × LRU 16件）のみであり、既定の上限は過大。
- **microSD 保護**:
  - `dphys-swapfile` を無効化し zram swap に置き換える
  - Chromium のプロファイルとディスクキャッシュを tmpfs (`/dev/shm`) に置く
  - journald を `Storage=volatile`（または `SystemMaxUse=50M`）にする
  - `noatime` でマウントする
- **画面**: `xset s off -dpms s noblank` でスクリーンセーバーと DPMS を無効化し、`unclutter` でカーソルを消す。消灯はバックライトで行うため DPMS は使わない
- **バックライト**: 消灯条件は「再生中でない」かつ「操作がない」状態が `IDLE_TIMEOUT` 続いたとき。消灯中はポーリングを 15s に落とす
  - **再生中は無操作が続いても消灯しない。** 再生が止まった時刻と最後に操作された時刻の新しいほうを起点として計時する
  - 復帰の契機は画面への接触（`POST /api/wake`）と操作（`POST /api/command`）の2つ。どちらも計時の起点を更新する
  - `BACKLIGHT_PATH`（`/sys/class/backlight/10-0045/brightness`）に `BACKLIGHT_LEVEL_ON` / `BACKLIGHT_LEVEL_IDLE` を書き込む
  - **サーバは起動時に必ず `BACKLIGHT_LEVEL_ON` を書き込む。** `systemd-backlight@.service` が輝度を永続化するため、アイドル消灯中に電源が切られると次回起動時に消灯状態が復元される。起動時の明示的な点灯がないと、故障と区別がつかない状態で立ち上がる
  - `max_brightness=255` の段階制御が可能なため、消灯（`0`）だけでなく減光した常時表示も設定だけで選べる
  - `BACKLIGHT_PATH` が空の場合、および書き込みに失敗した場合は制御を行わない（開発環境では前者になる）
  - サーバ終了時にも `BACKLIGHT_LEVEL_ON` を書き込む。消灯したまま停止すると輝度が永続化され、次回起動が真っ暗になる
- **ネットワーク**: 有線 LAN を使用する

---

## 3. 受け入れ基準

実機で以下を計測する。

| 項目 | 基準 |
|---|---|
| 定常CPU（再生中・画面表示中） | サーバ < 1%、Chromium < 3%（1コア比） |
| 総使用RAM | < 700 MB。zram 使用量が単調増加しないこと |
| タッチ → 視覚フィードバック | < 100 ms |
| タッチ → WiiM に反映 | < 700 ms |
| 曲変更 → 画面反映 | < 6 秒 |
| 24時間連続稼働 | Chromium の RSS が単調増加しないこと |

---

🤖 Generated with [Claude Code](https://claude.com/claude-code) (Claude Opus 5)
