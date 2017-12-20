
angularjs기반의 웹 서비스를 빌드할 때, 설정된 locale에 따라 언어변환이 완료된 산출물이 나옴

> NOTE: 상용서비스에서 코드 추적을 위해 sourcemap파일도 생성할 수 있게 개발


* ## 기간
  * 2016/04 ~ 2016/04


* ## 개발인원
  * 1명


* ## 역할
  * 전체 프로세스 설계/구현


* ## 개발스택
  * javascript
  * node
  * grunt


* ## 예시

locale을 ko-kr로 설정

>Note: 모듈 적용 전과 후 **##\_OOO\_OOO\_##** 패턴이 어떻게 변환되는지 주목해주세요

### 모듈 적용 전
example/some-directive.html
```html
...
<div class="ts-minor tc-light m-t-2 clearfix">
    <span class="cursor-pointer" ng-click="$UI.like(comment)">
        <span class="icon icon-heart"></span> ##_COUNT_OF_LIKE_[comment.count.like | number:0]_##</span>
    </span>
    <span ng-if="reply && comment.count.reply">
        <span ng-class="::replyClass" ng-click="reply()">##_COUNT_OF_REPLY_OF_COMMENT_[comment.count.reply | number:0]_##</span>
    </span>
    <span ng-if="reply && !comment.count.reply">
        <span ng-class="::replyClass" ng-click="reply()">##_WRITE_REPLY_OF_COMMENT_##</span>
    </span>
    <span ng-if="delete">
        <span class="cursor-pointer" ng-click="delete()">##_DELETE_##</span>
    </span>
</div>
```
example/some-directive.js
```javascript
npApplication.directive('someDirectiveItem', function(...) {

    var component = {
        restrict: 'A',
        scope: { ... },
        templateUrl: '/example/some-directive-item.html',
        link: {}
    };

    function doDelete(isReply, commentId, ownerId) {

        var message = '##_ARE_YOU_SURE_DELETE_COMMENT_2_##';

        if(!isReply)
            message += '\n##_REPLIES_OF_COMMENT_WILL_BE_ALSO_DELETED_##';

        $npMessageBox.open('##_INFORM_##', message, { confirm: ['##_CANCEL_##', '##_DELETE_##'] })
        ...
    }

    component.link.pre = function($scope, $element, $attrs) {
        ...
    };

    return component;

});
```


### 모듈 적용 후
example/some-directive.ko-kr.html
```html
...
<div class="ts-minor tc-light m-t-2 clearfix">
    <span class="cursor-pointer" ng-click="$UI.like(comment)">
        <span class="icon icon-heart"></span> 좋아요 {{ comment.count.like | number:0] }}개</span>
    </span>
    <span ng-if="reply && comment.count.reply">
        <span ng-class="::replyClass" ng-click="reply()">답글 {{ comment.count.reply | number:0 }}개</span>
    </span>
    <span ng-if="reply && !comment.count.reply">
        <span ng-class="::replyClass" ng-click="reply()">답글 달기</span>
    </span>
    <span ng-if="delete">
        <span class="cursor-pointer" ng-click="delete()">삭제</span>
    </span>
</div>
```
example/some-directive-item.ko-kr.js
```javascript
npApplication.directive('someDirectiveItem', function(...) {

    var component = {
        restrict: 'A',
        scope: { ... },
        templateUrl: '/example/some-directive-item.html',
        link: {}
    };

    function doDelete(isReply, commentId, ownerId) {

        var message = '선택한 댓글을 삭제하시겠어요?';

        if(!isReply)
            message += '\n 댓글의 답글도 모두 삭제됩니다.';

        $npMessageBox.open('알림', message, { confirm: ['취소', '삭제'] })
        ...
    }

    component.link.pre = function($scope, $element, $attrs) {
        ...
    };

    return component;

});
```
