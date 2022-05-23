"The maximum size that might be required for buffer is PATH_MAX + 1 bytes."

UNIX의 PATH_MAX의 경우 4096으로 설정되어 있다.

MAC OS의 경우 아래의 출력을 보면, 1024로 설정되어 있음을 볼 수 있다.

```
$ cc -dM -E -xc - <<< '#include <sys/syslimits.h>' | grep -i ' [NP]A.._MAX'
#define NAME_MAX 255
#define PATH_MAX 1024
(base) 20:00:10 mook gim-yeongmug-ui-MacBookPro /U
```