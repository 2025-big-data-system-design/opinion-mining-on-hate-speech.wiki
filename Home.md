> 📌 이 프로젝트는 [pkdone/sharded-mongodb-docker](https://github.com/pkdone/sharded-mongodb-docker)의 원본 저장소를 기반으로 실행됩니다.  
> 원저작자: Paul Done / 라이선스: MIT License

## 🧩 프로젝트 소개: Docker를 이용한 로컬 MongoDB 샤딩 구성

### 🎯 목적

MongoDB에서 샤딩(Sharding) 및 레플리카셋(Replica Set)을 구성할 때,  
기존 방식은 `cmd` 창을 여러 개 띄워 수동으로 설정해야 했고,  
이 과정은 **복잡하고 반복적인 작업**이 많아 유지·협업·확장 모두에 비효율적이라고 판단했습니다.

---

### 🔍 도입 배경

- **팀 프로젝트**에서 레플리카/샤딩 구성이 반복적으로 필요한 상황이 있었고  
- 현실적으로 **서비스 환경에서도 CLI 명령을 수작업으로 구성하는 방식은 어렵다**고 판단  
- 해결책을 찾던 중, GitHub에서 [sharded-mongodb-docker](https://github.com/pkdone/sharded-mongodb-docker) 프로젝트를 발견

---

### ⚙️ 적용 목표

1. **Docker 환경에 익숙해지기**
2. 복잡한 수작업 없이, **명령어 한 줄로 샤딩 클러스터 실행**
3. MongoDB 레플리카/샤딩 설정을 유지한 상태로 **컴퓨터 재부팅 후에도 안정적으로 재시작**
4. Compass 및 mongosh를 통한 **샤딩 클러스터 연결/확인 작업 자동화 수준 확보**

---


