
# B4実験テーマBグループ1(5/27~6/3)
目的. MPPCの平均フォトン取得数の、MPPCへの印加電圧による寄与を調べた

## 方法
1. パルスジェネレーターを電圧2.4V(peak to peak), 周期100nsで固定、MPPCの印加電圧を55V-56.5Vまで0.5V刻み、55V-52.2Vまで0.2V刻みで各10000イベントずつデータ取得(実験で用いたMPPCのチャンネルはch26とch29)
2. データをヒストグラムにして、そのピーク位置をガウスフィット
![ヒストグラム](https://github.com/YTakagi-15/B4exp_team1/blob/main/plascin/fitgraph/led2029_26.gif)
3. ピーク位置(0,1,2...)とMCA channelが対応した直線を得て、直線式に-0.5-5.5の半整数を代入し、各ピークの区間を決めた
![ピーク直線](https://github.com/YTakagi-15/B4exp_team1/blob/main/plascin/linegraph/led2029_26.gif)
4. 3で決めた区間内のフォトン数を数え、(ピーク位置)×(その区間のフォトン数)÷(事象数(10000))　である印加電圧における平均フォトン取得数を出した
![区間ごとのフォトン数](https://github.com/YTakagi-15/B4exp_team1/blob/main/plascin/rebingraph/led2029_26.gif)
5. 2~4の作業を各チャンネル、各印加電圧で行い、横軸印加電圧、縦軸平均フォトン数のグラフにプロットした

![実験結果](https://github.com/YTakagi-15/B4exp_team1/blob/main/plascin/jikkenn%20photon.png)
