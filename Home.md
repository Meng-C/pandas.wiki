Welcome to the pandas wiki!

pandas的数据结构：series & Dataframe
# 1，导入pandas
## ##  `import pandas as pd
## ##  import numpy as np  `

# 2,series 和 Dataframe 的区别
## series为一维数组.例：
## ##  `s=pd.Series(np.random.randn(5))`  

## Dataframe为多维数组。例：
## ##  `c={'year':pd.Series(['1992','1995','1998','2001','2005','2008','2011']),
## ##    'sex':pd.Series(['M','F','M','F','F','F','M']),
## ##    'num':pd.Series(['158','12','','245','89','963'])}
## ##  df=pd.DataFrame(c)`
# 对象属性
## 索引
### Series 对象包含两个主要的属性：index 和 values：
### DataFrame(data=None,index=None,coloumns=None)
## 重新索引
###  Series.reindex(index=None,**kwargs) **kwargs 中常用的参数有俩：method & fill_value 
### method:{'backfill', 'bfill', 'pad', 'ffill', None} 参数用于指定插值（填充）方式，当没有给出时，自动用 fill_value 填充，默认为 NaN
## ## `s.reindex(['one','two','there','four','five','six'],fill_value=0)`
### DataFrame .reindex(index=None,columns=None,**kwargs)
## ## `df.reindex(index=range(1,8),columns=['year','sex','num'],fill_value=np.nan,method='ffill')`
## 删除项
### s.drop(labels, axis=0) 
### df.drop(labels, axis=0)
## 切片
## ## `s[:2]`
## ## `df.year=df.year.astype(float)
## ## df[df['year']>=100]`
## 算数运算
### Series直接运算符号
## ## `s1=pd.Series(np.random.randn(5))
## ## s1.index=range(1,6)
## ## s2=pd.Series(np.random.randn(5))
## ## s2.index=range(3,8)
## ## s1+s2`
### 其他算术方法还有：sub(), div(), mul()
## ## df1=pd.DataFrame({'1':['12','3','4'],
## ##                  '2':['2','13','8'],
## ##                  '3':['22','23','5'],
## ##                  '4':['32','33','6']}).astype(float)
## ## df2=pd.DataFrame({'7':['12','3','4'],
## ##                  '8':['2','13','8'],
## ##                  '5':['22','23','5'],
## ##                  '3':['32','33','6']}).astype(float)
## ## df1.add(df2,fill_value=0)
## 函数运用
### DataFrame.apply(func, axis=0, args=(), **kwds) 

## 排序&排名
###  Series.sort_index(ascending=True) 根据索引排序，默认为升序
###  Series.order() 根据值排序
### Series.rank(method='average', ascending=True)  method : average, min, max, first
### DateFrame 的 sort_index(axis=0, by=None, ascending=True) ，axis=0按列，axis=1按行
### DataFrame 的 .rank(axis=0, method='average', ascending=True)
## 统计方法
### DataFrame.mean(axis=0,skipna=True)
### 统计函数count,describe,max,min,argmin,argmax,idxmin,idxmax,quantile,sum,mean,median,mad,var,std,skew,cumsum,cummax,cummin,cumprod,diff,pct_change

## 处理缺失值： dropna , fillna , isnull , notnull
### dropna(axis=0, how='any', thresh=None)
### fillna(value=None, method=None, axis=0)
### Series: dropna  , isnull , notnull
### DataFrame: dropna , fillna , isnull , notnull