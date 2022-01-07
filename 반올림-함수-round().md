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
