# <i class="bi bi-emoji-smile-fill"></i> Manga Toon Mouth <span class="new-label">NEW</span> {data-toc-label="Manga Toon Mouth"}

<figure class="ms-page-hero"><img src="../assets/img/hero/hero_mtm.webp" alt="Manga Toon Mouth を使ったレンダリング"></figure>

<p style="font-family:var(--md-code-font);font-size:.62rem;color:var(--ms-guide-ink);letter-spacing:.06em">MTM · Material › Manga Toon Mouth › MTS Mouth Paint</p>

口は<strong>1枚の口のメッシュ</strong>だけでできています。歯・舌・喉は、そのメッシュの上にシェーダーで描きます。奥に別のメッシュは置かないので、口の形がそのままマスクになり、歯や舌が口からはみ出しません。

## <i class="bi bi-layers-fill"></i> 概要図 <span class="en">Layer stack</span>

奥にあるものから順に描きます。それぞれの位置は視線の向きから計算するので、カメラを動かすと奥行きのある口に見えます。

<div class="ms-stack" id="stack-mtm"></div>

## <i class="bi bi-diagram-2-fill"></i> 構成 <span class="en">Node tree</span>

<div class="ms-graph"><div class="flow"><div class="col"><div class="ms-node"><div class="hd h-geo">口のメッシュ</div><div class="bd">細分化 → シュリンクラップ<i>顔の面にくっつける</i></div></div></div><div class="wire"></div><div class="col"><div class="ms-node big sel"><div class="hd h-group">Manga Toon Mouth [マテリアル]</div><div class="bd">MTS Mouth Paint<i>歯・舌・喉・影を1つのノードグループで描く</i></div></div></div><div class="wire"></div><div class="ms-node"><div class="hd h-out">レンダー</div><div class="bd">メッシュの形に描く<i>口の外には何も出ない</i></div></div></div></div>

<div class="ms-pipe"><div><em>Coords</em><b>座標</b><span>口のメッシュの形から、中心・幅・上の向きを決める</span></div><div><em>Warp</em><b>歯の列</b><span>歯の列を1つの長方形として、アーチ・傾き・反りで変形する</span></div><div><em>Depth</em><b>奥行き</b><span>視線と、カーブした歯の面・丸い舌・奥の面が交わる位置を計算する</span></div><div><em>Shade</em><b>塗り</b><span>色・歯の厚み・影・ライトの陰影を重ねる</span></div></div>

## <i class="bi bi-box-seam-fill"></i> 前の方式（ジオメトリ）から切り替える

口の中をジオメトリノードで作っていた前の方式の口も、そのまま開けます。口を選び、マテリアルのパネルにある「**シェーダー方式に切り替え**」を押すと、この方式に変わります。

- 歯・舌・口の中の**色は引き継ぎます**
- 奥のメッシュ、顔の穴あけ、歯の形の設定、歯と舌のリグ連携は**なくなります**。形はこのページの項目で付け直します
- 歯のスタイル（丸・ギザ）と八重歯は、シェーダー方式にはありません。必要な口は、切り替えずに使い続けてください

## <i class="bi bi-sliders2"></i> パネルと数値 <span class="en">Inputs</span>

**左から右へ値を変えたもの**です。画像の下に値を書いています。黄色い欄がその項目の既定値で、ほかの項目は既定値のままです。値にはキーフレームやドライバーを付けられます。

??? info "項目一覧"

    | パネル | 項目 | 英語名 | 既定値 |
    |---|---|---|---|
    | 上の歯・下の歯 | [高さ](#mtm-upper-height) | `Upper Height` | 0.32 |
    | 上の歯・下の歯 | [アーチ](#mtm-upper-arch) | `Upper Arch` | −0.1 |
    | 上の歯・下の歯 | [傾き](#mtm-upper-slant) | `Upper Slant` | 0 |
    | 上の歯・下の歯 | [歯先の反り](#mtm-upper-bend) | `Upper Bend` | 0 |
    | 上の歯・下の歯 | [左右](#mtm-upper-x) | `Upper X` | 0 |
    | 上の歯・下の歯 | [前後](#mtm-upper-forward) | `Upper Forward` | 0 |
    | 歯の形 | [歯の列の幅](#mtm-teeth-width) | `Teeth Width` | 1.12 |
    | 歯の形 | [奥行きカーブ](#mtm-teeth-curve) | `Teeth Curve` | 0.3 |
    | 歯の形 | [歯の数](#mtm-teeth-count) | `Teeth Count` | 8 |
    | 歯の形 | [すき間の太さ](#mtm-gap-width) | `Gap Width` | 0.018 |
    | 歯の形 | 歯の奥行き位置 | `Teeth Depth` | 0.16 |
    | 歯の形 | 線の太さ | `Line Width` | 0.012 |
    | 歯の厚さ | [厚み](#mtm-thickness) | `Thickness` | 0.16 |
    | 歯の厚さ | 厚みを下へずらす | `Thickness Down` | 0.015 |
    | ドロップシャドウ | [唇の影](#mtm-lip-shadow) | `Lip Shadow` | 0.6 |
    | ドロップシャドウ | [影の距離](#mtm-shadow-distance) | `Shadow Distance` | 0.45 |
    | ドロップシャドウ | 唇の影の幅 | `Lip Shadow Size` | 0.12 |
    | ドロップシャドウ | 歯が落とす影 | `Teeth Shadow` | 0.5 |
    | ドロップシャドウ | カメラ追従 | `Camera Follow` | 0.7 |
    | ドロップシャドウ | 影のぼかし | `Shadow Softness` | 0 |
    | 舌 | [舌 上下](#mtm-tongue-updown) | `Tongue Up Down` | −0.35 |
    | 舌 | [舌 前後（奥へ）](#mtm-tongue-back) | `Tongue Back` | 0.95 |
    | 舌 | [舌の幅](#mtm-tongue-width) | `Tongue Width` | 0.58 |
    | 舌 | 舌の厚さ | `Tongue Thickness` | 0.25 |
    | 舌 | 舌の長さ | `Tongue Length` | 0.5 |
    | 内側 | [口の中の奥行き](#mtm-inside-depth) | `Inside Depth` | 1.3 |
    | 内側 | 喉の大きさ | `Throat Size` | 0.45 |
    | 内側 | 喉 上下 | `Throat Up Down` | 0.05 |
    | シェーディング | 輝度 | `Brightness` | 1 |
    | シェーディング | ライトの陰影 | `Light Shading` | オフ |
    | シェーディング | 上下を反転・左右を反転 | `Flip Vertical / Horizontal` | オフ |

    このほかに、歯・すき間・線・厚み・影・舌・口の中・喉の色をそれぞれ変えられます。下の歯の既定値は、高さが 0.2、ほかは上の歯と同じです。

### 上の歯・下の歯 <span class="en">Upper / Lower Teeth</span>

<p style="font-size:.66rem;color:var(--ms-ink-2)">上の歯で比べています。下の歯にも同じ項目があります。上下はそれぞれオン・オフできます。</p>

<div class="ms-prop" id="mtm-upper-height"><div class="ph"><strong>高さ</strong><code>Upper Height</code><span class="chips"><span class="chip p">既定 0.32</span><span class="chip">比較 0.1 → 0.6</span></span></div><p class="desc">歯の付け根から先までの高さ。口の幅の半分を 1 とした値です。</p><img loading="lazy" src="../assets/img/spec/mtm_upper_height.webp" alt="高さを0.1、0.2、0.32、0.45、0.6に変えた比較"><div class="ms-vals" style="--n:5"><span>0.1</span><span>0.2</span><span class="def">0.32</span><span>0.45</span><span>0.6</span></div></div>

<div class="ms-prop" id="mtm-upper-arch"><div class="ph"><strong>アーチ</strong><code>Upper Arch</code><span class="chips"><span class="chip p">既定 −0.1</span><span class="chip">比較 −0.4 → 0.3</span></span></div><p class="desc">歯先の線を弓なりにします。マイナスで中央が下がり、プラスで中央が上がります。</p><img loading="lazy" src="../assets/img/spec/mtm_upper_arch.webp" alt="アーチを−0.4、−0.25、−0.1、0.1、0.3に変えた比較"><div class="ms-vals" style="--n:5"><span>−0.4</span><span>−0.25</span><span class="def">−0.1</span><span>0.1</span><span>0.3</span></div></div>

<div class="ms-prop" id="mtm-upper-slant"><div class="ph"><strong>傾き</strong><code>Upper Slant</code><span class="chips"><span class="chip p">既定 0</span><span class="chip">比較 −0.3 → 0.3</span></span></div><p class="desc">歯先の線を左右に傾けます。片方の口角だけを上げた、にやり顔などに使います。</p><img loading="lazy" src="../assets/img/spec/mtm_upper_slant.webp" alt="傾きを−0.3、−0.15、0、0.15、0.3に変えた比較"><div class="ms-vals" style="--n:5"><span>−0.3</span><span>−0.15</span><span class="def">0</span><span>0.15</span><span>0.3</span></div></div>

<div class="ms-prop" id="mtm-upper-bend"><div class="ph"><strong>歯先の反り</strong><code>Upper Bend</code><span class="chips"><span class="chip p">既定 0</span><span class="chip">比較 −1.2 → 1.2</span></span></div><p class="desc">歯の列を先に向かって前後に反らせます。斜めから見ると、歯の境目の線が曲がって見えます。</p><img loading="lazy" src="../assets/img/spec/mtm_upper_bend.webp" alt="歯先の反りを−1.2、−0.6、0、0.6、1.2に変えた比較"><div class="ms-vals" style="--n:5"><span>−1.2</span><span>−0.6</span><span class="def">0</span><span>0.6</span><span>1.2</span></div></div>

<div class="ms-prop" id="mtm-upper-x"><div class="ph"><strong>左右</strong><code>Upper X</code><span class="chips"><span class="chip p">既定 0</span><span class="chip">比較 −0.4 → 0.4</span></span></div><p class="desc">歯の列を横に動かします。見やすいように「歯の列の幅」を 0.7 にして撮っています。</p><img loading="lazy" src="../assets/img/spec/mtm_upper_x.webp" alt="左右を−0.4、−0.2、0、0.2、0.4に変えた比較"><div class="ms-vals" style="--n:5"><span>−0.4</span><span>−0.2</span><span class="def">0</span><span>0.2</span><span>0.4</span></div></div>

<div class="ms-prop" id="mtm-upper-forward"><div class="ph"><strong>前後</strong><code>Upper Forward</code><span class="chips"><span class="chip p">既定 0</span><span class="chip">比較 −0.6 → 0.15</span></span></div><p class="desc">歯の列を前後に動かします。マイナスで奥へ、プラスで手前へ。口のメッシュより手前に出た歯は描かれないので、プラスは小さな値で使います。</p><img loading="lazy" src="../assets/img/spec/mtm_upper_forward.webp" alt="前後を−0.6、−0.3、−0.15、0、0.15に変えた比較"><div class="ms-vals" style="--n:5"><span>−0.6</span><span>−0.3</span><span>−0.15</span><span class="def">0</span><span>0.15</span></div></div>

### 歯の形 <span class="en">Teeth Shape</span>

<div class="ms-prop" id="mtm-teeth-width"><div class="ph"><strong>歯の列の幅</strong><code>Teeth Width</code><span class="chips"><span class="chip p">既定 1.12</span><span class="chip">比較 0.5 → 1.8</span></span></div><p class="desc">上下の歯の列の横幅（口の幅 = 1）。歯の数はそのままで、列ごと伸び縮みします。</p><img loading="lazy" src="../assets/img/spec/mtm_teeth_width.webp" alt="歯の列の幅を0.5、0.8、1.12、1.4、1.8に変えた比較"><div class="ms-vals" style="--n:5"><span>0.5</span><span>0.8</span><span class="def">1.12</span><span>1.4</span><span>1.8</span></div></div>

<div class="ms-prop" id="mtm-teeth-curve"><div class="ph"><strong>奥行きカーブ</strong><code>Teeth Curve</code><span class="chips"><span class="chip p">既定 0.3</span><span class="chip">比較 0 → 1</span></span></div><p class="desc">歯の列を、口角に向かって奥へ曲げます。斜めから見たときに、裏側へ回り込んだ部分は隠れます。</p><img loading="lazy" src="../assets/img/spec/mtm_teeth_curve.webp" alt="奥行きカーブを0、0.15、0.3、0.6、1に変えた比較"><div class="ms-vals" style="--n:5"><span>0</span><span>0.15</span><span class="def">0.3</span><span>0.6</span><span>1</span></div></div>

<div class="ms-prop" id="mtm-teeth-count"><div class="ph"><strong>歯の数</strong><code>Teeth Count</code><span class="chips"><span class="chip p">既定 8</span><span class="chip">比較 4 → 16</span></span></div><p class="desc">列に並ぶ歯の数。</p><img loading="lazy" src="../assets/img/spec/mtm_teeth_count.webp" alt="歯の数を4、6、8、12、16に変えた比較"><div class="ms-vals" style="--n:5"><span>4</span><span>6</span><span class="def">8</span><span>12</span><span>16</span></div></div>

<div class="ms-prop" id="mtm-gap-width"><div class="ph"><strong>すき間の太さ</strong><code>Gap Width</code><span class="chips"><span class="chip p">既定 0.018</span><span class="chip">比較 0 → 0.08</span></span></div><p class="desc">歯と歯の境目の線の太さ。0 にすると、境目のない一枚の歯になります。</p><img loading="lazy" src="../assets/img/spec/mtm_gap_width.webp" alt="すき間の太さを0、0.01、0.018、0.04、0.08に変えた比較"><div class="ms-vals" style="--n:5"><span>0</span><span>0.01</span><span class="def">0.018</span><span>0.04</span><span>0.08</span></div></div>

### 歯の厚さ <span class="en">Teeth Thickness</span>

<div class="ms-prop" id="mtm-thickness"><div class="ph"><strong>厚み</strong><code>Thickness</code><span class="chips"><span class="chip p">既定 0.16</span><span class="chip">比較 0 → 0.4</span></span></div><p class="desc">歯の厚みとして、歯先の面を描きます。上の歯は下から、下の歯は上から見たときによく見えます。</p><img loading="lazy" src="../assets/img/spec/mtm_thickness.webp" alt="厚みを0、0.08、0.16、0.28、0.4に変えた比較"><div class="ms-vals" style="--n:5"><span>0</span><span>0.08</span><span class="def">0.16</span><span>0.28</span><span>0.4</span></div></div>

### ドロップシャドウ <span class="en">Drop Shadow</span>

<div class="ms-prop" id="mtm-lip-shadow"><div class="ph"><strong>唇の影</strong><code>Lip Shadow</code><span class="chips"><span class="chip p">既定 0.6</span><span class="chip">比較 0 → 1</span></span></div><p class="desc">歯の付け根に落ちる唇の影の濃さ。幅は「唇の影の幅」で変えます。</p><img loading="lazy" src="../assets/img/spec/mtm_lip_shadow.webp" alt="唇の影を0、0.3、0.6、0.8、1に変えた比較"><div class="ms-vals" style="--n:5"><span>0</span><span>0.3</span><span class="def">0.6</span><span>0.8</span><span>1</span></div></div>

<div class="ms-prop" id="mtm-shadow-distance"><div class="ph"><strong>影の距離</strong><code>Shadow Distance</code><span class="chips"><span class="chip p">既定 0.45</span><span class="chip">比較 0 → 1.2</span></span></div><p class="desc">歯が舌や口の奥に落とす影の長さ。「カメラ追従」を上げると、影の向きがカメラに合わせて変わります。</p><img loading="lazy" src="../assets/img/spec/mtm_shadow_distance.webp" alt="影の距離を0、0.2、0.45、0.8、1.2に変えた比較"><div class="ms-vals" style="--n:5"><span>0</span><span>0.2</span><span class="def">0.45</span><span>0.8</span><span>1.2</span></div></div>

### 舌 <span class="en">Tongue</span>

<div class="ms-prop" id="mtm-tongue-updown"><div class="ph"><strong>舌 上下</strong><code>Tongue Up Down</code><span class="chips"><span class="chip p">既定 −0.35</span><span class="chip">比較 −0.7 → 0</span></span></div><p class="desc">舌の高さ。舌は丸い立体として計算しているので、見る角度で形と隠れ方が変わります。</p><img loading="lazy" src="../assets/img/spec/mtm_tongue_updown.webp" alt="舌 上下を−0.7、−0.5、−0.35、−0.2、0に変えた比較"><div class="ms-vals" style="--n:5"><span>−0.7</span><span>−0.5</span><span class="def">−0.35</span><span>−0.2</span><span>0</span></div></div>

<div class="ms-prop" id="mtm-tongue-back"><div class="ph"><strong>舌 前後（奥へ）</strong><code>Tongue Back</code><span class="chips"><span class="chip p">既定 0.95</span><span class="chip">比較 0.4 → 1.8</span></span></div><p class="desc">舌の奥行きの位置。小さいほど手前に出ます。</p><img loading="lazy" src="../assets/img/spec/mtm_tongue_back.webp" alt="舌 前後（奥へ）を0.4、0.7、0.95、1.3、1.8に変えた比較"><div class="ms-vals" style="--n:5"><span>0.4</span><span>0.7</span><span class="def">0.95</span><span>1.3</span><span>1.8</span></div></div>

<div class="ms-prop" id="mtm-tongue-width"><div class="ph"><strong>舌の幅</strong><code>Tongue Width</code><span class="chips"><span class="chip p">既定 0.58</span><span class="chip">比較 0.3 → 0.95</span></span></div><p class="desc">舌の横幅。厚さは「舌の厚さ」、前後の長さは「舌の長さ」で変えます。</p><img loading="lazy" src="../assets/img/spec/mtm_tongue_width.webp" alt="舌の幅を0.3、0.45、0.58、0.75、0.95に変えた比較"><div class="ms-vals" style="--n:5"><span>0.3</span><span>0.45</span><span class="def">0.58</span><span>0.75</span><span>0.95</span></div></div>

### 内側 <span class="en">Inside</span>

<div class="ms-prop" id="mtm-inside-depth"><div class="ph"><strong>口の中の奥行き</strong><code>Inside Depth</code><span class="chips"><span class="chip p">既定 1.3</span><span class="chip">比較 0.5 → 3</span></span></div><p class="desc">口の奥の面までの深さ。深いほど、斜めから見たときに喉が大きくずれます。見やすいように舌をオフにして撮っています。</p><img loading="lazy" src="../assets/img/spec/mtm_inside_depth.webp" alt="口の中の奥行きを0.5、0.9、1.3、2、3に変えた比較"><div class="ms-vals" style="--n:5"><span>0.5</span><span>0.9</span><span class="def">1.3</span><span>2</span><span>3</span></div></div>
