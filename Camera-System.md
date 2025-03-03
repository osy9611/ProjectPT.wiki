<aside>

라이라의 카메라 시스템에 대한 분석을 한 후 ProjectPT에 적용을 했다.
처음에는 SpringArm으로 구현을 진행했으나 다양한 카메라 모드를 설정하고 싶어서 분석을 진행했음

</aside>


## 결과물

![Fov](https://github.com/user-attachments/assets/f4843152-0221-45cb-94e1-36505312e8be)


### SpringArm

- 기본적인 카메라를 부드럽게 따라가거나 장애물 충돌을 처리하는데 유용한 기능
- 주요 장점
    - 카메라와 환경 간의 충돌을 자동으로 처리함
    - 캐릭터 위치를 중심으로 구현 궤도 구현이 편함

### **LyraCamera System**

> 라이라는 Spring Arm을 사용하지 않고 자체적인 시스템을 구현함
> 
- Spring Arm의 한계점
    - 특정 게임 플레이 상황에서는 세부적인 제어가 필요함
    ex) 1인칭/ 3인칭 혼합 게임에서는 동적으로 카메라를 전환해야할때
    - 다양한 게임 모드가 있다면 SpringArm을 각각 구현하거나 SpringArm을 여러개 설치하는 방향으로 개발을 해야하는데 게임을 개발할때 상당히 까다로운 문제이다.
- 전체적인 로직
    - CameraMode
        - 카메라의 동작을 관리하며, 카메라 뷰, 블랜딩 및 타겟 엑터와의 상호작용을 다룸
        - UpdateCameraMode
            - 매 프레임마다 카메라 상태를 업데이트한다.(UpdateView, UpdateBlending 매서드를 통해 처리함)
        - UpdateView
            - 카메라의 위치, 회전 및 FOV를 업데이트한다.
        - UpdateBlending
            - 카메라 전환 시 블랜딩 효과를 처리한다.
    - CameraModeStack
        - 카메라 모드를 스택으로 관리하고, 각 모드의 블랜딩을 처리하는 역할을 담당
        - PushCameraMode
            - 새로운 카메라 모드를 스택에 추가한다.
            - BlendWeight를 계산하여 카메라 모드 간 블랜딩을 설정
        - EvaluateStack
            - 스택에 있는 모든 카메라 모드를 업데이트하고, 블랜딩을 통해 최종 뷰를 계산
        - UpdateStack
            - 스택의 모든 카메라 모드를 업데이트
            - BlendWeight가 1.0이 되면 스택에서 제거
    - CameraComponent
        - 계산된 최종 CameraView를 적용

### ProjectPT에서 어떻게 적용했나

- ProjectPT는 다양한 카메라 모드를 사용할 수 있는 LyraCamera 시스템을 적용했다.
- ThirdPerson
    - Blueprint를 생성해서 CameraMode를 생성해서 각각의 카메라 설정을 진행하도록 한다.
        <p align=><img src="https://github.com/user-attachments/assets/47299439-f9bd-449e-a0b9-3e235b5dff54" width="70%" height="70%"></p>
        
    - 벽에 붙어있으면 카메라 Offset을 조정하는 로직 추가
        
        ```csharp
        void UPTCameraMode_ThirdPerson::UpdatePreventPentration(float DeltaTime)
        {
        	FVector PivotLocation = GetPivotLocation();
        	FVector DesiredCameraPosition = View.Location;
        	FVector Direction = DesiredCameraPosition - PivotLocation;
        	FHitResult HitResult;
        	FCollisionQueryParams QueryParams;
        	QueryParams.AddIgnoredActor(GetTargetActor());
        
        	float DistBlockedPct = 1.0f;
        	bool bHit = GetWorld()->SweepSingleByChannel(
        		HitResult,
        		PivotLocation,
        		DesiredCameraPosition,
        		FQuat::Identity,
        		ECC_Camera,
        		FCollisionShape::MakeSphere(CameraCollisionRadius),
        		QueryParams
        	);
        
        	if (bHit)
        	{
        		FVector AdjustedLocation = HitResult.Location - Direction.GetSafeNormal();
        		View.Location = AdjustedLocation;
        	}
        }
        ```
        
- HeroComponent에서 CameraMode를 등록할 수 있도록 구현진행
    - HeroComponent에는 기본 CameraMode와 GAS에 사용되는 CameraMode를 저장해 카메라 모드를 등록
    - 주요코드
        
        ```csharp
        TSubclassOf<UPTCameraMode> UPTHeroComponent::DetermineCameraMode() const
        {
        	if (AbilityCameraMode)
        		return AbilityCameraMode;
        
        	const APawn* Pawn = GetPawn<APawn>();
        
        	if (!Pawn)
        		return nullptr;
        
        	if (UPTPawnExtensionComponent* PawnExtComp = UPTPawnExtensionComponent::FindPawnExtensionComponent(Pawn))
        	{
        		if (const UPTPawnData* PawnData = PawnExtComp->GetPawnData<UPTPawnData>())
        		{
        			return PawnData->DefaultCameraMode;
        		}
        	}
        
        	return TSubclassOf<UPTCameraMode>();
        }
        ```
        
    - GA_FireZoom에서는 어빌리티가 시작되면 해당 모드를 전환하도록 수정함
        <p align=><img src="https://github.com/user-attachments/assets/a88570fd-5baa-4cc5-b836-58f2bf0095eb" width="50%" height="50%"></p>