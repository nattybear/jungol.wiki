C언어에서 반올림 함수 `round()`를 사용하려면 아래처럼 헤더 `math.h`를 선언해야 한다.

```c
#include <math.h>
```

그런데 `gcc`로 컴파일 시도를 하면 아래와 같은 에러가 발생한다.

```bash
undefined reference to `round'
```

이때는 아래와 같이 컴파일 할 때 옵션 `-lm`을 추가하면 된다.

```bash
gcc -lm <filename>
```

그런데 위처럼 옵션을 파일명보다 먼저 적으면 에러가 난다.

```bash
$ gcc -lm 623.c
/tmp/ccXFdfem.o: In function `main':
623.c:(.text+0x80): undefined reference to `round'
collect2: error: ld returned 1 exit status
```

옵션 `-lm`을 명령어 제일 마지막에 적으면 에러가 나지 않는다.

```bash
$ gcc 623.c -lm
```
## 참고 링크
https://stackoverflow.com/questions/54738295/how-to-use-the-round-function-in-c
