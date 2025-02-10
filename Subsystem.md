# Subsystem

<aside>
 Unity에서 사용했던 Manager 기능들을 Unreal의 Subsystem 구조로 변환한 과정 기록
</aside>

Unreal Engine에서는 **Subsystem을 활용하여 게임 내 전역 시스템을 관리**할 수 있습니다.  
Unity에서 개별 Manager 클래스로 관리하던 시스템을 Unreal의 `GameInstanceSubsystem` 및 `WorldSubsystem`으로 변환하였습니다.

---

## **Subsystem 목록**
| Subsystem | 설명 |
|-----------|------|
| [**SoundSubSystem**](https://github.com/osy9611/ProjectPT/wiki/SoundSubsystem) | BGM 및 SFX를 관리하는 전역 사운드 시스템 |
| [**ObjectPoolSubsystem**](https://github.com/osy9611/ProjectPT/wiki/ObjectPoolSubsystem) | 메모리 최적화를 위한 오브젝트 풀링 시스템 |
| [**ObjectSubSystem**](https://github.com/osy9611/ProjectPT/wiki/ObjectSubsystem) | 게임 내 오브젝트 생성을 관리하는 전역 시스템 |
| [**ClientLocalStorage**](https://github.com/osy9611/ProjectPT/wiki/Client-Local-Storage) | 클라이언트 설정, 진행 데이터 등을 저장 및 관리하는 시스템 |

---

## **Subsystem 전환 이유**
- Unity에서는 **Singleton Manager** 방식으로 개별 시스템을 관리했지만, Unreal에서는 **Subsystem이 더 적합**  
- **GameInstanceSubsystem & WorldSubsystem**을 활용하여 게임 내 전역 시스템을 효율적으로 관리  
- Subsystem을 사용함으로써 **언제든지 접근 가능**하며, **라이프사이클 관리가 간편**  
