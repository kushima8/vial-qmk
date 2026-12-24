# gbc24 (RP2040版 / Vial)

24キー + ロータリーエンコーダ + ポインティングデバイス(ジョイスティック / PMW3360トラックボール 交換式)のマクロパッド。
ATmega32u4 版 (`keyboards/gbc/gbc24`) を RP2040 (KB2040 互換ピン配置) に移植し、Vial に対応させたもの。

* Keyboard Maintainer: [kushima8](https://github.com/kushima8)
* MCU: RP2040 / Bootloader: rp2040 (UF2)
* 対応マイコン: Adafruit KB2040 / RP2040 Kee Boar Driver (KB2040 互換ピン配置)
* ベースファームウェア: [kushima8/vial-qmk](https://github.com/kushima8/vial-qmk) (`kb2040` ブランチ)
* キーマップ: `vial` (`keymaps/vial/`、Vial の定義は `vial.json`)

## Vial 固有の設定

* `VIAL_ENABLE = yes` (`rules.mk`)。追加キーコードは `vial.json` の `customKeycodes` で定義している(32 個目までは QMK版の `gbc24.json` と同じ順序。その後ろの 12 個はフリック入力の行キー)。Pro Micro版の容量節約のため `name` は書かない。Web版の Vial は英数字以外を表示できないので、`shortName` は英数字だけで書く。
* Vial のアンロック操作: マトリクス (0,0) と (0,1) のキー(左上から1番目と2番目のキー)を同時に押す(`VIAL_UNLOCK_COMBO_ROWS` / `VIAL_UNLOCK_COMBO_COLS`)。
* `QMK_SETTINGS = no`。QMK 版と機能を揃えるため Vial の「QMK Settings」は使えない (有効にすると keycode_config のスタブが外れ AVR 版がフラッシュに入らなくなる)。トラックボール構成の `AUTO_MOUSE_DELAY` は固定 200ms。

## ピン割り当て (AVR → RP2040 / KB2040換算)

Adafruit KB2040 のピン対応表に従って変換している。

| 機能 | AVR (Pro Micro) | RP2040 (KB2040) |
|---|---|---|
| ROW | D4, C6, D7, E6, B4 | GP4, GP5, GP6, GP7, GP8 |
| COL | B5, F4, F5, B6 | GP9, GP29, GP28, GP10 |
| エンコーダ A/B | D3 / D2 | GP0 / GP1 |
| ジョイスティック押し込み (信号/GND) | B2 / B1 | GP19 / GP18 |
| ジョイスティック X/Y | F6 / F7 (ADC) | GP27 / GP26 (ADC1/ADC0) |
| PMW3360 SCK/MOSI/MISO/NCS | B1/B2/B3/F7 | GP18/GP19/GP20/GP26 (SPI0) |

RP2040 の ADC は 12bit だが、QMK が 10bit に換算して返すため、`config.h` のジョイスティック可動域 (`JOY_X_MIN` / `JOY_X_MAX` / `JOY_Y_MIN` / `JOY_Y_MAX`、端の ADC 絶対値) は AVR 版と同じ値を使う。

`EXTRAKEY_ENABLE = yes` (メディアキー対応)、`NKRO_ENABLE = no` は QMK 版と同じ。

## ポインティング入力の切り替え (コンパイル時)

AVR 版と同じく `rules.mk` の【A】ジョイスティック /【B】トラックボール ブロックのコメントアウトで切り替える。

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
    OPT_DEFS += -DGBC_CORE_ENABLE
    VIAL_JSON = $(KEYMAP_PATH)/vial_trackball.json

ビルド:

    make gbc_rp2040/gbc24:vial

### trackball ビルドでの注意点

* ハードウェア SPI が GP18(SCK)/GP19(MOSI) を使用するため、**ジョイスティックの押し込みスイッチ (GP19, GND=GP18) は併用不可**。押し込みの読み取り (`gbc24.c` の `matrix_init_kb` / `duplex_scan_raw_post_kb`) は `JOYSTICK_ENABLE` 時のみコンパイルされる。
* `JOYSTICK_ENABLE = no` になるため、JOY_DIGI / JOY_MOUS / JOY_ANLG / JOY_SPD_UP / JOY_SPD_DN / JOY_DZ_UP / JOY_DZ_DN / JOY_DZ_RST / JOY_CALIBRATION / JOY_DIAG / JOY_TH_UP / JOY_TH_DN / JOY_TH_RST / FLICK_TOG キーコードは無効(キーマップは共通のままコンパイル可能)。
* 文字入力は、トラックボール構成ではトグル入力 (行キーの連打) だけが使える。スティックを倒せないため、`FLICK_TOG` によらず常にオン。行キーを押した時点で文字を出し、や行は や → ゆ → よ → （ → ） の順。処理は `lib/joystick_user/joystick_user.c` の `#else /* トラックボール構成 */` 側。
* センサーへのアクセスとトラックボール用キーコード (BALL_CFG_RST など) の処理は `lib/gbc/gbc.c` が行う。gbc.c が custom pointing device driver を提供するため、`drivers/pmw3360/pmw3360_pointing_device_driver.c` は使わない。
* `GBC_CORE_ENABLE` は gbc24.c 側の軸補正を無効化するためのフラグ (gbc.c 側で同じ向きの補正を行うため、二重に補正しないよう必ず定義する)。
* RP2040 はフラッシュに余裕があるため LTO は不要。

## Bootloader / Bootmagic

ブートローダーに入る方法:

* **Physical reset button**: 基板上面のリセットボタンを押す(Caterina ブートローダーの Pro Micro は素早く2回押す。RP2040 も素早く2回押しで RPI-RP2 ドライブが出る)。
* **Keycode in layout**: `QK_BOOT` を割り当てたキーを押す。
* **Bootmagic Lite**: 上段の左端と右端のキー (マトリクス (0,0) と (1,2)) の 2 つだけを押しながら USB を接続する。左上キーだけを押した場合や、ほかのキーも押されている場合は何もせず通常どおり起動する (誤操作で設定が消えるのを防ぐため、`gbc24.c` で判定を上書きしている)。**EEPROM が初期化され (Remap/Vial のキー配置、ジョイスティック設定、トラックボール設定が消える)**、そのままブートローダーに入る。RP2040 版は EEPROM 全体を消去するため、ジョイスティックのキャリブレーション値も消える (AVR 版では残る)。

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

## コンパイラについて

* 使うコンパイラ: **arm-none-eabi-gcc 13.2.1** (Ubuntu の `gcc-arm-none-eabi` パッケージ)。
* RP2040 はフラッシュに余裕があるので、コンパイラの設定は標準のまま。追加オプションは付けていない。
* Vial 版 (kushima8/vial-qmk) の AVR (Pro Micro) だけは、フラッシュに入れるための追加オプションを付けている (`keyboards/gbc/gbc24/rules.mk` の `GBC24_SIZE_OPTS`)。くわしくは、同じリポジトリの `keyboards/gbc/gbc24/readme.md` の「コンパイラについて」を参照。
* 命令の並べ方を変えるだけのオプションなので、AVR 版と RP2040 版で機能や動きの差は出ない。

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
RP2040 版はフラッシュに余裕があるため、ジョイスティック / トラックボールのどちらの構成でも OLED と両方有効 (`TAP_DANCE_ENABLE = yes`)。
AVR 版はジョイスティック構成だけ OLED とタップダンスの選択式 (`keyboards/gbc/gbc24/readme.md` 参照)。
