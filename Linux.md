find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null

./ 目前資料夾
/ 整個地方

sort data.txt | uniq -u
只出現一次的那行文字

sort data.txt
先把所有行排序  
→ 相同內容的行會排在一起

uniq -u
uniq = 只看「相鄰」的重複行  
`-u` = **只顯示沒有重複的那一行**

uniq -d 顯示 _只出現多次_ 的行

strings
cat不能顯示的binary file要用strings

base64 data.txt -d
解碼

xxd -r data.txt > data
還原hexdump

解壓縮:
gzip   ->  gunzip file.gz
bzip2  ->  bunzip2 file.bz2
tar    ->  tar xf file.tar
解壓縮前要mv給他副檔名
