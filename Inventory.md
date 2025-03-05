# Inventory

<aside>

해당 문서는 인벤토리 시스템을 구현한 내용이다.

</aside>

### 결과물

<table>
  <tr>
    <td align="center">
      <strong>Item ToolTip</strong><br>
      <img src="https://github.com/user-attachments/assets/fa4e9cc1-3381-494a-b769-99e0952175e3" width="100%" alt="Item ToolTip GIF">
    </td>
    <td align="center">
      <strong>Item Divide</strong><br>
      <img src="https://github.com/user-attachments/assets/35a93fce-c54a-4848-be31-b7206a9f195cc" width="80%" height="80%" alt="Item Divide GIF">
    </td>
    <td align="center">
      <strong>Item Category</strong><br>
      <img src="https://github.com/user-attachments/assets/fc5b7d2c-269a-48c9-bebe-053febaba079" width="80%" height="80%" alt="Item Category GIF">
    </td>
    <td align="center">
      <strong>Item Drag&Drop, Sort </strong><br>
      <img src="https://github.com/user-attachments/assets/fdb81cc7-76ad-4d25-a369-d18db93e168a" width="80%" height="80%" alt="Item Drag&Drop, Sort GIF">
    </td>
  </tr>
</table>

**주요 기능**

- **아이템 이동**
    - 드래그 앤 드롭을 통한 아이템 이동 기능 구현
- **아이템 정렬**
    - 등급, 아이템 타입, TableID 순으로 정렬하는 정렬 기능 추가
- **아이템 필터링**
    - 아이템 타입에 따른 필터링 기능 추가
- **아이템 나누기 및 병함**
    - 아이템에 따라 나누기 및 병합이 가능하도록 구현
- **아이템 툴팁**
    - 아이템에 따라 툴팁이 다르게 나오도록 구현

### 분석 및 고려사항

 **UI/UX 고려 사항**

- **아이템 이동**
    - 아이템 이동 시 전체 인벤토리 데이터를 갱신하지 않고 교환된 데이터만 업데이트하여 성능 최적화
    - 서버 연동 시 클라이언트에서 UI 갱신을 선행하고 이후 서버 요청을 보내는 방식 고려
- **아이템 필터링**
    - 카테고리 기반 필터링을 적용하여 사용자가 원하는 아이템만 조회 가능하도록 구현
- **아이템  병합, 나누기**
    - 특정 키 입력 시 아이템 나누기 UI를 표시하고 사용자의 입력을 받아 분할 수행
    - 병합 시 스택 제한을 고려하여 최대치를 초과하지 않도록 설계
- **아이템 툴팁**
    - 마우스 오버 시 아이템의 상세 정보를 보여주도록 구현 (등급, 설명, 사용 가능 여부 등)

**서버 연동 및 확장성**

- **서버 연동 대비 설계**
    - 현재는 클라이언트 단에서 동작하지만, GUID 기반으로 아이템을 관리하여 서버와의 동기화할 수 있도록 준비
    - 향후 서버 연동 시 아이템 획득/삭제/이동 등의 요청을 서버에서 처리하고 결과를 반영하는 구조로 확장 가능

### 구현 내용

**아이템 데이터 갱신**

- 로그인 또는 인벤토리 동기화 요청이 들어오면 데이터 동기화 진행
- 아이템 삭제 및 추가, 전체 업데이트를 통해 부분 데이터 동기화할 수 있도록 구현
- 주요 코드
    
    ```csharp
    void UPTUserData_Inventory::UpdateSlotData(const TArray<FInventoryItem>& ServerInventory)
    {
    	if (ServerInventory.IsEmpty())
    		return;
    
    	EmptySlots.IsEmpty();
    
    	InventoryData.Reset();
    	ItemIDToGUIDMap.Reset();
    
    	for (const FInventoryItem& InvenItem : ServerInventory)
    	{
    		if (!InventoryData.Contains(InvenItem.GUID))
    		{
    			InventoryData.Add(InvenItem.GUID, InvenItem);
    		}
    
    		TSet<FString>& GUIDSet = ItemIDToGUIDMap.FindOrAdd(InvenItem.ItemID);
    		if (!GUIDSet.Contains(InvenItem.GUID))
    		{
    			GUIDSet.Add(InvenItem.GUID);
    		}
    	}
    
    	TSet<int32> UsedSlots;
    	for (const TPair<FString, FInventoryItem>& Pair : InventoryData)
    	{
    		UsedSlots.Add(Pair.Value.SlotNum);
    	}
    
    	for (int32 Slot = 0; Slot < MaxSlots; ++Slot)
    	{
    		if (!UsedSlots.Contains(Slot))
    		{
    			EmptySlots.Add(Slot);
    		}
    	}
    }
    ```
    

**아이템 이동 및 병합**

- NativeOnDrop 함수가 호출되면 이동 또는 병합이 가능한지 검증 후 처리
- 이동 및 병합이 가능하면 클라이언트는 데이터를 즉시 갱신하고, 서버 연동 시 서버 요청을 보내는 방식으로 구현
- 주요코드
    
    ```csharp
    void UPTInventoryWidget::OnCellDropped(UPTItemCell_Drag* DraggedCell, UPTItemDragOperation* DragDropOperation)
    {
    	if (!DragDropOperation)
    		return;
    
    	UPTItemCell_Inventory* TargetCell = Cast<UPTItemCell_Inventory>(DraggedCell);
    	UPTItemCell_Inventory* SelectCell = Cast<UPTItemCell_Inventory>(DragDropOperation->SourceCell);
    	if (TargetCell == SelectCell)
    		return;
    
    	if (TargetCell->Data->TableID == SelectCell->Data->TableID)
    	{
    		FItemData* ItemData = GetItemData(SelectCell->Data->TableID);
    		if (!ItemData)
    			return;
    
    		if (ItemData->CanStack)
    		{
    			if (ItemData->MaxStackCount > TargetCell->Data->Amount || ItemData->MaxStackCount > SelectCell->Data->Amount)
    			{
    				MergeItem(SelectCell, TargetCell);
    				return;
    			}
    		}
    	}
    
    	SwapItem(SelectCell, TargetCell);
    }
    ```
    

**아이템 나누기**

- 아이템을 나누는 팝업을 띄운 후 아이템 개수를 지정하고 적용
- 서버 연동 시 아이템 나누기 요청을 서버에 보내고 결과를 UI에 반영
- 주요 코드
    
    ```csharp
    void UPTUserData_Inventory::DivideItemData(FString ItemGUID, int32 DivideCount)
    {
    	if (ItemGUID.IsEmpty())
    	{
    		UE_LOG(PTLog, Error, TEXT("[PTUserData_Inventory] Divide Item Fail ItemGUID is Empty"));
    		return;
    	}
    
    	if (DivideCount < 0)
    	{
    		UE_LOG(PTLog, Error, TEXT("[PTUserData_Inventory] Divide Item Fail DivideCount Under 0"));
    		return;
    	}
    
    	FInventoryItem* Item = InventoryData.Find(ItemGUID);
    	if (!Item)
    	{
    		UE_LOG(PTLog, Error, TEXT("[PTUserData_Inventory] Divide Item Fail ItemGUID Not Found InventoryData"));
    		return;
    	}
    
    	if (Item->Count < DivideCount)
    	{
    		UE_LOG(PTLog, Warning, TEXT("[PTUserData_Inventory] Divide Item Fail Not enough items to divide. Current: %d, Requested: %d"), Item->Count, DivideCount);
    		return;
    	}
    
    	int32 EmptySlot = GetEmptySlot();
    	if (EmptySlot == -1)
    	{
    		UE_LOG(PTLog, Warning, TEXT("[PTUserData_Inventory] Divide Item Fail: No available slots to place new item"));
    		return;
    	}		
    
    	Item->Count -= DivideCount;
    
    	//서버와의 통신을 할것이다(아마)
    	FInventoryItem NewItem;
    	NewItem.GUID = FGuid::NewGuid().ToString();
    	NewItem.ItemID = Item->ItemID;
    	NewItem.Count = DivideCount;
    	NewItem.SlotNum = EmptySlot;
    
    	InventoryData.Add(NewItem.GUID, NewItem);
    
    	UpdateUI();
    }
    ```