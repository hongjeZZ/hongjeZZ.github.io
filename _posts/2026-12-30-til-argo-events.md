---
title: "TIL - Argo Events"
date: 2026-12-30 16:33:21 +0900
categories: [Infra, Kubernetes]
tags: [TIL, Argo Events, Argo Workflows, Kubernetes]
---

{% raw %}

> [!NOTE]
>
> ※ 본 게시물은 AI(인공지능)를 활용하여 작성된 콘텐츠입니다.<br>
> ※ This post was created with the help of AI.

Argo Events는 외부에서 일어난 이벤트를 받아 Kubernetes 안의 작업을 실행하는 도구다.<br>
Argo Workflows가 작업을 실행한다면, Argo Events는 언제 무엇을 실행할지를 맡는다.

<br>

## 구조

![Argo Events 구조와 힙 덤프 예시](/assets/img/til-argo-events/architecture.png)

- **EventSource**: S3, SQS, Kafka, webhook 등에서 이벤트를 받아 공통 형식(CloudEvents)으로 바꾼다.
- **EventBus**: 이벤트를 보관하고 전달한다.<br>
  JetStream이나 Kafka를 쓰며, 예전 방식인 NATS Streaming은 폐기되었다.
- **Sensor**: 조건에 맞는 이벤트인지 확인하고 Trigger를 실행한다. "A와 B가 모두 도착하면 실행"도 가능하다.
- **Trigger**: 실행할 대상이다. Workflow 생성 외에 Lambda 호출, HTTP 요청, Kafka 발행도 할 수 있다.

**기본 설정으로는 작업을 놓칠 수 있다.** Trigger는 기본적으로 한 번만 시도하고, 실패해도 재시도하지 않는다.<br>
놓치지 않으려면 `atLeastOnce: true`와 `retryStrategy`를 함께 켜야 한다.<br>
이때는 같은 이벤트가 두 번 실행될 수 있어 중복 방지도 필요하다.

<br>

## 어떤 작업에 맞는가

Argo Workflows를 쓰는 쇼핑몰 서비스를 가정하고 작업별로 따져 보면 다음과 같다.

| 작업 | 지금 방식 | 적합도 |
|---|---|---|
| 알림이 울릴 때 진단 자료 수집 | 없음 | **적합** |
| 상품 이미지 업로드 후 가공 | S3 → Lambda → 상품 API → Workflow | 가능하지만 이득이 작음 |
| 판매 리포트 생성 시작 | Kafka → 리포트 서버 → Workflow | 맞지 않음 |
| 임시 파일 정리 | CronWorkflow | 필요 없음 |

- **상품 이미지 업로드**: 모양은 전형적인 사용 사례다.<br>
  다만 중간에 DB에서 상품 정보를 찾고 이미지를 등록하는 단계가 있으면 Sensor만으로는 대체할 수 없다.<br>
  호출이 많지 않다면 Lambda로 충분하다.
- **판매 리포트 생성**: 동시 실행 수 제한과 우선순위를 리포트 서버가 DB를 보고 정한다.<br>
  Sensor는 이런 판단을 하지 못한다.

<br>

## 예시: 메모리 알림이 울리면 힙 덤프 수집

메모리 누수를 찾으려고 매일 정해진 시각에 힙 덤프를 뜨는 크론을 돌린다고 하자.<br>
추이를 보기에는 크론이 맞지만, **메모리가 치솟은 순간의 상태**는 놓치기 쉽다.<br>
Argo Events를 쓰면 Grafana 알림을 받은 직후에 덤프를 뜰 수 있다.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Sensor
metadata:
  name: heap-dump
spec:
  template:
    serviceAccountName: operate-workflow-sa   # Workflow 생성 권한
  dependencies:
    - name: memory-alert
      eventSourceName: grafana                # webhook EventSource
      eventName: alert
      filters:
        data:
          - path: body.commonLabels.alertname
            type: string
            value: ["AppMemoryHigh"]
  triggers:
    - template:
        name: heap-dump
        argoWorkflow:
          operation: submit
          source:
            resource:
              apiVersion: argoproj.io/v1alpha1
              kind: Workflow
              metadata:
                generateName: heap-dump-
              spec:
                workflowTemplateRef:
                  name: heap-dump
      atLeastOnce: true
      retryStrategy:
        steps: 3
        duration: 5s
```

YAML은 문서 형식에 맞춰 작성했고 실행해 보지는 않았다. 알림 이름과 `heap-dump` 템플릿은 가상의 값이다.<br>
Grafana가 다른 클러스터에 있다면 webhook이 EventSource까지 닿는 네트워크 경로도 필요하다.

<br>

## 더 가벼운 방법

이 예시 하나가 목적이라면 Argo Events까지는 필요 없다.<br>
Argo Workflows에 `WorkflowEventBinding`이라는 기능이 있어, HTTP 요청을 받아 바로 Workflow를 만들 수 있다.<br>
대신 HTTP만 받고, EventBus 같은 보관이나 재시도 설정이 없다.

Argo Events는 이벤트 종류가 여러 가지이거나, 여러 이벤트를 조합하거나, 보관과 재시도가 필요할 때 도입할 가치가 있다.

<br>

## 참고 자료

- [Argo Events 구조](https://argoproj.github.io/argo-events/concepts/architecture/)
- [EventBus 종류](https://argoproj.github.io/argo-events/concepts/eventbus/)
- [Trigger 재시도와 전달 보장](https://argoproj.github.io/argo-events/sensors/more-about-sensors-and-triggers/)
- [Argo Workflow Trigger](https://argoproj.github.io/argo-events/sensors/triggers/argo-workflow/)
- [Argo Workflows의 Events 기능](https://argo-workflows.readthedocs.io/en/latest/events/)

{% endraw %}
