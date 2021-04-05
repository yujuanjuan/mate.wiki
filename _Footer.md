@@ -0,0 +1,59 @@


### 【通用字符编码检测器】
```math
E = mc^2
```

[Python 版本字符编码检查](https://github.com/chardet/chardet)
[C++ 版本字符编码检查](https://github.com/sspring/chardet)
[JavaScript 版本字符编码检查](https://github.com/aadsm/jschardet)

从文件/url中的数据流判断对应的编码类型 DEMO

```
>>> pip install charset
>>> import chardet
>>> f = open('songs.txt','r')
>>> result = chardet.detect(f.read())
>>> result
{'confidence': 0.99, 'encoding': 'utf-8'}
```

```
def description_of(file, name='stdin'):
    detector = UniversalDetector()
    for line in file:
        detector.feed(line)
    detector.close()
    result = detector.result
    if result['encoding']:
        return '%s: %s with confidence %s' % (name, result['encoding'], result['confidence'])
    else:
        return '%s: no result' % name
```

```
import chardet  
import urllib  
TestData = urllib.urlopen('http://www.baidu.com/').read()  
print chardet.detect(TestData)  

运行结果：  {'confidence': 0.99, 'encoding': 'GB2312'}
```

```
import urllib
from chardet.universaldetector import UniversalDetector
usock = urllib.urlopen('http://www.baidu.com/')
detector = UniversalDetector()
for line in usock.readlines():
    detector.feed(line)
    if detector.done: break
detector.close()
usock.close()
print detector.result
 
运行结果：{'confidence': 0.99, 'encoding': 'GB2312'}
```
