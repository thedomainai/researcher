# ハッブル定数の緊張問題

ハッブル定数とは、宇宙が膨張している速さを示す数値のことで、現在の宇宙の年齢や大きさのスケールを決める最も基本的なパラメータの一つである。この定数を測る方法には大きく二つの系統があり、近傍の天体を使って直接測る方法と、宇宙初期の名残から逆算する方法がある。近年、この二つの系統で得られる値が、測定誤差では説明しにくいほど異なっていることが分かってきた。これが「ハッブル定数の緊張問題」であり、宇宙を記述する標準モデルに見落としがあるのか、測定そのものに未知の系統誤差があるのかを問う、現代宇宙論の大きな論点になっている。

## 概要

ハッブル定数の推定には、二つの独立した経路がある。一つは、セファイド変光星という明るさの変化パターンから距離が分かる星を足がかりに、その星がある銀河で観測された超新星の明るさを校正し、さらに遠方の超新星観測へと「距離梯子」を伸ばしていく局所的な方法である。もう一つは、宇宙マイクロ波背景放射(CMB、宇宙誕生から約38万年後に放たれた光の残光)や、銀河分布に刻まれた音速ホライズン(初期宇宙で音波が伝わった距離を標準的な「ものさし」として使う手法)といった、宇宙初期の物理から宇宙論パラメータ全体を同時にフィットして導く方法である。これら二つの方法で得られたハッブル定数の値に統計的な不一致があることが、本概念の核心である。

## 理論的背景と知見

局所的測定の代表例は、Riessらによる研究である。2016年の研究では、Hubble Space Telescope(HST)のWFC3カメラを用いてセファイドの観測を改善し、距離梯子の不確実性を3.3%から2.4%まで縮小した。校正の基準点として、NGC 4258の水メーザー、大マゼラン雲の食連星、銀河系内セファイドの視差という複数の幾何学的距離指標を用い、相対的な系統誤差を抑える工夫がなされている。2022年の研究(SH0ESチーム)では、同一の観測装置・フィルターで42個のIa型超新星とその母銀河のセファイドを観測し、Gaia EDR3の視差やNGC 4258のメーザー試料を3倍に拡大するなど校正を一段と精密化し、不確実性を1 km/s/Mpc程度まで絞り込んだ。これらの研究が示す局所的なハッブル定数の値は、宇宙初期由来の推定値より高い傾向にある。

一方、宇宙初期由来の推定としては、BennettらによるWMAP9年観測の結果があり、CMBの温度・偏光の全天図からΛCDM模型(宇宙の標準模型)のパラメータを高精度に決定している。この研究では、CMB単独の結果を、より微細スケールのCMBデータやバリオン音響振動(BAO)、ハッブル定数測定と組み合わせることで、整合性や緊張の有無を検討している。さらに新しいデータとして、DESI(Dark Energy Spectroscopic Instrument)による2024年のBAO測定があり、650万個を超える天体を用いて音速ホライズンという標準尺度に対する距離や膨張率を赤方偏移の7つのビンで測定した。DESIのBAOデータ単独、あるいはビッグバン元素合成からのバリオン密度事前情報とCMBの音響角スケールを組み合わせた場合、ハッブル定数はおよそ68.5 km/s/Mpcと得られ、PlanckのCMBデータとCMBレンジング(CMB光が重力で曲げられる効果)を加えた場合はおよそ68.0 km/s/Mpcとなる。これらの値は、局所測定で得られる値より低く、両者の間に有意な差が存在することが複数の独立な手法で確認されている。

## 意義と未解決の問い

- 局所的測定と初期宇宙由来推定という独立した二つの経路が、互いに矛盾しない精度向上を重ねてきたにもかかわらず、一致しない値に収束している点は、単純な測定誤差では説明しづらい状況を示している。
- 距離梯子による逐次校正は、各段階の校正誤差が次の段階に伝播する構造を持つため、どこかに未知の系統誤差が潜んでいる可能性を排除できない。これは測定対象についての情報の不完全性という制約と関わる問題であり、系統誤差の検証自体が精密化の鍵になっている。
- 音速ホライズンを標準尺度とする早期宇宙推定は、ΛCDM模型のパラメータに強く依存するため、模型そのものに見落としがある可能性(新物理仮説)と、観測上の未知の系統誤差という二つの競合する説明がまだ切り分けられていない。
- DESIのBAO単独の結果とCMBを組み合わせた結果で得られるハッブル定数にも差があり、どのデータセットの組み合わせが最も信頼できるかという方法論的な課題が残っている。
- この緊張が測定上の問題として解消されるのか、あるいは宇宙論の標準模型を修正する新物理の兆候なのかは、ソースの時点では未解決の問いとして残されている。

## 関連概念

- [[cmb-precision-cosmology]]
- [[baryon-acoustic-oscillation-large-scale-structure]]
- [[cosmological-constant-dark-energy-acceleration]]

## 参考ソース

* **タイトル**: A Comprehensive Measurement of the Local Value of the Hubble Constant with 1 km s −1 Mpc −1 Uncertainty from the Hubble Space Telescope and the SH0ES Team (2022)
  **ファイルパス**: `raw/papers/cosmology_astrophysics/a-comprehensive-measurement-of-the-local-value-of-the-hubble-constant-with-1-km-.md`

* **タイトル**: NINE-YEAR WILKINSON MICROWAVE ANISOTROPY PROBE (WMAP) OBSERVATIONS: FINAL MAPS AND RESULTS (2013)
  **ファイルパス**: `raw/papers/cosmology_astrophysics/nine-year-wilkinson-microwave-anisotropy-probe-wmap-observations-final-maps-and-.md`

* **タイトル**: A 2.4% DETERMINATION OF THE LOCAL VALUE OF THE HUBBLE CONSTANT (2016)
  **ファイルパス**: `raw/papers/cosmology_astrophysics/a-24-determination-of-the-local-value-of-the-hubble-constant.md`

* **タイトル**: DESI 2024 VI: cosmological constraints from the measurements of baryon acoustic oscillations (2025)
  **ファイルパス**: `raw/papers/cosmology_astrophysics/desi-2024-vi-cosmological-constraints-from-the-measurements-of-baryon-acoustic-o.md`
