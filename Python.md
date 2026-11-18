## 설정

### 확인
#### 설치된 Python 경로 확인

```python
>>> import sys
>>> print sys.prefix
```

## 문법
[Python 문법](Python-문법) 참조

## docstring

### reStructuredTextスタイル

```python
def func(arg1, arg2):
    """概要
    
    詳細説明
    
    :param int 引数(arg1)の名前: 引数(arg1)の説明
    :param 引数(arg2)の名前: 引数(arg2)の説明
    :type 引数(arg2)の名前: 引数(arg2)の型
    :return: 戻り値の説明
    :rtype: 戻り値の型
    :raises 例外の名前: 例外の定義
    """
    value = arg1 + arg2
    return value
```

### Googleスタイル

```python
def func(arg1, arg2):
    """概要

    詳細説明

    Args:
        引数(arg1)の名前 (引数(arg1)の型): 引数(arg1)の説明
        引数(arg2)の名前 (:obj:`引数(arg2)の型`, optional): 引数(arg2)の説明

    Returns:
        戻り値の型: 戻り値の説明

    Raises:
        例外の名前: 例外の説明

    Yields:
        戻り値の型: 戻り値についての説明

    Examples:

        関数の使い方

        >>> func(5, 6)
        11

    Note:
        注意事項や注釈など

    """
    value = arg1 + arg2
    return value
```

## 날짜/시간
date, time, datetime 객체 사용.

### 날짜 시간 포맷팅

```python
time.strftime()
```

C함수를 쓰기 때문에 유니코드를 전달할 때는 포맷팅 문자열을 utf-8로 인코딩을 해야함.
```python
time.strftime(u'%d\u200f/%m\u200f/%Y %H:%M:%S'.encode('utf-8'), t).decode('utf-8')
```

### 현재 날짜/시간

```python
from datetime import datetime

datetime.today()
datetime.now([tz])
```

### 요일 확인

```python
 datetimeObj.weekday()
```
Return the day of the week as an integer, where Monday is 0 and Sunday is 6. The same as self.date().weekday().

```python
datetimeObj.isoweekday()
```
Return the day of the week as an integer, where Monday is 1 and Sunday is 7. The same as self.date().isoweekday().

### Sleep

```python
import time
time.sleep(sec)
```

## CSV
### Read

```python
import csv

with open('some.csv', 'rb') as f:
    reader = csv.reader(f)
    for row in reader:
        print row
```

### Write

```python
import csv

with open('filename.csv', 'w') as f:
    writer = csv.writer(f, lineterminator='\n')
    writer.writerow(list)
    writer.writerows(array2d)
```

## JSON

http://docs.python.org/2/library/json.html

### JSON Encoding

```python
import json

json.dumps(data)
json.dumps(data, sort_keys=True)
```

### JSON Decoding

```python
import json

data = json.loads(json_string)
```

## Http, URL
### GET

```python
import urllib

url = 'http://dna.daum.net'
data = urllib.urlopen(url).read()
```

```python
import urllib2
try:
  data = urllib2.urlopen(url).read()
except urllib2.HTTPError, e:
  print "HTTP error: %d" % e.code
except urllib2.URLError, e:
  print "Network error: %s" % e.reason.args[1]
```

인증이 필요한 경우
```python
import urllib2

url = 'http://www.abc.com/index.html'
username = 'user'
password = 'pass'
p = urllib2.HTTPPasswordMgrWithDefaultRealm()

p.add_password(None, url, username, password)

handler = urllib2.HTTPBasicAuthHandler(p)
opener = urllib2.build_opener(handler)
urllib2.install_opener(opener)

page = urllib2.urlopen(url).read()
```

### POST

```python
import urllib

url = "http://apis.daum.net/search/knowledge?&;output=xml&q=OpenAPI"

apikey = "DAUM_SEARCH_DEMO_APIKEY"
output = "xml"
q = "OpenAPI"

params = urllib.urlencode({
  'apikey': apikey,
  'output': output,
  'q': q
})

data = urllib.urlopen(url, params).read()
```

## OS
### 명령행 인수

```python
import sys

argc = len(sys.argv)

print 'argument 1: ' + sys.argv[1]
print 'argument 2: ' + sys.argv[2]
# . . .
```

### 현재 파일의 경로 가져오기

```python
import os.path

os.path.dirname(__file__)
```

### Command 실행

```python
import subprocess
subprocess.call("command1")
subprocess.call(["command1", "arg1", "arg2"])
```

## IO

### File IO

```python
f = open("file.name", "r", encoding="utf-8")
s = f.read()
f.close()
```

#### 파일 존재여부 확인

```python
import os.path
os.path.exists(path)
```

#### 파일 및 디렉토리 목록 

```python
for root, dirs, files in os.walk(directory):
    for file in files:
        if file.endswith('.txt'):
            print file
```

#### 파일 이름만 가져오기

```python
>>> print os.path.splitext(os.path.basename("hemanth.txt"))[0]
hemanth
```

## Random

```python
>>> import random
>>> random.random()
0.90389642027948769

>>> random.randrange(1,7)
6

>>> abc = ['a', 'b', 'c', 'd', 'e']
>>> random.shuffle(abc)
>>> abc
['a', 'd', 'e', 'b', 'c']

>>> abc
['e', 'd', 'a', 'c', 'b']
>>> random.choice(abc)
'a'
```
