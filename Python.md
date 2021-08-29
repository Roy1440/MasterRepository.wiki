複数のcsvを横方向に結合する処理
```
import os
import csv
import pandas as pd

# URL
# https://teratail.com/questions/310275
#

ReadPath = 'C:/Users/xaldi/Documents/workspace/Python/CsvData'
WritePath = 'C:/Users/xaldi/Documents/workspace/Python/Output'
print(ReadPath)

df1 = []
df2 = []
df3 = []
df_list = [df1,df2,df3]

OutPutDf1 = []
OutPutDf2 = []
OutPutDf3 = []
OutPutDf_list = [OutPutDf1,OutPutDf2,OutPutDf3]

i = 0

for filename in os.listdir(ReadPath):

    FileNamePath = ReadPath + '/' + filename
    print(FileNamePath)

    df_list[i].append(pd.read_csv(FileNamePath, index_col=0))
    OutPutDf_list[i] = pd.concat(df_list[i], axis='columns').reset_index()

    i = i+1
    if (i==3):
        i = 0

for j in range(3):
    SaveFileName = WritePath + '/' + 'Area' + str(j) + '.csv'
    OutPutDf_list[j].to_csv(SaveFileName,index=False)

print(SaveFileName)
#print(OutPutDf_list[0])
#print(OutPutDf_list[1])
#print(OutPutDf_list[2])

```