---
layout: post
published: false
title: Niagara Moodule
subtitle: Unreal engine RDG
date: 2026-12-01 13:01:00 +0900
description: NiagaraSystem
categories:
  - Engine
tags:
  - UnrealClass
  - Unreal
---
Niagra Module을 알아보기 위해서는 기본 뼈대를 알아볼 필요가 있겠다.


Transient : 임시 저장
Transient.PhysicsFoce : 한 프렐임 안에서 모듈끼리 누적 시키고 버림


`Map Get`

<table width="100%" style="table-layout: fixed; border-collapse: collapse; border: none;"> <tr style="border: none;"> <td width="50%" style="text-align: center; border: none; padding: 5px;"> <img src="/assets/postimg/Niagara/GravityModule.png" alt="GravityModule" style="width: 100%; max-width: 100%; height: auto;"> <br><strong>GravityModule</strong> </td> </tr> </table>
이렇게 
`Gravity * Mass + Transient.PhysicsForce`로 Gravity Moudule의 결과가 나가서, PhysicsForce 좌표계에 힘을 더한다.