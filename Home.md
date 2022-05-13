# 기능 목록
## 파일 정보 받아오기  
### filestat1, filestat2  
stat 함수를 이용해 text1과 text2 파일 정보를 가져옵니다. stat 함수는 stat 구조체에 파일의 정보를 저장합니다.  
## 파일 시간 받아오기  
### filetime1, filetime2  
localtime 함수를 통해 stat.st_mtime의 시간 정보를 tm 구조체로 가져옵니다. tm 구조체에 월, 일, 시, 분 등의 정보가 저장되어 있습니다.  
## 파일 사이즈 비교  
### sizecmp  
text1 파일과 text2 파일의 stat.st_size를 비교하여 크기를 비교합니다.  
## 파일 블락 수 비교  
### blockcmp  
text1 파일과 text2 파일의 stat.st_blocks를 비교하여 블락 수를 비교합니다.  
## 파일 수정 날짜(월/일) 비교  
### datecmp  
text1 파일과 text2 파일의 tm.tm_mon 및 tm.tm_mday 를 비교하여 수정 날짜를 비교합니다.  
## 파일 수정 시간(시/분) 비교  
### timecmp  
text1 파일과 text2 파일의 tm.tm_hour 및 tm.tm_min 를 비교하여 수정 날짜를 비교합니다.  