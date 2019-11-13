### 많이 쓰이는 명령
* 스크립트 위치로 이동
  * pushd %~dp0
* 파일 및 폴더 확인
  * if exist FN.EXT
  * if not exist DN
* FOR 루프
  * for /L %%i in (1, 1, 10) do ( ... )
  * 초기값, 증가값, 목표값

* Sample : 파일명 일괄변환
~~~
@echo off
set PR= 
set /p PR= INPUT : 
for /L %%i in (1, 1, 30) do (     
    if exist "01 (%%i).jpg" (
        if %%i LSS 10 (
            ren "01 (%%i).jpg" "%PR%00%%i.jpg"
        )else (
            ren "01 (%%i).jpg" "%PR%0%%i.jpg"
        )
    )
)
~~~

* 경로 확인
  * %0 : 파일 전체 경로 :  C:\Test\Path\ex1.txt
  * %~d0 : 드라이브명 : C:
  * %~p0 : 경로 : \Test\Path\
  * %~n0 : 파일명 : ex1
  * %~x0 : 확장자 : ex1
  * %~dp0 : 드라이브와 경로 : C:\Test\Path\

* 키보드 입력
  * set STR=
  * set /p STR=아무 문자열이나 입력하세요:
  * echo 입력받은 문자열 : %STR%

* Pause : 동작을 중지하고 키입력을 받아야 이후 명령 수행
* 콘솔 색상 지정 : color 61
  * 배경색|문자색 61 = 노랑색 배경 파랑색 글자
  * 0 : 검은색
  * 1 : 파랑색
  * 2 : 초록색
  * 3 : 옥색
  * 4 : 빨강색
  * 5 : 자주색
  * 6 : 노랑색
  * 7 : 흰색
  * 8 : 회색
  * 9 : 연한 파랑색
  * A : 연한 초록색
  * B : 연한 옥색
  * C : 연한 빨강색
  * D : 연한 자주색
  * E : 연한 노랑색
  * F : 밝은 흰색

* 배치파일 샘플 : 3가지 일을 동시에 처리한 후 cygwin의 delay로 일정시간 체크한 후 에러로 처리
~~~
@echo off
SET /A LOOP_COUNT=1
SET /A LOOP_MAX_COUNT=5
SET CYGWIN_DELAY=[Cygwin 경로]\delay.exe
SET DELAY_TIME=5m

rem WORK1, 2, 3를 동시에 돌린다. 다음 작업에 dependency 가 있는 작업에
rem start의 /W 옵션을 주어 기다리도록 한다.
start WORK1.bat
start WORK2.bat
start /W WORK3.bat
goto CHECK

:DELAY
rem if LOOP_COUNT >= LOOP_MAX_COUNT
IF %LOOP_COUNT% GEQ %LOOP_MAX_COUNT% (
   echo ERROR!
   exit 1
)
rem Delay 한다.
%CYGWIN_DELAY% %DELAY_TIME%
rem LOOP_COUNT += 1
SET /A LOOP_COUNT+=1

:CHECK
echo Checking…
IF [WORK1 실패조건] (
   echo Work 1 is Failed!
   goto DELAY
)
echo Work1 is success!
IF [WORK2 실패조건] (
   echo Work 2 is Failed!
   goto DELAY
)
echo Work2 is success!
IF [WORK3 실패조건] (
   echo Work 3 is Failed!
   goto DELAY
)
echo Work3 is success!
call WORK4.bat
~~~