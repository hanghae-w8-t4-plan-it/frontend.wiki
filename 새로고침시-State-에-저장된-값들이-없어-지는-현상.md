-> 상황 : 전에 이미 저장된 카테고리들의 값들이 유저가 수정하기 위해서 열었고 새로고침 했을때 state 에 담긴 값들이 없어 지는 현상<br/>
-> 해결 : 새로고침시 dispatch 를 통해 해당 페이지에 값들을 불러오는게 아니라 직접 API 를 fetch 하여서 값이 넘오면 상응하는 값을 찾아서 setState 로 넣어주어 새로고침하여서 사진과 같은 방법으로 이전값이 나오게 해주었다. 

![Screen Shot 2022-10-03 at 4 02 14 PM](https://user-images.githubusercontent.com/48500149/193518537-a9d8ca6a-7e5f-4bda-bcdf-30c42ac52ab6.png)
