---
title: "TIL - Kustomize"
date: 2026-12-29 14:06:21 +0900
categories: [Infra, Kubernetes]
tags: [TIL, Kustomize, Kubernetes]
---

{% raw %}

> [!NOTE]
>
> ※ 본 게시물은 AI(인공지능)를 활용하여 작성된 콘텐츠입니다.<br>
> ※ This post was created with the help of AI.

Kustomize는 Kubernetes 매니페스트(YAML)를 템플릿 없이 환경별로 다르게 만들어 주는 도구다.<br>
공통 YAML은 그대로 두고 환경마다 달라지는 부분만 덧씌워 최종 매니페스트를 만든다.<br>
Kubernetes SIG CLI 프로젝트이고 kubectl 1.14부터 내장되어 `kubectl apply -k`로 쓸 수 있다.

<br>

## 해결하려는 문제

같은 서비스를 qa와 prod에 배포하면 매니페스트 대부분은 같고 namespace, 이미지 태그, replica 수, 리소스 한도 정도만 다르다.<br>
Kustomize 없이 이를 다루는 방법은 두 가지인데 각각 약점이 있다.

- **환경별 복사**: 공통 부분을 고칠 때 모든 사본을 같이 고쳐야 하고, 사본끼리 어긋나기 쉽다.
- **템플릿(Helm)**: 달라질 수 있는 자리를 모두 변수로 뚫어 두어야 한다.<br>
  원본이 유효한 YAML이 아니게 되어 읽기와 검증이 어려워진다.

Kustomize에서는 원본이 그대로 적용 가능한 YAML로 남고, 차이는 별도 파일에 patch로 선언한다.

<br>

## 동작 방식

디렉터리마다 `kustomization.yaml`을 두고 무엇을 모아 어떻게 바꿀지 적는다.<br>
`kustomize build <dir>`(또는 `kubectl kustomize <dir>`)이 이를 읽어 최종 YAML을 출력한다. 클러스터에는 그 출력만 적용된다.

- **base**: 환경과 무관한 공통 리소스 묶음이다.
- **overlay**: base를 `resources`로 가져와 환경별 차이를 얹는 디렉터리다. overlay가 다른 overlay를 base로 삼을 수도 있다.

`kustomization.yaml`에서 자주 쓰는 필드는 다음과 같다.

| 필드 | 역할 |
|---|---|
| `resources` | 포함할 YAML 파일 또는 다른 kustomization 디렉터리 |
| `patches` | 특정 리소스의 일부만 덮어쓰기 |
| `images` | 이미지 이름·태그 교체 |
| `namespace`, `namePrefix`, `labels` | 전체 리소스에 일괄 적용 |
| `configMapGenerator`, `secretGenerator` | 파일·리터럴에서 ConfigMap·Secret 생성 |

`patches`는 두 가지 형식을 받는다.

- **Strategic Merge Patch**: 대상과 같은 kind·name을 가진 부분 YAML을 쓰면 해당 필드만 병합된다.
- **JSON 6902 Patch**: `op`, `path`, `value`로 위치를 지정해 바꾼다.<br>
  `target`으로 kind나 name을 골라 여러 리소스에 한 번에 적용할 수 있다.

`configMapGenerator`는 내용의 해시를 이름 뒤에 붙이고 참조하는 쪽도 함께 바꾼다.<br>
그래서 설정이 바뀌면 Pod가 자동으로 다시 배포된다.

<br>

## 예시

서비스 하나를 base와 환경별 overlay로 나눈 구조다.

```
my-api/
├── base/
│   ├── kustomization.yaml      # deployment.yaml, service.yaml
│   └── ...
└── overlays/
    ├── qa/kustomization.yaml
    └── prod/kustomization.yaml
```

```yaml
# overlays/prod/kustomization.yaml
resources:
  - ../../base             # 공통 리소스
  - pdb.yaml               # prod에만 있는 리소스
  - scaledobject.yaml
namespace: prod
patches:
  - path: patch-deployment.yaml
images:
  - name: my-api
    newName: registry.example.com/my-api
    newTag: 1.3.0
```

- **환경별 차이**: prod overlay에는 `pdb.yaml`과 `scaledobject.yaml`이 있고 qa에는 없다.<br>
  차이가 overlay 파일 목록에 그대로 드러난다.
- **patch 형식**: `patch-deployment.yaml`은 Strategic Merge Patch다.<br>
  JSON 6902 Patch를 인라인으로 쓰고 `target`으로 이름을 골라, 리소스마다 서로 다른 env와 리소스 한도를 넣을 수도 있다.
- **Argo CD 연결**: Application의 `source.path`가 overlay 디렉터리를 가리키게 한다.<br>
  Argo CD는 그 경로에 `kustomization.yaml`이 있으면 build 결과를 클러스터와 동기화한다.
- **배포 방식**: 자동 sync가 켜져 있으면 overlay의 `newTag`를 올리는 커밋이 곧 배포가 된다.

<br>

## Helm과의 관계

| | Kustomize | Helm |
|---|---|---|
| 방식 | 원본 YAML + patch | 템플릿 + values |
| 원본 | 그대로 적용 가능한 YAML | 렌더링 전에는 YAML이 아님 |
| 패키징·버전 배포 | 없음 | chart로 배포, release 이력 관리 |
| 조건·반복 로직 | 없음 | 있음 |

둘은 함께 쓰이는 경우가 많다.<br>
자체 서비스는 Kustomize로, 외부 소프트웨어는 Helm chart로 설치하는 구성이 흔하다.<br>
Kustomize의 `helmCharts` 필드로 chart를 렌더링한 뒤 patch를 얹을 수도 있다.

<br>

## 자주 쓰는 명령

```bash
kubectl kustomize overlays/qa      # 최종 YAML 출력 (적용하지 않음)
kubectl diff -k overlays/qa        # 클러스터 현재 상태와 비교
kubectl apply -k overlays/qa       # 적용 (GitOps 환경에서는 Argo CD가 대신 수행)
```

overlay를 고친 뒤 `kubectl kustomize`로 출력을 먼저 확인하면 patch가 의도대로 적용되었는지 커밋 전에 볼 수 있다.

<br>

## References

- [Kustomize 공식 사이트](https://kustomize.io/)
- [Kustomization 파일 레퍼런스](https://kubectl.docs.kubernetes.io/references/kustomize/kustomization/)
- [Kubernetes 문서: Declarative Management Using Kustomize](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/)
- [kubernetes-sigs/kustomize](https://github.com/kubernetes-sigs/kustomize)
- [Argo CD: Kustomize](https://argo-cd.readthedocs.io/en/stable/user-guide/kustomize/)

{% endraw %}
