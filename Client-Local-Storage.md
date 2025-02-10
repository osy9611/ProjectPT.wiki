# Client Local Storage

<aside>

클라이언트에서 직접 데이터를 저장해야하는 경우가 있다.(예: 레드닷, 게임설정 등)

해당 문서는 Unity에서 Client Local Storage를 구현했던 경험을 바탕으로
Unreal의 SaveGame을 활용한 Client Local Storage를 구현한 내용을 정리했다.

</aside>

### Unity에서의 Client Local Storage

> Unity에서는 SaveGame 같은 기능이 없어 직접 구현을 했었다.
해당 내용에서는 어떻게 구현을 진행했는지 간단하게 설명을 진행하고 넘어가려고 한다.
> 
- 주요 기능
    - BinaryFormatter를 사용하여 데이터를 바이너리 파일로 저장 및 불러오기
    - 여러 저장소를 ClientLocalStorageManager에서 관리
    - 주요 코드
        
        ```csharp
        public void BinarySerialize<T>(T t, string fileName, FileMode streamType = FileMode.Create)
        {
            var defaultFullPath = assetFolderPath + defaultFolder;
            if (!Directory.Exists(defaultFullPath))
            {
                Directory.CreateDirectory(defaultFullPath);
            }
        
            BinaryFormatter formatter = new BinaryFormatter();
            FileStream stream = new FileStream($"{defaultFullPath}/{fileName}", streamType);
            formatter.Serialize(stream, t);
            stream.Close();
        
            SetIsDirty<T>(false);
        }
        ```
        

### Unreal에서의 ClientLocalStorage

> Unreal에는 SaveGame 클래스를 상속해 구현을 진행했다.
> 
- 주요 기능
    
    
    | 기능 | 설명 |
    | --- | --- |
    | **데이터 저장** | Unreal의 `SaveGameToSlot`을 활용하여 게임 데이터를 로컬에 저장 |
    | **데이터 로드** | 게임 실행 시 `LoadGameFromSlot`을 사용하여 자동으로 저장된 데이터 불러오기 |
    | **자동 저장 시스템** | `SaveAllStorage()`를 호출하여 게임 종료 시 모든 데이터 자동 저장 |
    | **여러 유형의 저장소 지원** | `ELocalStorageType`을 사용하여 다양한 유형의 데이터 관리 |
- ClientLocaStorageBase
    - 각종 저장 데이터를 담당하는 기본 클래스
    - 데이터 저장 및 로드를 처리한다.
    - 하위 클래스에서 확장하여 특정 데이터 유형을 관리할 수 있도록 구현을 진행했다.
    - 주요 코드
        
        ```csharp
        bool UClientLocalStorageBase::SaveData()
        {
        	UEnum* EnumPtr = StaticEnum<ELocalStorageType>();
        	if (!EnumPtr)
        	{
        		UE_LOG(PTLog, Error, TEXT("[ClientLocalStorageBase] Invalid StorageType"));
        		return false;
        	}
        
        	// 저장 타입을 문자열로 변환하여 슬롯 이름으로 사용
        	FString EnumStr = EnumPtr->GetNameStringByIndex(static_cast<int32>(StorageType));
        	bool Result = UGameplayStatics::SaveGameToSlot(this, EnumStr, UserIndex);
        
        	UE_LOG(PTLog, Log, TEXT("[ClientLocalStorageBase] %s Save %s"), *EnumStr, Result ? TEXT("Success") : TEXT("Fail"));
        
        	return Result;
        }
        ```
        
- ClientLocalStorageSubsystem
    - 게임의 모든 저장 데이터를 관리하는 Subsystem
    - ClientLocalStorage 데이터를 생성, 조회, 저장 기능을 담당한다.
    - 주요 코드
        
        ```csharp
        void UClientLocalStorageSubsystem::LoadAllStorage()
        {
        	const UEnum* EnumPtr = StaticEnum<ELocalStorageType>();
        	if (!EnumPtr)
        	{
        		UE_LOG(PTLog, Error, TEXT("[ClientLocalStorageSubsystem] LoadAllStorage Fail: Enum Not Found"));
        		return;
        	}
        
        	UWorld* World = GetWorld();
        
        	for (int32 i = 0; i < EnumPtr->NumEnums(); ++i)
        	{
        		ELocalStorageType EnumValue = static_cast<ELocalStorageType>(EnumPtr->GetValueByIndex(i));
        		if (EnumValue == ELocalStorageType::NONE) continue;
        
        		// 저장된 데이터를 불러와서 StorageDatas에 저장
        		UClientLocalStorageBase* StorageBase = UClientLocalStorageBase::LoadClientLocalStorage(EnumValue, UserIndex);
        		if (StorageBase)
        		{
        			StorageDatas.Add(EnumValue, StorageBase);
        			StorageBase->CompleteLoadData(World);
        		}
        	}
        }
        ```