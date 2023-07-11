# ニュートン法

## 参考
+ 

## 用途
+ 与えられた方程式  $f(\boldsymbol{x})=0$ の解を反復&数値的に求める手法.
+ 導関数が0になる解を求めるような最適化にはニュートン法を利用できる.

## 特徴
+ 関数 $y=f(\boldsymbol{x})$ を設定する.
+ 初期値 $\boldsymbol{x_{0}}$ から逐次 $\boldsymbol{x_{1}},\boldsymbol{x_{2}},\cdots$ と最適解 $\hat{\boldsymbol{x}}$ に近づけていく.

### 適用方法
1. 初期値 $\boldsymbol{x}_{0}$ と ある十分小さいスカラ値 $\epsilon$ を与える.
2.  $\boldsymbol{x}_{k}$ における関数 $f(\boldsymbol{x}_{k})$ の接線(接平面)と $\boldsymbol{x}$ の各軸(次元)との交点(パラメータ) $\boldsymbol{x}_{k+1}$ を求める.
3. 右式の条件を満たした場合, 反復処理を終了 $||\boldsymbol{x}_{k+1} - \boldsymbol{x}_k|| \leqq \epsilon$

### 更新式
```math
\boldsymbol{x}_{k+1} = \boldsymbol{x}_{k} - \frac{f(\boldsymbol{x}_k)}{f'(\boldsymbol{x}_k)}
```

