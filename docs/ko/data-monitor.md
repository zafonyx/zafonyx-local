# 로컬 데이터 모니터

Zafonyx Local이 네트워크로 무엇을 보내는지 앱 외부에서, 직접 실행하는 패킷 캡처 도구로
관찰하는 실습 매뉴얼입니다. 제품 내부 구조를 설명하는 문서가 아니라 검증 절차입니다.

| | |
|---|---|
| **Document status** | Public |
| **적용 대상** | 2.0 ~ 2.4.1 (Shipped); 계획 항목 표시됨 |
| **플랫폼** | macOS 및 Windows |
| **함께 읽을 문서** | 주장된 송출 경로는 [데이터 보호](data-protection.md), 무엇이 검증되었고 검증되지 않았는지는 [보증](assurance.md) |

---

## 1. 이 매뉴얼이 보여 주는 것과 보여 주지 않는 것

제품의 주장은 좁고 검증 가능합니다: 볼트 데이터를 저장하는 서버가 없고, 제품 분석이 없으며,
클라우드 동기화도 없습니다. 로컬 네트워크 동기화와 단방향 공유는 기기 간에만 이루어집니다.
충돌 보고는 선택 사항이며 설정에서 끌 수 있습니다.

이 매뉴얼을 사용하여 앱 프로세스에 귀속된 네트워크 트래픽을 지켜보고, 본 내용을 그 주장과
비교할 수 있습니다. macOS 또는 Windows에서 모두 가능합니다.

**보여 주는 것:**

- 작업을 수행하는 동안 앱 프로세스가 접속하는 원격 주소.
- HTTPS 연결에서 서버 이름(SNI), 존재하는 경우.
- 연결별 바이트 카운터 — 핸드셰이크와 전송을 구분할 수 있습니다.

**보여 주지 않는 것:**

- 페이로드 내용. TLS를 가로채지 않으므로 메타데이터만 볼 수 있습니다.
- 어떤 볼트 항목이 (있다면) 연결에 관련되었는지.
- 트리거하지 않은 연결이 다른 일정에 발생했을지 여부.

---

## 2. 사전 준비

| 요구 사항 | macOS | Windows |
|-------------|-------|---------|
| 운영 체제 | 모든 최신 macOS | 모든 최신 Windows |
| `rustnet` | 제3자 오픈 소스 터미널 네트워크 모니터. 자체 프로젝트에서 설치: [설치 안내](https://github.com/domcyrus/rustnet/blob/main/INSTALL.md), [中文安装指南](https://github.com/domcyrus/rustnet/blob/main/INSTALL.zh-CN.md) | 동일한 도구 및 설치 프로그램 옵션; 캡처를 위해 Npcap 필요(아래 참조) |
| 패킷 캡처 드라이버 | 없음 — 내장 캡처 인터페이스 사용 | **Npcap**, 자체 프로젝트에서 별도 설치. 최신 릴리스는 기본 Npcap 설정을 지원함 |
| `jq` | Homebrew | Scoop, Chocolatey, 또는 winget |
| 권한 상승된 터미널 | `sudo` | Npcap 설치 시 선택한 옵션에 따라 권한 상승된 터미널이 필요할 수 있음 |
| Zafonyx Local | 실행 중, 최소 잠금 해제 상태(프로세스가 존재하도록) | 동일 |

`rustnet`은 Zafonyx Local의 일부가 아니며, 함께 배포되지 않고, 보증되지도 않습니다. 그
출력은 자체 프로세스 귀속만큼만 정확합니다.

---

## 3. 트래픽을 운반하는 인터페이스 찾기

장치 이름이 항상 예상하는 것과 같지는 않으므로, 가정하지 말고 확인하십시오.

### 3.1 macOS

```bash
networksetup -listallhardwareports
```

`Hardware Port: Wi-Fi` 블록을 찾아 그 옆의 `Device:` 값을 읽으십시오 — 예를 들어 `en0`이 아닌
`en1`일 수 있습니다.

기본 경로와 교차 확인:

```bash
route -n get default
```

```text
 route to: default
destination: default
       mask: default
    gateway: 192.168.1.1
  interface: en1
      flags: <UP,GATEWAY,DONE,STATIC,PRCLONING,GLOBAL>
 recvpipe  sendpipe  ssthresh  rtt,msec    rttvar  hopcount      mtu     expire
       0         0         0         0         0         0      1500         0
```

그 출력의 `interface:` 값이 캡처 도구에 전달할 값입니다.

### 3.2 Windows

어댑터와 상태 나열:

```powershell
Get-NetAdapter | Select-Object Name, InterfaceDescription, Status
```

`Name` 열은 어댑터의 친화적 이름입니다 — 예를 들어 `Wi-Fi`. 캡처 도구는 그 친화적 이름이나
캡처 드라이버가 어댑터를 등록한 장치 이름을 모두 받으며, 친화적 이름을 자동으로 해석합니다.

도구 자체가 캡처 가능하다고 간주하는 인터페이스와 그 이름을 확인하려면:

```powershell
rustnet --list-interfaces
```

선택한 이름을 `-i`에 전달하십시오. 공백이 있으면 따옴표로 감싸십시오.

---

## 4. 앱의 연결만 캡처하기

`--filter` 식은 앱 프로세스에 귀속된 연결만 유지합니다; 나머지 옵션은 출력을 기계 판독
가능하고 예측 가능하게 만듭니다.

플래그는 두 플랫폼에서 동일합니다. 셸의 줄 이어쓰기 문법과 권한 상승 프롬프트만 다릅니다.

### 4.1 macOS

`en1`을 본인의 인터페이스로 바꾸십시오:

```bash
sudo rustnet -i en1 \
  --headless \
  --filter 'process:zafonyx' \
  --output jsonl-delta \
  --refresh-interval 5000 \
  --no-resolve-dns
```

### 4.2 Windows

`Wi-Fi`를 본인의 어댑터 이름으로 바꾸고, Npcap이 캡처를 관리자로 제한하도록 설치된 경우
터미널을 권한 상승 상태로 시작하십시오:

```powershell
rustnet -i "Wi-Fi" --headless --filter "process:zafonyx" --output jsonl-delta --refresh-interval 5000 --no-resolve-dns
```

PowerShell의 줄 이어쓰기 문자는 줄 끝의 백틱 문자이며, 백슬래시가 아닙니다:

```powershell
rustnet -i "Wi-Fi" `
  --headless `
  --filter "process:zafonyx" `
  --output jsonl-delta `
  --refresh-interval 5000 `
  --no-resolve-dns
```

### 4.3 플래그의 역할

- `--headless` — 대화형 인터페이스 없음, 파이프에 적합.
- `--filter 'process:zafonyx'` — 앱 프로세스로 제한. 프로세스 이름에 대한 대소문자 비구분
  부분 문자열 매칭이므로, macOS 프로세스 이름뿐 아니라 Windows 실행 파일 이름에도 일치합니다.
- `--output jsonl-delta` — 이벤트당 JSON 객체 하나, 전체 스냅샷 대신 변경 사항 방출.
- `--refresh-interval 5000` — 5초 보고 주기.
- `--no-resolve-dns` — 주소가 숫자로 유지되므로 모니터 자체가 추가 DNS 트래픽을 생성하지 않습니다.

---

## 5. 중요한 레코드만 남기도록 스트림 줄이기

아래 `jq` 프로그램은 두 플랫폼에서 동일합니다; 앞에 붙는 캡처 명령만 다릅니다. macOS:

```bash
sudo rustnet -i en1 \
  --headless \
  --filter 'process:zafonyx' \
  --output jsonl-delta \
  --refresh-interval 5000 \
  --no-resolve-dns \
| jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0) | {type, ts:.timestamp, connection_count, connections:[.connections[]? | {pid,process,remote,sni,proto,bytes_sent,bytes_recv}]}'
```

Windows에서는 PowerShell에서 한 줄로 동일하게:

```powershell
rustnet -i "Wi-Fi" --headless --filter "process:zafonyx" --output jsonl-delta --refresh-interval 5000 --no-resolve-dns | jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0) | {type, ts:.timestamp, connection_count, connections:[.connections[]? | {pid,process,remote,sni,proto,bytes_sent,bytes_recv}]}'
```

세 조건이 모두 성립할 때만 레코드가 출력됩니다:

1. `type`이 `delta` 또는 `snapshot`입니다.
2. `connection_count`가 0보다 큽니다.
3. `connections` 배열이 비어 있지 않습니다 — 두 번째 가드로, 개수와 배열이 불일치할 때
   빈 행이 출력되지 않습니다.

출력된 각 레코드의 필드:

| 필드 | 의미 |
|-------|---------|
| `type` | `snapshot` 또는 `delta` |
| `ts` | 이벤트 타임스탬프 |
| `connection_count` | 이 이벤트에서 집계된 연결 수 |
| `pid`, `process` | 연결이 귀속된 프로세스 |
| `remote` | 원격 주소 및 포트 |
| `sni` | HTTPS의 서버 이름(존재하는 경우) |
| `proto` | 전송 프로토콜 |
| `bytes_sent`, `bytes_recv` | 이 연결의 바이트 카운터 |

---

## 6. 세션 기록 남기기

세션을 나중에 검토할 수 있도록 축약된 레코드를 임시 파일에 추가하십시오.

macOS:

```bash
sudo rustnet -i en1 \
  --headless \
  --filter 'process:zafonyx' \
  --output jsonl-delta \
  --refresh-interval 5000 \
  --no-resolve-dns \
| jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0) | {type, ts:.timestamp, connection_count, connections:[.connections[]? | {pid,process,remote,sni,proto,bytes_sent,bytes_recv}]}' \
>> /tmp/zafonyx_only.jsonl
```

Windows:

```powershell
rustnet -i "Wi-Fi" --headless --filter "process:zafonyx" --output jsonl-delta --refresh-interval 5000 --no-resolve-dns | jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0) | {type, ts:.timestamp, connection_count, connections:[.connections[]? | {pid,process,remote,sni,proto,bytes_sent,bytes_recv}]}' | Add-Content -Encoding utf8 "$env:TEMP\zafonyx_only.jsonl"
```

임시 파일은 암호화되지 않으며 어떤 볼트 내용도 담지 않지만, 기기가 접속한 주소는 기록합니다.
검토가 끝나면 삭제하십시오.

---

## 7. 서버 이름이 있는 HTTPS 연결로 좁히기

서버 이름을 명시하는 연결만 신경 쓴다면 `select`에 조건 하나를 추가하십시오:

```bash
| jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0 and (.connections[]?.sni != null))'
```

이 필터는 서버 이름을 운반하지 않는 연결 — 일반 DNS 및 일부 고정(pinned) 또는 IP 리터럴
연결 — 을 숨깁니다. 이 필터에서 빈 결과가 나온 것이 트래픽이 없었다는 증거는 아니므로, 그런
결론을 내리기 전에 필터 없이 저장된 파일을 확인하십시오.

---

## 8. 예상되는 서버 이름 (허용 목록)

`sni`가 아래 이름 중 하나인 레코드는 예상된 트래픽입니다. 앱 프로세스에 귀속된 레코드가
그 밖의 서버 이름을 가리키면 예상치 못한 것이며, [SECURITY.md](SECURITY.md)의 채널을 통해
신고할 가치가 있습니다.

목록은 설치한 버전에 따라 다릅니다. 스토어(계정) 버전은 sentry.io 서버에만 접속하고, 설정에서 충돌 보고를 켜 둔 동안에만 접속합니다. 단일 기기 버전은 아래 네 곳 모두에 접속합니다.

### 8.1 스토어(계정) 버전

| 서버 이름(`sni`) | 용도 | 수신 내용 |
|---------------------|---------|------------------|
| `o4512069812748288.ingest.us.sentry.io` | 충돌 보고. 기본으로 켜져 있으며, 켜 두는 동안에만 전송됩니다 | 충돌 기술 정보; 금고 내용은 결코 포함하지 않습니다 |

스토어(계정) 버전이 접속하는 서버 이름은 이것 하나뿐입니다.

### 8.2 단일 기기 버전

| 서버 이름(`sni`) | 용도 | 수신 내용 |
|---------------------|---------|------------------|
| `o4512069812748288.ingest.us.sentry.io` | 충돌 보고. 기본으로 켜져 있으며, 켜 두는 동안에만 전송됩니다 | 충돌 기술 정보; 금고 내용은 결코 포함하지 않습니다 |
| `app.passwordsafevault.com` | 업데이트 확인. 새 버전이 있는지 묻습니다 | 볼트 데이터 없음 |
| `api.circlecoin.me` | 주문 및 결제. 구매 정보를 담습니다 | 볼트 데이터 없음 |
| `app.circlecoin.me` | 라이선스 확인. 이 기기의 결제 여부를 확인합니다 | 볼트 데이터 없음 |

스토어 버전은 sentry.io 서버에만 접속하고, 단일 기기 버전은 네 곳 모두에 접속합니다. 어느 곳도 볼트, 항목 제목, 볼트 키를 받지 않습니다. 앱 이름으로 다른 연결이 보인다면 [SECURITY.md](SECURITY.md)의 채널을 통해 알려 주세요.

충돌 보고 호스트는 이름만 공개됩니다. 그 서비스에 대한 앱 설정은 공개되지 않습니다 — [documentation-set.md](documentation-set.md)의 공개 모델은 구성 세부 사항과 기기별 값을 보류합니다. 캡처에서는 어느 쪽이든 호스트가 보입니다.

### 8.3 로컬 네트워크 전송 (공개 서버 아님)

로컬 네트워크 동기화와 단방향 공유는 같은 로컬 네트워크(이더넷 또는 Wi-Fi)에 있는 두 기기 간의
피어 투 피어입니다. 어떤 공개 서버에도 접속하지 않으므로 이 트래픽에 대해 캡처에 서버
이름이 나타나지 않습니다 — 피어는 공개 `sni`가 아니라 로컬 서브넷의 주소입니다.

수신 기기는 동기화 또는 공유 페어링 창이 열려 있는 동안에만, 그리고 로컬 네트워크
인터페이스에서만 수신 대기합니다. 개방 서버가 아닙니다: 인터넷에서 접근할 수 없으며,
창이 닫힐 때 수신 대기를 중지합니다.

전송은 포스트 양자 세션 핸드셰이크와 모든 메시지 본문의 인증 암호화를 사용합니다
([암호화](cryptography.md) 참조). 볼트 내용, 항목 메타데이터, 볼트 키는 평문으로 이동하지
않으며, 인터넷으로 아무것도 전송되지 않습니다. 폐기된 레거시 프로토콜 버전은 수용되지 않고
거부됩니다.

### 8.4 앱이 실제로 접속한 대상 요약

세션에서 관찰된 고유 서버 이름 수집:

```bash
jq -r '.connections[]?.sni' /tmp/zafonyx_only.jsonl | sort -u
```

Windows에서는 §6의 PowerShell 명령이 작성한 임시 파일에 대해:

```powershell
jq -r '.connections[]?.sni' "$env:TEMP\zafonyx_only.jsonl" | Sort-Object -Unique
```

결과를 위 표와 비교하십시오. 빈 줄이 있는 항목은 서버 이름을 운반하지 않는 연결 — 일반 DNS
또는 이름이 아닌 주소로 연결한 연결 — 이며, 어느 쪽으로도 앱에 대한 증거가 아닙니다.

---

## 9. 주장과 비교할 수 있는 세션

1. 한 터미널에서 임시 파일에 쓰며 캡처를 시작합니다.
2. 앱을 잠그고 1분 동안 그대로 둡니다. 휴식 중에는 아무것도 전송되지 않아야 합니다.
3. 잠금을 해제하고 항목 하나를 공개하고, 일회용 코드 하나가 주기를 넘기도록 둡니다. 각각
   아무것에도 접속하지 않아야 합니다; 접속할 서버가 없습니다.
4. 의도적으로 네트워크를 사용하는 작업 — 업데이트 확인, 자격 확인, 또는 활성화된 충돌 보고
   — 을 트리거하고, 서버 이름이 §8의 예상 이름 중 하나인지, 그리고 이런 종류의 이벤트만
   레코드를 생성하는지 확인합니다.
5. 캡처를 중지하고 임시 파일을 읽습니다.

---

## 10. 결과를 정직하게 읽기

- **아무것도 캡처되지 않은 것은 아무것도 전송되지 않았다는 증거가 아닙니다.** 짧은 세션은 한
  구간을 표본으로 삼을 뿐이며, 트리거하지 않은 일정은 그 밖에 있습니다.
- **플랫폼이 요구하는 곳에서는 플랫폼 스토어로의 연결이 예상됩니다.** 자격은
  [데이터 보호](data-protection.md)에 설명된 대로 발급한 스토어에 대해 확인됩니다. 단일 기기
  버전은 추가로 자체 엔드포인트에 대해 자격과 업데이트를 확인하며, §8.2에 나열되어 있습니다.
- **충돌 보고는 사용자가 제어합니다.** 활성화한 경우 충돌이 깨끗한 세션에서는 발생하지 않을
  연결을 생성할 수 있습니다.
- **모니터는 앱이 아닙니다.** 귀속은 캡처 도구가 프로세스 테이블을 올바르게 읽는지에
  달려 있습니다; 앱 프로세스로 태그된 주소는 그 도구의 진술입니다.
- **프로세스 귀속은 플랫폼마다 다릅니다.** macOS에서는 프로세스 메타데이터를 운반하는 캡처
  인터페이스를 사용합니다. Windows에서는 Windows용 이벤트 추적(ETW)을 선호하고 추적이
  불가능할 때 시스템의 연결 테이블로 폴백합니다 — 그 폴백에서는 매우 짧은 수명의 프로세스가
  테이블 스냅샷 사이에서 누락될 수 있고, 소켓 소유자가 없는 행이 프로세스 이름 없이 나타날
  수 있습니다. 프로세스 이름이 없는 레코드는 어느 쪽으로도 앱에 대한 증거가 아닙니다.
- **이 문서는 위협 모델을 대체하지 않습니다.** 제품이 무엇을 방어하고 무엇을 방어하지
  않는지는 [위협 모델](threat-model.md)을 참조하십시오.
