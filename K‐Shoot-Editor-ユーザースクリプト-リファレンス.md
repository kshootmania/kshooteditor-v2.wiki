## はじめに

### スクリプトの基本的な書き方

スクリプトはJavaScriptで記述します。エントリポイントとして`execute(chart, ctx)`関数を定義すると、スクリプト実行時に呼び出されます。

```js
function execute(chart, ctx) {
	chart.buttonNotes.push({
		lane: 0,
		y: ctx.cursorPulse,
		length: 0,
	});
	Editor.setChart(chart);
}
```

- `chart`はエディタ内部形式の譜面オブジェクト([譜面データ](#譜面データ)を参照)
- `ctx`は実行時のエディタ状態([コンテキスト](#コンテキスト)を参照)
- 譜面を書き換えた場合は`Editor.setChart(chart)`で反映します。呼ばない限りエディタへ反映されません
- ノーツやイベントの変更は1回のUndoで元に戻せます
    - メタデータ系、カーソル、選択状態、エディタ設定の変更はUndo対象外

### スクリプトの格納先

`user_scripts`フォルダ内にスクリプト毎のサブフォルダを作成し、`manifest.json`と`script.js`を配置します。

なお、`user_scripts`フォルダは以下に配置されています。エディタの「スクリプト＞スクリプトフォルダを開く」から開くこともできます。

- Windowsの場合:  `user_scripts`フォルダ(editor.exeと同じディレクトリ内)
- macOSの場合:  `~/Library/Application Support/kshootmania/editor/user_scripts`フォルダ

```text
user_scripts/
└── example/
	├── manifest.json
	└── script.js
```

サブフォルダは再帰的に探索されるため、任意の階層で分類できます。フォルダを追加・変更した後は「スクリプト＞スクリプトを再読み込み」で再読み込みします。

```text
user_scripts/
└── my_scripts/
	└── example/
		├── manifest.json
		└── script.js
```

### manifest.json

スクリプトに関する情報をmanifest.jsonというファイルへ記述します。

```json
{
	"name": "Swap Laser Color",
	"name:ja": "LASERの色を反転",
	"description": "Swap left and right laser colors",
	"description:ja": "左右のLASERの色を入れ替える",
	"author": "スクリプト作者名",
	"version": "1.0.0"
}
```

- `name` (string型): スクリプト名。省略時はフォルダ名が使われます
- `name:<言語コード>` (string型): ローカライズされたスクリプト名。エディタの言語設定に一致する場合に優先されます
- `description` (string型): 説明文
- `description:<言語コード>` (string型): ローカライズされた説明文
- `author` (string型): 作者名
- `version` (string型): スクリプトのバージョン

言語コードは`ja`(日本語)、`ko`(韓国語)、`zh_CN`(簡体字中国語)、`zh_TW`(繁体字中国語)、`en`(英語)です。

### 実行方法

- 「スクリプト」メニューからスクリプト名を選択して実行します
- 「スクリプト＞スクリプトのショートカットキー設定」で各スクリプトにショートカットキーを割り当てられます

### 名前空間

組み込みAPIは大文字始まりの名前空間で提供されます。

| 名前空間 | 内容 |
|---|---|
| `Chart` | 定数、時間変換、要素検索 |
| `Editor` | エディタへの変更反映、バージョン情報 |
| `Dialog` | ユーザー入力用の各種ダイアログ |
| `File` | ファイルの読み書き、ファイル選択ダイアログ |
| `Render` | 音声・動画の書き出し |
| `Script` | 別スクリプトファイルの読み込み |
| `System` | 外部コマンド実行 |

### エラー処理

- `File`系、`Render`系、`Script`系、`System`系の関数は失敗時にJavaScript例外をthrowします。`try`/`catch`で捕捉できます
- `Dialog`系の関数はユーザーがキャンセルした場合に`null`を返します
- 未捕捉の例外が発生した場合、スクリプトの実行は中断され、エディタへの変更は反映されません

### セキュリティ

- スクリプトフォルダ外のファイルへアクセスする場合、ユーザーへ許可を求める確認ダイアログが表示されます
- 外部コマンドの実行時も同様に確認ダイアログが表示されます
- ユーザーが許可しなかった場合は例外がthrowされます

## コンテキスト

`execute(chart, ctx)`の第2引数`ctx`で参照できるプロパティです。

`ctx`は読み取り専用です。書き換えてもエディタへは反映されません(変更は`Editor`系関数で行います)。

| プロパティ | 型 | 内容 |
|---|---|---|
| `ctx.cursorPulse` | number | カーソル位置(Pulse) |
| `ctx.cursorRangeStart` | number | カーソル範囲の開始位置(Pulse) |
| `ctx.cursorRangeEnd` | number | カーソル範囲の終了位置(Pulse) |
| `ctx.hasCursorRange` | boolean | カーソル範囲が設定されているか |
| `ctx.chartEndPulse` | number | 譜面末尾の位置(Pulse) |
| `ctx.hasUnsavedChanges` | boolean | 未保存の変更があるか<small>(※v2.2.1〜)</small> |
| `ctx.editTool` | string | 編集ツール([Editor.setEditTool](#editorsetedittoolvalue)を参照) |
| `ctx.editTarget` | string | 編集ターゲット([Editor.setEditTarget](#editorsetedittargetvalue)を参照) |
| `ctx.quantizeDiv` | number | クオンタイズ分割数 |
| `ctx.laserXSnapMode` | string | LASERオブジェクトの配置([Editor.setLaserXSnapMode](#editorsetlaserxsnapmodevalue)を参照) |
| `ctx.wideLaserDefaultStart` | boolean | 「はみ出しLASER挿入時に始点位置を標準位置にする」が有効か |
| `ctx.suppress32ndSlam` | boolean | 「32分連続直角LASERの挿入を避ける」が有効か |
| `ctx.suppressNarrowSlam` | boolean | 「横幅の小さい直角LASERの挿入を避ける」が有効か |
| `ctx.cancel16thSegmentAfterSlam` | boolean | 「直角LASER直後の16分以下のセグメント挿入を避ける」が有効か |
| `ctx.selection` | object | 選択中の要素([選択状態](#選択状態)を参照) |
| `ctx.language` | string | エディタの言語コード |

## 譜面データ

`execute(chart, ctx)`の第1引数`chart`は、ksonフォーマットではなく、エディタが編集中に扱うための独自形式のJSオブジェクトです。例えば直角LASERとその後のLASERは、kson形式では`v`と`vf`のペアとして1つに統合されますが、この形式では別々のセグメントとして扱われます。

`File.readKshFile`、`File.readKsonFile`も譜面データを戻り値として返す関数で、これらの戻り値も同じ形式です。

### 位置と長さ

要素の位置`y`と長さ`length`はPulse単位です。1小節(4拍)が960Pulseに相当します。

### 要素のid

各要素は一意な整数`id`を持ちます。選択状態の指定や`Chart.findById`での検索に使用します。新規要素を追加する場合は`id`を省略できます(反映時に自動採番されます)。

### トップレベル構造

| プロパティ | 内容 |
|---|---|
| `chart.meta` | 曲・譜面のメタデータ |
| `chart.bgm` | BGM設定 |
| `chart.bg` | 背景設定 |
| `chart.gauge` | ゲージ設定(`total`) |
| `chart.editor` | 作成アプリ情報(`appName`、`appVersion`) |
| `chart.compat` | KSH互換情報(`kshVersion`、`kshUnknown`) |
| `chart.laserAudioSettings` | LASER音声エフェクトの設定(`peakingFilterDelayMs`) |
| `chart.laserSlamSettings` | 直角音の音量設定(`volAuto`) |
| `chart.impl` | 実装依存データ |

### メタデータ(chart.meta)

| プロパティ | 型 | 内容 |
|---|---|---|
| `title` | string | 曲名 |
| `titleTranslit` | string | 曲名の翻字 |
| `titleImgFilename` | string | 曲名画像のファイル名 |
| `artist` | string | アーティスト名 |
| `artistTranslit` | string | アーティスト名の翻字 |
| `artistImgFilename` | string | アーティスト画像のファイル名 |
| `chartAuthor` | string | 譜面作者名 |
| `difficulty` | number | 難易度番号(0:LT, 1:CH, 2:EX, 3:IN) |
| `difficultyString` | string | カスタム難易度名(他クライアント向け。K-Shoot MANIAでは現状不使用) |
| `level` | number | レベル(1〜20) |
| `dispBpm` | string | 表示用BPM |
| `stdBpm` | number | ハイスピードの基準BPM(0:自動) |
| `jacketFilename` | string | ジャケット画像のファイル名 |
| `jacketAuthor` | string | ジャケット作者名 |
| `iconFilename` | string | アイコン画像のファイル名 |
| `information` | string | 追加情報 |

### BGM設定(chart.bgm)

| プロパティ | 型 | 内容 |
|---|---|---|
| `filename` | string | 音声ファイル名 |
| `volume` | number | 音量(1.0が100%) |
| `offsetMs` | number | オフセット(ミリ秒) |
| `previewOffsetMs` | number | プレビュー開始位置(ミリ秒) |
| `previewDurationMs` | number | プレビュー長さ(ミリ秒) |
| `legacyFpFilenames` | string[] | f/fp音源(レガシー)の音声ファイル名 |

### 背景設定(chart.bg)

| プロパティ | 型 | 内容 |
|---|---|---|
| `filename` | string | 背景ファイル名(ksonフォーマットの`bg.filename`。K-Shoot MANIAでは現状不使用) |
| `legacyBg` | string[] | プレイ背景のファイル名(ksonフォーマットの`bg.legacy.bg`。1つ目:ゲージ70%未満、2つ目:ゲージ70%以上) |
| `layer` | object | プレイ背景の前面アニメーションの設定(ksonフォーマットの`bg.legacy.layer`) |
| `movie` | object | ムービーの設定(ksonフォーマットの`bg.legacy.movie`) |

### 前面アニメーション設定(chart.bg.layer)

| プロパティ | 型 | 内容 |
|---|---|---|
| `filename` | string | 前面アニメーションのファイル名 |
| `durationMs` | number | 1ループの長さ(ミリ秒。0:テンポに同期、負の値:逆再生) |
| `rotationTilt` | boolean | レーンの傾きに合わせて回転するか |
| `rotationSpin` | boolean | 回転エフェクトに合わせて回転するか |

### ムービー設定(chart.bg.movie)

| プロパティ | 型 | 内容 |
|---|---|---|
| `filename` | string | ムービーのファイル名 |
| `offsetMs` | number | ムービーの先頭のタイミング(ミリ秒) |
| `loop` | boolean | ループ再生するか<small>(※v2.3.0〜)</small> |
| `placement` | string | 表示位置。`"panel"`(パネル表示)、`"behind_layer"`(前面アニメーションの奥)、`"in_front_of_layer"`(前面アニメーションの手前)のいずれか<small>(※v2.3.0〜)</small> |
| `blendMode` | string | 合成モード。`"normal"`(通常合成)、`"additive"`(加算合成)のいずれか<small>(※v2.3.0〜)</small> |
| `opacity` | number | 不透明度(1.0が100%)<small>(※v2.3.0〜)</small> |
| `scale` | number | 拡大率(1.0が100%)<small>(※v2.3.0〜)</small> |
| `x` | number | 横方向の位置(-100.0〜100.0、0.0が中央、正の値で右)<small>(※v2.3.0〜)</small> |
| `y` | number | 縦方向の位置(-100.0〜100.0、0.0が中央、正の値で下)<small>(※v2.3.0〜)</small> |
| `rotationTilt` | boolean | レーンの傾きに合わせて回転するか<small>(※v2.3.0〜)</small> |
| `rotationSpin` | boolean | 回転エフェクトに合わせて回転するか<small>(※v2.3.0〜)</small> |

### 要素の配列

| 配列 | 要素のプロパティ | 内容 |
|---|---|---|
| `chart.buttonNotes` | `id`, `lane`, `y`, `length`, `fxParams` | BT/FXノーツ |
| `chart.laserSegments` | `id`, `lane`, `y`, `length`, `startX`, `endX`, `curve`, `widthScale` | LASERセグメント |
| `chart.bpmChanges` | `id`, `y`, `bpm` | BPM変更 |
| `chart.timeSigChanges` | `id`, `y`, `n`, `d` | 拍子変更 |
| `chart.scrollSpeedChanges` | `id`, `y`, `v`, `vf`, `curve`, `immediateChange`, `useCurve` | 譜面速度 |
| `chart.stops` | `id`, `y`, `duration` | 譜面停止 |
| `chart.tilts` | `id`, `y`, `auto`または`v`, `vf`, `curve`, `immediateChange`, `useCurve` | 傾きエフェクト |
| `chart.zoomTopEvents` | `id`, `y`, `v`, `vf`, `curve`, `immediateChange`, `useCurve` | レーンの拡大(上部) |
| `chart.zoomBottomEvents` | 同上 | レーンの拡大(下部) |
| `chart.zoomSideEvents` | 同上 | レーンの左右移動 |
| `chart.centerSplitEvents` | 同上 | レーンの中央分離 |
| `chart.highwayWipeEvents` | 同上 | レーン消失<small>(※v2.3.0〜)</small> |
| `chart.rotationDegEvents` | 同上 | 視点変更の回転角度 |
| `chart.rotationDegHighwayEvents` | 同上 | 視点変更の回転角度(レーンのみ)<small>(※v2.3.0〜)</small> |
| `chart.rotationDegJdglineEvents` | 同上 | 視点変更の回転角度(判定ラインのみ)<small>(※v2.3.0〜)</small> |
| `chart.rotationDegLayerEvents` | 同上 | 視点変更の回転角度(前面アニメーションのみ)<small>(※v2.3.0〜)</small> |
| `chart.spins` | `id`, `y`, `direction`, `length`, `count` | 回転 |
| `chart.halfSpins` | `id`, `y`, `direction`, `length`, `deg` | 半回転 |
| `chart.swings` | `id`, `y`, `direction`, `length`, `scale`, `repeat`, `decayOrder` | ばねエフェクト |
| `chart.camPatternCustoms` | `id`, `y`, `name`, `direction`, `length`, `scale` | カスタム視点パターン<small>(※v2.3.0〜)</small> |
| `chart.camPatternDefs` | `name`, `body`, `slamShake`, `flipByDirection` | 視点パターン定義<small>(※v2.3.0〜)</small> |
| `chart.comments` | `id`, `y`, `text` | 注釈コメント |
| `chart.fxEffectDefs` | `name`, `type`, `params` | FX音声エフェクトの定義 |
| `chart.laserEffectDefs` | `name`, `type`, `params` | LASER音声エフェクトの定義 |
| `chart.fxParamChanges` | `id`, `y`, `effectName`, `paramName`, `value` | FX音声エフェクトのパラメータ変更 |
| `chart.laserParamChanges` | `id`, `y`, `effectName`, `paramName`, `value` | LASER音声エフェクトのパラメータ変更 |
| `chart.laserEffectChanges` | `id`, `y`, `effectName` | LASER音声エフェクトの種類 |
| `chart.laserFilterGains` | `id`, `y`, `gain` | LASER音声エフェクトの強さ |
| `chart.laserSlamVolumes` | `id`, `y`, `volume` | 直角音の音量 |
| `chart.laserSlamSounds` | `id`, `y`, `sound` | 直角音の種類 |

### 補足

- `buttonNotes`はBT/FXノーツが統合された配列
    - `lane`が0〜3の場合はBT、4〜5の場合はFX
    - `length`が0の場合はチップ、0より大きい場合はロング
    - ロングFXの`fxParams`のプロパティは`audioEffectName`、`audioEffectParams`、`keySoundFilename`、`keySoundVolume`
- `laserSegments`はLASERセグメントの配列
    - `lane`は0が左(青)LASER、1が右(赤)LASER
    - `length`が0の場合は直角LASER
    - `startX`と`endX`は0.0〜1.0のX座標
- `curve`は`{ a, b }`形式の曲線パラメータ
- 視点変更系(レーンの拡大など)と譜面速度の`v`は開始値、`vf`は終了値
- `spins`、`halfSpins`、`swings`の`direction`は-1が左、1が右
- `spins`の`count`は回転数(既定値1)、`halfSpins`の`deg`は角度(既定値60.0)<small>(※v2.3.0〜)</small>
- `camPatternCustoms`は配置したカスタム視点パターンの配列<small>(※v2.3.0〜)</small>
    - `name`は視点パターン定義の名前
    - `direction`は-1が左、1が右、0が自動(直角LASERに関わらずその位置で発動)
    - `scale`は倍率(既定値1.0)
- `camPatternDefs`は視点パターン定義の配列<small>(※v2.3.0〜)</small>
    - `body`は`zoomTop`、`zoomBottom`、`zoomSide`、`rotationDeg`、`rotationDegHighway`、`rotationDegJdgline`、`rotationDegLayer`、`centerSplit`、`highwayWipe`の各プロパティを持つオブジェクト
    - `body`の各プロパティは`y`, `v`, `vf`, `curve`を持つ点の配列(`y`は発動位置からの相対位置)
    - `slamShake`は直角LASERで揺らすか、`flipByDirection`は左向き直角LASERで左右反転するか(いずれも既定値true)

## 選択状態

`ctx.selection`と`Editor.setSelection(selection)`で使用するオブジェクトです。各プロパティは選択中の要素の`id`が入った配列です。

| プロパティ | 対象 |
|---|---|
| `bt` | BTノーツ |
| `fx` | FXノーツ |
| `laser` | LASERセグメント |
| `spin` | 回転 |
| `halfSpin` | 半回転 |
| `swing` | ばねエフェクト |
| `tilt` | 傾きエフェクト |
| `zoomTop` | レーンの拡大(上部) |
| `zoomBottom` | レーンの拡大(下部) |
| `zoomSide` | レーンの左右移動 |
| `rotationDeg` | 視点変更の回転角度 |
| `rotationDegHighway` | 視点変更の回転角度(レーンのみ)<small>(※v2.3.0〜)</small> |
| `rotationDegJdgline` | 視点変更の回転角度(判定ラインのみ)<small>(※v2.3.0〜)</small> |
| `rotationDegLayer` | 視点変更の回転角度(前面アニメーションのみ)<small>(※v2.3.0〜)</small> |
| `centerSplit` | レーンの中央分離 |
| `highwayWipe` | レーン消失<small>(※v2.3.0〜)</small> |
| `camPatternCustom` | カスタム視点パターン<small>(※v2.3.0〜)</small> |
| `stop` | 譜面停止 |
| `scrollSpeed` | 譜面速度 |
| `comment` | 注釈コメント |
| `laserEffectChange` | LASER音声エフェクトの種類 |
| `laserFilterGain` | LASER音声エフェクトの強さ |
| `laserSlamVolume` | 直角音の音量 |
| `laserSlamSound` | 直角音の種類 |
| `fxParamChange` | FX音声エフェクトのパラメータ変更 |
| `laserParamChange` | LASER音声エフェクトのパラメータ変更 |

```js
Editor.setSelection({
	bt: [buttonNoteId],
	fx: [],
	laser: [laserSegmentId],
});
```

省略したプロパティは空(選択なし)として扱われます。整数ではない値や、譜面内に存在しない`id`が含まれる場合はエラーになります。

## 定数

### `Chart.RESOLUTION`

1拍あたりのPulse数(240)

### `Chart.NUM_BT_LANES`

BTレーン数(4)

### `Chart.NUM_FX_LANES`

FXレーン数(2)

### `Chart.NUM_LASER_LANES`

LASERレーン数(2)

### `Chart.NUM_BUTTON_LANES`

BTレーンとFXレーンを合わせたボタンレーン数(6)

### `Editor.version`

エディタのバージョン情報

| プロパティ | 型 | 内容 |
|---|---|---|
| `Editor.version.major` | number | メジャーバージョン |
| `Editor.version.minor` | number | マイナーバージョン |
| `Editor.version.patch` | number | パッチバージョン |
| `Editor.version.full` | string | バージョン文字列 |

例えばバージョンが2.1.0-alpha1の場合、`major`は`2`、`minor`は`1`、`patch`は`0`、`full`は`"2.1.0-alpha1"`になります。

### `Editor.platform` <small>(※v2.2.1〜)</small>

実行中のOSを表す文字列です。

| 値 | OS |
|---|---|
| `"windows"` | Windows |
| `"macos"` | macOS |
| `"linux"` | Linux |
| `""` | 上記以外のOS |

```js
if (Editor.platform === "windows") {
	System.runCommand("explorer", [File.chartFolderPath()]);
} else if (Editor.platform === "macos") {
	System.runCommand("open", [File.chartFolderPath()]);
}
```

## Chart系

譜面オブジェクトを対象とする変換・検索関数です。時間変換関数は、渡された`chart`のBPM変更と拍子変更を使って計算します。

### `Chart.pulseToSec(chart, pulse)`

Pulseを秒数へ変換します。

```js
const sec = Chart.pulseToSec(chart, ctx.cursorPulse);
```

### 引数

- `chart` (object型): 譜面オブジェクト
- `pulse` (number型): 変換するPulse

### 戻り値

秒数(number型)

### `Chart.secToPulse(chart, sec)`

秒数をPulseへ変換します。

```js
const pulse = Chart.secToPulse(chart, 60.0);
```

### 引数

- `chart` (object型): 譜面オブジェクト
- `sec` (number型): 変換する秒数

### 戻り値

Pulse(number型)

最も近い整数へ丸められます。

### `Chart.measureIdxAt(chart, pulse)`

指定したPulseが含まれる小節番号を返します。

```js
const measureIdx = Chart.measureIdxAt(chart, ctx.cursorPulse);
```

### 引数

- `chart` (object型): 譜面オブジェクト
- `pulse` (number型): 位置

### 戻り値

0始まりの小節番号(number型)

### `Chart.measureStartPulse(chart, measureIdx)`

指定した小節番号の先頭Pulseを返します。

```js
const startPulse = Chart.measureStartPulse(chart, 10);
```

### 引数

- `chart` (object型): 譜面オブジェクト
- `measureIdx` (number型): 0始まりの小節番号

### 戻り値

小節先頭のPulse(number型)

### `Chart.bpmAt(chart, pulse)`

指定したPulseにおけるBPMを返します。

```js
const bpm = Chart.bpmAt(chart, ctx.cursorPulse);
```

### 引数

- `chart` (object型): 譜面オブジェクト
- `pulse` (number型): 位置

### 戻り値

BPM(number型)

BPM変更がない場合は120.0を返します。

### `Chart.timeSigAt(chart, pulse)`

指定したPulseにおける拍子を返します。

```js
const timeSig = Chart.timeSigAt(chart, ctx.cursorPulse);
const pulsesPerMeasure = Chart.RESOLUTION * 4 * timeSig.n / timeSig.d;
```

### 引数

- `chart` (object型): 譜面オブジェクト
- `pulse` (number型): 位置

### 戻り値

`{ n, d }`形式のオブジェクト

- `n`: 分子
- `d`: 分母

拍子変更がない場合は`{ n: 4, d: 4 }`を返します。

### `Chart.findById(elements, id)`

配列から指定した`id`の要素を探します。

```js
const note = Chart.findById(chart.buttonNotes, ctx.selection.bt[0]);
```

### 引数

- `elements` (array型): 譜面の要素配列
- `id` (number型): 探す要素のid

### 戻り値

見つかった要素(object型)

見つからない場合はnullを返します。

## Editor系

エディタへ変更を反映する関数です。`execute`関数の実行が正常に終了した後、まとめて反映されます。

### `Editor.setChart(chart)`

譜面データ全体をエディタへ反映します。

```js
function execute(chart, ctx) {
	chart.buttonNotes.push({ lane: 0, y: ctx.cursorPulse, length: 0 });
	Editor.setChart(chart);
}
```

### 引数

- `chart` (object型): 反映する譜面オブジェクト

### 戻り値

なし

### 注意点

- 呼ばない限り譜面の変更はエディタへ反映されません
- ノーツやイベントの変更は1回のUndoで元に戻せます
    - メタデータ系の変更はUndo対象外
    - 音声エフェクト定義(`fxEffectDefs`、`laserEffectDefs`)もUndo対象外

### `Editor.setChartMetaDataOnly(chart)`

譜面のメタデータ系(メタデータ、BGM設定、背景設定など)のみをエディタへ反映します。

```js
chart.meta.level = 15;
Editor.setChartMetaDataOnly(chart);
```

### 引数

- `chart` (object型): 反映する譜面オブジェクト

### 戻り値

なし

### 注意点

- ノーツやイベントの変更は反映されないため、メタデータだけを変更する場合は`Editor.setChart`より安全です
- メタデータ系の変更はUndo対象外です

### `Editor.setCursorPulse(pulse)`

カーソル位置を変更します。

```js
Editor.setCursorPulse(ctx.cursorPulse + Chart.RESOLUTION);
```

### 引数

- `pulse` (number型): 移動先の位置(Pulse)

### 戻り値

なし

### `Editor.setCursorRange(start, end)`

カーソル範囲を変更します。

```js
Editor.setCursorRange(0, Chart.RESOLUTION * 4);
```

### 引数

- `start` (number型): 範囲の開始位置(Pulse)
- `end` (number型): 範囲の終了位置(Pulse)

### 戻り値

なし

### `Editor.clearCursorRange()`

カーソル範囲を解除します。

```js
Editor.clearCursorRange();
```

### 引数

なし

### 戻り値

なし

### `Editor.setSelection(selection)`

選択状態を変更します。

```js
Editor.setSelection({ bt: [noteId] });
```

### 引数

- `selection` (object型): 選択する要素のid配列([選択状態](#選択状態)を参照)

### 戻り値

なし

### 注意点

- 譜面内に存在しない`id`や整数ではない値が含まれる場合はエラーになります
- `Editor.setChart`と併用した場合、反映後の譜面に対して`id`が検証されます

### `Editor.setEditTool(value)`

編集ツールを変更します。

```js
Editor.setEditTool("Pencil");
```

### 引数

- `value` (string型): `"Select"`(選択ツール)、`"Pencil"`(鉛筆ツール)、`"Eraser"`(消しゴムツール)のいずれか

### 戻り値

なし

### `Editor.setEditTarget(value)`

編集ターゲットを変更します。

```js
Editor.setEditTarget("ChipBT");
```

### 引数

- `value` (string型): 以下のいずれか
  - `"Position"`、`"ChipBT"`、`"LongBT"`、`"ChipFX"`、`"LongFX"`、`"LaserLeft"`、`"LaserRight"`、`"LaserAudioEffect"`、`"FilterGain"`、`"SlamVolume"`、`"LaserSlamSound"`、`"Spin"`、`"Tilt"`、`"RotationDeg"`、`"ZoomTop"`、`"ZoomBottom"`、`"ZoomSide"`、`"CenterSplit"`、`"Stop"`、`"ScrollSpeed"`、`"FXParamChange"`、`"LaserParamChange"`、`"Comment"`
  - `"CamPatternCustom"`、`"RotationDegHighway"`、`"RotationDegJdgline"`、`"RotationDegLayer"`、`"HighwayWipe"`<small>(※v2.3.0〜)</small>

### 戻り値

なし

### `Editor.setQuantizeDiv(value)`

クオンタイズ分割数を変更します。

```js
Editor.setQuantizeDiv(16);
```

### 引数

- `value` (number型): 4、8、12、16、24、32、48、64、96、192のいずれか

### 戻り値

なし

### `Editor.setLaserXSnapMode(value)`

LASERオブジェクトの配置を変更します。

```js
Editor.setLaserXSnapMode("Detailed");
```

### 引数

- `value` (string型): 以下のいずれか
  - `"Standard"`(標準、11分割)
  - `"Detailed"`(詳細、21分割)
  - `"DetailedKshCompat"`(詳細(レガシー)、21分割)
  - `"MostDetailed"`(最も詳細、101分割)

### 戻り値

なし

### `Editor.setWideLaserDefaultStart(enabled)`

「はみ出しLASER挿入時に始点位置を標準位置にする」の設定を変更します。

```js
Editor.setWideLaserDefaultStart(true);
```

### 引数

- `enabled` (boolean型): 有効にするか

### 戻り値

なし

### `Editor.setSuppress32ndSlam(enabled)`

「32分連続直角LASERの挿入を避ける」の設定を変更します。

```js
Editor.setSuppress32ndSlam(true);
```

### 引数

- `enabled` (boolean型): 有効にするか

### 戻り値

なし

### `Editor.setSuppressNarrowSlam(enabled)`

「横幅の小さい直角LASERの挿入を避ける」の設定を変更します。

```js
Editor.setSuppressNarrowSlam(true);
```

### 引数

- `enabled` (boolean型): 有効にするか

### 戻り値

なし

### `Editor.setCancel16thSegmentAfterSlam(enabled)`

「直角LASER直後の16分以下のセグメント挿入を避ける」の設定を変更します。

```js
Editor.setCancel16thSegmentAfterSlam(true);
```

### 引数

- `enabled` (boolean型): 有効にするか

### 戻り値

なし

### `Editor.versionAtLeast(major, minor, patch)`

エディタのバージョンが指定以上かを判定します。

```js
if (!Editor.versionAtLeast(2, 1, 0)) {
	Dialog.message("エラー", "このスクリプトの実行にはv2.1.0以降が必要です。");
	return;
}
```

### 引数

- `major` (number型): メジャーバージョン
- `minor` (number型、省略可): マイナーバージョン
- `patch` (number型、省略可): パッチバージョン

### 戻り値

指定バージョン以上の場合はtrue(boolean型)

### 注意点

- 省略した引数は比較されません(例えば`versionAtLeast(2)`はメジャーバージョンのみ比較)
- 整数ではない引数が1つでも含まれる場合はfalseを返します

## Dialog系

ユーザー入力用のダイアログを表示する関数です。キャンセルされた場合はnullが返ります。

### `Dialog.inputInt(title, label, defaultValue, options)`

整数入力ダイアログを表示します。

```js
const count = Dialog.inputInt("繰り返し", "回数:", 4, { min: 1, max: 100 });
if (count === null) return;
```

### 引数

- `title` (string型): ダイアログのタイトル
- `label` (string型): 入力欄のラベル
- `defaultValue` (number型): 初期値
- `options` (object型、省略可): `min`(最小値)、`max`(最大値)

### 戻り値

入力された整数(number型)

キャンセルされた場合はnullを返します。

### `Dialog.inputDouble(title, label, defaultValue, options)`

実数入力ダイアログを表示します。

```js
const bpm = Dialog.inputDouble("BPM", "値:", 120.0, { min: 1.0, max: 999.0, decimals: 2 });
if (bpm === null) return;
```

### 引数

- `title` (string型): ダイアログのタイトル
- `label` (string型): 入力欄のラベル
- `defaultValue` (number型): 初期値
- `options` (object型、省略可): `min`(最小値)、`max`(最大値)、`decimals`(小数点以下の桁数、既定値2)

### 戻り値

入力された実数(number型)

キャンセルされた場合はnullを返します。

### `Dialog.inputPercent(title, label, defaultValue, options)`

パーセント入力ダイアログを表示します。値は1.0を100%とする小数で受け渡しし、画面上でのみ100倍されて表示されます。

```js
const volume = Dialog.inputPercent("音量", "値:", 0.5);
if (volume === null) return;
```

### 引数

- `title` (string型): ダイアログのタイトル
- `label` (string型): 入力欄のラベル
- `defaultValue` (number型): 初期値(1.0が100%に対応)
- `options` (object型、省略可): `min`(最小値、既定値0.0)、`max`(最大値、既定値1.0)、いずれも1.0が100%に対応

### 戻り値

入力された値(number型、1.0が100%に対応)

キャンセルされた場合はnullを返します。

### `Dialog.inputText(title, label, defaultValue)`

テキスト入力ダイアログを表示します。

```js
const name = Dialog.inputText("名前の変更", "名前:", "デフォルト");
if (name === null) return;
```

### 引数

- `title` (string型): ダイアログのタイトル
- `label` (string型): 入力欄のラベル
- `defaultValue` (string型): 初期値

### 戻り値

入力された文字列(string型)

キャンセルされた場合はnullを返します。

### `Dialog.confirm(title, message)`

Yes/Noの確認ダイアログを表示します。

```js
if (!Dialog.confirm("確認", "全てのノーツを削除しますか？")) return;
```

### 引数

- `title` (string型): ダイアログのタイトル
- `message` (string型): 表示するメッセージ

### 戻り値

Yesが選択された場合はtrue(boolean型)

### `Dialog.message(title, message)`

メッセージダイアログを表示します。

```js
Dialog.message("完了", "10個のノーツを処理しました。");
```

### 引数

- `title` (string型): ダイアログのタイトル
- `message` (string型): 表示するメッセージ

### 戻り値

なし

### `Dialog.selectFromList(title, label, items, defaultIndex)`

ドロップダウンリストから項目を選択するダイアログを表示します。

```js
const index = Dialog.selectFromList("モード", "選択:", ["コピー", "移動"], 0);
if (index === null) return;
```

### 引数

- `title` (string型): ダイアログのタイトル
- `label` (string型): リストのラベル
- `items` (array型): 選択肢の文字列配列
- `defaultIndex` (number型、省略可): 初期選択のインデックス(既定値0)

### 戻り値

選択された項目のインデックス(number型)

キャンセルされた場合はnullを返します。

### 注意点

- `items`が空の場合はダイアログを表示せずnullを返します

### `Dialog.chooseButton(title, message, buttons, defaultIndex)`

複数のボタンから1つを選択するダイアログを表示します。

```js
const index = Dialog.chooseButton("方向", "選択:", ["左", "右"], 0);
if (index === null) return;
```

### 引数

- `title` (string型): ダイアログのタイトル
- `message` (string型): 表示するメッセージ
- `buttons` (array型): ボタンのラベル文字列配列
- `defaultIndex` (number型、省略可): デフォルトボタンのインデックス(既定値0)

### 戻り値

押されたボタンのインデックス(number型)

キャンセルされた場合はnullを返します。

### 注意点

- `buttons`が空の場合はダイアログを表示せずnullを返します

### `Dialog.form(title, fields)`

複数の入力欄を持つフォームダイアログを表示します。

```js
const result = Dialog.form("設定", [
	{ type: "label", label: "パラメータを入力" },
	{ type: "int", key: "count", label: "回数:", value: 4, min: 1, max: 100 },
	{ type: "double", key: "scale", label: "倍率:", value: 1.0, decimals: 2 },
	{ type: "percent", key: "volume", label: "音量:", value: 0.5 },
	{ type: "text", key: "name", label: "名前:", value: "デフォルト" },
	{ type: "select", key: "mode", label: "モード:", items: ["コピー", "移動"], value: 0 },
	{ type: "checkbox", key: "mirror", label: "左右反転", value: false },
	{ type: "separator" },
	{ type: "curve", key: "curve", label: "曲線:", value: [0.0, 0.0] },
]);
if (result === null) return;
const count = result.count;
```

### 引数

- `title` (string型): ダイアログのタイトル
- `fields` (array型): フィールド定義の配列

フィールド定義のプロパティは以下の通りです。

| プロパティ | 内容 |
|---|---|
| `type` | フィールドの種類(下表を参照) |
| `key` | 結果オブジェクトのプロパティ名 |
| `label` | 表示ラベル |
| `value` | 初期値 |

`type`には以下を指定できます。

| type | 入力内容 | 追加プロパティ | 結果の型 |
|---|---|---|---|
| `"int"` | 整数 | `min`、`max` | number |
| `"double"` | 実数 | `min`、`max`、`decimals`(既定値2) | number |
| `"percent"` | パーセント(1.0を100%とする小数で受け渡し) | `min`(既定値0.0)、`max`(既定値1.0) | number |
| `"text"` | 文字列 | なし | string |
| `"select"` | ドロップダウンリスト | `items`(選択肢の文字列配列) | number(インデックス) |
| `"checkbox"` | チェックボックス | なし | boolean |
| `"curve"` | 曲線パラメータ(`[a, b]`形式) | なし | array |
| `"label"` | ラベル表示のみ(`key`不要) | なし | なし |
| `"separator"` | 区切り線(`key`不要) | なし | なし |
| `"space"` | 空行(`key`不要) | なし | なし |

### 戻り値

各フィールドの`key`をプロパティ名とする入力結果(object型)

キャンセルされた場合はnullを返します。

### 注意点

- `fields`が空の場合や配列ではない場合はダイアログを表示せずnullを返します

## File系

ファイルの読み書きとファイル選択ダイアログの関数です。

相対パスはスクリプトフォルダ(`script.js`のあるフォルダ)基準で解決されます。スクリプトフォルダ外へのアクセスには確認ダイアログが表示され、許可されなかった場合は例外になります。一度許可したパスとファイル選択ダイアログで選んだパスは、そのスクリプト実行中は再確認なしでアクセスできます。

### `File.readTextFile(path)`

テキストファイルを読み込みます。

```js
const text = File.readTextFile("data.txt");
```

### 引数

- `path` (string型): ファイルパス

### 戻り値

ファイルの内容(string型)

UTF-8として読み込まれます。

### 注意点

- ファイルが存在しない場合や読み込みに失敗した場合は例外をthrowします

### `File.writeTextFile(path, content)`

テキストファイルを書き込みます。

```js
File.writeTextFile("result.txt", "完了");
```

### 引数

- `path` (string型): ファイルパス
- `content` (string型): 書き込む内容

### 戻り値

なし

### 注意点

- 既存ファイルは上書きされます
- 書き込み先の親フォルダが存在しない場合は例外をthrowします
- 書き込み先がシンボリックリンクの場合は拒否されます

### `File.readJsonFile(path)`

JSONファイルを読み込み、パースして返します。

```js
const config = File.readJsonFile("config.json");
```

### 引数

- `path` (string型): ファイルパス

### 戻り値

パース結果のオブジェクト(object型)

### 注意点

- ファイルが存在しない場合やJSONとして不正な場合は例外をthrowします

### `File.writeJsonFile(path, obj, minify)`

オブジェクトをJSONとしてファイルへ書き込みます。

```js
File.writeJsonFile("output.json", { count: 10 });
File.writeJsonFile("output.min.json", { count: 10 }, true);
```

### 引数

- `path` (string型): ファイルパス
- `obj` (object型): 書き込むオブジェクト
- `minify` (boolean型、省略可): trueの場合、改行やインデントなしで書き込み(既定値false)

### 戻り値

なし

### 注意点

- `minify`がfalseの場合、インデント2のJSONとして整形されます

### `File.readBinaryFile(path)`

バイナリファイルを読み込みます。

```js
const data = File.readBinaryFile("image.png");
```

### 引数

- `path` (string型): ファイルパス

### 戻り値

ファイルの内容(ArrayBuffer型)

### `File.writeBinaryFile(path, data)`

バイナリファイルを書き込みます。

```js
File.writeBinaryFile("copy.png", data);
```

### 引数

- `path` (string型): ファイルパス
- `data` (ArrayBuffer型): 書き込むデータ

### 戻り値

なし

### `File.readKshFile(path)`

KSHファイルを読み込み、エディタ内部形式の譜面オブジェクトへ変換して返します。

```js
const exampleChart = File.readKshFile("example.ksh");
```

### 引数

- `path` (string型): ファイルパス

### 戻り値

譜面オブジェクト(object型)

[譜面データ](#譜面データ)と同じ形式です。

### 注意点

- 読み込みに失敗した場合は例外をthrowします

### `File.readKsonFile(path)`

KSONファイルを読み込み、エディタ内部形式の譜面オブジェクトへ変換して返します。

```js
const exampleChart = File.readKsonFile("example.kson");
```

### 引数

- `path` (string型): ファイルパス

### 戻り値

譜面オブジェクト(object型)

[譜面データ](#譜面データ)と同じ形式です。

### 注意点

- 読み込みに失敗した場合は例外をthrowします

### `File.writeKsonFile(path, chart)`

エディタ内部形式の譜面オブジェクトをKSONファイルとして保存します。

```js
File.writeKsonFile("output.kson", chart);
```

### 引数

- `path` (string型): ファイルパス
- `chart` (object型): 譜面オブジェクト

### 戻り値

なし

### 注意点

- 譜面オブジェクトとして不正な場合や保存に失敗した場合は例外をthrowします

### `File.chooseOpenFile(title, filter)`

ファイルを開くダイアログを表示します。

```js
const path = File.chooseOpenFile("譜面ファイルを選択", "譜面ファイル (*.kson *.ksh)");
if (path === null) return;
```

### 引数

- `title` (string型): ダイアログのタイトル
- `filter` (string型): ファイルフィルタ(例: `"JSON Files (*.json)"`)

### 戻り値

選択されたファイルパス(string型)

キャンセルされた場合はnullを返します。

### 注意点

- 選択されたパスは許可済みとなり、以降の読み書きで確認ダイアログは表示されません

### `File.chooseSaveFile(title, filter)`

ファイルを保存するダイアログを表示します。

```js
const path = File.chooseSaveFile("名前を付けて保存", "KSONファイル (*.kson)");
if (path === null) return;
```

### 引数

- `title` (string型): ダイアログのタイトル
- `filter` (string型): ファイルフィルタ

### 戻り値

選択されたファイルパス(string型)

キャンセルされた場合はnullを返します。

### 注意点

- 選択されたパスは許可済みとなり、以降の読み書きで確認ダイアログは表示されません

### `File.chooseFolder(title)`

フォルダ選択ダイアログを表示します。

```js
const folder = File.chooseFolder("出力先フォルダを選択");
if (folder === null) return;
```

### 引数

- `title` (string型): ダイアログのタイトル

### 戻り値

選択されたフォルダパス(string型)

キャンセルされた場合はnullを返します。

### 注意点

- 選択されたフォルダは許可済みとなり、フォルダ内のアクセスで確認ダイアログは表示されません

### `File.fileExists(path)`

ファイルが存在するかを判定します。

```js
if (File.fileExists("config.json")) {
	config = File.readJsonFile("config.json");
}
```

### 引数

- `path` (string型): ファイルパス

### 戻り値

ファイルとして存在する場合はtrue(boolean型)

### 注意点

- スクリプトフォルダ外のパスの場合は確認ダイアログが表示されます

### `File.folderExists(path)`

フォルダが存在するかを判定します。

```js
if (!File.folderExists("output")) return;
```

### 引数

- `path` (string型): フォルダパス

### 戻り値

フォルダとして存在する場合はtrue(boolean型)

### 注意点

- スクリプトフォルダ外のパスの場合は確認ダイアログが表示されます

### `File.listFiles(path)`

フォルダ内のファイル名一覧を返します。

```js
const files = File.listFiles(File.chartFolderPath());
```

### 引数

- `path` (string型): フォルダパス

### 戻り値

ファイル名の配列(array型)

名前順にソートされます。

### 注意点

- フォルダが存在しない場合は例外をthrowします
- サブフォルダは含まれません

### `File.createFolder(path)` <small>(※v2.2.1〜)</small>

フォルダを作成します。

```js
File.createFolder("output");
```

### 引数

- `path` (string型): フォルダパス

### 戻り値

なし

### 注意点

- 途中の存在しないフォルダもまとめて作成されます
- スクリプトフォルダ外のパスの場合は確認ダイアログが表示されます
- 作成に失敗した場合は例外をthrowします

### `File.deleteFile(path)` <small>(※v2.2.1〜)</small>

ファイルを削除します。

```js
File.deleteFile("output/temp.txt");
```

### 引数

- `path` (string型): ファイルパス

### 戻り値

なし

### 注意点

- スクリプトフォルダ外のパスの場合は確認ダイアログが表示されます(許可済みパスでも表示されます)
- ファイルが存在しない場合や削除に失敗した場合は例外をthrowします

### `File.deleteFolder(path)` <small>(※v2.2.1〜)</small>

フォルダを中身ごと削除します。

```js
File.deleteFolder("output");
```

### 引数

- `path` (string型): フォルダパス

### 戻り値

なし

### 注意点

- スクリプトフォルダ内のパスの場合は確認なしで削除されます
- スクリプトフォルダ外のパスの場合、中のファイルごとに確認ダイアログが表示されます。「今回の実行中は確認しない」にチェックすると、以降のファイルは確認なしで削除されます
- スクリプトフォルダ外の場合、すべてのファイルを削除し終わった後、フォルダ自体の削除の確認ダイアログが表示されます。この確認はチェックボックスの状態に関係なく表示されます
- 途中で拒否した場合は例外をthrowします。それまでに削除されたファイルは元に戻りません
- フォルダが存在しない場合や削除に失敗した場合は例外をthrowします

### `File.chartFilePath()`

編集中の譜面ファイルのパスを返します。

```js
const chartPath = File.chartFilePath();
```

### 引数

なし

### 戻り値

譜面ファイルのパス(string型)

未保存の場合は空文字列を返します。

### `File.chartFolderPath()`

編集中の譜面ファイルがあるフォルダのパスを返します。

```js
const folder = File.chartFolderPath();
```

### 引数

なし

### 戻り値

譜面フォルダのパス(string型)

未保存の場合は空文字列を返します。

### `File.scriptFolderPath()`

実行中のスクリプトがあるフォルダのパスを返します。

```js
const scriptDir = File.scriptFolderPath();
```

### 引数

なし

### 戻り値

スクリプトフォルダのパス(string型)

## Script系

### `Script.include(path)`

別のスクリプトファイルを読み込んで実行します。共通処理の分割に使用します。

```js
Script.include("utils.js");
```

### 引数

- `path` (string型): 実行中のスクリプトからの相対パス

### 戻り値

なし

### 注意点

- スクリプトフォルダ外のパスは指定できません(例外をthrowします)
- 同じファイルを複数回読み込んだ場合は、最初の1回だけ実行されます
- 循環参照を検出した場合は例外をthrowします

## System系

### `System.runCommand(command, args)`

外部コマンドを実行し、結果を返します。

```js
const result = System.runCommand("python", ["convert.py", "input.txt"]);
if (result.exitCode !== 0) {
	Dialog.message("エラー", result.stderr);
	return;
}
```

### 引数

- `command` (string型): コマンド名または実行ファイルの絶対パス
- `args` (array型、省略可): コマンドへ渡す引数の文字列配列

### 戻り値

`{ exitCode, stdout, stderr }`形式のオブジェクト

- `exitCode`: 終了コード(異常終了の場合は-1)
- `stdout`: 標準出力の内容
- `stderr`: 標準エラー出力の内容

### 注意点


- 「ツール＞環境設定」(macOSでは「K-Shoot Editor＞設定」)の「スクリプト」ページで「スクリプトによる外部コマンドの実行を許可する」が有効になっている必要があります。無効の場合はその旨のダイアログが表示され、例外がthrowされます
- 初回実行時はユーザーへ許可を求める確認ダイアログが表示されます
    - ユーザーが許可しなかった場合は例外がthrowされます
    - 許可はコマンドと引数の組み合わせ単位で、同じスクリプト実行中でも引数が異なれば再度確認されます
    - ユーザーが「このコマンドは次回から確認しない」にチェックを入れた場合、スクリプトとコマンド内容の組の許可が記憶され、次回から確認なしで実行されます。ただし、スクリプトの内容が変更されると記憶した許可は無効になり、再度確認されます
- コマンド名を指定した場合はPATHから実行ファイルを検索します。シェルの解釈は行われません
- 実行中はダイアログが表示され、完了まで待機します。キャンセルするとコマンドは強制終了され、例外がthrowされます

## Render系

音声・動画を書き出すことができます。<small>(※v2.2.1〜)</small>

書き出し中は進捗ダイアログが表示され、完了までスクリプトの実行がブロックされます。出力パスは`File`系と同様にスクリプトフォルダ基準で解決され、スクリプトフォルダ外への書き込みには確認ダイアログが表示されます。

### `Render.renderAudio(path, options)` <small>(※v2.2.1〜)</small>

譜面の音声を音声ファイルに書き出します。

```js
Render.renderAudio("output.ogg");
Render.renderAudio("output.wav", { assistTick: true, chartFilePath: "../other/chart.ksh" });
```

### 引数

- `path` (string型): 出力先のファイルパス。拡張子(`.wav`/`.ogg`/`.mp3`)で出力フォーマットが決まります
- `options` (object型、省略可): 書き出しオプション。省略したプロパティは既定値になります

| プロパティ | 型 | 既定値 | 内容 |
|---|---|---|---|
| `chartFilePath` | string | (現在の譜面) | 書き出す譜面ファイル(.ksh/.kson)のパス。省略時は現在編集中の譜面 |
| `songAudio` | boolean | true | 曲の音声を含めるか |
| `fxAudioEffect` | boolean | true | FXの音声エフェクトを適用 |
| `laserAudioEffect` | boolean | true | LASERの音声エフェクトを適用 |
| `laserSlamSE` | boolean | false | 直角音を含めるか |
| `fxChipSE` | boolean | false | チップFXの音を含めるか |
| `assistTick` | boolean | false | Assist Tickを含めるか |
| `assistTickVolume` | number | 100 | Assist Tickの音量(0〜100) |
| `applyBgmOffset` | boolean | true | 譜面のオフセットを適用するか(offset=0で使用できる音声を出力するか) |
| `extendForSETail` | boolean | true | SEの再生が終わるまで音声を延長するか |
| `trailingSilenceSec` | number | 0.0 | 末尾に挿入する無音の秒数(0〜30) |
| `sampleRate` | number | 44100 | サンプリングレート(44100または48000のみ指定可) |

### 戻り値

なし

### 注意点

- キャンセルした場合や失敗した場合は例外がthrowされます
- `chartFilePath`省略時、`Editor.setChart`による変更はスクリプト完了後に反映されるため、書き出されるのは変更前の譜面です
- 曲の音声ファイルが見つからない場合や譜面ファイルが未保存の場合は、曲の音声は無音として書き出されます

### `Render.renderMovie(path, options)` <small>(※v2.2.1〜)</small>

譜面をオートプレイ動画(mp4)に書き出します。

```js
Render.renderMovie("output.mp4");
Render.renderMovie("output.mp4", { width: 1920, height: 1080, hispeed: 600 });
```

### 引数

- `path` (string型): 出力先のファイルパス(拡張子は`.mp4`のみ)
- `options` (object型、省略可): 書き出しオプション。省略したプロパティは既定値になります

| プロパティ | 型 | 既定値 | 内容 |
|---|---|---|---|
| `chartFilePath` | string | (現在の譜面) | 書き出す譜面ファイル(.ksh/.kson)のパス。省略時は現在編集中の譜面 |
| `width` | number | 1280 | 動画の幅(128〜3840) |
| `height` | number | 720 | 動画の高さ(128〜3840) |
| `fps` | number | 60 | フレームレート(15〜120) |
| `hispeed` | number | 400 | ハイスピード(25〜2000) |
| `videoBitrate` | number | 8000000 | 映像ビットレート(bps) |
| `audioBitrate` | number | 192000 | 音声ビットレート(bps) |
| `sampleRate` | number | 44100 | 音声のサンプリングレート(44100または48000) |
| `includeAudio` | boolean | true | 音声を含めるか |
| `assistTick` | boolean | false | Assist Tickを含めるか |
| `assistTickVolume` | number | 100 | Assist Tickの音量(0〜100) |
| `includePrepareScreen` | boolean | true | プレイ前の画面を含めるか |
| `includePerfectDisplay` | boolean | true | PERFECT表示とフェードアウトを含めるか |
| `bgBrightness` | number | 100 | プレイ背景の明るさ(0〜100)<small>(※v2.3.0〜)</small> |

### 戻り値

なし

### 注意点

- キャンセルした場合や失敗した場合は例外がthrowされます
- `chartFilePath`省略時、`Editor.setChart`による変更はスクリプト完了後に反映されるため、書き出されるのは変更前の譜面です
- 譜面で指定したムービーファイルは、v2.3.0以降で動画に含まれます(v2.2.1では含まれません)

### `Render.showAudioRenderOptionsDialog()` <small>(※v2.2.1〜)</small>

音声書き出しの設定ダイアログを表示し、設定内容をオブジェクトで返します。

```js
const options = Render.showAudioRenderOptionsDialog();
if (options === null) {
	return;
}
Render.renderAudio("output." + options.format, options);
```

### 引数

なし

### 戻り値

`Render.renderAudio`の`options`にそのまま渡せる形式のオブジェクト。キャンセルした場合は`null`

ダイアログで選択したフォーマットは`format`プロパティ(`"wav"`/`"ogg"`/`"mp3"`)で返されます。出力フォーマットは`renderAudio`の出力パスの拡張子で決まるため、上記の例のようにファイル名へ反映させてください。

### `Render.showMovieRenderOptionsDialog()` <small>(※v2.2.1〜)</small>

動画書き出しの設定ダイアログを表示し、設定内容をオブジェクトで返します。

```js
const options = Render.showMovieRenderOptionsDialog();
if (options === null) {
	return;
}
Render.renderMovie("output.mp4", options);
```

### 引数

なし

### 戻り値

`Render.renderMovie`の`options`にそのまま渡せる形式のオブジェクト。キャンセルした場合は`null`

## サンプルコード

### LASERの色を反転

選択中のLASERセグメントの色を入れ替えます。選択がない場合は譜面全体を対象にします。

```js
function execute(chart, ctx) {
	const selectedIds = new Set(ctx.selection.laser);

	for (const seg of chart.laserSegments) {
		if (selectedIds.size > 0 && !selectedIds.has(seg.id)) {
			// 選択LASERがある場合、選択中のLASER以外はスキップ
			continue;
		}
		seg.lane = 1 - seg.lane;
	}

	Editor.setChart(chart);
}
```

### BTレーンをランダムに入れ替え

BTレーンの対応関係をランダムに決めて、選択中のノーツへ適用します。選択がない場合は譜面全体を対象にします。

```js
function execute(chart, ctx) {
	const selectedIds = new Set(ctx.selection.bt);

	// レーンの対応関係をランダムに決定
	const lanes = [];
	for (let i = 0; i < Chart.NUM_BT_LANES; i++) {
		lanes.push(i);
	}
	for (let i = lanes.length - 1; i > 0; i--) {
		const j = Math.floor(Math.random() * (i + 1));
		const tmp = lanes[i];
		lanes[i] = lanes[j];
		lanes[j] = tmp;
	}

	for (const note of chart.buttonNotes) {
		if (note.lane >= Chart.NUM_BT_LANES)
		{
			// FXレーンは対象外
			continue;
		}
		if (selectedIds.size > 0 && !selectedIds.has(note.id))
		{
			// 選択ノーツがある場合、選択中のノーツ以外はスキップ
			continue;
		}
		note.lane = lanes[note.lane];
	}

	Editor.setChart(chart);
}
```