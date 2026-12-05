# 시작하기

```sh
curl -fsSL \
  https://raw.githubusercontent.com/amugoto/.dotfile/config-nushell/bootstrap.sh \
  -o /tmp/dotfiles-bootstrap.sh
/bin/bash /tmp/dotfiles-bootstrap.sh
```

## 설치 후 Nushell 시작

부트스트랩은 로그인 셸을 변경하거나 Ghostty의 실행 명령을 지정하지 않습니다. 이 저장소의 설정으로 Nushell을 시작하려면 다음 명령을 사용할 수 있습니다.

```sh
nu --config-home ~/.config/nushell
```

일반 `nu` 실행 시 사용하는 경로는 Nushell 안에서 확인합니다.

```nu
$nu.config-path
$nu.env-path
```

macOS의 기본 설정 경로는 환경에 따라 저장소가 배포하는 `~/.config/nushell`과 다를 수 있습니다. 경로 선택 방식은 [Nushell 설정 문서](https://www.nushell.sh/book/configuration.html)를 참고합니다.

## 설정 수정과 적용

프로젝트 파일을 수정한 뒤 chezmoi로 실제 사용 경로에 반영합니다.

```sh
cd ~/.dotfiles
chezmoi diff
chezmoi apply
```

`chezmoi diff`는 적용할 파일 차이를 확인하고, `chezmoi apply`는 대상 경로에 반영합니다. 자세한 동작은 [diff](https://www.chezmoi.io/reference/commands/diff/)와 [apply](https://www.chezmoi.io/reference/commands/apply/) 문서를 참고합니다.

`Brewfile` 내용이 바뀌면 다음 적용에서 패키지 설치 스크립트가 다시 실행됩니다. `brew bundle --no-upgrade`를 사용하며, 이미 설치된 패키지의 업그레이드는 별도로 관리합니다. `.macos` 내용이 바뀌면 macOS 설정 적용 스크립트도 다시 실행됩니다.
