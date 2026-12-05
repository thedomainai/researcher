# 階層的構造形成とダークマターハローの統計

宇宙の大規模構造は、微小な初期密度のゆらぎが重力によって徐々に成長し、小さな天体がより大きな天体へと合体していく「階層的構造形成」という過程を通じて形成されたと考えられている。この過程の主役はダークマター（光を発せず重力のみで存在が確認される未知の物質）であり、その集まりである「ハロー」の個数・質量分布・内部構造を統計的に記述することは、宇宙の物質密度や構造形成の速さを決める宇宙論パラメータを測定するための基盤となる。弱い重力レンズ効果（背景の銀河の形が手前の質量分布によってわずかに歪む現象）による観測的検証とも結びつき、理論と観測の両面から宇宙モデルの正しさを検証する中心的な枠組みを成している。

## 概要

重力による階層的クラスタリングでは、小さな密度ゆらぎがまず収縮して小さなハローを形成し、それらが合体を繰り返して次第に大きなハローへと成長する。この過程で生まれるハローの質量ごとの個数（質量関数）、ハロー内部に残る小さな構造（サブハロー）の統計、そして物質分布の非線形な密度ゆらぎの強さ（非線形パワースペクトル）は、いずれも初期条件やダークマターの性質を反映した普遍的なふるまいを示すとされる。これらの理論的予測は、弱い重力レンズ観測によるクラスタリング振幅の測定と比較することで検証される。

## 理論的背景と知見

Sheth・Mo・Tormen（2001）は、球対称な崩壊を仮定する従来のPress–Schechter理論を拡張し、周囲のせん断場の影響を受ける「楕円形崩壊」モデルを提案した。球対称崩壊モデルでは、ある領域が崩壊するかどうかを決める密度のしきい値が最終的な質量に依存しないと仮定されていたが、楕円形崩壊モデルではこのしきい値が領域の形状や周囲の重力場に応じて変化する。この改良により、シミュレーションで観測される高質量天体の過小評価・低質量天体の過大評価という従来モデルの不一致が大幅に縮小された。

Smith・Peacock・Jenkins・Whiteら（2003）は、大規模なN体シミュレーション（重力相互作用する多数の粒子の軌道を計算機上で追跡する手法）を用いて非線形領域の物質パワースペクトルを調べ、従来仮定されていた「安定クラスタリング」（高度に非線形化した構造が固有座標系で凍結しているという仮定）が実際のシミュレーション結果とは異なり、時間依存性が弱いことを示した。この不一致はハローが継続的な合体によって変形を受け続けることに起因すると解釈され、個々のハローの性質を足し合わせて物質分布全体を記述する「ハローモデル」によって、この非線形パワースペクトルの振る舞いをより精度よく再現できることが示された。

Tinker・Kravtsov・Klypinら（2008）は、球面過密度質量（特定の過密度を持つ球の半径内で測った質量）を用いたハロー質量関数の較正を行い、z≲2の範囲でビリアル質量10^11〜10^15太陽質量にわたり約5%の精度で予測できることを示した。同時に、ハロー質量関数は宇宙論パラメータや赤方偏移に依らない単一の普遍形で記述できるわけではないことも明らかになった。

Springel・Wang・Vogelsbergerら（2008）によるAquariusプロジェクトでは、銀河系サイズのダークマターハローに対する最高解像度のN体シミュレーションが行われ、ビリアル半径内に最大約30万個の重力的に束縛されたサブハローが階層的に（サブハロー内にさらにサブハローが入れ子になる形で、最大4世代まで）存在することが確認された。ただし主ハロー内の部分構造の質量比率はサブハロー内部よりも高く、構造が入れ子になるほど部分構造の割合は低下する傾向が示された。

これらの理論的枠組みは、Amon・Gruen・Troxelら（2022）によるDark Energy Surveyの宇宙シア（弱い重力レンズによる広域の銀河形状のひずみ）観測と対比される。4143平方度・1億個以上の銀河の形を用いた測定から、クラスタリング振幅を表すパラメータS₈について0.759〜0.772程度という3%精度の制約が得られ、これはより高赤方偏移のプランク衛星によるCMB（宇宙マイクロ波背景放射）観測からの予測値よりもやや低い値を示している。

## 意義と未解決の問い

- ハロー質量関数とサブハロー統計の理論モデルは、N体シミュレーションという理論的・計算的手法によって検証されてきたが、球面過密度の定義や解像度の限界といった計算資源の制約が、質量関数の精度やサブハロー世代数の決定に影響する。
- 楕円形崩壊モデルとハローモデルはシミュレーション結果への適合という形で検証されているが、安定クラスタリング仮説が破れる物理的メカニズム（継続的な合体によるハローの変形）の定量的な理解は発展途上である。
- 弱い重力レンズによるS₈測定が低赤方偏移と高赤方偏移（CMB）とでわずかに異なる値を示す傾向は、理論的予測と観測との間に残された緊張関係であり、系統誤差か、構造形成モデルの未知の要素かは明確に結論づけられていない。
- Aquariusプロジェクトが示したサブハローの階層的入れ子構造は大規模シミュレーションで確認された実証的知見だが、地球質量程度までの外挿による部分構造質量比の予測は、観測的に直接検証されていない理論的推定にとどまる。
- ハロー質量関数が宇宙論パラメータや赤方偏移に依らない普遍形で表せないという知見は、精密宇宙論に向けた較正作業が個別の条件ごとに必要であることを示しており、単純な普遍則への期待に限界があることを意味する。

## 関連概念

[[baryon-acoustic-oscillation-large-scale-structure]], [[cmb-precision-cosmology]], [[nfw-dark-matter-halo-profile]], [[missing-satellites-problem]]

## 参考ソース

* **タイトル**: Dark Energy Survey Year 3 results: Cosmology from cosmic shear and robustness to data calibration (2022)
  **ファイルパス**: `raw/papers/cosmology_astrophysics/dark-energy-survey-year-3-results-cosmology-from-cosmic-shear-and-robustness-to-.md`

* **タイトル**: Large-scale structure of the Universe and cosmological perturbation theory (2002)
  **ファイルパス**: `raw/papers/cosmology_astrophysics/large-scale-structure-of-the-universe-and-cosmological-perturbation-theory.md`

* **タイトル**: Stable clustering, the halo model and non-linear cosmological power spectra (2003)
  **ファイルパス**: `raw/papers/cosmology_astrophysics/stable-clustering-the-halo-model-and-non-linear-cosmological-power-spectra.md`

* **タイトル**: The Aquarius Project: the subhaloes of galactic haloes (2008)
  **ファイルパス**: `raw/papers/cosmology_astrophysics/the-aquarius-project-the-subhaloes-of-galactic-haloes.md`

* **タイトル**: Toward a Halo Mass Function for Precision Cosmology: The Limits of Universality (2008)
  **ファイルパス**: `raw/papers/cosmology_astrophysics/toward-a-halo-mass-function-for-precision-cosmology-the-limits-of-universality.md`

* **タイトル**: Ellipsoidal collapse and an improved model for the number and spatial distribution of dark matter haloes (2001)
  **ファイルパス**: `raw/papers/cosmology_astrophysics/ellipsoidal-collapse-and-an-improved-model-for-the-number-and-spatial-distributi.md`
