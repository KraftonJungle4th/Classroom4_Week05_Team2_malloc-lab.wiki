> 아래는 [카네기멜론 컴공 수업 강의](https://scs.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=3efacbed-aa6d-4d18-b354-24cdc453e1e8)를 슬쩍 듣고 정리한 내용입니다.

- **Explicit free list**
    - 전체 heap 메모리에서
    가용 블럭 부분만 따로 떼어내서
    **연결리스트 형태**로 관리하는 방식
    - 가용 블럭만 저장되어 있는 자료구조에서
    새로 할당하려는 데이터 사이즈에 맞는 것을 탐색하는 방법을 쓸 수 있음
    - 가용 연결리스트의 각 block Structure는
    payload가 들어갈 공간에 `next` , `prev` 노드의 주소를 담는 포인터 추가해서 사용
    - 따라서 최소 Block사이즈는 header, footer, next, prev를 담을 수 있는 크기여야 함
    
    - **구현 방법**
        - **Allocate**
            - Free List에서 First-fit 방식으로 가용블럭을 찾고,
            찾은 경우, 해당 블럭을 꺼낸뒤,
            해당 블럭의 prev와 next 노드를 연결 시키기
        
        - **Free**
            
            
            - **LIFO 정책을 적용하여 관리**
                - Root 포인터를 만들어서,
                가용리스트의 head block의 주소를 담아놓고,
                새로운 free block을 전체 연결리스트의 head로 만들어,
                Root 포인터에 해당 block의 주소를 넣고,
                원래의 head는 새로운 free block의 next에 대입
            
            - **Block의 Address 순서대로 관리**
                - Free list를 search하여 적절한 address에 insert
                - 단편화 문제는 LIFO 방식보다 적게 나타나지만
                느림
                - 이런 search 문제를 해결하기 위해 Balanced Tree를 사용할 수도 있음.
                그러나 ordering process에 걸리는 시간이 또 있음.
                - Segregated Free List를 사용하면,
                LIFO의 문제와 Balanced Tree 등의 ordering process에 소비되는 문제를 모두 해결할 수 있음.
            
            - **문제는 Coalescing 과정에서 발생!**
                - case2처럼 이미 존재하는 free block의 뒤로 합체가 되면,
                사실 LIFO 안 따르고, 그냥 둬도 됨.
                주소값은 그대로고 size만 업데이트하면 되니까. 이런게 optimization임.
                - case3의 경우는 case2와 방향만 다를 뿐이라,
                마찬가지로 그냥둬도 되나 싶겠지만
                주소값이 update되기 때문에 어차피 head로 연결시키는 것과
                같은 시간의 일을 해줘야 해서,
                그냥 LIFO를 따르는 게 나음.
                - case4의 경우는,
                원래 존재하던 2개 노드가 합쳐져야 하기 때문에
                불가피 하게 header로 빼줘야 함
            
            - **따라서, Explicit Free List의 핵심 함수는?**
                - insert free block과
                remove free block 함수
                - 그것과 Coalescing의 기민한 결합!
    
    ![case1](https://www.notion.so/image/https%3A%2F%2Fprod-files-secure.s3.us-west-2.amazonaws.com%2F5261a9e7-e5b9-4e71-b383-63b7ad738cb5%2F90b12a8a-c5a8-4cd4-b3cc-83f5e40e2f8e%2FScreenshot_2024-02-19_at_01.34.55.png?table=block&id=0344bdbe-ff39-4cbf-8fab-384f0f306caf&spaceId=5261a9e7-e5b9-4e71-b383-63b7ad738cb5&width=2000&userId=89646be7-c392-4238-8784-8d69a180851e&cache=v2)
    
    ![case2](https://www.notion.so/image/https%3A%2F%2Fprod-files-secure.s3.us-west-2.amazonaws.com%2F5261a9e7-e5b9-4e71-b383-63b7ad738cb5%2Fd46c50b3-9336-4689-86b5-9bc62472e221%2FScreenshot_2024-02-19_at_01.37.04.png?table=block&id=7948568b-6455-45f8-a2ca-4fcc89255782&spaceId=5261a9e7-e5b9-4e71-b383-63b7ad738cb5&width=2000&userId=89646be7-c392-4238-8784-8d69a180851e&cache=v2)
    
    ![case3](https://www.notion.so/image/https%3A%2F%2Fprod-files-secure.s3.us-west-2.amazonaws.com%2F5261a9e7-e5b9-4e71-b383-63b7ad738cb5%2Fe1238495-3103-45c8-9961-90c4b7b94c36%2FScreenshot_2024-02-19_at_01.41.19.png?table=block&id=b9134667-3d4d-414c-bb77-67ca72147429&spaceId=5261a9e7-e5b9-4e71-b383-63b7ad738cb5&width=2000&userId=89646be7-c392-4238-8784-8d69a180851e&cache=v2)
    
    ![case4](https://www.notion.so/image/https%3A%2F%2Fprod-files-secure.s3.us-west-2.amazonaws.com%2F5261a9e7-e5b9-4e71-b383-63b7ad738cb5%2F346b973c-77c8-43aa-8919-01f5c4a02f88%2FScreenshot_2024-02-19_at_01.42.55.png?table=block&id=9ecfa9dc-8ebc-456d-8003-2d01aee065fb&spaceId=5261a9e7-e5b9-4e71-b383-63b7ad738cb5&width=2000&userId=89646be7-c392-4238-8784-8d69a180851e&cache=v2)
    
- **Segregate free list**
    - 전체 heap 메모리에서
    가용 블럭을 분리 하되,
    가용 블럭을 사이즈별 클래스로 나누어 관리하는 방식
    - **클래스 사이즈 종류는 배열**로 관리하고,
    클래스별 **블럭은 stack 방식의 연결리스트**로 관리
    - 이 클래스를 어떻게 나눌 것인가에 대한 이론이 아주 다양함.
        - 어쨌건 작은 fragmentation이 모여 외/내부 단편화를 만드니,
        작은 size는 잘게 Class를 나누는 것이 유리함
    
    - **클래스** 사이즈 종류 & 관리 방식
        - 각 클래스별 배열을 인덱스로 활용하여,
        각 인덱스에는 각 클래스의 head node의 주소를 연결해 놓는다
        
        ```c
        **// [ Free List Class ]**
        [1, 2, 4, 8, ...]
        
        // **[ Free List Heads Array ]**
        [Index 0] -> [Block A] -> [Block B] -> NULL
        [Index 1] -> [Block C] -> NULL
        ...
        [Index N] -> [Block X] -> [Block Y] -> NULL
        ```
        
    
    - 클래스 별 블럭의 **연결리스트**
        - 동일한 size를 갖는 가용 리스트들은
        `size`와 `Next node pointer`를 멤버로 갖는
        Structure의 노드로 구성한다.
        - 연결 리스트는 LIFO 정책으로 insert, delete된다.
            
            ```c
            typedef struct FreeBlock {
                size_t size;           
                struct FreeBlock* next;
            } FreeBlock;
            
            // **[ Linked List by Free List Size Classes ]**
            
            **[Class 1]**
            [Block A] -> [Block B] -> NULL
            	[Block A]: [Size | Next] -> [Block B]
            	[Block B]: [Size | Next] -> NULL
            
            **[Class 2]**
            [Block I] -> [Block J] -> NULL
            	[Block I]: [Size | Next] -> [Block J]
            	[Block J]: [Size | Next] -> NULL
            ```