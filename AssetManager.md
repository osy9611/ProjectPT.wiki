<aside>

Unity에서는 Addressable을 사용해서 리소스를 관리했었다. Unreal의 AssetManager와 비교해 차이점을 정리했다.

</aside>

### Unity에서 사용했던 에셋 관리법

- 기본적으로 Addressable을 이용해서 리소스를 관리했다.
(AssetBundle과 Resource 방식도 있지만 해당 부분은 이 글에서 다루지 않겠다)
- Addressable을 이용한 ResourceManager를 구현할때 고려했던 사항
    - 리소스 중복 로드를 방지하기 위해서 각 AsyncOperationHandle 관리함
    - 프리팹 내에서 암묵적으로 리소스 중복 로딩되는 문제

### Unreal의 AssetManager

- 유니티와 비슷하게 리소스를 로딩하고 관리하는데 중점을 두고있다.
- Unreal의 에셋의 종류
    - Primary Asset
        - AssetManager가 직접적으로 로딩 가능한 에셋
        - 대표적으로 UWorld 에셋이 있음
        - UWorld와 같은 맵에 대한 정보는 언리얼 엔진 프로젝트를 생성하면 디폴트 세팅으로 에셋 매니저가 참조할 수 있게 해준다.
            
            ![image](https://github.com/user-attachments/assets/d7e2b61b-2d3d-412f-8433-5c9b87a8cb67)
            
    - Secondary Asset
        - 에셋 매니저가 직접적으로 처리하고 로딩하지 못하는 에셋
        - 대부분의 에셋이 Seconary Asset이다.
- Secondary Asset을 AssetManager로 로딩하게 되면 어떻게 될까?
    - AssetManager로 로드는 가능하다.
    - LoadObject와 같이 섞어서 사용을 하게되면 문제가 생기는거 같다.
    LoadObject와 AssetManager를 같이 사용하게 되면 동일한 에셋이 여러 번 로드될 수 있다.
- Unity의 Addressable과의 차이점

  | **기능** | **AssetManager** | **Addressables (Unity)** |
  | --- | --- | --- |
  | **핸들 관리** | `FStreamableHandle`로 추적 가능. 필수는 아니며 필요에 따라 관리. | `AsyncOperationHandle`을 명시적으로 관리. 메모리 해제를 위해 핸들 릴리즈 필요. |
  | **중복 로딩 방지** | 자동으로 중복 로드 방지. 동일 리소스 요청 시 기존 핸들 재사용. | 자동으로 중복 로드 방지. 동일 리소스 요청 시 핸들 재사용. |
  | **비동기 로드 방식** | `RequestAsyncLoad`로 비동기 로드 수행. 완료 시 콜백 호출. | `Addressables.LoadAssetAsync`로 비동기 로드 수행. 핸들 반환. |
  | **메모리 관리** | GC로 자동 관리. 하지만 언로드를 명시적으로 호출해야 메모리 해제 가능. | 핸들 해제 및 명시적 `Addressables.Release` 호출 필요. |

### Unreal에서 구현한 AssetManager

- 동기 로드
    
    ```csharp
    template<typename AssetType>
    AssetType* UPTAssetManager::GetAsset(const TSoftObjectPtr<AssetType>& AssetPointer, bool bKeepMemory)
    {
    	AssetType* LoadedAsset = nullptr;
    
    	const FSoftObjectPath& AssetPath = AssetPointer.ToSoftObjectPath();
    	if (AssetPath.IsValid())
    	{
    		LoadedAsset = AssetPointer.Get();
    		if (!LoadedAsset)
    		{
    			LoadedAsset = Cast<AssetType>(SynchronusLoadAsset(AssetPath));
    
    			//ensureAlwaysMsgf : 실행 중지하지 않고 오류 보고
    			ensureAlwaysMsgf(LoadedAsset, TEXT("Failed to loaded asset [%s]"), *AssetPointer.ToString());
    
    			if (LoadedAsset && bKeepMemory)
    			{
    				//여기서 AddLoadAsset은 메모리에 상주하기 위한 장치라고 생각하면 됨
    				// - 한번 등록되면 직접 내리지 않는한 Unloaded가 되지 않음(캐싱된다는 의미)
    				Get().AddLoadedAsset(Cast<UObject>(LoadedAsset));
    			}
    		}
    	}
    
    	return LoadedAsset;
    }
    ```
    
- 비동기 로드
    
    ```csharp
    template <typename AssetType>
    void UPTAssetManager::GetAssetAsync(const TSoftObjectPtr<AssetType>& AssetPointer, TFunction<void(UObject*)> callback, bool bKeepInMemory)
    {
    	const FSoftObjectPath& AssetPath = AssetPointer.ToSoftObjectPath();
    	if (AssetPath.IsValid())
    	{
    		AssetType* LoadedAsset = nullptr;
    
    		LoadedAsset = AssetPointer.Get();
    		if (!LoadedAsset)
    		{
    			AsynchronusLoadAsset(AssetPath, [bKeepInMemory, callback](UObject* result)
    				{
    					if (result && bKeepInMemory)
    						Get().AddLoadedAsset(result);
    
    					callback(result);
    				});
    		}
    	}
    }
    ```

            