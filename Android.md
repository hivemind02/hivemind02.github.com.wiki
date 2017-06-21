### basics
* [Things That Cannot Change](http://android-developers.blogspot.kr/2011/06/things-that-cannot-change.html)
* [Android의 이미지로딩 라이브러리](http://d2.naver.com/helloworld/429368)
* [How Android Draws Views](http://developer.android.com/intl/ko/guide/topics/ui/how-android-draws.html)
* [Developing for Android](https://medium.com/google-developers/developing-for-android-introduction-5345b451567c#.liodfwiah)
* [Material Design Guideline](https://www.google.com/design/spec/material-design/introduction.html)
* [android best practice](https://github.com/futurice/android-best-practices)
* [android-testing-templates](https://github.com/googlesamples/android-testing-templates)
* [Best Android Libraries for Developers](https://cloudrail.com/best-android-libraries-for-developers/)

### Tasks and statck
* [Tasks and statck](http://developer.android.com/guide/components/tasks-and-back-stack.html)
* [CodePath Android Cliffnotes](https://github.com/codepath/android_guides/wiki)

### fragment
* [Fragment Transactions Reference](http://daniel-codes.blogspot.kr/2012/06/fragment-transactions-reference.html)
* [Fragment Transactions & Activity State Loss](http://www.androiddesignpatterns.com/2013/08/fragment-transaction-commit-state-loss.html)
* [activity#alwaysRetainTaskState](http://developer.android.com/intl/ko/guide/topics/manifest/activity-element.html#always)
* [Android's matryoshka problem](http://delyan.me/android-s-matryoshka-problem/)
* [Android. Support library. Nested fragments and startActivityForResult()](http://blog.shamanland.com/2014/01/nested-fragments-for-result.html)

### Flow & Mortar
* [Advocating Against Android Fragments](https://medium.com/square-corner-blog/advocating-against-android-fragments-81fd0b462c97#.tkeo803e4)
* http://stackoverflow.com/questions/31021429/what-is-the-prefered-way-to-save-restore-screen-state-with-flow-mortar-dagge/31279239#31279239

### network
* [volley 설명](https://gist.github.com/benelog/5981448)

### open gl
* [Game Performance: Vertex Array Objects](http://android-developers.blogspot.kr/2015/10/game-performance-vertex-array-objects.html)

### view
* [Android RecyclerView 사용하기](http://www.kmshack.kr/2014/10/android-recyclerview/)
* [Data binding](https://developer.android.com/tools/data-binding/guide.html)

#### coordinator layout
* [NESTED SCROLLING WITH COORDINATORLAYOUT ON ANDROID](https://lab.getbase.com/nested-scrolling-with-coordinatorlayout-on-android/)
* [Intercepting everything with CoordinatorLayout Behaviors](https://medium.com/google-developers/intercepting-everything-with-coordinatorlayout-behaviors-8c6adc140c26#.bs50ytexl)
* [Android Devloper: Using Touch Gestures](http://developer.android.com/training/gestures/index.html)
* [Codepath: Handling Scrolls with CoordinatorLayout](https://github.com/codepath/android_guides/wiki/Handling-Scrolls-with-CoordinatorLayout)
 * [issues: Handling Scrolls with CoordinatorLayout #80](https://github.com/codepath/android_guides/issues/80)
* match_parent 인 부모와 wrap_content 이 child 구조에서 height 가 화면사이즈를 넘어가지 않는 문제
  - measureChild()/measureChildWithMargin 을 오버라이드해서 height spec 을 UNSPECIFIED 로 지정해주어야 한다.
  - http://stackoverflow.com/questions/16022841/when-will-measurespec-unspecified-and-measurespec-at-most-be-applied

#### 라이브러리 configuration 설정하기
- https://github.com/googlesamples/android-ndk/wiki#how-to-trace-code-in-native-lib
- https://developer.android.com/studio/build/dependencies.html#library_dependency_configurations
- http://tools.android.com/tech-docs/new-build-system/user-guide#TOC-Library-Publication