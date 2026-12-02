<div align="center">

# first

**처음 만든 테스트 저장소와 minishell 허용 함수 정리 노트**

![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![Markdown](https://img.shields.io/badge/Markdown-000000?style=flat-square&logo=markdown&logoColor=white)

</div>

## 소개

2022년 3월 GitHub에 처음 파일을 올려 보려고 만든 저장소입니다. `index.html`에 `hello World` 한 줄을 커밋한 것이 시작입니다.

2024년 3월에는 42서울 minishell 과제를 준비하면서 과제에서 쓸 수 있는 함수들을 `command.md`에 정리했습니다. 함수마다 헤더, 원형, 동작, 반환값을 적었습니다.

## command.md에 정리한 함수

| 분류 | 함수 |
|:--|:--|
| readline | `readline`, `rl_clear_history`, `rl_on_new_line`, `rl_replace_line`, `rl_redisplay`, `add_history` |
| 파일 | `access`, `open`, `read`, `close`, `stat`, `lstat`, `fstat`, `unlink`, `opendir`, `readdir`, `closedir` |
| 프로세스 | `fork`, `wait`, `waitpid`, `wait3`, `wait4`, `execve`, `kill` |
| 시그널 | `signal`, `sigaction`, `sigemptyset`, `sigaddset` |
| 파일 디스크립터 | `dup`, `dup2`, `pipe` |
| 디렉터리, 환경 | `getcwd`, `chdir`, `getenv` |
| 에러 | `strerror`, `perror` |
| 터미널 | `isatty`, `ttyname`, `ttyslot`, `ioctl`, `tcsetattr`, `tcgetattr`, `tgetent`, `tgetflag`, `tgetnum`, `tgetstr`, `tgoto`, `tputs` |

`access`, `open`, `fork`처럼 이름만 적고 설명은 아직 비어 있는 항목도 있습니다.

## 파일 구조

```
index.html   hello World 테스트 페이지 (2022.03)
command.md   minishell 허용 함수 정리 (2024.03)
```
