Welcome to the pandas wiki!

pandas的数据结构：series & Dataframe
# 1，导入pandas
  `import pandas as pd`
  `import numpy as np`
# 2,series 和 Dataframe 的区别
## series为一维数组.例：
`s=pd.series(np.random.randn(5))`
`# 0   -0.503359
# 1    0.391060
# 2   -0.206316
# 3    1.525872
# 4   -0.757832`
## Dataframe为多维数组。例：
`c={'one':pd.Series([1.,2.,3.]),
    'two':pd.Series([1.,2.,3.,4.])}
 df=pd.DataFrame(c)
 df`
`	# one	two
# 0	1.0	1.0
# 1	2.0	2.0
# 2	3.0	3.0
# 3	NaN	4.0`
3,