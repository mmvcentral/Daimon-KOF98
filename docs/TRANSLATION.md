# Translation Reference

This document contains translations of Japanese text found in the character files. All original Japanese content is preserved here for reference.

---

## Var Usage (from メモ.txt)

| Variable | Purpose |
|----------|---------|
| var(0) | Random var use |
| var(1) | Sprite file image number |
| var(2) | Paddle number |
| var(3) | Key state flag use |
| var(4) | Start state flag use |
| var(5) | Team member number |
| var(6) | Character type |
| var(7) | (unused) |
| var(8) | (unused) |
| var(9) | ADV/EX type |
| var(10) | Mode type |
| var(11) | Round start flag |
| var(12) | Option setting 1 |
| var(13) | Option setting 2 |
| var(14) | Option setting 3 |
| var(15) | Charge type (charge type use, combo charge use) |
| var(16) | Reserve flag use |
| var(17) | Throw invincibility 1 |
| var(18) | Throw invincibility 2 |
| var(19) | Partner/ally type |
| var(20) | Separate start type use |
| var(21) | Hit pause |
| var(22) | (unused) |
| var(23) | Fixed number pause |
| var(24) | Jirai Shin option |
| var(25) | Taunt state option |
| var(26) | Other stage 1 |
| var(27) | Other stage 2 |
| var(28) | Multi/hit guard 1 |
| var(29) | Multi/hit guard 2 |
| var(30) | Multi/hit guard 3 |
| var(31) | Hit override |
| var(32) | Taunt recovery |
| var(33) | Start separate type after |
| var(34) | (unused) |
| var(35) | (unused) |
| var(36) | Power display/taunt display option 1 |
| var(37) | Power display/taunt display option 2 |
| var(38) | (unused) |
| var(39) | Training option use |
| var(40) | MAX power use |
| var(41) | (unused) |
| var(42) | (unused) |
| var(43) | (unused) |
| var(44) | (AI) New attack selection |
| var(45) | (unused) |
| var(46) | (unused) |
| var(47) | (unused) |
| var(48) | (unused) |
| var(49) | (AI) Reserve use (priority) |
| var(50) | (AI) Reserve use |
| var(51) | (AI) Throw state |
| var(52) | (AI) Throw state |
| var(53) | (AI) Partner's new attack result detection |
| var(54) | (unused) |
| var(55) | (AI) Key throw |
| var(56) | (AI) Response level |
| var(57) | (AI) AI level |
| var(58) | (AI) Timer option type |
| var(59) | (AI) AI character option |

### FVar Usage

| Variable | Purpose |
|----------|---------|
| fvar(0) | MAX time attack value pause |
| fvar(1) | (unused) |
| fvar(2) | (unused) |
| fvar(3) | (unused) |
| fvar(4) | (unused) |
| fvar(5) | (unused) |
| fvar(6) | (unused) |
| fvar(7) | Stage value option |
| fvar(8) | Power ratio option |
| fvar(9) | Target stage power |
| fvar(10) | Key buffer 1 |
| fvar(11) | Key buffer 2 |
| fvar(12) | Key buffer 3 |
| fvar(13) | Partner 1 |
| fvar(14) | Partner 2 |
| fvar(15) | Partner 3 |
| fvar(16) | Partner 4 |
| fvar(17) | Partner total (for use) |
| fvar(18) | Air juggle |
| fvar(19) | (unused) |
| fvar(20) | (unused) |
| fvar(21) | (unused) |
| fvar(22) | (unused) |
| fvar(23) | (unused) |
| fvar(24) | (unused) |
| fvar(25) | (unused) |
| fvar(26) | (unused) |
| fvar(27) | (unused) |
| fvar(28) | (unused) |
| fvar(29) | (AI) Distance calculation |
| fvar(30) | Reserve stage display (stage option use) |
| fvar(31) | Reserve stage display (stage option use) |
| fvar(32) | Reserve stage display (stage option use) |
| fvar(33) | Reserve stage display (stage option use) |
| fvar(34) | Reserve stage display (stage option use) |
| fvar(35) | Reserve stage display (stage option use) |
| fvar(36) | Reserve stage display (stage option use) |
| fvar(37) | Reserve stage display (stage option use) |
| fvar(38) | Reserve stage display (stage option use) |
| fvar(39) | Reserve stage display (stage option use) |

---

## Skill Names (Japanese → English)

| Japanese | Romaji | English |
|----------|--------|---------|
| 十字固め | Juuji Gatame | Cross Arm Lock |
| 掴み叩きつけ | Tsukami Tatakitsuke | Grab and Slam |
| 送り足払い | Okuri Ashibarai | Leg Sweep |
| 玉砕 | Tama Tsubushi | Ball Crusher |
| 頭上払い | Zujou Barai | Overhead Sweep |
| 地雷震 | Jirai Shin | Earth Quake |
| 超受け身 | Chou Ukemi | Super Fall Recovery |
| 雲掴み投げ | Kumo Tsukami Nage | Cloud Grab Throw |
| 朽木返し | Kirikabu Gaeshi | Dead Wood Reversal |
| 天地返し | Tenchi Gaeshi | Heaven and Earth Reversal |
| 超大外刈 | Chou Ohsoto Gari | Super Major Outer Reap |
| 根っこ返し | Nekko Gaeshi | Root Reversal |
| 裏投げ | Ura Nage | Back Throw |
| 地獄極楽落とし | Jigoku Gokuraku Otoshi | Hell Paradise Drop |
| 嵐の山 | Arashi no Yama | Storm Mountain |
| 続・朽木返し | Zoku: Kirikabu Gaeshi | Follow-up: Dead Wood Reversal |
| 続・天地返し | Zoku: Tenchi Gaeshi | Follow-up: Heaven and Earth Reversal |
| 続・掴み叩きつけ | Zoku: Tsukami Tatakitsuke | Follow-up: Grab and Slam |
| 武骨抜き裏投げ | Bukkonuki Uranage | Bone-Removing Back Throw |

---

## Command File Comment Translations

| Original (Japanese) | English |
|---------------------|---------|
| コマンドの定義ファイルです | Command definition file |
| コマンドの定義欄に記述するページと、技を出すための条件を記述するページに分かれています | Divided into pages for command definition and conditions for executing moves |
| 定義欄の設定ページ | Definition setting page |
| 設定はこの形が基本です。以下は参考 | Basic format for settings. Below is reference |
| コマンドの名前：「name = "***"」と書きます。***に技名を入れてください | Command name: Write "name = "***"". Put move name in *** |
| 大文字と小文字は区別されます。半角も可能です | Case sensitive. Half-width also supported |
| 指定方法：「command = ###」と書きます | Specification method: Write "command = ###" |
| ###に下記の欄を組み合わせたコマンドを指定してください | Specify command combining the following in ### |
| 方向欄：B, DB, D, DF, F, UF, U, UB (全て大文字で) | Direction keys: B, DB, D, DF, F, UF, U, UB (all uppercase) |
| B=Back(後) D=Down(下) F=Forward(前) U=Up(上) となっています | B=Back, D=Down, F=Forward, U=Up |
| ボタン：a, b, c, x, y, z, s (全て小文字で) | Buttons: a, b, c, x, y, z, s (all lowercase) |
| 特殊文字 | Special characters |
| スラッシュ(/)：ボタンを押し離さずにします。離す場合はこれを使います | Slash (/): Hold button without releasing. Use when releasing |
| チルダ(~)：ボタンが押される時を表します。離す場合はこれを使います | Tilde (~): Represents when button is pressed. Use when releasing |
| プラス(+)：ボタンを同時押しします。場合はこれを使います | Plus (+): Simultaneous button press |
| コマンド入力時間：「time = &&&」と書きます。オプション等で省略可能 | Command input time: Write "time = &&&". Can be omitted with options |
| &&&にコマンドを入力する時間を入れてください。時間はフレーム数です(1フレーム=1/60秒) | Put command input time in &&&. Time is in frames (1 frame = 1/60 sec) |
| 後は参照に登録されているものを参照してください | Refer to items registered in reference |
| ボタン割り当て | Button assignment |
| 各ボタンの割り当てを一括で変更できます | Can change all button assignments at once |
| このキャラクターのボタン割り当てを変えたいときは使います | Use when you want to change this character's button assignment |
| x = x を x = a に変えれば、xがaに変わります | Changing x = x to x = a will change x to a |
| timeを記述しなかった場合、以下の値が参照されます。最低値は1です | When time is not described, the following value is used. Minimum is 1 |
| buffer.timeの値です。1〜30まで指定できます | Value of buffer.time. Can specify 1-30 |
| 省略時は1です | 1 when omitted |

---

## CNS File Comment Translations

### Constants.cns
| Original | English |
|----------|---------|
| CNSファイルはカンフーマンの定数（基本データ）と状態（各動作）を記述するものです | CNS files describe constants (basic data) and states (each action) |
| キャラクターの心臓とも言える部分なのでとても重要です | Very important as it is the heart of the character |
| 基本データ部分 | Basic data section |
| 体力ゲージの最大値を決めます | Sets maximum life gauge value |
| パワーゲージ最大値（デフォルトは3000=Lv.3になります・オプション） | Power gauge max (default 3000 = Lv.3) |
| 攻撃力パーセンテージ（デフォルトは100%になります） | Attack power percentage (default 100%) |
| 防御力パーセンテージ（デフォルトは100%になります） | Defense power percentage (default 100%) |
| 一時的に上昇するダウン時の防御力パーセンテージ | Temporarily increased defense when downed |
| 倒れてから起き上がるまでの時間 | Time from knockdown to get-up |
| ジャグルポイント限界値 | Juggle point limit |
| デフォルトのヒットスパーク番号 | Default hit spark number |
| デフォルトのガードスパーク番号 | Default guard spark number |
| ＫＯ時の声にエコーを掛けるかどうか（0=しない・1=する） | Whether to add echo to KO voice (0=no, 1=yes) |
| キャラの音量　255が最高 | Character volume, 255 is max |
| Varを次のラウンドへ持ち越しが可能 | Var can carry over to next round |
| FVarを次のラウンドへ持ち越しが可能 | FVar can carry over to next round |
| サイズ設定 | Size settings |
| キャラ画像の横のスケール | Character image horizontal scale |
| キャラ画像の縦のスケール | Character image vertical scale |
| キャラの幅（地上前方） | Character width (ground front) |
| キャラの幅（地上後方） | Character width (ground back) |
| キャラの幅（空中前方） | Character width (air front) |
| キャラの幅（空中後方） | Character width (air back) |
| 跳び越す相手のためのキャラの高さ | Character height for jumping over opponent |
| 攻撃を出した時に相手がガード体勢に入る最低の距離 | Minimum distance for opponent to enter guard stance when attacking |
| 相手がガード体勢に入る発射物との最低の距離 | Minimum distance for projectiles to trigger guard stance |
| BindToTargetの時に必要な頭の座標 | Head coordinates needed for BindToTarget |
| BindToTargetの時に必要な体中心の座標 | Body center coordinates for BindToTarget |
| 影の垂直方向の位置 | Shadow vertical position |
| キャラ描画表示位置（Ｘ軸,Ｙ軸） | Character draw position (X axis, Y axis) |
| 移動速度設定 | Movement speed settings |
| 前進歩行速度 | Forward walk speed |
| 後退歩行速度 | Backward walk speed |
| 前に走る時の速度（Ｘ軸,Ｙ軸） | Forward run speed (X, Y) |
| 後ろに走る時の速度（Ｘ軸,Ｙ軸） | Backward run speed (X, Y) |
| 垂直ジャンプ速度（Ｘ軸,Ｙ軸） | Neutral jump velocity (X, Y) |
| 前ジャンプ速度 | Forward jump speed |
| 後ジャンプ速度 | Backward jump speed |
| 動作設定 | Movement settings |
| 空中ジャンプが出来る回数（オプション） | Number of air jumps (option) |
| 空中ジャンプするために必要な最低限の高さ（オプション） | Minimum height for air jump (option) |
| 重力（垂直下降加速度） | Gravity (vertical fall acceleration) |
| 立ち状態の摩擦係数 | Standing friction coefficient |
| しゃがみ状態の摩擦係数 | Crouching friction coefficient |
| 勝利メッセージ | Victory messages |
| 甘いぞ・・・・！ | Too sweet! |
| 浅い・・・・！ | Shallow! |
| うむ・・・・！ | Hmm! |
| これが答えだ・・・・！ | This is the answer! |
| 御指南の数々、今後の糧といたします！ | I will take your many teachings as nourishment for the future! |

### Config.cns
| Original | English |
|----------|---------|
| 設定概要 | Configuration overview |
| 基本ステージ設定 | Basic stage settings |
| ADV/EX mode selection time | ADV/EX mode selection time |
| var(1)の数値を秒の値に変更してください。単位は秒です | Change var(1) value to seconds. Unit is seconds |
| デフォルトはvar(1) = 5(5秒) | Default is var(1) = 5 (5 seconds) |
| 予備メンバーの表示 | Reserve member display |
| var(10) = 0 : 非表示 | var(10) = 0 : Hidden |
| var(10) = 1 : 表示 | var(10) = 1 : Display |
| AI設定 | AI settings |
| AI level setting | AI level setting |
| var(57)の数値を1〜8の間で変更してください | Change var(57) value between 1-8 |
| 反応速度設定 | Response speed setting |
| var(56)の数値を1〜10の間で変更してください | Change var(56) value between 1-10 |
| 設定概要はここまでです。以下は変更しないでください | Configuration overview ends here. Do not change below |

---

## DEF File Comment Translations

| Original | English |
|----------|---------|
| パレット設定 | Palette settings |
