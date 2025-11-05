# shell

## rm
디렉토리 삭제(하위 내용까지 포함)
```
$ rm -rf {dir}
```

## find
```
$ find . type f -name "*.xxx"
```
현재 경로에서 하위 디렉토리를 포함하여 "\*.xxx"인 파일들을 모두 찾아낸다. xargs 명령을 파이프로 전달하면 찾아낸 파일들을 대상으로 원하는 작업을 할 수 있다.
```
$ find . type f -name "*.xxx" | xargs -I{} mv {} {}.temp
```

## xargs
단독으로 쓰이기 보단, 다른 명령을 표준출력 결과를 인자로 받아서 새로운 작업을 하고자 할 때 사용.
```
xargs -I{} command {}
```
**-I** 옵션으로 지정한 문자 **{}**를 명령행 인자 전체로 치환하게 해준다.

## count of files in directory

### Counting Files and Directories in a Single Directory (excluding hidden files)
```bash
ls -1 <path_to_directory> | wc -l
```

### Counting Files and Directories Recursively (including hidden files)
```bash
ls -1RA <path_to_directory> | wc -l
```