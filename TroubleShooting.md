## ⚠️ 트러블 슈팅

### 1. music의 review get 도중 이슈


review를 get하려던 도중 해당과 같은 오류가 나왔다.

```python
class ReviewView(APIView):
    def get(self, request, music_id):
        review = Review.objects.get(music_id=music_id)
        print(review)
        serializer = ReviewMusicSerializer(review, many=True)
        return Response(serializer.data, status=status.HTTP_200_OK)
```

![Untitled](https://user-images.githubusercontent.com/113073174/210761191-edf6fdbc-8881-41ce-b8f0-215e1c17f57a.png)


# 시도 1

```
class ReviewView(APIView):
    def get(self, request, music_id):
        music = Music.objects.get(id=music_id)
        comment = music.review_set.all()
        serializer = ReviewMusicSerializer(comment, many=True)
        return Response(serializer.data, status=status.HTTP_200_OK)
```

해당과 같이 related_name을 이용하여

Model.related_name.all()을 이용하여 시리얼라이저를 진행하면 MultipleObjectsReturned 이슈를 해결하고 원하는 데이터를 조회할 수 있다.

# 시도 2

```python
class ReviewView(APIView):
    def get(self, request, music_id):
        review = Review.objects.filter(music_id=music_id)
        serializer = ReviewMusicSerializer(review, many=True)
        return Response(serializer.data, status=status.HTTP_200_OK)
```

music_id는 review DB의 종속되어있는 id이며, 

해당 id를 통하여 필요한 데이터를 조회하고 싶을 때는 objects.filter()를 사용하여 조회 할 수 있다.

## 이슈 해결 결과

![Untitled](https://user-images.githubusercontent.com/113073174/210761256-e9fa9838-38ae-40a1-921f-c447365e8ef6.png)


위의 사진과 같이 두 가지의 방법으로 related_name을 이용하거나, filter를 이용하니, music_id의 review GET 결과가 잘 나오는 것을 확인 할 수 있다.