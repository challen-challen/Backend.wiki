## 💡 챌린지

### ✔ 챌린지 현황
- Request
  - URL
    ```js
    GET /api/challen
    ```
- Response

  | Name | Type | Description |
  | :--: | :--: | :-- |
  | sumPostNum | Integer | 총 챌린지 게시물 개수 |
  | todayPostNum | Integer | 오늘의 챌린지 게시물 개수 |
  | sumUserNum | Integer | 총 참여자 수 | 

### ✔ 챌린지 피드 받아오기
카테고리 별 챌린지 리스트 받아오기
- Request
  - URL
    ```js
    GET /api/posts?category=${}&sort=${}&skip=${}
    ```
  - Parameter

    | Name | Type | Description | Required | 
    | :--: | :--: | :-- | :--:|
    | category | String | 다음 값만 사용 가능 <br>- `electricity`: 전기<br>- `traffic`:   교통<br>- `airCondition`: 냉난방<br>- `resource`: 자원 | O |
    | sort | String | 정렬 유형 선택<br>다음 값만 사용 가능<br>- `likes`: 좋아요 순<br>-  `latest`: 최신순 | O |

### ✔ 챌린지 1개 받아오기
- Request
  - URL
    ```js
    GET /api/challen/post/${postId}
    ```
  - Parameter

    | Name | Type | Description | Required | 
    | :--: | :--: | :-- | :--:|
    | postId | String | 챌린지 게시물의 id | O | 

- Response

  | Name | Type | Description |
  | :--: | :--: | :-- |
