# gbc24 (AVR版 / Vial)

24キー + ロータリーエンコーダ + ポインティングデバイス(ジョイスティック / PMW3360トラックボール 交換式)のマクロパッド。

* Keyboard Maintainer: [kushima8](https://github.com/kushima8)
* MCU: ATmega32u4 / Bootloader: caterina (Pro Micro)
* ベースファームウェア: [kushima8/vial-qmk](https://github.com/kushima8/vial-qmk) (`kb2040` ブランチ)
* キーマップ: `vial` (`keymaps/vial/`、Vial の定義は `vial.json`)

## Vial 固有の設定

* `VIAL_ENABLE = yes` (`rules.mk`)。追加キーコードは `vial.json` の `customKeycodes` で定義している(32 個目までは QMK版の `gbc24.json` と同じ順序。その後ろの 12 個はフリック入力の行キー)。容量節約のため `name` は書かない。Web版の Vial は英数字以外を表示できないので、`shortName` は英数字だけで書く。
* Vial のアンロック操作: マトリクス (0,0) と (0,1) のキー(左上から1番目と2番目のキー)を同時に押す(`VIAL_UNLOCK_COMBO_ROWS` / `VIAL_UNLOCK_COMBO_COLS`)。
* `QMK_SETTINGS = no`。QMK 版と機能を揃えるため Vial の「QMK Settings」は使えない (有効にすると keycode_config のスタブが外れ AVR 版がフラッシュに入らなくなる)。トラックボール構成の `AUTO_MOUSE_DELAY` は固定 200ms。


## ポインティング入力の切り替え (コンパイル時)

ジョイスティック接続部を交換して PMW3360 センサ搭載トラックボールを装着できる。
どちらを使うかは **rules.mk 内のブロックのコメントアウト** で切り替える。

| 設定値 | 構成 | 使用ピン |
|---|---|---|
| `joystick` (デフォルト) | アナログジョイスティック(DIGI/MOUS/ANLG 3モード) | X=F6, Y=F7 (ADC) |
| `trackball` | PMW3360 トラックボール | SCK=B1, MOSI=B2, MISO=B3, NCS=F7 |

### 切り替え方法

`keyboards/gbc/gbc24/rules.mk` に【A】ジョイスティック構成と【B】トラックボール構成の2ブロックがある。

* **ジョイスティックを使う**: 【A】を有効化し、【B】を全てコメントアウト(デフォルト状態)
* **トラックボールを使う**: 【A】を全てコメントアウトし、【B】の `#` を外す

トラックボール構成の例:

    # 【A】アナログジョイスティック構成 (デフォルト)
    #JOYSTICK_ENABLE = yes

    # 【B】PMW3360 トラックボール構成 (lib/gbc 経由)
    JOYSTICK_ENABLE = no
    POINTING_DEVICE_ENABLE = yes
    POINTING_DEVICE_DRIVER = custom
    SRC += drivers/pmw3360/pmw3360.c
    SRC += lib/gbc/gbc.c
    QUANTUM_LIB_SRC += spi_master.c
    LTO_ENABLE = yes
    OPT_DEFS += -DGBC_CORE_ENABLE
    VIAL_JSON = $(KEYMAP_PATH)/vial_trackball.json
    TAP_DANCE_ENABLE = yes

書き換え後は通常どおりビルドする:

    make gbc/gbc24:vial

### trackball ビルドでの注意点

* ハードウェア SPI が B1(SCK)/B2(MOSI) を使用するため、**ジョイスティックの押し込みスイッチ (B2, GND=B1) は併用不可**。押し込みの読み取り (`gbc24.c` の `matrix_init_kb` / `duplex_scan_raw_post_kb`) は `JOYSTICK_ENABLE` 時のみコンパイルされる。
* `JOYSTICK_ENABLE = no` になるため、JOY_DIGI / JOY_MOUS / JOY_ANLG / JOY_SPD_UP / JOY_SPD_DN / JOY_DZ_UP / JOY_DZ_DN / JOY_DZ_RST / JOY_CALIBRATION / JOY_DIAG / JOY_TH_UP / JOY_TH_DN / JOY_TH_RST / FLICK_TOG キーコードは無効(キーマップは共通のままコンパイル可能)。
* 文字入力は、トラックボール構成ではトグル入力 (行キーの連打) だけが使える。スティックを倒せないため、`FLICK_TOG` によらず常にオン。行キーを押した時点で文字を出し、や行は や → ゆ → よ → （ → ） の順。処理は `lib/joystick_user/joystick_user.c` の `#else /* トラックボール構成 */` 側。
* センサーへのアクセスとトラックボール用キーコード (BALL_CFG_RST など) の処理は `lib/gbc/gbc.c` が行う。gbc.c が custom pointing device driver を提供するため、`drivers/pmw3360/pmw3360_pointing_device_driver.c` は使わない。
* `GBC_CORE_ENABLE` は gbc24.c 側の軸補正を無効化するためのフラグ (gbc.c 側で同じ向きの補正を行うため、二重に補正しないよう必ず定義する)。
* トラックボールのカーソル移動はマウス HID として送信される。クリックは KC_MS_BTN1 等(MOUSEKEY)で行う。
* フラッシュ節約のため LTO_ENABLE = yes を有効にする(【B】ブロックに含まれる)。
* PMW3360 ドライバは同梱の `drivers/pmw3360/` を使用(NCS デフォルト = F7)。
* 本ドライバ差し替えにより REEX 系キーボードはコンパイル不可になる場合がある(許容)。

## Bootloader / Bootmagic

ブートローダーに入る方法:

* **Physical reset button**: 基板上面のリセットボタンを押す(Caterina ブートローダーの Pro Micro は素早く2回押す。RP2040 も素早く2回押しで RPI-RP2 ドライブが出る)。
* **Keycode in layout**: `QK_BOOT` を割り当てたキーを押す。
* **Bootmagic Lite**: 上段の左端と右端のキー (マトリクス (0,0) と (1,2)) の 2 つだけを押しながら USB を接続する。左上キーだけを押した場合や、ほかのキーも押されている場合は何もせず通常どおり起動する (誤操作で設定が消えるのを防ぐため、`gbc24.c` で判定を上書きしている)。**EEPROM が初期化され (Remap/Vial のキー配置、ジョイスティック設定、トラックボール設定が消える)**、そのままブートローダーに入る。ジョイスティックのキャリブレーション値だけは消えない (消すには `JOY_CALIBRATION` 2 秒長押し)。

`rules.mk` の `BOOTMAGIC_ENABLE` は `VIA_ENABLE = yes` によって強制的に `yes` にされるため、`no` と書いても無効化できない。

## フリック入力とトグル入力のキーの番号

| キー | QMK 版 (Remap) | Vial 版 |
|---|---|---|
| `FLICK_AA` (かな⇔英字) | `QK_KB_30` (0x7E1E) | 同じ |
| `FLICK_TOG` (トグル入力 オン⇔オフ) | `QK_KB_31` (0x7E1F) | 同じ |
| 行キー 12 個 | `QK_USER_0`〜`QK_USER_11` (0x7E40〜0x7E4B。Remap の「User 0」〜「User 11」) | `QK_KB_31` の次の 12 個 (0x7E20〜0x7E2B) |

* 行キーの番号だけは、版によって違う (Vial は `QK_USER` を一覧に出さないため)。処理の本体 (`lib/joystick_user`) は 4 構成で同じファイル。
* `QK_KB_0`〜`QK_KB_31` は使い切った。QMK 版にキーを足すときは `QK_USER_12` 以降を使う。
* Vial 版の行キーは、トグル入力を入れる前のファームでは 0x7E1F〜0x7E2A だった。GBC24 Viewer は、情報応答 [6] の bit5 (`gbc24.h`) でどちらかを見分けている。Vial 版の番号をまた動かすときは、Viewer (Windows / Android / ブラウザ) も直すこと。

## コンパイラについて (フラッシュ節約の追加オプション)

ATmega32U4 のフラッシュは 28672 バイトまで。Vial 版 AVR は、トグル入力を足した時点 (2026-12) で標準の設定では入らなくなったため、`rules.mk` の `GBC24_SIZE_OPTS` で GCC に追加オプションを渡している。

* 使うコンパイラ: **avr-gcc 7.3.0** (Ubuntu の `gcc-avr` パッケージ)。版が変わると大きさも変わる。
* 追加オプションは、Vial 版 AVR の 3 構成で共通。QMK 版と RP2040 版は標準の設定のまま。
* LTO (リンク時にまとめて最適化) を使っているので、`OPT_DEFS` (コンパイル) と `LDFLAGS` (リンク) の両方に渡す。片方だけでは効かない。

### 大きさの実測値 (上限 28672)

| 構成 | 追加なし | 追加あり | 空き |
|---|---|---|---|
| ジョイスティック (OLED 有効・タップダンス無効) | 28850 (178 超過) | 28340 | 332 |
| ジョイスティック (OLED 無効・タップダンス有効) | 28876 (204 超過) | 28234 | 438 |
| トラックボール (OLED・タップダンス両方有効) | 29172 (500 超過) | 28612 | **60** |

同じソースでも、ビルドの日時と Vial の `BUILD_ID` で数バイト変わる。

### 追加オプションの意味と効き目

「効き目」は、それだけを外したときに増えるバイト数 (マイナスは、外したほうが小さくなる)。左から、ジョイスティック (OLED) / ジョイスティック (タップダンス) / トラックボール。組み合わせで変わるので、コードを変えたら測り直す。

| オプション | 意味 | OLED | タップダンス | トラックボール |
|---|---|---|---|---|
| `-fno-move-loop-invariants` | ループの中で変わらない計算を、外へ出さない | 366 | 302 | 330 |
| `-fno-gcse` | 同じ計算の結果を覚えて使い回す最適化 (GCSE) をしない | 360 | 396 | 206 |
| `-mstrict-X` | X レジスタを単純な読み書きだけに使う (AVR 専用) | 176 | 156 | 96 |
| `-fira-algorithm=priority` | レジスタの割り当て方を変える | 70 | 66 | 82 |
| `-fno-tree-sink` | 計算を、使う直前へ移さない | 38 | 76 | 28 |
| `-fno-tree-loop-ivcanon` | ループに専用の回数カウンターを足さない | 32 | 30 | 38 |
| `-fno-expensive-optimizations` | 時間のかかる細かい最適化をしない | 38 | 12 | 50 |
| `-frename-registers` | 空いているレジスタに付け替えて、無駄な写しを減らす | 16 | 24 | 20 |
| `-fno-shrink-wrap` | レジスタの退避を一部の経路だけに狭めない | 6 | 4 | 6 |
| `-fno-tree-coalesce-vars` | 別々の変数を 1 つのレジスタにまとめない | 16 | -54 | 50 |
| `-fno-early-inlining` | 早い段階で関数を埋め込まない | -8 | 34 | -18 |

構成ごとに最適な組み合わせは少し違うが、管理しやすいように 3 構成で同じにしている。

ほかに、`lib/joystick_user/joystick_user.c` の `flick_tap()` に `__attribute__((noinline))` を付けている (関数を埋め込ませず、小さくするため)。

### 動きへの影響

* どれも命令の並べ方を変えるだけの、GCC の正規のオプション。計算の結果を変えるもの (`-ffast-math` など) や、書き方の決まりを緩めるものは使っていない。
* ATmega32U4 のシミュレーター (simavr) で、追加オプションなしの配布版と突き合わせ、動きに違いがないことを確かめた。走査の速さと反応時間も同じ。
  * ジョイスティックの 2 構成: キー・レイヤー・マクロ・スティック 3 モード・ダイヤル・OLED・タップダンス・フリック入力・設定の保存・GBC24 Viewer への応答
  * トラックボール構成: センサー (PMW3360) の模型をつないで、カーソル移動・CPI・スクロール・自動マウスレイヤー・ドラッグ・`CONFIG_SHOW`・設定の保存など
* 本物のセンサーと USB 機器としての動きは、シミュレーターでは確かめられないので、実機で確認すること。

### 機能を足して入らなくなったとき

1. `make gbc/gbc24:vial` の最後に出る大きさを見る。`The firmware is too large!` と出たら、はみ出したバイト数を確かめる。
2. まずコードを短くする。同じ処理を関数にまとめる、`noinline` を付ける・外すだけで 10〜20 バイト変わることがある。
3. `vial.json` / `vial_trackball.json` の `customKeycodes` の説明文を短くする (LZMA で圧縮されるので、減るのは 4 バイト単位)。
4. 上の表のオプションを 1 つずつ外して、測り直す。コードが変わると、外したほうが小さくなるものが出る。
5. 足すとさらに小さくなることがあるもの: `-fno-rerun-cse-after-loop`、`-fno-ssa-phiopt` (トラックボールで約 20 バイト減るが、ジョイスティックは増える)。
6. 3 構成すべてで入ることを確かめる (空きがいちばん少ないのはトラックボール)。
7. それでも入らなければ、機能を外す。`CONFIG_SHOW` は OLED 有効のジョイスティック構成からすでに外している (`GBC24_NO_CONFIG_SHOW`)。

## 機能セットの統一

QMK(Remap/VIA) 版・Vial 版、AVR 版・RP2040 版の 4 構成で機能差を出さないため、
マニュアルに記載のない次の機能はすべての構成で無効にしている (AVR 版のフラッシュ節約も兼ねる)。

* Vial コンボ (`COMBO_ENABLE = no`)。VIA は元々非対応、Vial AVR 版はフラッシュに入らない
* Magic キーコード (`MAGIC_ENABLE = no`)。`keycode_config()` / `mod_config()` はスタブ化 (gbc24.c / lib/gbc/gbc.c)
* Space Cadet、Grave Esc、メカニカルロックキー (`LOCKING_SUPPORT_ENABLE`)
* Vial QMK Settings (`QMK_SETTINGS = no`)

ジョイスティックのキャリブレーション (`JOY_CALIBRATION`) は 4 構成すべてで有効。保存先は EEPROM 末尾の
16 バイトで、`DYNAMIC_KEYMAP_EEPROM_MAX_ADDR` を同じ量だけ手前に下げて確保している
(VIA/Vial のマクロバッファが 16 バイト縮むだけで、既存のキーマップ / マクロの位置は変わらない)。

## タップダンス (Vial 版のみ)

タップダンスは Vial 版だけの機能 (VIA/Remap は設定画面がなく非対応) のため、上の「4 構成で機能差を出さない」の例外とする。
AVR 版はフラッシュが足りないため、構成ごとに次のようにしている。

| 構成 | OLED | タップダンス | 配布物 |
|---|---|---|---|
| ジョイスティック (デフォルト) | 有効 | 無効 | `vial_gbc24_joystick_TDoff_OLEDon.hex` |
| ジョイスティック (選択式) | 無効 | 有効 | `vial_gbc24_joystick_TDon_OLEDoff.hex` |
| トラックボール | 有効 | 有効 | `vial_gbc24_trackball.hex` |

* デフォルトは OLED 有効。ジョイスティック構成でタップダンスを使う場合は、`rules.mk` の `OLED_ENABLE = no` / `TAP_DANCE_ENABLE = yes` にしてビルドする。
* トラックボール構成は【B】ブロックの `TAP_DANCE_ENABLE = yes` で有効になる。
* 実測値 (avr-gcc 7.3.0): ジョイスティック + OLED + タップダンスは、追加オプションを付けても 30146/28672 で入らない。それぞれの大きさは「コンパイラについて」を参照。
