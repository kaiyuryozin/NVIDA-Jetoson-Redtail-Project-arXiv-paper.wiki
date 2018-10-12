III. SYSTEM DESCRIPTION

森林飛行実験のための堅牢で柔軟なプラットフォームを確保するために、我々は安価な市販のコンポーネントを使用することを選択した。

図1に示す当社のハードウェア設定には、オープンソースのPixhawkオートパイロットを搭載した3DR Iris +クワッドコプロセッサと、Auvidea J120キャリアボードを搭載したNVIDIA Jetson TX1が含まれています。

このホワイトペーパーで説明しているビジョン処理は、単一の正面向きのMicrosoft HD Lifecam HD5000 USBカメラを使用し、720pモードで30fpsで動作します。すべての処理はJetson TX1で行われます。

3dR Iris + quadcopterは、必要に応じて、DJI Flame Wheelなどの同様の450〜550の無人機で置き換えることができます。

MAVは下向き、ソナーで高フレームレート（400 Hz）でPX4FLOWオプティカルフローセンサ、及びライダーライトV3を備えている。PX4FLOWはによって信頼メトリック位置及び姿勢推定を提供し、ETH [15]によってPX4 / Pixhawkプロジェクトのために開発します地上で2Dオプティカルフローを計算し、地上距離測定とジャイロ測定を使用して車両の地上速度を計算します。

計算されると、この速度は実行中の拡張カルマンフィルタ（EKF）に送られます
Pixhawk上で、さらに正確な状態推定のために他のセンサ測定値（例えば、IMU）と融合させる。

図2の図は、当社のソフトウェアアーキテクチャを示しています。

![Fig. 1. Our MAV following a trail in a forest.](https://blog-imgs-123.fc2.com/k/a/i/kaiyuryozin/20181012141553acb.png)　![Fig. 2. System diagram.](https://blog-imgs-123.fc2.com/k/a/i/kaiyuryozin/20181012141551d70.png)

