## Anatomy of a Prompt
- `[me@linux ~]$`
	- it contains username, our hostname, and our current working directory.
### PS1(Prompt String 1)
- PS1은 기본 프롬프트의 형식을 정의하는 셀 변수이다. 
```zsh
$ echo $PS1
# -> %n@%m %1 ~ %#
```
- shell은 프롬프트를 표시할 때 특수 기호를 실제 값으로 변환한다. 이를 prompt expansion이라고 한다. 
	- Prompt Expansion in Zsh 
		- %n: 사용자 이름
		- %m: 호스트 이름의 첫 번째 부분
		- %~: 홈 디렉터리를 ~로 축약한 부분
		- %1~: 현재 경로의 마지막 부분
		- %d: 현재 작업 디렉터리의 전체 경로 
		- %#: 일반 사용자 %, 특권 사용자 \#
		- %+: 현재 시간(HH:MM:SS)
- Bash VS Zsh 
	- Bash &zsh는 동일한 프롬프트 개념을 공유하지만, 프롬프트 확장 문법이 다르다. 
	- 교재의 Bash 예제 
		- `[\u@\h \W]\$`
## Trying Some Alternative Prompt Designs

## Adding Color 
- ANSI Escape Sequence
	- 터미널의 색상, 글자 속성, 커서 위치 등을 제어하기 위한 문자 시퀀스이다. 
	- 화면에 직접 출력되지 않고 터미널 에뮬레이터에 의해 제어 명령으로 해석된다. 
- 문법 
	- `\e[0;31m`
		- \e: ESC 문자(8진수 033)
		- \[: 제어 시퀀스 구성 요소 
		- 0: 글자 속성 초기화
		- 31: 빨간색 전경색
		- m: 글자 표시 속성 설정 
- Character Attributes
	- 0: Reset
	- 1: Bold / Increased intensity 
- Non-printing Characters
	- 제어 문자는 화면에서 공간을 차지하지 않는다. 
	- 따라서 셀이 프롬프트의 길이를 정확하게 계산할 수 있도록 제어 문자의 범위를 표시해야 한다. 

## Moving the Cursor
- 개념
	- ANSI Escape sequence를 이용하여 터미널의 커서 위치와 화면 상태를 제어할 수 있다. 
	- 터미널 화면은 row, column으로 구성되며, 특정 위치로 이동하여 문자를 출력하거나 기존 내용을 덮어쓸 수 있다. 
## Saving the Prompt
- 복잡한 문자열을 매번 입력하고 싶지 않을 때 프롬프트 설정을 어딘가에 저장할 필요가 있다. 
- 프롬프트 설정을 .bashrc(.zshrc) 파일에 추가함으로써 영구적으로 유지할 수 있다. 