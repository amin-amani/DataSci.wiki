Mount drive like this
```
from google.colab import drive
drive.mount('/content/gdrive')
df = pd.read_csv( "/content/gdrive/My Drive/DataSets/BreastTissue.csv", encoding = "ISO-8859-1")
```