# BentoBoxWorld GitHub 리포지토리 분석 요약

> 원본: https://github.com/BentoBoxWorld

---

## 1. 조직 개요

**BentoBoxWorld**는 마인크래프트(Minecraft) 서버용 **아일랜드형 게임 플러그인 플랫폼**인 BentoBox를 개발·유지하는 오픈소스 GitHub 조직입니다.

- **핵심 컨셉**: 일본 도시락(弁当箱, Bento)에서 이름을 따왔으며, 여러 개의 **애드온(Addon)** 칸이 모여 하나의 완성된 서버 경험을 제공한다는 철학을 담고 있습니다.
- **기술 스택**: 주로 **Java** (Bukkit/PaperMC API 기반), 일부 TypeScript·Python·HTML
- **리포지토리 수**: 약 53개 (공개 기준)
- **커뮤니티**: Discord, SpigotMC, 공식 문서 사이트(docs.bentobox.world), CI 서버(ci.bentobox.world) 운영 중
- **라이선스**: 자유·오픈소스 소프트웨어 (Free & Open-Source Software)

---

## 2. 핵심 프로젝트: BentoBox

| 항목 | 내용 |
|------|------|
| **리포지토리** | [BentoBoxWorld/BentoBox](https://github.com/BentoBoxWorld/BentoBox) |
| **언어** | Java |
| **스타** | ⭐ 392 |
| **포크** | 🍴 147 |
| **역할** | 모든 애드온의 기반이 되는 **코어 라이브러리 플러그인** |

BentoBox는 SkyBlock, AcidIsland, SkyGrid 등의 아일랜드형 게임 모드를 만들기 위한 강력한 Bukkit 라이브러리 플러그인입니다.  
**고유한 Addon 시스템**을 통해 게임 모드와 기능을 자유롭게 조합·확장할 수 있으며, 섬 보호(Island Protection), GUI, 팀 관리 등 복잡한 요소를 간단하게 처리하는 **강력한 API**를 제공합니다.

### 개발 역사

- 2017년 5월: **tastybento**와 **Poslovitch**가 ASkyBlock을 완전 재작성하여 BSkyBlock 프로젝트 시작
- 핵심 기능이 분리되면서 **BentoBox** 및 애드온 시스템으로 발전
- 2019년 12월: SpigotMC에 BentoBox 컬렉션 공개 런칭
- 2025년: Spigot에서 **PaperMC API** 호환으로 전환

---

## 3. 게임 모드 애드온 (Gamemode Addons)

아일랜드 환경·규칙을 정의하는 게임 모드별 애드온입니다.

| 애드온 | 스타 | 설명 |
|--------|------|------|
| [BSkyBlock](https://github.com/BentoBoxWorld/BSkyBlock) | ⭐ 157 | 인기 ASkyBlock의 후계자. 허공에 뜬 섬에서 생존하는 기본 스카이블록 |
| [AOneBlock](https://github.com/BentoBoxWorld/AOneBlock) | ⭐ 89 | 단 하나의 마법 블록에서 시작하는 게임 모드 |
| [AcidIsland](https://github.com/BentoBoxWorld/AcidIsland) | ⭐ 22 | 산성 바다 위의 섬에서 생존하는 게임 모드 |
| [CaveBlock](https://github.com/BentoBoxWorld/CaveBlock) | ⭐ 16 | 지하 동굴에서 생활하는 스카이블록 변형 모드 |
| [Boxed](https://github.com/BentoBoxWorld/Boxed) | ⭐ 16 | 도전과제를 완료할수록 영역이 넓어지는 갇힌 공간 생존 모드 |
| [SkyGrid](https://github.com/BentoBoxWorld/SkyGrid) | ⭐ 8 | 흩어진 블록으로 이루어진 세계에서 생존하는 모드 |
| [Parkour](https://github.com/BentoBoxWorld/Parkour) | ⭐ 3 | 파쿠르 코스를 제작·플레이하는 모드 |
| [poseidon](https://github.com/BentoBoxWorld/poseidon) | ⭐ 1 | 수중 환경에서 생존하는 어드벤처 모드 |
| [StrangerRealms](https://github.com/BentoBoxWorld/StrangerRealms) | ⭐ 1 | 반전된 차원(Upside Down)이 존재하는 공포 생존 모드 |

---

## 4. 기능 애드온 (Feature Addons)

게임 모드에 기능을 추가하는 범용 애드온입니다.

| 애드온 | 스타 | 설명 |
|--------|------|------|
| [Level](https://github.com/BentoBoxWorld/Level) | ⭐ 23 | 섬 레벨 계산 기능 |
| [Greenhouses](https://github.com/BentoBoxWorld/Greenhouses) | ⭐ 14 | 유리 온실로 개인 바이옴 생성 |
| [Challenges](https://github.com/BentoBoxWorld/Challenges) | ⭐ 13 | 섬 도전과제 시스템 |
| [Border](https://github.com/BentoBoxWorld/Border) | ⭐ 13 | 섬 주변 월드 경계선 표시 |
| [MagicCobblestoneGenerator](https://github.com/BentoBoxWorld/MagicCobblestoneGenerator) | ⭐ 12 | 조약돌 생성기에서 다양한 광물 생성 커스터마이즈 |
| [Warps](https://github.com/BentoBoxWorld/Warps) | ⭐ 10 | 환영 워프 표지판(Welcome Warp Signs) 기능 |
| [Limits](https://github.com/BentoBoxWorld/Limits) | ⭐ 9 | 섬의 블록·엔티티 수 제한 |
| [Biomes](https://github.com/BentoBoxWorld/Biomes) | ⭐ 7 | 바이옴 변경 기능 |
| [Upgrades](https://github.com/BentoBoxWorld/Upgrades) | ⭐ 5 | Vault 연동 섬 업그레이드 기능 |
| [TwerkingForTrees](https://github.com/BentoBoxWorld/TwerkingForTrees) | ⭐ 4 | 트워킹(Twerking)으로 나무 성장 가속 |
| [IslandFly](https://github.com/BentoBoxWorld/IslandFly) | ⭐ 3 | 섬 내 비행 명령어 |
| [Chat](https://github.com/BentoBoxWorld/Chat) | ⭐ 3 | 팀 채팅·섬 채팅 기능 |
| [Likes](https://github.com/BentoBoxWorld/Likes) | ⭐ 2 | 섬 투표·랭킹 시스템 |
| [Bank](https://github.com/BentoBoxWorld/Bank) | ⭐ 2 | 섬 은행 기능 (입금/출금) |
| [Visit](https://github.com/BentoBoxWorld/Visit) | ⭐ 1 | 다른 섬 방문 기능 |
| [InvSwitcher](https://github.com/BentoBoxWorld/InvSwitcher) | ⭐ 2 | 월드별 인벤토리·체력·경험치·도전과제 분리 관리 |

---

## 5. 인프라·개발 지원 리포지토리

| 리포지토리 | 언어 | 설명 |
|-----------|------|------|
| [Downloads](https://github.com/BentoBoxWorld/Downloads) | TypeScript | 공식 다운로드 웹사이트 |
| [website](https://github.com/BentoBoxWorld/website) | HTML | BentoBoxWorld 공식 웹사이트 |
| [docs](https://github.com/BentoBoxWorld/docs) | Python | 공식 문서 |
| [docs-chinese](https://github.com/BentoBoxWorld/docs-chinese) | HTML | 중국어 문서 |
| [BentoBot](https://github.com/BentoBoxWorld/BentoBot) | JavaScript | Discord 봇 |
| [Java2PUML](https://github.com/BentoBoxWorld/Java2PUML) | Python | Java 클래스에서 PlantUML 클래스 다이어그램 자동 생성 |
| [bbox-test-harness](https://github.com/BentoBoxWorld/bbox-test-harness) | Python | BentoBox 테스트 하네스 |
| [Converter](https://github.com/BentoBoxWorld/Converter) | Java | ASkyBlock → BSkyBlock 데이터 변환기 |
| [.github](https://github.com/BentoBoxWorld/.github) | - | 조직 공통 GitHub 설정 파일 |

---

## 6. 기술 아키텍처 요약

```
[BentoBox Core] ← Bukkit/PaperMC API
      │
      ├── 게임 모드 애드온 (BSkyBlock, AOneBlock, AcidIsland, ...)
      │        └── 각 애드온이 독립적인 섬 환경 정의
      │
      ├── 기능 애드온 (Challenges, Level, Border, ...)
      │        └── 모든 게임 모드에서 공통으로 동작
      │
      └── API (Maven/Gradle 의존성으로 제공)
               └── world.bentobox:bentobox
               └── repo: https://repo.codemc.org/repository/bentoboxworld/
```

- **빌드 도구**: Maven
- **CI/CD**: CodeMC Jenkins CI (ci.codemc.io), SonarCloud (코드 품질 분석)
- **API 배포**: CodeMC Maven 리포지토리
- **JavaDocs**: https://bentoboxworld.github.io/BentoBox/

---

## 7. 커뮤니티 및 기여

| 항목 | 링크 |
|------|------|
| Discord | https://discord.bentobox.world |
| 공식 문서 | https://docs.bentobox.world |
| 다운로드 | https://download.bentobox.world |
| CI 서버 | https://ci.bentobox.world |
| 스폰서 | https://github.com/sponsors/tastybento |

- **핵심 기여자**: tastybento (창시자), Poslovitch (공동 창시자), BONNe (CaveBlock, SkyGrid, Challenges, Biomes 등)
- 기여 시 [라이선스](https://github.com/BentoBoxWorld/BentoBox/blob/develop/LICENSE) 및 [행동 강령](https://github.com/BentoBoxWorld/.github/blob/master/CODE_OF_CONDUCT.md) 준수 필요

---

## 8. 요약

BentoBoxWorld는 마인크래프트 아일랜드형 게임 서버를 구축하고자 하는 **서버 관리자**, **플러그인 개발자**, **마인크래프트 열성 팬** 모두를 위한 성숙한 오픈소스 생태계입니다.  
핵심 BentoBox 플러그인을 중심으로 다양한 게임 모드와 기능 애드온이 모듈형으로 조합되며, 약 **53개 리포지토리**, **총 1,000+ 스타** 이상의 활발한 커뮤니티를 보유하고 있습니다.  
2017년부터 꾸준히 발전해온 이 프로젝트는 2025년 PaperMC 전환을 통해 현대적인 마인크래프트 생태계에도 적극 대응하고 있습니다.
