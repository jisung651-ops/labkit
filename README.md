# labkit

ESXi 한 대로 네트워크 실습 랩을 꾸리는 컨트롤러입니다. OVA 하나를 배포하고 웹에서 첫 설정을 마치면, 실습용 VM을 이름과 역할만 골라 찍어 낼 수 있습니다.
PNETLab이 있으면 스파인·리프 EVPN/VXLAN 패브릭을 짓고, 그 뒤의 테넌트 변경, 점검, 백업, 관제까지 같은 포털에서 합니다.

![labkit 포털](docs/media/readme/hero.gif)

<sub>첫 설정 적용 → 노드 만들기 → 웹 터미널 → 테넌트 변경 미리 보기 → 영향 분석 → 패브릭 대시보드 → 장비 명령</sub>

최신 버전은 **1.3.3**입니다. [릴리스에서 받기](https://github.com/jisung651-ops/labkit/releases/tag/v1.3.3) · [사용 가이드](docs/guide.md) · [가이드 PDF](https://github.com/jisung651-ops/labkit/releases/download/v1.3.3/labkit-guide-1.3.3.pdf)

## 무엇을 하나

강의실이나 집 랩에서 실습 환경을 다시 만들 때마다 같은 일을 반복하게 됩니다. VM을 배포하고 콘솔에 들어가 IP와 계정을 넣고, 장비를 올려 설정을 처음부터 다시 넣습니다. labkit은 그 반복을 줄이려고 만들었습니다.

| | |
|:-:|:-:|
| ![첫 설정](docs/media/readme/shot-setup.jpg) | ![웹 터미널](docs/media/readme/shot-node-term.jpg) |
| **첫 설정.** VM 콘솔에 나온 설정 코드를 넣고 ESXi 주소, 데이터스토어, 노드 IP 풀, 암호를 정합니다 | **노드.** 역할(syslog, docker, traffic …)을 고르면 첫 부팅에 IP와 계정, 앱까지 끝난 VM이 나옵니다. 포털에서 바로 SSH로 들어갑니다 |
| ![패브릭 대시보드](docs/media/readme/shot-fabric.jpg) | ![변경 미리 보기](docs/media/readme/shot-preview.jpg) |
| **패브릭.** 장비 수와 이미지를 정하면 PNETLab에 랩을 만들고 주소·AS·설정을 넣습니다. NX-OSv 10.2.4로 시험했습니다 | **변경.** VLAN 하나를 더해도 장비별로 들어갈 줄을 먼저 보여 줍니다. 쓰는 중인 VLAN을 빼려 하면 영향을 "높음"으로 표시합니다 |

그 밖에 넣은 것:

- 설정 백업과 변경 이력, 변경 전후 비교, 준수 점검
- 엔드포인트 찾기, 경로 분석, 여러 장비에 show 명령 보내기, 저장된 설정 검색
- 스파인 링크 패킷 캡처(pcap 받기), 기준점으로 랩 초기화
- Prometheus와 Grafana 내장 관제, 경보, 정기 리포트
- 사용자와 역할(관리자·운영자·조회), 감사 기록, API 토큰, Ansible 모듈
- 암호로 잠근 백업과 복원, 서명한 묶음만 받는 업그레이드

인터넷이 없는 망을 기준으로 만들었습니다. 노드 이미지와 앱 이미지 8개가 OVA 안에 들어 있습니다.

## 받기

OVA는 2.54 GiB라 GitHub 릴리스 한 파일 한도(2 GiB)를 넘습니다. 그래서 둘로 잘라 올렸습니다. 내용은 자르기 전과 똑같고, 이어 붙이기만 하면 됩니다.

| 파일 | 내용 |
|---|---|
| `labkit-controller-1.3.3.ova.partaa` | 앞 조각 1.86 GiB |
| `labkit-controller-1.3.3.ova.partab` | 뒤 조각 0.68 GiB |
| `SHA256SUMS` · `SHA256SUMS.sig` | sha256 목록과 그 서명 |
| `allowed_signers` | 서명을 확인할 공개 키 (이 저장소에도 있음) |
| `labkit-guide-1.3.3.pdf` | 사용 가이드 64쪽 |
| `labkit-1.3.3.tar.gz` | 이미 컨트롤러를 쓰는 경우의 업그레이드 묶음 |

두 조각을 한 폴더에 받고 이어 붙입니다.

```bash
# macOS · Linux
cat labkit-controller-1.3.3.ova.partaa labkit-controller-1.3.3.ova.partab > labkit-controller-1.3.3.ova
```

```bat
:: Windows 명령 프롬프트
copy /b labkit-controller-1.3.3.ova.partaa + labkit-controller-1.3.3.ova.partab labkit-controller-1.3.3.ova
```

합친 파일의 sha256이 아래 값과 같으면 됩니다.

```
dff0891b0f09854e9a1bd679acecd194ba485fcbe2eda7ecf4f676af358f891e  labkit-controller-1.3.3.ova
```

```bash
shasum -a 256 labkit-controller-1.3.3.ova               # macOS · Linux
certutil -hashfile labkit-controller-1.3.3.ova SHA256   # Windows
```

목록 파일이 바뀌지 않았는지까지 보려면 서명을 확인합니다. `ssh-keygen`은 macOS, Linux, Windows 10·11에 다 들어 있습니다.

```bash
ssh-keygen -Y verify -f allowed_signers -I labkit-release -n labkit-release -s SHA256SUMS.sig < SHA256SUMS
```

## 처음 켜기

1. ESXi 호스트 클라이언트에서 **VM 생성/등록 → OVF 또는 OVA 파일에서 배포**로 합친 OVA를 올리고 켭니다.
2. VM 콘솔에 주소와 8자리 설정 코드가 나옵니다. DHCP가 없는 망이면 콘솔 메뉴 `1`에서 고정 IP를 넣습니다.
3. 브라우저로 그 주소에 들어가 첫 설정 6단계를 마칩니다. 노드 이미지를 데이터스토어로 옮기는 데 30초쯤 걸립니다.
4. 로그인하면 바로 노드를 만들 수 있습니다. 패브릭은 **패브릭** 메뉴에서 PNETLab을 연결한 뒤 짓습니다.

단계마다 화면은 [사용 가이드](docs/guide.md)에 번호를 붙여 넣어 두었습니다. 막히면 가이드 [13장 "안 될 때"](docs/guide.md#13-안-될-때)를 보세요.

## 필요한 것

| | 조건 |
|---|---|
| ESXi | 7.0 이상, 단독 호스트. 8.0U3에서 시험했습니다 |
| 컨트롤러 VM | 4 vCPU, 메모리 8 GB, 디스크 씬 25 GB |
| 노드 | 기본 2 vCPU · 2 GB · 25 GB, 역할마다 다름 |
| PNETLab (패브릭을 쓸 때만) | 4.2.8에서 시험. 장비 이미지는 직접 넣어야 하고, NX-OSv는 한 대에 메모리 8 GB |

포털 인증서는 컨트롤러가 스스로 만든 것이라 처음 들어갈 때 브라우저가 경고합니다. 콘솔에 나온 지문과 맞춰 보거나 자기 인증서로 바꾸면 됩니다.

## 시연 영상

그림을 누르면 영상(mp4)이 열립니다. 소리는 없고, 기다리는 구간은 잘라 냈습니다. 화면은 1.3.2 기준입니다.

| | | |
|:-:|:-:|:-:|
| [![K0](docs/media/readme/thumbs/kit-K0-full-walkthrough.jpg)](https://github.com/jisung651-ops/labkit/releases/download/v1.3.3/kit-K0-full-walkthrough.mp4) | [![K1](docs/media/readme/thumbs/kit-K1-setup-wizard.jpg)](https://github.com/jisung651-ops/labkit/releases/download/v1.3.3/kit-K1-setup-wizard.mp4) | [![K2](docs/media/readme/thumbs/kit-K2-node-create.jpg)](https://github.com/jisung651-ops/labkit/releases/download/v1.3.3/kit-K2-node-create.mp4) |
| **전체 흐름** (4분 48초)<br>아래 여덟 개를 이어 붙인 것 | **첫 설정**<br>설정 코드부터 적용까지 | **노드 만들기**<br>역할 고르기, 앱 켜기, 웹 터미널 |
| [![K3](docs/media/readme/thumbs/kit-K3-tenant-change-approval.jpg)](https://github.com/jisung651-ops/labkit/releases/download/v1.3.3/kit-K3-tenant-change-approval.mp4) | [![K4](docs/media/readme/thumbs/kit-K4-impact-analysis.jpg)](https://github.com/jisung651-ops/labkit/releases/download/v1.3.3/kit-K4-impact-analysis.mp4) | [![K5](docs/media/readme/thumbs/kit-K5-multi-device-cli-search.jpg)](https://github.com/jisung651-ops/labkit/releases/download/v1.3.3/kit-K5-multi-device-cli-search.mp4) |
| **테넌트 변경과 승인**<br>미리 보기, 승인, 적용 뒤 점검 | **영향 분석**<br>끊기는 호스트를 찾아 반려 | **여러 장비 명령과 설정 검색** |
| [![K6](docs/media/readme/thumbs/kit-K6-packet-capture.jpg)](https://github.com/jisung651-ops/labkit/releases/download/v1.3.3/kit-K6-packet-capture.mp4) | [![K7](docs/media/readme/thumbs/kit-K7-lab-reset.jpg)](https://github.com/jisung651-ops/labkit/releases/download/v1.3.3/kit-K7-lab-reset.mp4) | [![K8](docs/media/readme/thumbs/kit-K8-web-terminal.jpg)](https://github.com/jisung651-ops/labkit/releases/download/v1.3.3/kit-K8-web-terminal.mp4) |
| **패킷 캡처**<br>30초 잡아 요약하고 pcap으로 | **랩 초기화**<br>기준점과 다른 줄만 25초 만에 되돌림 | **웹 터미널**<br>장비 SSH, 세션은 감사 기록에 |

## 이미 컨트롤러를 쓰고 있다면

OVA를 다시 깔지 않아도 됩니다. 포털 **설정 → 업그레이드**에 `labkit-1.3.3.tar.gz`를 올리면 서명을 확인한 뒤 엔진과 포털만 바꿉니다. 설정과 노드는 그대로 남습니다.

1.3.3에서 고친 것은 첫 설정 도중 컨트롤러가 꺼졌을 때입니다. 전에는 반쯤 옮겨진 노드 이미지를 그대로 써서, 그 이미지로 만든 노드가 부팅 중에 깨졌습니다. 이제는 끝까지 옮겨진 이미지만 쓰고, 남은 조각은 지우고 다시 옮깁니다. ESXi 오류도 원문 대신 읽을 수 있는 문장으로 보여 줍니다.

## 소스

이 저장소가 OVA 안에 든 코드 그대로입니다. Python 표준 라이브러리 위주로 썼고, 포털 화면은 빌드 도구 없는 순수 JavaScript입니다.

```bash
pip install pyyaml jinja2
python -m unittest discover -s tests      # ESXi 없이 도는 단위 시험 134개
```

골든 이미지 굽기, 명령줄로 노드 만들기, VirtualBox로 OVA 굽기는 [구성 · 명령줄 참고](docs/reference.md)에 있습니다.

| 문서 | 내용 |
|---|---|
| [사용 가이드](docs/guide.md) | 처음 쓰는 사람용. OVA 배포부터 관리 화면까지 그림으로 |
| [구성 · 명령줄 참고](docs/reference.md) | 폴더 구성, 빠른 시작, 직접 굽기, 포털 화면 배치 |
| [노드 · 이미지 · OVA](docs/nodes.md) | 골든 이미지, 노드, 앱, OVA 실측 기록 |
| [패브릭](docs/fabric.md) | PNETLab에 EVPN 패브릭 짓기, 호환 이미지 |
| [운영](docs/operations.md) | 테넌트 정책, 준수, 백업, 분석, 관제, 배포 시험 기록 |
| [플랫폼](docs/platform.md) | 사용자, 감사, API, 알림, 백업, 업그레이드, 보안 |

## 한계

- 단독 ESXi 기준입니다. vCenter는 시험하지 않았습니다.
- 패브릭은 PNETLab 4.2.8과 NX-OSv 10.2.4에서만 시험했습니다. Arista vEOS는 이미지를 구하지 못해 일부 조합을 못 해 봤습니다.
- 두 사이트를 잇는 BGW(EVPN Multi-Site)는 설정 줄까지만 확인했습니다. 실제로 이으려면 NX-OSv가 여섯 대 넘게 필요했습니다.
- 노드는 NIC가 하나입니다.
- 통합 시험과 화면 점검은 컨트롤러에 대고 손으로 돌렸습니다. CI는 단위 시험만 돕니다.

## 배경

데이터센터 네트워크 과정의 파이널 프로젝트를 하면서 관리 서버를 깔고 패브릭을 다시 짓는 일을 몇 번이나 되풀이했습니다. 그 경험을 바탕으로 따로 만든 것이 labkit입니다. 앞선 프로젝트들은 [dc-netops-portfolio](https://github.com/jisung651-ops/dc-netops-portfolio)에 있습니다.

## 라이선스

코드는 [MIT](LICENSE)입니다. 포털에 넣은 글꼴은 Pretendard(OFL), 아이콘은 Lucide(ISC)이고 문구는 [`labkit/static/LICENSES.txt`](labkit/static/LICENSES.txt)에 있습니다. OVA 안의 Ubuntu와 앱 이미지(Prometheus, Grafana 등)는 각자의 라이선스를 따릅니다.
