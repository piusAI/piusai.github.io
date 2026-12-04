---
layout: post
published: false
title: Chaos Architecture 톺아보기
subtitle: Unreal engine Chaos
date: 2026-11-25 01:01:00 +0900
description: Chaos
categories:
  - Engine
tags:
  - UnrealClass
  - Unreal
---
Chaos : 물리 객체의 상태를 지속적으로 관리하면서 정해진 시뮬레이션 단계를 실행하는 물리 FrameWork.

- Chaos도 개발자가 명령, Callback, 물리 객체등을 등록해 시뮬레이션에 개입 가능.
- Solver : 물리 시뮬레이션의 전체 실행 관리자
- Evolution : 물리 객체 상태를 시간에 따라 변화시키는 연산 pipeline
- Constraint Solver : Evlution 내부에서 충돌이나 물리적 제약 조건을 해결하는 연산기.

### Chaos Simulation

<table width="100%" style="table-layout: fixed; border-collapse: collapse; border: none;"> <tr style="border: none;"> <td width="100%" style="text-align: center; border: none; padding: 15px;"> <img src="/assets/postimg/Physics/UEPhysicsArchitecture.png" alt="UEPhysicsArchitecture" style="width: 100%; max-width: 100%; height: auto;"> <br><strong>UEPhysicsArchitecture</strong> </td>  </tr> </table>




``` mermaid
flowchart TD
    A[UGeometryCollectionComponent] --> B[OnCreatePhysicsState]
    B --> C[FGeometryCollectionPhysicsProxy]
    C --> D[Physics Scene / Solver Registration]
    D --> E[Physics Thread Initialization]
    E --> F[Rigid Body Particles]
    E --> G[Cluster Hierarchy]
    F --> H[FPBDRigidsEvolutionGBF]
    G --> H
```
- Particles : Niagara Particle아님, Chaos에서 물리 객체 표현하는 시뮬레이션 단위


### 04. FPBDRigidsEvoluation 내부 구조

<table width="100%" style="table-layout: fixed; border-collapse: collapse; border: none;"> <tr style="border: none;"> <td width="100%" style="text-align: center; border: none; padding: 15px;"> <img src="/assets/postimg/Physics/PhysicsSimulationStep.png" alt="PhysicsSimulationStep" style="width: 100%; max-width: 100%; height: auto;"> <br><strong>Physics Simulation Step</strong> </td>  </tr> </table>

물리 연산의 개념적인 순서, 실제 엔진에서는 Field, Callback, Clustering 등이 세부 단계에 걸쳐 처리.

#### 4.1 Integration

외력과 현재 속도를 이용해 다음 위치를 예측한다.

$$
v_{t+\Delta t}=v_t+\frac{F}{m}\Delta t
$$

$$
p^*=p_t+v_{(t+\Delta t)}\Delta t
$$

- $P^*$: 충돌과 Constraint 보정 전의 예측 위치

#### 4.2 Collision Detection

<table width="100%" style="table-layout: fixed; border-collapse: collapse; border: none;"> <tr style="border: none;"> <td width="100%" style="text-align: center; border: none; padding: 15px;"> <img src="/assets/postimg/Physics/CollisionDetection.png" alt="CollisionDetection" style="width: 100%; max-width: 100%; height: auto;"> <br><strong>CollisionDetection</strong> </td>  </tr> </table>

- Broad Phase : Bounding Volume을 활용해 충돌 후보 검색
- Narrow Phas : 실제 충돌 형상과 Contact 정보 계산

#### 4.3 Constraint / Island

충돌 / Joint 등으로 연결된 물리 객체를 그룹화해서 처리하는 구조

<table width="100%" style="table-layout: fixed; border-collapse: collapse; border: none;"> <tr style="border: none;"> <td width="100%" style="text-align: center; border: none; padding: 15px;"> <img src="/assets/postimg/Physics/ChaosConstraint.png" alt="ChaosConstraint" style="width: 100%; max-width: 100%; height: auto;"> <br><strong>Chaos Constraint</strong> </td>  </tr> </table>
- Node : Rigidbody
- Edge : Constraint
- 독립적인 Island는 병렬 처리할 수 있는 기반이 된다.

- 실제 Chaos의 Evoluation에는 island manager와 Constraint Container를 관리하는 인터페이스가 존재
- 파편 수만큼, 파편끼리 접촉 및 Constraint 관계가 중요한 이유

#### 4.4 Clustering
<table width="100%" style="table-layout: fixed; border-collapse: collapse; border: none;"> <tr style="border: none;"> <td width="100%" style="text-align: center; border: none; padding: 15px;"> <img src="/assets/postimg/Physics/Clustering.png" alt="Clustering" style="width: 100%; max-width: 100%; height: auto;"> <br><strong>Clustering</strong> </td>  </tr> </table>
`FRigidClustering` Class 분석하면 된다
- Cluster Parent / Children 관리
- 연결 관계 및 Strain 관리
- Damage Threshold에 따른 파괴
- Cluster 해제 및 Child Particle 활성화

- Houdini로 Fracture를 만드는 것은 파괴될 형상을 준비하는 작업
- Chaos Clustering은 어떤 조건에서 그 형상들이 실제 물리 객체로 분리 처리 작업

### **Houdini Bullet과 비교**

| 개념       | Houdini Bullet      | Unreal Chaos                      |
| -------- | ------------------- | --------------------------------- |
| 시뮬레이션    | Bullet Solver       | Chaos Solver                      |
| 파편       | Packed RBD          | Geometry Collection Piece         |
| 파편 그룹    | RBD Cluster         | Cluster Hierarchy                 |
| 파괴 조건    | Glue Constraints    | Cluster Strain / Damage Threshold |
| 외부 영향    | Forces / Attributes | Physics Fields                    |
| 충돌       | Bullet Collision    | Chaos Collision                   |
| 시뮬레이션 결과 | Packed Transform    | GC Bone Transform                 |
