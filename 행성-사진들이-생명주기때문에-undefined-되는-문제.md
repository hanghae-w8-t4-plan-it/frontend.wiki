-> 상황 : 행성 사진들을 생명주기 때문에 API가 불리기전에 먼저 렌더가 되어서 undefined 이 되는 문제<br/>
-> 해결 : 원래는 행성 사진이 담긴 API와 다른 todo 관련 API 가 useEffect 를 asynchronous 가 fetch 가 되서 오류가 번번히 발생해 아래 사진과 같이 행성 사진을 불러오는 API 를 불러오는것이 fulfilled 되게 synchronous 처리 해주었다. 

<img width="608" alt="Screen Shot 2022-10-03 at 3 50 50 PM" src="https://user-images.githubusercontent.com/48500149/193516918-b2828e10-f070-4b53-8725-e9961486f4b2.png">
