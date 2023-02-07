# Release Notes

## 2023/02/07 - 1.1.1
- 在 podspec 中移除了對於 arm64 架構的排除

## 2022/09/08 - 1.1.0
- 在 GADCustomEvent 中移除了 didUntrackView 的 trek ad destroy 實作

## 2022/08/26 - 1.0.9
- 新增了 AotterTrekGADMediaAdapter 作為 admob v9 adapter 的新支援
- 舊的 CustomEvent 仍然可以使用

## 2022/08/08 - 1.0.8
- 移除了多餘的 log
- 移除了 suprAd 中 placeUid 的 fallback，改為直接回傳 error message. 此版強制需使用 adType + adPlace
- 實作了 mediaContentAspectRatio property

## 2022/06/07 - 1.0.8-beta2
- 在 didUntrackView 時將 trek ad destroy
- 現在 nativeAd 會以非同步方式顯示 main Image 在 mediaView 上了

# Verions 
| release date | admob mediation version | mediationVersion | mediationVersionCode | 
| --- | --- | --- | --- |
| 2023/02/07 | 1.1.1 | AdMob_1.1.1 | 7 |
| 2022/09/08 | 1.1.0 | AdMob_1.1.0 | 6 |
| 2022/08/26 | 1.0.9 | AdMob_1.0.9 | 5 |
| 2022/08/08 | 1.0.8 | AdMob_1.0.8 | 4 |
| 2022/06/07 | 1.0.8-beta2 | AdMob_1.0.8-beta2 | 3 |
| 2022/06/06 | 1.0.7 | AdMob_1.0.7 | 2 |
| 2021/09/15 | 1.0.6 | AdMob_1.0.6 | 1 | 

