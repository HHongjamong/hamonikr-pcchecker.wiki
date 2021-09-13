## What is PC Checker?
‘HamoniKR PC Checker’ 는 리눅스 데비안 계열의 OS 사용자들이 쉽게 보안상태를 점검/관리하고, 개인정보를 보호할 수 있도록 하는 데스크톱 어플리케이션입니다.

주요 기능은 다음과 같습니다.
* 시스템 점검 : PC의 여러가지 시스템 정보 및 점검항목들의 보안상태를 확인하고 각 점검항목을 설정합니다.
* 보안점검 알림 : 보안상태가 위험할 경우 알람 기능을 통해 사용자가 보안상태를 점검하도록 합니다.
* 개인 정보 보호 : PC 내 개인정보로 추정되는 데이터가 들어있는 파일을 찾고 해당되는 데이터에 대한 조치를 일괄적으로 수행합니다.

## System Architecture
PC Checker의 시스템 아키텍처는 다음과 같습니다.
![pcchecker_system_architecture](http://team.hamonikr.org:18090/download/attachments/18415694/Untitled%20Workspace.png?version=1&modificationDate=1631116824811&api=v2)

## Contributing Guideline
다음 사항에 대해 참여하실 수 있습니다.
* 버그 보고 - GitHub 이슈를 통해 PC Checker를 사용하며 발생한 버그를 공유해 주세요.
* 버그 수정 - 등록한 GitHub 이슈를 통해 다른 팀원들과 해당 이슈에 대해 소통하면 보다 쉽고 효율적으로 해결할 수 있습니다.
* 아이디어 제시 - PC Checker가 보다 나은 방향으로 나아갈 수 있도록 여러분의 다양한 의견을 기다리고 있습니다.
* 문서작업 - [GitHub 저장소](https://github.com/HHongjamong/hamonikr-pcchecker), [PC Checker 커뮤니티](http://team.hamonikr.org:18090/pages/viewpage.action?pageId=18415642)는 열려있는 공간으로, 자유로운 소통과 참여가 가능합니다.
* 번역 작업 - 현재 PC Checker는 한국어만 지원하고 있습니다. 다국어 지원 구현이 진행중이며, 여러분의 참여를 기다리고 있습니다.

프로젝트에 기여하는 방법은 다음과 같습니다.

1. GitHub 이슈를 등록해 기여하고자 하는 사항에 대해 다른 팀원들과 소통할 것을 권장합니다.
2. 이 저장소를 Fork 하세요.
3. 자신이 작업할 branch 를 생성합니다 : `git checkout -b <branch_name>`.
4. 수정사항을 반영하고 커밋합니다 : `git commit -m '<commit_message>'`
5. 저장소에 작업한 브랜치를 Push : `git push origin hamonikr-pcchecker/<location>`
6. [Pull request를 생성](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request)합니다.
7. Pull request의 수정 사항을 검토한 후, 오류 사항이 없다면 merge를, 오류 사항이 있다면 댓글을 통한 논의를 진행할 것입니다.
