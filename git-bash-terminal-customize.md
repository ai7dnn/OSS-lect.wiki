## git bash 프롬프트 수정
- ```C:\users\[사용자]\.bashrc```에 다음 내용을 넣은 후 쉘을 다시 실행
  - ![image](https://user-images.githubusercontent.com/70050528/192081179-0ac838ec-611c-40b3-8779-d315b3ddb134.png)

```shell
git_stats() {
  local STATUS=$(git status -s 2> /dev/null)
  local ADDED=$(echo "$STATUS" | grep '??' | wc -l)
  local DELETED=$(echo "$STATUS" | grep ' D' | wc -l)
  local MODIFIED=$(echo "$STATUS" | grep ' M' | wc -l)
  local STATS=''
  if [ $ADDED != 0 ]; then
    # STATS="\e[42m $ADDED"
    STATS=" A: $ADDED"
  fi
  if [ $DELETED != 0 ]; then
    # STATS="$STATS\e[101m $DELETED"
    STATS=" $STATS D: $DELETED"
  fi
  if [ $MODIFIED != 0 ]; then
    # STATS="$STATS\e[30;103m $MODIFIED"
    STATS=" $STATS M: $MODIFIED"
  fi
  # echo -e "\e[0m $STATS\e[0m"
  echo "$STATS "
}
__PS1_BEFORE='\n'
__PS1_USER='\[\e[97;104m\] \u '
__PS1_LOCATION='\[\e[30;43m\] \w '
__PS1_GIT_BRANCH='\[\e[97;45m\]`__git_ps1`'
__PS1_GIT_STATS='`git_stats`'
# __PS1_GIT_STATS='\[\e[35;45m\]`git_stats`'
__PS1_AFTER='\[\e[0m\] \$ '

export PS1="${__PS1_BEFORE}${__PS1_USER}${__PS1_LOCATION}${__PS1_GIT_BRANCH}${__PS1_GIT_STATS}${__PS1_AFTER}"
# export PS1="${__PS1_BEFORE}${__PS1_USER}${__PS1_LOCATION}${__PS1_GIT_BRANCH}${__PS1_GIT_STATS} \$ "
```

### 참고
- [How to Pimp Up the Git Bash Prompt on Windows](https://medium.com/@damianczapiewski/how-to-pimp-up-the-git-bash-prompt-on-windows-without-any-external-stuff-c69eb9ef0125)
- [Showing Status in the Git Bash Prompt](https://blog.sasworkshops.com/showing-status-in-the-git-bash-prompt/)
- [bash:tip_colors_and_formatting](https://misc.flogisoft.com/bash/tip_colors_and_formatting)