---
title: "큰 AI 이미지, containerd에서 overlayfs 외에 다른 좋은 선택지가 있지 않을까요?"
date: 2026-12-03T16:38:01+09:00
draft: false
tags: ["containerd", "snapshotter", "overlayfs", "erofs", "zfs", "devmapper", "kubernetes", "ai", "benchmark"]
categories: ["Kubernetes"]
description: "CUDA, vLLM 그리고 NeMo처럼 큰 AI 이미지를 containerd 스냅샷터로 받아 언팩 시간, 디스크 사용량, 읽기 시간 그리고 쿠버네티스 파드 8개를 만든 뒤 남은 메모리를 비교했습니다. 모든 항목에서 overlayfs보다 나은 후보는 없었고 레이어가 100개인 이미지에서는 btrfs, native 그리고 압축한 erofs가 실패했습니다. erofs, devmapper 그리고 blockfile에서는 kubelet이 집계한 남은 메모리가 더 적었습니다."
summary: "AI 이미지처럼 일반적인 이미지보다 훨씬 크고 사용 방법도 다소 다른 이미지에 overlayfs보다 좋은 스냅샷터가 있는지 containerd 공식 바이너리에 들어 있는 7종으로 측정했습니다. 후보마다 나은 항목, 그 대신 드는 비용, 실패한 조합 그리고 스냅샷터를 바꾸기 전에 확인해야 할 설정과 kubelet 지표를 정리했습니다."
ShowToc: true
TocOpen: true
cover:
    image: "/images/og/snapshotter-benchmark.jpg"
    alt: "큰 AI 이미지, containerd에서 overlayfs 외에 다른 좋은 선택지가 있지 않을까요?"
    hidden: true
---

## 이미지를 다 받은 뒤에도 노드에 남는 일

쿠버네티스에서 AI 워크로드를 실행하려면 먼저 CUDA, vLLM 또는 NeMo 같은 이미지를 노드로 받아야 합니다. 그런데 이런 이미지는 모델 가중치가 없는 상태로도 압축 크기가 4.9GB에서 20.0GB에 이릅니다. 이렇게 큰 이미지를 받는다고 하면 내려받는 시간을 먼저 떠올리기 쉽지만 다 받은 뒤에도 노드에서는 압축된 레이어를 풀어서 디스크에 저장하는 **언팩**(unpack)이 남아 있습니다. 이번 측정에서 NeMo 이미지(압축 20.0GB)는 같은 호스트의 레지스트리에서 내려받는 데 243초가 소요되었고 언팩에 overlayfs 기준으로 128초가 더 필요했습니다.

containerd에서 이렇게 레이어를 노드 디스크에 풀어서 저장하고 컨테이너의 루트 파일시스템으로 마운트해 주는 구성 요소가 **스냅샷터**(snapshotter)입니다. 기본값은 레이어를 디렉터리로 풀어서 겹쳐 보여 주는 overlayfs이지만 containerd 공식 바이너리에는 다른 스냅샷터도 6종 들어 있습니다. erofs는 레이어를 파일시스템 이미지로 저장하고 zfs와 btrfs는 파일시스템 스냅샷으로 남기며 devmapper와 blockfile은 블록 장치 형태로 저장합니다. 이 밖에 레이어마다 부모 스냅샷 전체를 복사하는 native도 있습니다.

![containerd에서 스냅샷터가 하는 일과 이번에 비교한 후보 7종](/images/snapshotter-overview-ko.svg "containerd와 스냅샷터의 관계, 비교한 후보 7종")

AI 이미지는 일반적인 이미지보다 훨씬 클 뿐 아니라 사용 방법도 다소 다릅니다. 레이어 1개가 수 GB에 이르고(vLLM의 한 레이어는 압축 5.97GB) 컨테이너가 시작할 때 CUDA 라이브러리 같은 큰 파일과 torch 패키지 같은 많은 작은 파일을 읽습니다. 그리고 큰 모델의 가중치는 이미지에 넣지 않고 실행할 때 객체 저장소에서 받는 방식이 권장되기 때문에([EKS 모범 사례](https://docs.aws.amazon.com/eks/latest/best-practices/aiml-performance.html)) 노드가 받는 것은 가중치 없이 CUDA, PyTorch 그리고 추론 엔진이 든 런타임 이미지입니다. 이 이미지는 노드가 늘어날 때마다 새 노드가 처음부터 받아야 하는데, GKE의 [Image streaming](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/image-streaming), AKS의 [Artifact Streaming](https://github.com/Azure/AKS/releases/tag/2026-07-17) 그리고 EKS의 [SOCI 병렬 pull](https://docs.aws.amazon.com/eks/latest/best-practices/aiml-performance.html)처럼 클라우드마다 이미지를 빠르게 받는 기능을 따로 제공하는 것도 이 시간이 실제 운영에서 문제가 되기 때문으로 보입니다. 그렇다면 이런 이미지에는 overlayfs 외에 다른 좋은 선택지가 있지 않을까요? 저도 이 부분이 궁금해서 이번 측정을 시작하게 되었습니다. 레이어를 저장하는 형태가 다르면 언팩 시간, 디스크 사용량, 메모리 사용량 그리고 파일을 읽는 속도도 달라질 텐데, 큰 이미지에서 얼마나 차이가 생기는지는 직접 확인해 봐야 알 수 있었습니다. 범위는 containerd를 직접 사용하는 환경 그리고 새로 설치하면 containerd 이미지 저장소를 기본으로 사용하는 도커(Docker) 엔진 29 이상입니다. 반면 CRI-O와 Podman은 containers/storage라는 별도의 저장 계층을 사용하기 때문에 이번 범위에 넣지 않았습니다.

결론부터 말씀드리면 {{< hl >}}**모든 항목에서 overlayfs보다 나은 스냅샷터**{{< /hl >}}는 없었습니다. 끝까지 측정한 후보 4종마다 overlayfs보다 나은 항목이 있었지만 그 대신 다른 항목에서 비용이 들었고 레이어가 100개인 이미지에서는 받지 못하거나 컨테이너를 만들지 못한 조합도 있었습니다. 그래서 이 글에서는 어느 후보가 빠른지보다 실패한 경우와 스냅샷터를 바꾸기 전에 확인해야 하는 것을 중심으로 정리해 보겠습니다. 전체 수치와 재현 방법은 [GitHub 저장소](https://github.com/sysnet4admin/Research/tree/main/cloud-native/snapshotter-benchmark)에 있습니다.

## 무엇을 어떻게 측정했나

후보는 containerd 2.4.1 공식 바이너리에 들어 있는 스냅샷터 7종입니다. 후보마다 1회씩 진행한 선별 측정에서 btrfs와 native가 NeMo를 받지 못해 빠졌고 남은 overlayfs, erofs, devmapper, blockfile 그리고 zfs의 5종을 5회씩 반복해서 측정했습니다. devmapper의 thin-pool은 containerd 문서의 예시 값(데이터 블록 64KiB)으로 만들었고 zfs는 lz4 압축을 사용했습니다. erofs는 노드에서 레이어를 바로 변환하는 구성이고 압축이나 **사전 변환 캐시**(`layer_content_caches`)는 사용하지 않았습니다. 사전 변환 캐시는 레이어를 미리 erofs로 변환해 별도 디스크에 두는 기능으로, 이미지의 모든 레이어가 캐시에 있으면 pull할 때 노드에서 다운로드와 변환을 하지 않습니다.

이미지는 linux/arm64용 CUDA 13.3.1(cudnn-devel, 압축 4.9GB, 레이어 15개), vLLM 0.29.0(10.7GB, 37개) 그리고 NeMo 26.08(20.0GB, 100개)입니다. 노드에서는 `ctr content fetch`로 레이어 내용을 먼저 받아 둔 뒤 `crictl pull`로 언팩 시간만 따로 측정했습니다. 이어서 컨테이너 시작 시간, 큰 파일 읽기(CUDA 라이브러리 4.56GB), 작은 파일 읽기(torch 패키지 전체), `import torch` 시간, 이미지 삭제 시간, 디스크 사용량 그리고 언팩 중 메모리 소비를 측정했고 읽기 전에는 매번 페이지 캐시를 비웠습니다. 쿠버네티스에서는 같은 vLLM 이미지로 파드(Pod) 8개를 한 번에 만들고 모두 `import torch`를 마친 뒤 kubelet 기준과 커널 기준의 남은 메모리를 비교했습니다.

측정 노드는 MacBook Pro M4 Pro 48GB에서 실행한 VirtualBox VM(arm64, 8 vCPU, 메모리 16GB) 1대이고 레지스트리도 같은 호스트의 VM에 두었습니다. 내려받는 시간은 스냅샷터에 따른 차이가 반복 측정값의 범위 안이었고 이 시간을 줄이는 지연 로딩(lazy loading), P2P(Peer-to-Peer) 배포 그리고 노드 이미지에 미리 굽는 방식은 측정 범위 밖입니다. 본문의 수치는 따로 적지 않았다면 2026년 10월 26\~27일에 측정한 5회의 중앙값이고 쿠버네티스 쪽은 10월 24일에 진행한 3회의 중앙값입니다.

{{< note title="[노트] 이 글에서 쓰는 용어" >}}
- **커널 MemAvailable**: `/proc/meminfo`의 값으로, 회수할 수 있는 캐시까지 포함해 새로 사용할 수 있는 메모리를 추정한 값입니다.
- **언팩 중 메모리 소비**: 언팩 직전의 커널 MemAvailable에서 언팩 중 최저값을 뺀 값입니다. 회수할 수 있는 캐시도 소비로 잡힙니다.
- **working set**: 컨테이너의 메모리 사용량에서 비활성 파일 캐시를 뺀 값으로, 페이지 캐시의 일부가 여기에 포함됩니다.
- **kubelet 남은 메모리**: kubelet 요약 API(`/stats/summary`)에 나오는 노드의 `availableBytes`로, working set을 기준으로 계산합니다. 메모리 압박에 따른 파드 축출(eviction)이 이 값을 따른다는 것은 시연 1회에서 확인했습니다.
- **memory.peak**: 컨테이너 cgroup에 기록되는 메모리 사용량의 최댓값으로, 컨테이너에 잡힌 페이지 캐시도 포함됩니다.
- **thin-pool**: devmapper 스냅샷터가 스냅샷마다 만드는 thin 장치에 공간을 나누어 주는 풀입니다. 이하에서는 데이터 블록 크기에 따라 "64KiB 풀"처럼 부르겠습니다.
- **read_ahead**: 순차 읽기에 대비해 커널이 장치에서 미리 읽어 두는 크기입니다.
- **ARC**(Adaptive Replacement Cache): zfs가 사용하는 메모리 캐시로, 블록을 압축된 채로 보관합니다.
{{< /note >}}

## 측정 결과: 후보마다 나은 항목과 부족한 항목이 함께 있었습니다

후보 4종을 항목마다 overlayfs와 비교한 결과를 이미지별 칸으로 놓으면 다음과 같습니다. 효과가 좋은 칸은 파란색, 나쁜 칸은 빨간색입니다.

![후보마다 overlayfs와 비교한 결과](/images/snapshotter-tradeoff-ko.svg "후보별 overlayfs 대비 차이(containerd 2.4.1)")

그림에서 overlayfs보다 확실히 나았던 항목은 이미지 삭제 시간, zfs의 디스크 사용량 그리고 erofs의 작은 파일 읽기 정도였습니다. 구체적으로는 NeMo 이미지를 지우는 데 overlayfs는 10.6초였지만 erofs는 0.17초, blockfile은 0.13초, devmapper는 0.81초였습니다. zfs는 lz4 압축 덕분에 디스크를 34\~46% 적게 사용했고 erofs는 torch 패키지 전체를 읽는 시간이 overlayfs의 4분의 1 정도였습니다(vLLM 0.50초 대 1.96초).

반면 이미지를 받을 때마다 언팩에 소요되는 시간은 erofs로 받은 NeMo(-12%)만 overlayfs보다 짧았고 나머지는 같거나 길었습니다. 특히 devmapper는 +19\~42%, blockfile은 CUDA와 NeMo에서 +18%였고 erofs도 vLLM에서는 35% 길었습니다. 한편 erofs는 작은 파일 읽기가 4분의 1로 줄었는데도 `import torch` 시간은 vLLM +1%, NeMo -6%에 머물렀고 파드 8개를 동시에 만든 쿠버네티스 측정에서도 import 시간이 overlayfs 2.71초, erofs 2.72초로 같았습니다. 그래서 개인적으로는 erofs를 검토할 때 가장 먼저 봐야 할 결과라고 생각합니다. 그럼 이제부터 실패한 조합과 후보마다 따로 드는 비용을 하나씩 살펴보겠습니다.

## 발견 1. 레이어가 100개인 이미지에서는 실패한 조합이 있었습니다

선별 측정에서 btrfs는 NeMo를 측정 상한인 90분 안에 받지 못했습니다. 그래서 상한을 늘려 다시 받아 보니 다운로드는 4분 만에 끝났는데, 레이어 1개를 커밋하는 간격이 처음 10초에서 점점 늘어나 80번째 레이어 이후에는 평균 123초가 되었고 102.5분 시점에도 레이어 100개 가운데 98개까지만 커밋되었습니다.

이렇게 커밋이 느려진 원인을 살펴보면 btrfs 스냅샷터는 레이어를 커밋할 때마다 사용량을 계산하는 `fs.DiffUsage`에서 부모 스냅샷과 새 스냅샷을 비교하는데, 서브볼륨(subvolume)마다 장치 번호가 달라서 같은 파일도 같은 파일로 판정되지 않고 크기와 수정 시각이 같으면서 나노초 값이 0이면 파일 내용을 끝까지 읽어서 확인합니다. 비교 대상이 그때까지 쌓인 레이어 전체라서 뒤쪽 레이어로 갈수록 커밋이 길어지게 됩니다. 실제로 진단 중에 30초마다 남긴 고루틴(goroutine) 덤프의 93%에서 파일 내용을 읽는 중이었고 CRI(Container Runtime Interface)의 스냅샷 통계 수집도 같은 트리를 동시에 비교하고 있었으므로 언팩 시간의 대부분을 이 비교에 사용한 것으로 보입니다. 이번 이미지의 파일이 나노초 값 0에 해당한다는 것은 이 덤프를 보고 추정한 것이고 파일의 stat으로 따로 살펴보지는 않았습니다.

native는 레이어마다 부모 스냅샷 전체를 복사하기 때문에 ext4 디스크에서는 NeMo를 받는 도중 디스크가 찼습니다. 레이어 100개를 모두 복사해 쌓으면 약 2,200GB로 계산되어 120GB 디스크로는 처음부터 받을 수 없는 크기였습니다. 블록을 공유하는 xfs(reflink)에서는 디스크가 차지 않았지만 5,400초 안에 59개까지만 처리했습니다. containerd 문서에는 native가 도커의 vfs 드라이버와 비슷하다고 나와 있고 도커 문서에는 vfs가 테스트 목적이나 CoW(Copy-on-Write) 파일시스템이 없는 상황을 위한 것이라고 적혀 있습니다. 이런 점을 보면 native는 운영 노드에서 큰 이미지를 받는 용도로 사용하기는 어려워 보입니다.

사실 선별 측정에서 btrfs와 native의 첫 pull을 취소한 것은 스냅샷터가 아니라 CRI의 `image_pull_progress_timeout`(기본 5분)이었습니다. CRI는 받은 바이트가 5분 동안 늘지 않으면 pull을 취소합니다. 그런데 다운로드가 끝난 레이어를 처리 중인 요청으로 남겨 두는 경우가 있고(containerd #13909) 이때는 마지막 진행 시각이 갱신되지 않기 때문에 다 받은 뒤 언팩이 5분을 넘으면 진행이 없는 상태로 처리되어 pull이 취소되었습니다. 그날 NeMo의 첫 pull 7건 가운데 6건에서 요청이 남았습니다. 나머지 후보들은 다운로드가 끝난 뒤의 언팩이 5분보다 짧아서 취소되지 않았을 뿐입니다. 따라서 다 받은 뒤 언팩이 5분을 넘을 수 있는 노드라면 스냅샷터와 관계없이 이 값을 충분히 큰 값으로 늘려 두시는 게 좋을 것 같은데, 0으로 두면 안 되는 이유는 진단할 때 이 값을 0으로 두었더니 pull이 아예 시작되지 않았기 때문입니다(containerd #14158과 같은 증상).

erofs도 레이어를 lz4hc나 zstd로 압축하면 NeMo에서 실패했습니다. pull은 성공했지만 `ctr run`과 쿠버네티스가 사용하는 CRI 모두 컨테이너를 만들 때 `mount options is too long` 오류가 발생했고 압축한 사전 변환 캐시에서도 NeMo의 컨테이너를 만들지 못했습니다. 압축하지 않았을 때와 달리 containerd의 마운트 관리자가 overlay 마운트 옵션의 경로를 줄이는 처리를 끝까지 하지 않아 길이 한도를 넘었는데, 왜 압축한 경우에만 그런지는 확인하지 못했습니다. 레이어가 37개인 vLLM은 성공했지만 레이어가 몇 개부터 실패하는지는 이번 측정 범위 밖입니다.

이처럼 실패한 조합이 모두 레이어가 100개인 NeMo에서 나왔으므로 레이어가 많은 이미지라면 스냅샷터나 erofs 설정을 바꾸기 전에 실제로 사용할 이미지로 pull부터 컨테이너 생성까지 한 번 확인해 보시는 게 좋겠습니다.

## 발견 2. erofs, devmapper 그리고 blockfile에서는 kubelet이 집계한 남은 메모리가 더 적었습니다

쿠버네티스에서 같은 vLLM 이미지로 파드 8개를 만들기 전에는 모든 조건에서 kubelet 남은 메모리가 15.99\~16.19GB로 같았습니다. 파드 8개가 모두 `import torch`를 마친 뒤 kubelet 남은 메모리와 커널 MemAvailable을 함께 놓으면 다음과 같습니다.

![같은 vLLM 파드 8개를 만든 뒤 남은 메모리](/images/snapshotter-kubelet-ko.svg "vLLM 파드 8개를 만든 뒤 남은 메모리(kubelet 기준과 커널 기준)")

커널 MemAvailable은 zfs를 빼면 12.99\~13.03GB로 같았지만 kubelet 남은 메모리는 overlayfs(12.53GB)보다 erofs가 2.16GB, devmapper가 1.51GB, blockfile이 4.31GB 적었습니다. 이 차이는 파드 working set 합의 차이(erofs +2.27GB, devmapper +1.59GB, blockfile +4.55GB)와 크기가 같았고 노드의 페이지 캐시(Cached)가 많은 순서와도 일치했습니다. 다시 말해 커널 기준으로는 회수할 수 있는 캐시인 메모리가 kubelet 기준으로는 사용 중인 메모리로 집계되었습니다. 이 캐시가 더 많이 생기는 이유는 뒤의 "왜 이런 결과가 나올까요?"에서 살펴보겠습니다.

이 차이가 실제로 축출에 영향을 주는지 보려고 10월 15일에 따로 진행한 측정(파드가 `import torch` 뒤에도 python 프로세스를 계속 실행)에서 축출 기준을 overlayfs와 erofs의 kubelet 남은 메모리 사이(10,954Mi)에 두자 erofs 쪽에서만 파드 2개가 축출되었습니다(1회). 다만 기본 축출 기준(100Mi)에 도달하려면 노드 메모리가 거의 다 차 있어야 하므로 이 시연으로 알 수 있는 것은 기준에 가까운 노드라면 erofs를 사용하는 쪽이 먼저 메모리 압박을 받는다는 방향까지입니다. 추가로 메모리 제한(768Mi\~1536Mi)을 둔 파드는 overlayfs와 erofs 모두 OOM(Out Of Memory)으로 종료되지 않았는데, 늘어난 것이 회수할 수 있는 페이지 캐시라서 제한에 도달하면 커널이 캐시를 줄였기 때문입니다. 대신 erofs 컨테이너의 memory.peak가 제한 1Gi와 1536Mi에서 더 높았고(제한이 1536Mi인 파드에서 1.46GB 대 0.63GB) 768Mi에서는 같았습니다.

따라서 같은 이미지로 파드를 여러 개 실행하는 노드에서 이 스냅샷터 3종을 사용하신다면 working set이나 memory.peak를 기준으로 한 알림과 축출 기준을 overlayfs 때와 같은 값으로 두어도 되는지 먼저 확인하셔야 합니다.

## 발견 3. devmapper는 thin-pool 설정에 따라 읽기 시간과 남은 메모리가 함께 달라졌습니다

devmapper를 containerd 문서의 thin-pool 예시 값(데이터 블록 64KiB)으로 구성하면 CUDA 라이브러리 4.56GB를 읽는 데 3.84초가 소요되어 overlayfs(1.46초)의 2.6배였습니다(10월 26\~27일). 이때 장치로 나간 읽기 요청은 약 70,500번으로 4.56GB를 64KiB로 나눈 수(약 69,500)에 가까웠으므로 읽기 요청이 데이터 블록 단위로 장치에 전달된 것으로 볼 수 있습니다.

실제로 데이터 블록을 512KiB로 키운 풀은 요청이 약 9,540번으로 줄고 읽기가 overlayfs보다 30% 짧았는데, 10월 27일 쿠버네티스 측정에서는 kubelet 남은 메모리가 64KiB 풀보다 1.87GB 적었습니다. 데이터 블록을 키우면 커널이 정하는 thin 장치의 read_ahead도 데이터 블록의 2배(최소 128KiB)로 같이 커지기 때문에(512KiB 풀은 1,024KiB), 이 2가지를 나누어 보려고 udev 규칙으로 read_ahead만 따로 고정한 조건을 10월 28일부터 사흘 동안 추가로 측정했습니다.

그 결과 kubelet 남은 메모리는 read_ahead 크기에 따라 달라졌습니다. 쿠버네티스에서 측정한 풀에서는 read_ahead가 같으면 데이터 블록 크기와 관계없이 kubelet 남은 메모리가 0.08GB 안에서 같았고 64KiB 풀에 비해 read_ahead 1,024KiB에서는 1.80\~1.92GB, 8,192KiB에서는 4.90\~4.95GB가 적었습니다(10월 30\~31일). 파드가 장치에서 읽은 양, 노드의 페이지 캐시 그리고 파드 working set 합도 같은 크기로 늘었으므로 미리 읽은 만큼 캐시가 늘어 kubelet 남은 메모리가 줄어든 것으로 판단했습니다.

반면 읽기 시간은 데이터 블록과 read_ahead를 함께 키워야 짧아졌습니다. read_ahead를 128KiB로 고정하면 데이터 블록이 64KiB에서 1,024KiB 사이의 어느 크기여도 읽기 시간이 64KiB 풀과 비교해 차이가 10% 안이었습니다. 반대로 64KiB 풀에서 read_ahead만 1,024KiB나 8,192KiB로 키우면 3.80초가 2.09초, 2.31초로 줄었지만 같은 날 측정한 overlayfs(1.49초)보다는 여전히 길었습니다(10월 29\~30일). 데이터 블록이 256KiB 이상이고 read_ahead가 1,024KiB인 풀에서야 1.06\~1.16초로 overlayfs보다 빨랐습니다(10월 30\~31일).

또 작은 파일 읽기와 `import torch` 시간은 데이터 블록을 1,024KiB까지 키워도 overlayfs보다 길거나 같았습니다. 따라서 devmapper는 문서의 예시 값을 그대로 두기보다 데이터 블록과 read_ahead를 같이 정하시는 게 좋겠는데, 큰 라이브러리의 읽기 시간을 줄이려고 read_ahead를 1,024KiB로 키운 풀은 쿠버네티스에서 kubelet 남은 메모리가 64KiB 풀보다 1.8GB 이상 줄었습니다. 그리고 256KiB 풀에 read_ahead 1,024KiB를 준 조합은 쿠버네티스에서 측정하지 않았습니다.

## 발견 4. zfs는 디스크 사용량을 34\~46% 줄였지만 언팩 중에는 MemAvailable이 12.9GiB까지 줄었습니다

zfs는 lz4 압축으로 디스크 사용량이 적었고 같은 이미지로 만든 컨테이너끼리 페이지 캐시도 공유했습니다. 그런데 언팩하는 동안 커널 MemAvailable이 이미지에 따라 6.0\~12.9GiB 줄었고 이 크기는 언팩 중 ARC가 커진 크기(10월 23일 측정에서 vLLM과 NeMo 최대 12.6\~13.2GiB)와 비슷했습니다. 노드 메모리가 16GB이므로 NeMo를 언팩하는 동안에는 사용할 수 있는 메모리 대부분이 줄어든 셈입니다.

이 감소는 zfs 풀을 만들기 전에 ARC 상한(`zfs_arc_max`)을 4GiB로 지정하면 4.3\~4.5GiB로 줄었고 다른 항목은 상한이 없을 때와 같았습니다. 다만 메모리 압박이 생겼을 때 ARC가 실제로 회수되는지는 측정하지 않았기 때문에 언팩과 다른 워크로드가 동시에 진행되는 노드라면 상한을 두는 편이 안전할 것 같습니다.

쿠버네티스에서 파드 8개를 만든 뒤에는 zfs의 커널 MemAvailable이 다른 조건보다 약 1.2GB 낮았지만(10월 24일) kubelet 남은 메모리는 overlayfs 다음으로 많았습니다. 10월 27일 측정에서는 ARC 크기(1.0GB)가 그날의 MemAvailable 차이(1.04\~1.07GB)와 비슷했는데, ARC가 MemAvailable에서 빠지는지는 확인하지 않았습니다. 메모리와 달리 읽기와 시작 시간은 overlayfs보다 길어서 작은 파일 읽기가 32\~46%, `import torch`가 22\~25% 길었고 파드 8개의 import도 10월 24일에는 1.17배, 10월 27일에는 1.06배였습니다. 이런 이유로 zfs를 검토하신다면 ARC 상한을 정하고 실제 워크로드의 시작 시간도 확인하시기 바랍니다.

## 발견 5. kubelet 요약 API의 이미지 디스크 값이 실제와 다른 조합이 있었습니다

kubelet 요약 API에는 이미지 저장소의 용량(capacityBytes), 남은 공간(availableBytes) 그리고 사용량(usedBytes)이 나오는데, 스냅샷터에 따라 이 값이 실제와 달랐습니다.

blockfile은 usedBytes가 320GiB로 장치 용량(128.8GB)의 2.7배였고 vLLM을 받기 전에도 256GiB였는데, 256GiB와 320GiB 모두 blockfile 설정의 scratch 파일 크기(64GiB)의 정수배입니다. kubelet 1.37 소스를 확인해 보니 이미지 GC(Garbage Collection)와 축출 신호 `imagefs.available`은 usedBytes를 읽지 않았는데, 실제 GC와 축출 동작으로 확인한 것은 아닙니다. 반면 이 값을 읽는 모니터링에는 그대로 표시됩니다.

erofs의 사전 변환 캐시를 사용했을 때도 usedBytes는 80GB였지만 containerd 루트가 있는 작업 디스크의 실제 사용량은 0.9GB였습니다. 다른 디스크에 있는 캐시 블롭(blob)이 스냅샷 사용량에 포함되었기 때문입니다. usedBytes가 80GB로 나와도 이미지 GC는 실행되지 않았고 캐시 디스크는 처음부터 kubelet GC 대상이 아니므로 그 공간은 따로 관리해야 합니다.

devmapper는 capacityBytes가 thin-pool이 아니라 작업 디스크의 용량(157.4GB)과 같아서 이 값으로는 thin-pool이 얼마나 찼는지 알 수 없었습니다.

이처럼 이미지 디스크 값이 실제와 다른 조합이 있으므로 스냅샷터를 바꾸기 전에는 모니터링과 디스크 알림이 이 3가지 값 가운데 무엇을 읽는지 점검해 보시는 게 좋을 것 같습니다.

## containerd 2.5 출시 전 개발 버전(main)에서는 erofs 언팩 시간이 달라졌습니다

containerd 2.5(2027년 1월 6일 예정)부터는 erofs 레이어를 만드는 기본 방법이 mkfs.erofs에서 containerd 안의 **Go 변환기**(go-erofs)로 바뀝니다(containerd #13589). 2.4.1에서 vLLM의 erofs 언팩이 길었던 원인은 뒤의 "왜 이런 결과가 나올까요?"에서 살펴볼 것처럼 mkfs.erofs에 있었습니다. 그래서 이 지연이 사라지는지 먼저 확인하려고 2.5 출시 전의 개발 브랜치인 main으로 erofs만 다시 측정했습니다. 사용한 커밋은 9f3f084b43b2(2026년 12월 1일)이고 측정은 12월 2일 밤에 조건마다 5회씩 반복했습니다. 조건은 공식 2.4.1, 기존 설정을 그대로 둔 main(`mkfs_options`가 있어 mkfs.erofs를 사용, 이하 main + mkfs.erofs) 그리고 `mkfs_options`를 뺀 main의 기본값(Go 변환기)입니다.

![erofs 언팩 시간: containerd 2.4.1과 출시 전 main](/images/snapshotter-goconv-ko.svg "erofs 언팩 시간(containerd 2.4.1과 출시 전 main)")

12월 2일 측정에서 main + mkfs.erofs는 언팩 시간과 containerd CPU 사용량이 2.4.1과 2% 안에서 같았습니다. 반면 Go 변환기에서는 main + mkfs.erofs보다 vLLM 언팩이 12% 짧아지고(114.5초에서 101.1초) containerd CPU 사용량이 34% 줄었습니다. 변환기만 따로 시험했을 때도 한 디렉터리에 항목 70,651개를 넣은 경우와 디렉터리 70개로 나눈 경우의 시간이 비슷했으므로 디렉터리에 몰린 항목 때문에 생기던 비용이 Go 변환기에서는 없어진 것으로 볼 수 있습니다.

하지만 CUDA와 NeMo는 main + mkfs.erofs보다 언팩이 오히려 18% 길어졌습니다(12월 2일 측정, NeMo 120.5초에서 142.6초). containerd CPU 사용량은 같거나 줄었는데 시간만 늘어났고 그 원인은 확인하지 못했습니다. main은 정식 버전이 아니어서 2.5.0에서는 결과가 달라질 수 있고 overlayfs는 같은 날 측정하지 않았기 때문에 이 절의 비율은 모두 erofs 조건끼리 비교한 값입니다. 2.5.0으로 다시 측정하게 되면 저장소의 내용을 바꾸겠습니다.

추가로 main에서도 `mkfs_options`를 지정하거나 `use_mkfs`를 활성화하면 Go 변환기 대신 mkfs.erofs를 사용한다는 점도 주의하셔야 합니다. containerd 문서에 재현 빌드용으로 적혀 있는 `-T0 --mkfs-time`을 지정한 설정도 여기에 해당하므로, 2.5로 올린 뒤에도 erofs의 언팩 시간이 그대로라면 `mkfs_options`가 남아 있는지부터 확인해 보시면 됩니다.

## 왜 이런 결과가 나올까요?

우선 2.4.1의 erofs가 vLLM에서만 언팩이 35% 길었던 것은 vLLM 이미지의 레이어 1개(압축 5.97GB)에 flashinfer 커널 파일 70,651개가 한 디렉터리에 들어 있고 mkfs.erofs 1.9.4가 항목을 넣을 때마다 그 디렉터리를 처음부터 탐색하기 때문입니다. 합성 tar로 시험해 보니 한 디렉터리에 항목 7만 개를 넣으면 29.7초, 같은 수를 디렉터리 70개로 나누면 0.28초가 소요되었습니다. 그리고 Microsoft가 2026년 4월에 공개한 [LLM 컨테이너 콜드 스타트 측정](https://techcommunity.microsoft.com/blog/linuxandopensourceblog/dissecting-llm-container-cold-start-where-the-time-actually-goes/4508831)에서도 vLLM 이미지는 EROFS 스냅샷터의 pull이 overlayfs보다 길었습니다. 그 측정은 조건마다 2~3회라 방향만 참고할 수 있습니다.

erofs가 다른 이미지에서도 언팩 시간을 크게 줄이지 못한 것은 언팩 시간의 상당 부분을 gzip 압축 해제가 차지하기 때문입니다. overlayfs와 erofs만 비교했던 앞 단계 측정(containerd 작업 디스크 ext4)에서 erofs로 받은 NeMo의 언팩은 overlayfs보다 11% 짧았는데, 같은 레이어를 압축 해제만 해 보니 NeMo 언팩 시간의 63\~70%(overlayfs 63%, erofs 70%)가 스냅샷터와 관계없는 해제였습니다. 이 때문에 나머지인 파일시스템을 만드는 부분은 erofs가 29% 짧았는데도 전체로는 11%에 그쳤습니다(containerd가 해제와 쓰기를 겹쳐서 진행하므로 근사값입니다).

읽기 시간은 장치로 나간 요청 수가 적을수록 대체로 짧았습니다. 예를 들어 torch 패키지를 읽을 때 erofs는 레이어 블롭 파일을 직접 읽었고(loop 장치 읽기 0) 요청은 694번으로 overlayfs(13,380번)보다 훨씬 적었으며 요청당 크기는 1,805KiB로 컸습니다. 다만 이 차이가 `import torch` 시간으로 이어지지 않은 이유는 확인하지 못했습니다.

발견 2에서 본 kubelet 남은 메모리의 차이는 컨테이너끼리 페이지 캐시를 공유하는지와 관계가 있었습니다. 같은 이미지로 만든 컨테이너 2개가 같은 파일(1.10GB)을 차례로 읽게 해 보니(10월 22일, 3회) overlayfs와 zfs는 두 번째 컨테이너가 읽을 때 캐시가 거의 늘지 않았지만 erofs와 devmapper는 컨테이너마다 읽은 양만큼, blockfile은 그 2배만큼 캐시가 더 늘었습니다. erofs는 첫 컨테이너에서도 레이어 블롭 파일의 캐시와 erofs 파일 캐시가 같이 생겨 읽은 양의 2배였습니다. 컨테이너마다 마운트하는 레이어 37개를 마운트 1개로 합친 경우(`fsmeta.erofs`)에도 캐시가 줄지 않았기 때문에 erofs의 중복은 마운트 수가 아니라 컨테이너마다 따로 마운트한다는 점에서 생기는 것으로 보입니다.

erofs의 이 중복을 줄이는 방법도 확인해 봤습니다. 커널의 페이지 캐시 공유 옵션(`CONFIG_EROFS_FS_PAGE_CACHE_SHARE`)과 측정용 containerd 패치를 적용하면 컨테이너가 늘어도 erofs 파일 캐시가 늘지 않았지만 첫 컨테이너의 2배는 그대로 남았습니다. 이 방법은 지금의 공식 구성에서는 사용할 수 없는데, Ubuntu 커널에서는 이 옵션이 비활성화되어 있고 containerd 2.4.1에서는 erofs 마운트 옵션을 바꿀 수 없기 때문입니다. directio 마운트도 시험해 봤는데, 블롭 파일 캐시는 사라졌지만 작은 파일 읽기가 4.3배로 길어졌습니다.

## 그래서 무엇을 하면 될까요?

지금까지 살펴본 내용을 노드의 상황별로 정리하면 다음과 같습니다. 표의 근거는 측정 결과이지만 무엇을 검토할지는 제 해석입니다.

| 이런 노드라면 | 검토해 볼 것 | 확인할 것 |
|---|---|---|
| 같은 이미지로 파드를 여러 개 실행하거나 메모리 여유가 적은 노드 | overlayfs 유지 | erofs, devmapper, blockfile은 파드 8개에서 kubelet 남은 메모리가 1.51\~4.31GB 적음 |
| 디스크가 부족한 노드 | zfs(lz4 압축) | 언팩 중 MemAvailable이 최대 12.9GiB 감소하므로 `zfs_arc_max` 지정, 작은 파일 읽기 +32\~46% |
| 레이어가 많은 이미지(이번 측정에서는 100개)를 받는 노드 | btrfs, native, 압축한 erofs 제외 | 실제 이미지로 pull과 컨테이너 생성까지 확인 |

비용으로 보면 디스크 사용량은 측정한 5종 가운데 zfs가 가장 작았습니다. 앞 단계 측정에서 erofs 블롭을 압축했을 때도 디스크 사용량이 34\~46% 줄었지만 NeMo의 컨테이너를 만들지 못했고 containerd CPU 사용량이 2.2\~2.8배로 늘었습니다. 한편 저라면 이미지 교체가 잦은 노드라도 overlayfs가 NeMo 이미지 1개를 지우는 데 소요된 10.6초만 보고 스냅샷터를 바꾸지는 않을 것 같은데, 교체할 때마다 언팩도 반복되고 erofs로 받은 vLLM처럼 이미지에 따라 언팩이 더 길어질 수 있기 때문입니다.

그래도 스냅샷터를 바꾸신다면 다음 4가지를 미리 확인해 두시면 좋겠습니다.

**첫 번째는 containerd CRI의 pull 설정**입니다. containerd 2.4.1의 기본 `unpack_config`에는 overlayfs와 erofs만 들어 있어서 다른 스냅샷터는 직접 추가해야 CRI pull이 동작합니다. `image_pull_progress_timeout`은 발견 1에서 말씀드린 대로 0이 아닌 충분히 큰 값으로 지정해 두시기 바랍니다.

**두 번째는 kubelet 지표를 읽는 모니터링과 축출 기준**입니다. 발견 2와 발견 5에서 본 것처럼 working set과 이미지 디스크 값이 스냅샷터에 따라 다르게 집계되므로 알림과 `memory.available` 축출 기준을 다시 점검하셔야 합니다.

**세 번째는 스냅샷터별 메모리 관련 설정**입니다. zfs를 사용한다면 zfs 풀을 만들기 전에 `zfs_arc_max`로 ARC 상한을 지정해 두면 됩니다. devmapper는 thin-pool의 데이터 블록과 thin 장치의 read_ahead를 함께 조정해야 읽기 시간과 남은 메모리 가운데 어느 쪽을 우선할지 선택할 수 있습니다.

**네 번째는 erofs의 설정 조합**입니다. tar 인덱스(`enable_tar_index`)를 활성화하면 기본 구성보다 언팩 시간만 길어졌고 측정한 항목에서 나아진 것이 없었습니다. 사전 변환 캐시는 pull 시간을 0.1\~0.44초로 줄였지만 캐시를 만드는 데 언팩의 5\~9배가 소요되었고 캐시 디스크로 75GB가 필요했으며 `set_immutable`이나 fs-verity와는 같이 사용할 수 없었습니다. 이 결과를 보면 erofs는 기본 구성으로 두고 사전 변환 캐시는 캐시를 만드는 시간과 디스크 75GB를 감당할 수 있을 때만 검토하시는 게 좋을 것 같습니다.

## 수치를 읽을 때 주의하실 점

스냅샷터 디스크가 호스트 SSD에 있는 VDI(VirtualBox Disk Image) 파일이었기 때문에 장치 지연과 요청 크기에 따른 비용은 실제 서버와 다를 수 있습니다. 또 GPU와 추론 없이 `import torch`까지만 측정했고 쿠버네티스와 페이지 캐시 측정은 3회, 축출 시연은 1회입니다. 본문에서 차이가 있다거나 같다고 적은 것은 반복 측정값의 범위가 겹치지 않으면서 중앙값 차이가 시간 5%, 메모리 0.1GiB, 디스크 1% 이상인지로 판단한 결과이고 통계 검정을 거친 것은 아닙니다. 3회만 측정한 쿠버네티스 결과에는 이 기준을 적용하지 않았습니다. 결과는 containerd 2.4.1, erofs-utils 1.9.4, 커널 7.0 그리고 kubelet 1.37.0 기준입니다.

## 정리하며

처음 질문은 "AI 이미지처럼 일반적인 이미지보다 훨씬 크고 사용 방법도 다소 다른 이미지에는 overlayfs 외에 다른 좋은 선택지가 있지 않을까"였습니다. 이번 측정 범위에서 얻은 답은 "모든 항목에서 overlayfs보다 나은 스냅샷터는 없다"였습니다. 후보 4종이 overlayfs보다 나았던 항목에는 kubelet 남은 메모리 감소, 언팩 중 MemAvailable 감소 또는 다른 읽기 시간의 증가 같은 비용이 있었습니다. 레이어가 100개인 이미지에서는 실패한 조합도 있었는데, btrfs와 native는 이미지를 받지 못했고 압축한 erofs는 컨테이너를 만들지 못했습니다.

그래서 지금은 기본값인 overlayfs를 그대로 두고 디스크처럼 특정 항목이 실제로 부담이 되는 노드에서만 그 노드의 이미지로 후보를 직접 확인한 뒤 바꾸시는 게 좋을 것 같습니다. erofs는 containerd 2.5에서 변환 방법이 바뀌면서 결과가 달라질 수 있으니 정식 버전이 나온 뒤에 다시 확인해 보시면 됩니다.

조건별 전체 수치, 설정 변형의 결과 그리고 재현용 스크립트는 [GitHub 저장소](https://github.com/sysnet4admin/Research/tree/main/cloud-native/snapshotter-benchmark)에 정리해 두었으니 참고하시기 바랍니다.
