利用 bs4 與 urllib.request 自動查驗網頁連結內容資料

```python
from bs4 import BeautifulSoup
import urllib.request

resp = urllib.request.urlopen("https://github.com/2015fallhw/2015fallcpb/wiki")
soup = BeautifulSoup(resp, from_encoding=resp.info().get_param('charset'))

count = 0
count2 = 0
# 利用 soup 找出所有 anchor 連結, 然後開啟連結檢查那些頁面為 404 (即 url 資料 not found)
for link in soup.find_all('a', href=True):
    #print(type(link['href']))
    url = link['href']
    if "http://" in url:
        #print(url)
        try:
            #html = urllib.request.urlopen(url).read()
            #print(html)
            resp2 = urllib.request.urlopen(url)
            soup2 = BeautifulSoup(resp2, from_encoding=resp2.info().get_param('charset'))
            for link2 in soup2.find_all('a', href=True):
                if "個人網頁" in link2.text:
                    count2 += 1
                    print(link2.text)
        except:
            count += 1
            print("404: ", url)
print(count, count2)

```
