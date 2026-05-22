# ✦ Mythics

**YMLファイルだけでオリジナルの魔法と杖を作れる Paper 1.20.4 向けプラグイン**

---

## 特徴

- 魔法・杖を **YMLファイルだけ** で自作できる
- 発射体・範囲攻撃・追尾弾・テレポート・ブロック操作など多彩なアクション
- 連射（発射数・発射間隔の指定）対応
- 経験値バーでマナをリアルタイム表示
- マナ自動回復・クールダウン管理

---

## 同梱サンプル

| ID | 名前 | 内容 |
|----|------|------|
| `fireball` | ファイアボール | 炎の球を発射。着弾時に爆発＋範囲ダメージ |
| `thunderbolt` | サンダーボルト | 前方扇形の敵全員に雷を落とす |
| `heal` | ヒール | 前方プレイヤーを回復。対象なし時は自分に |
| `freeze` | フリーズ | 前方ブロック周囲を氷にして敵を拘束（自動復元） |
| `blink` | ブリンク | 前方8ブロック先に補間移動（壁抜け不可） |
| `ascend` | アセンド | 上昇後に落下衝撃波 |
| `ghost_bolt` | ゴーストボルト | 不可視の矢。ガラス・光源を貫通 |
| `storm_call` | ストームコール | 時間差で3連続の雷 |
| `wind_dash` | ウィンドダッシュ | 速度ベクトルで前方に高速移動 |
| `homing_missile` | ホーミングミサイル | 近くの敵を自動追尾する魔力弾 |
| `multi_homing` | マルチホーミング | 最大5体を同時追尾（予測射撃あり） |
| `sniper_bolt` | スナイパーボルト | 最も遠い敵を予測射撃で仕留める雷の矢 |
| `earth_wall` | アースウォール | 前方に土の壁を出現（10秒後に自動消滅） |

---

## 魔法の作り方

`plugins/Mythics/magics/` に `.yml` ファイルを作成します。  
**ファイル名がそのまま魔法IDになります**（例: `my_spell.yml` → ID: `my_spell`）

```yaml
name: "マイスペル"
description: "説明文"
mana-cost: 20
cooldown: 3.0

effects:
  cast:                          # 詠唱時エフェクト
    - type: SOUND
      sound: ENTITY_BLAZE_SHOOT
      volume: 1.0
      pitch: 1.2
    - type: PARTICLE
      particle: FLAME
      count: 20
      spread-x: 0.3
      spread-y: 0.3
      spread-z: 0.3
      speed: 0.05
      location: CASTER           # CASTER / TARGET / TARGET_BLOCK / PROJECTILE_HIT
  travel:                        # 発射体飛行中エフェクト
    - type: PARTICLE
      particle: FLAME
      count: 3
      location: PROJECTILE_HIT
  hit:                           # 着弾時エフェクト
    - type: PARTICLE
      particle: EXPLOSION_LARGE
      count: 1
      location: PROJECTILE_HIT

actions:
  - type: PROJECTILE
    projectile: SNOWBALL         # FIREBALL / SNOWBALL / ARROW / SMALL_FIREBALL / WITHER_SKULL
    speed: 1.5
    gravity: false
    count: 3                     # 発射する弾数（省略時: 1）
    interval: 5                  # 発射間隔 tick（省略時: 0 = 同時発射）
    invisible: true              # 発射体を非表示にしてパーティクルのみ表示
    on-entity-hit:
      - type: DAMAGE
        amount: 8.0
        bypass-invincibility: true
    on-block-hit:
      - type: EXPLOSION
        power: 1.5
        break-blocks: false
```

---

## アクション一覧

### ターゲット指定系

<details>
<summary><b>PROJECTILE</b> — 発射体を放つ</summary>

```yaml
- type: PROJECTILE
  projectile: SNOWBALL    # FIREBALL / SNOWBALL / ARROW / SMALL_FIREBALL / WITHER_SKULL
  speed: 1.5
  gravity: false
  count: 3                # 発射する弾数
  interval: 5             # 弾と弾の発射間隔（tick）省略時は同時発射
  invisible: true         # 発射体を非表示（パーティクルのみ）
  passthrough-blocks:     # 追加で貫通するブロック（デフォルト: 空気・水・光源等）
    - GLASS
    - GLASS_PANE
  on-entity-hit:
    - type: DAMAGE
      amount: 8.0
  on-block-hit:
    - type: EXPLOSION
      power: 1.5
```
</details>

<details>
<summary><b>AOE</b> — 範囲攻撃</summary>

```yaml
- type: AOE
  radius: 5.0
  angle: 120              # 前方何度の扇形（360で全方向）
  max-targets: 5
  target: ENEMY           # ENEMY / PLAYER / ALL / ENTITY
  exclude-direct-hit: true
  actions:
    - type: DAMAGE
      amount: 5.0
```
</details>

<details>
<summary><b>TARGET_BLOCK</b> — 前方ブロックを対象</summary>

```yaml
- type: TARGET_BLOCK
  range: 20.0
  skip-passthrough: true
  target-area:            # ブロック周囲のエンティティに効果
    radius: 4.0
    target: ENEMY
    actions:
      - type: DAMAGE
        amount: 5.0
  block-area:             # ブロック変換（自動復元対応）
    shape: SPHERE         # SPHERE / CUBE / CYLINDER
    radius: 3
    block: PACKED_ICE
    duration: 200         # tick後に自動復元
    restore: true
    replace: [AIR, WATER] # 対象マテリアル（省略で全て）
```
</details>

<details>
<summary><b>RAY_CAST</b> — 前方の最初のエンティティを対象</summary>

```yaml
- type: RAY_CAST
  range: 10.0
  target-type: PLAYER     # PLAYER / ENTITY
  fallback-to-self: true
  actions:
    - type: HEAL
      amount: 6.0
```
</details>

<details>
<summary><b>SELF</b> — 自分自身を対象</summary>

```yaml
- type: SELF
  actions:
    - type: POTION_EFFECT
      effect: SPEED
      duration: 100
      amplifier: 1
```
</details>

### 移動系

<details>
<summary><b>TELEPORT</b> — 補間移動（壁抜け不可）</summary>

```yaml
- type: TELEPORT
  direction: FORWARD      # FORWARD / UP / BACKWARD / DOWN
  blocks: 8               # 最大移動ブロック数
  steps: 4                # 1ブロックあたりの補間ステップ数
  check-collision: true   # trueで壁抜けしない
  particle: PORTAL        # 移動中パーティクル（省略可）
  particle-count: 5
```
</details>

<details>
<summary><b>DASH</b> — 速度ベクトルで素早く移動（物理的な移動）</summary>

```yaml
- type: DASH
  direction: FORWARD      # FORWARD / UP / BACKWARD / DOWN
  power: 1.8              # 速度（大きいほど速い）
  vertical-boost: 0.3     # 上方向の追加ブースト
  particle: CLOUD         # 残像パーティクル（省略可）
  particle-count: 4
```
</details>

### タイミング制御系

<details>
<summary><b>WAIT</b> — 待機後に次のアクションを実行</summary>

```yaml
- type: WAIT
  ticks: 20               # 20tick = 1秒後に次のアクションへ
```

アクションリスト内に `WAIT` があると、それ以降のアクションが指定tick後に実行されます。

```yaml
actions:
  - type: LIGHTNING        # 即時
  - type: WAIT
    ticks: 20              # 1秒待機
  - type: EXPLOSION        # 1秒後に実行
```
</details>

<details>
<summary><b>SEQUENCE</b> — アクションを一定間隔で順番に実行</summary>

```yaml
- type: SEQUENCE
  step-delay: 10           # アクション間の間隔（tick）
  actions:
    - type: LIGHTNING
    - type: DAMAGE
      amount: 5.0
    - type: EXPLOSION
      power: 1.0
```
</details>

### ダメージ・効果系

<details>
<summary>DAMAGE / HEAL / LIGHTNING / EXPLOSION / KNOCKBACK / POTION_EFFECT / FREEZE</summary>

```yaml
- type: DAMAGE
  amount: 8.0
  fire-ticks: 100          # 燃焼時間（tick）
  bypass-invincibility: true  # 無敵時間を無視してダメージを与える

- type: HEAL
  amount: 6.0

- type: LIGHTNING
  damage: true
  fire: false
  bypass-invincibility: true

- type: EXPLOSION
  power: 2.0
  break-blocks: false
  fire: true
  bypass-invincibility: true

- type: KNOCKBACK
  power: 1.5

- type: POTION_EFFECT
  effect: SLOWNESS
  duration: 100            # tick数
  amplifier: 2             # 効果レベル（0始まり）
  show-particles: true

- type: FREEZE
  ticks: 100
```

`bypass-invincibility: true` を指定すると無敵時間を無視して確実にダメージを与えます。  
DAMAGE・LIGHTNING・EXPLOSION の3つで使用できます。

</details>

### ブロック操作系

<details>
<summary>BLOCK_SET / BLOCK_AREA</summary>

```yaml
- type: BLOCK_SET
  block: FIRE
  duration: 60             # tick後に自動復元（0で復元しない）
  restore: true            # true推奨
  offset-x: 0
  offset-y: 1
  offset-z: 0

- type: BLOCK_AREA
  block: PACKED_ICE
  shape: CYLINDER          # SPHERE / CUBE / CYLINDER
  radius: 3
  height: 1                # CYLINDERのみ使用
  duration: 200
  restore: true
  replace: [AIR, WATER]    # 対象マテリアル（省略で全て）
```

ベッドロック・コマンドブロック・バリア等の保護ブロックは変更不可です。

</details>

---

## 追尾弾オプション

`PROJECTILE` アクションに追加することで追尾弾になります。  
`count` と組み合わせることで複数の追尾弾を連射できます。

```yaml
- type: PROJECTILE
  projectile: SNOWBALL
  speed: 1.5
  gravity: false
  invisible: true
  count: 3                 # 3発連射
  interval: 4              # 4tick間隔で発射

  homing: true
  homing-radius: 20.0      # 追尾対象を探す半径（ブロック数）
  homing-count: 3          # 同時追尾ターゲット数（2以上で複数エンティティを個別追尾）
  homing-order: NEAREST    # NEAREST（近い順）/ FARTHEST（遠い順）/ RANDOM
  homing-target: ENEMY     # ENEMY / PLAYER / ALL
  homing-turn-speed: 0.15  # 旋回速度（0.0〜1.0）
  homing-max-ticks: 100    # 追尾する最大tick数（超えたら直進）
  homing-predict: false    # 移動先を予測して先読みするか
  on-entity-hit:
    - type: DAMAGE
      amount: 8.0
```

---

## 杖の作り方

`plugins/Mythics/wands/` に `.yml` ファイルを作成します。  
**ファイル名がそのまま杖IDになります**

```yaml
name: "&c&l炎の杖"
lore:
  - "&7炎を操る魔術師の杖"
  - "&c右クリック: &fファイアボール"
material: BLAZE_ROD
custom-model-data: 1001    # カスタムモデルデータ（省略可。0以上で有効）

mana:
  max: 100
  initial: 100
  regen-amount: 2          # 1回あたりのマナ回復量
  regen-interval: 20       # 回復間隔（tick。20 = 1秒）
mana-bar-color: RED        # RED / ORANGE / YELLOW / GREEN / BLUE / PURPLE / WHITE

right-click: "fireball"
left-click: "heal"
shift-right-click: "blink"
shift-left-click: "freeze"

properties:
  glow: true               # エンチャントの輝きを付ける
  passive-effects:         # 持っている間、常時付与されるポーション効果
    - effect: SPEED
      amplifier: 0

restrictions:
  use-in-water: false
  use-while-riding: true
  use-while-sneaking: true
```

---

## マナ表示

| 表示 | 内容 |
|------|------|
| 経験値バー | マナの割合をリアルタイム表示 |
| レベル数字 | 現在のマナ量 |
| アクションバー | クールダウン中は `⏳ X.X 秒間お待ちください` |
| アクションバー | マナ不足時は `✦ マナが足りません` |

---

## コマンド

| コマンド | 説明 | 権限 |
|---------|------|------|
| `/wand give <杖ID> [プレイヤー]` | 杖を付与 | `mythics.give` |
| `/wand list` | 全杖を一覧表示 | 全員 |
| `/magic list` | 全魔法を一覧表示 | 全員 |
| `/magic cast <魔法ID> [プレイヤー]` | マナ・クールダウン無視で魔法を発動 | `mythics.cast` |
| `/magic reload` | 設定をリロード | `mythics.reload` |

---

## パーミッション

| パーミッション | 説明 | デフォルト |
|--------------|------|-----------|
| `mythics.use` | 杖・魔法の使用 | 全員 |
| `mythics.give` | 杖の付与 | OP |
| `mythics.cast` | コマンドから魔法を発動 | OP |
| `mythics.reload` | 設定のリロード | OP |
